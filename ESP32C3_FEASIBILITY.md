# ESP32-C3 可行性調查：5 ms connection interval

日期：2026-11-29
ESP-IDF：v6.1（`C:\esp\v6.1\esp-idf`）
Toolchain：`riscv32-esp-elf` esp-15.2.0_20251204

## 背景

在 ESP32-C6 上，Switch 2 的重連路徑要求 5 ms connection interval（4 × 1.25 ms）。C6 controller 不接受低於 7.5 ms 的值，結果是連線會建立、notification 也送得出去，但主機不採用 HID report。實證與 A/B 測試見 [`SWITCH2_C6_HANDOFF.md`](SWITCH2_C6_HANDOFF.md)。

目前專案的解法是在 build 時 patch C6 的 controller archive（`cmake/switch2_ble_patch.cmake`、`tools/prepare_switch2_ble_lib.py`）。

這份文件要回答的是：**市售的 ESP32-C3 USB dongle（USB-CDC、Wi-Fi + BLE 5.0）能不能跑這個專案？如果能，需要同樣的 patch 嗎？**

## 結論

**C3 不需要 binary patch。** C3 controller 的 interval 下限是一個執行期變數，ESP-IDF 已經提供官方 Kconfig 選項，可以把它降到 3.75 ms，而且預設就是開啟的。

剩下的風險在 radio 時序、記憶體和移植工作，不在 controller 拒絕連線這一層。最終仍要拿真機驗收。

## 逆向證據

### C6 對照（`lib_esp32c6/esp32c6-bt-lib/esp32c6/libble_app.a`，`ble_ll_conn.c.o`）

`r_ble_ll_conn_slave_start` 處理 CONNECT_IND 的地方：

```
178:  lhu   a4,140(s0)          ; conn interval
184:  addi  a5,a4,-6            ; ← 下限 6 寫死在指令裡（patch 改成 -4）
18a:  slli/srli a5 (u16)
18e:  addi  a2,a3,-902          ; 0xc7a = 3200 - 6
192:  bltu  a2,a5,.L1081        ; 超出 6..3200 → 拒絕
```

下限是 immediate 常數，沒有任何設定可以改，所以只能 patch 二進位。

### C3（`lib_esp32c3_family/esp32c3/libbtdm_app.a`）

C3 和 S3 共用 RivieraWaves 架構的 controller（`bt_rw_v9.o`、`lld_*`、`llc_*`），程式碼跟 C6 的 `ble_ll_*` 完全不同。

**slave 收到 CONNECT_IND**：`lld_adv.o` 裡的 `r_lld_adv_pkt_rx_connect_ind_hack`

```
c4:  lhu   a4,54(sp)            ; supervision timeout
ca:  addi  a2,a5,-906           ; timeout 範圍 10..3200
ce:  addi  a3,a4,-10
d6:  bltu  a2,a3,.L717          ; → 拒絕
da:  lui   a2,%hi(g_ble_con_interval_min)
de:  lhu   a3,50(sp)            ; conn interval
e2:  lhu   a2,%lo(g_ble_con_interval_min)
e6:  bltu  a3,a2,.L717          ; interval < g_ble_con_interval_min → 拒絕
ea:  addi  a5,a5,-896           ; 0xc80 = 3200
ee:  bltu  a5,a3,.L717          ; interval > 3200 → 拒絕
f6:  li    a2,499
fa:  bltu  a2,a5,.L717          ; latency > 499 → 拒絕
```

**connection parameter update**：`llc_con_upd.o` 裡的 `r_llc_con_upd_param_in_range_hack`，同樣讀 `g_ble_con_interval_min`，沒有寫死 6。

**`g_ble_con_interval_min`**：定義在 `arch_main.o`，`.data` 的初始值是 `06 00`，也就是 6（7.5 ms）。`llm_init.o` 裡 central 端的 create connection（`f_hci_le_create_con_cmd_handler`、`f_hci_le_ext_create_con_cmd_handler`）也讀這個變數。

