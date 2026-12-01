# RL78_F24_Xmodem_Transfer

[繁體中文](README.zh-TW.md) | [English](README.md)

Xmodem 獨立通訊測試範例，使用自己的 HEX 安裝，測試期間不擦寫 Flash。

## 硬體與建置

| 項目 | 設定 |
| --- | --- |
| MCU | RL78/F24，R7F124FPJ5xFB |
| 時脈 | X1 4 MHz，CPU 40 MHz |
| 資料 UART1 | TX P74／RX P75，115200，8-N-1 |
| 診斷 UART0 | TX P15／RX P16，115200，8-N-1 |
| 本專案交付檔 | `DefaultBuild/RL78_F24_Xmodem_Transfer.hex` |

以 CS+ IDE 開啟 `RL78_F24_Xmodem_Transfer.mtpj` 並執行 Build／Rebuild。
周邊設定變更後先在同名 `.scfg` Generate Code，再 Rebuild。
本專案持有獨立來源碼與工具。

## 操作

1. 以燒錄器安裝 `DefaultBuild/RL78_F24_Xmodem_Transfer.hex`。
2. 離開 Debug 並拔除 E2 Lite，以 standalone 執行。
3. 完成 Tool 的 **Open + Probe Host**，選擇 **UART / Xmodem → Xmodem Transfer**。
4. 執行 **Discover Test Target → Transfer Test**，核對通訊測試結果。

## 映像與限制

- Transfer 僅使用自己的 HEX，不需要 App BIN。
- 247 KiB 是配對 Boot/App 的完整更新 BIN 上限。
- Flash 更新與 ENTER 不屬於 Transfer 操作。

## 工程入口

- `custom_func.c`：`hardware_init()` 初始化與 `loop()` 前景服務。
- `hal/device`：板級初始化、UART、timer 與 CPU 交接。
- `hal/isp`：封包、狀態與資料傳輸。
- `hal/image`：metadata 與 CRC 驗證。
- `hal/flash`：選定更新角色的 Flash 服務。
- `tools`：專案內建置、metadata 與封裝檢查。

[完整指南 Markdown](docs/PROJECT_GUIDE.md) · [HTML](docs/PROJECT_GUIDE.html) · [PDF](docs/PROJECT_GUIDE.pdf)

[Tool 操作](https://released.github.io/slide_simple_renesas_isp_tool/xmodem.html) · [工程與接線](https://released.github.io/slide_boot_loader_for_RL78/xmodem-device.html#upgrade-f24-xmodem) · [封包格式](PROTOCOL.md)

## ????

[Transfer](https://github.com/released/RL78_F24_Xmodem_Transfer) ? [Boot](https://github.com/released/RL78_F24_ISP_Boot_loader_Xmodem) ? [App](https://github.com/released/RL78_F24_ISP_Boot_loader_Xmodem_app)