**`ble_min_conn_interval_enable(uint16_t)`**（`arch_main.o`）：

```
sh   a0, g_ble_con_interval_min                     ; 寫入新的下限
sw   r_llc_con_upd_param_in_range_hack → r_ip_funcs_p[1512/4]  ; 換掉 ROM 版的範圍檢查
```

### ESP-IDF 的呼叫點

`components/bt/controller/esp32c3/bt.c:1353`：

```c
#if CONFIG_BT_CTRL_BLE_MIN_CONN_INTERVAL_ENABLE
    ble_min_conn_interval_enable(3); // 3 * 1.25 = 3.75ms
#endif
```

`components/bt/controller/esp32c3/Kconfig.in:575`：

```
config BT_CTRL_BLE_MIN_CONN_INTERVAL_ENABLE
    bool "Allow BLE connection interval below the spec minimum"
    default y
    ... On ESP32-C3/S3, when this option is enabled, the connection interval
    can go as low as 3 * 1.25 ms = 3.75 ms.
```

這個 Kconfig 只存在於 `esp32c3` controller 目錄（C3/S3 共用），C6 沒有對應的選項。

## C6 與 C3 dongle 比較

| 項目 | C6（已驗證） | C3 dongle | 備註 |
|---|---|---|---|
| 5 ms interval | 需要 binary patch | Kconfig，預設開啟 | 見上方證據 |
| USB Serial/JTAG | 有 | 有 | serial ingress 不用改 |
| Flash | 8 MB | 多半 4 MB | app 約 1.3 MB，現在的 partition 到 0x310000，4 MB 放得下 |
| SRAM | 512 KB | 400 KB | Wi-Fi、NimBLE、httpd 同時開可能比較緊 |
| CPU | 單核 RISC-V 160 MHz | 單核 RISC-V 160 MHz | 一樣 |
| Radio | Wi-Fi 6 + BLE 5 + 802.15.4 | Wi-Fi 4 + BLE 5 | 都是單一 2.4 GHz radio 加上 coex |

## 移植待辦

1. 在 `CMakeLists.txt` 開放 `esp32c3` target，`cmake/switch2_ble_patch.cmake` 只在 `esp32c6` 時引入。
2. 新增 `sdkconfig.defaults.esp32c3`：確認 `CONFIG_BT_CTRL_BLE_MIN_CONN_INTERVAL_ENABLE=y`，flash 設 4 MB，NimBLE 照現有設定。
3. 檢查程式碼裡是否有 C6 專屬的 API 或 sdkconfig 依賴，例如 `CONFIG_BT_LE_*`，C3 用的是 `CONFIG_BT_CTRL_*`。
4. 第一輪先用 `sdkconfig.usb_only`（關掉 Wi-Fi），排除 coex 干擾。
5. 加一個 build-time 或啟動時的檢查，確認 `g_ble_con_interval_min <= 4`，讓 fail-closed 的程度跟 C6 的 ELF 驗證一樣。

## 真機驗收（照 C6 的標準）

- [ ] 首次配對
- [ ] 重開機後自動重連，連按四次 A 全部收到
- [ ] Switch 2 睡眠 → 喚醒 → 重連，連按四次 A 全部收到
- [ ] serial ingress：`invalid = 0`
- [ ] （第二輪）開啟 Wi-Fi 後重跑上面各項，並做 coexistence soak

## 重現方式

```sh
T=~/.espressif/tools/riscv32-esp-elf/esp-15.2.0_20251204/riscv32-esp-elf/bin
mkdir c3 && cd c3
$T/riscv32-esp-elf-ar x $IDF_PATH/components/bt/controller/lib_esp32c3_family/esp32c3/libbtdm_app.a
$T/riscv32-esp-elf-objdump -dr --disassemble=r_lld_adv_pkt_rx_connect_ind_hack lld_adv.o
$T/riscv32-esp-elf-objdump -dr --disassemble=ble_min_conn_interval_enable arch_main.o
$T/riscv32-esp-elf-objdump -s -j .data.g_ble_con_interval_min arch_main.o
```
