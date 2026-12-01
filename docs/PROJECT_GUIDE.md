# RL78_F24_Xmodem_Transfer 使用與架構

[專案首頁](../README.zh-TW.md) · [English entry](../README.md)

Xmodem 獨立通訊測試範例，使用自己的 HEX 安裝，測試期間不擦寫 Flash。

## 第一次使用

1. 以燒錄器安裝 `DefaultBuild/RL78_F24_Xmodem_Transfer.hex`。
2. 離開 Debug 並拔除 E2 Lite，以 standalone 執行。
3. 完成 Tool 的 **Open + Probe Host**，選擇 **UART / Xmodem → Xmodem Transfer**。
4. 執行 **Discover Test Target → Transfer Test**，核對通訊測試結果。

## 接線與建置

| 項目 | 設定 |
| --- | --- |
| MCU | RL78/F24，R7F124FPJ5xFB |
| 時脈 | X1 4 MHz，CPU 40 MHz |
| 資料 UART1 | TX P74／RX P75，115200，8-N-1 |
| 診斷 UART0 | TX P15／RX P16，115200，8-N-1 |
| 本專案交付檔 | `DefaultBuild/RL78_F24_Xmodem_Transfer.hex` |

TX/RX 交叉連接，並使用共地與相容邏輯電壓。
以 CS+ 開啟 `RL78_F24_Xmodem_Transfer.mtpj`，執行 Build／Rebuild。
Smart Configurator 設定變更後先 Generate Code，再 Rebuild。
App-only 建置不需要配對 Boot checkout。

## 前景服務與中斷分工

`main.c` 與選定 startup adapter 呼叫 `hardware_init()`，再持續呼叫 `loop()`。
UART RX ISR 收集有限資料，封包解析與回覆由前景執行。

```mermaid
flowchart TD
  accTitle: F24 Xmodem Transfer 通訊測試
  accDescr: UART 接收中斷收集資料，前景迴圈解析與回覆通訊測試。Transfer 不擦除或寫入 Flash。
  A[獨立 HEX 啟動] --> B[初始化時脈與 UART]
  B --> C[UART RX ISR 收集資料]
  C --> D[loop 解析並檢查封包]
  D --> E{封包有效}
  E -->|否| F[拒絕或丟棄]
  E -->|是| G[PING ECHO 計數器或 RAM 串流]
  F --> C
  G --> H[送出回覆並返回前景服務]
  H --> C
```

## 資料驗證與 RAM 交接

Xmodem 使用有框架的 ISP 控制命令。串流採用 XMODEM-CRC128，每個 128-byte block 核對編號及 CRC16 後回覆 ACK。

Transfer 回覆 PING、ECHO 與計數器命令，拒絕 Flash 更新。 Xmodem 串流使用 RAM sink，核對資料統計與 CRC。

此獨立 Transfer 由自己的 reset 入口啟動，不使用 Boot/App 交接。

## 限制與結果判讀

- Transfer 僅使用自己的 HEX，不需要 App BIN。
- 247 KiB 是配對 Boot/App 的完整更新 BIN 上限。
- Flash 更新與 ENTER 不屬於 Transfer 操作。

更新成功以 App 啟動及全部 installed metadata 確認，不能只由進度 100% 判斷。
冷啟動與故障恢復的證據範圍見[實板紀錄](https://released.github.io/slide_boot_loader_for_RL78/experiments.html#f24-xmodem-update-measurements)。

## 程式位置

- `custom_func.c`：`hardware_init()` 初始化與 `loop()` 前景服務。
- `hal/device`：板級初始化、UART、timer 與 CPU 交接。
- `hal/isp`：封包、狀態與資料傳輸。
- `hal/image`：metadata 與 CRC 驗證。
- `hal/flash`：選定更新角色的 Flash 服務。
- `tools`：專案內建置、metadata 與封裝檢查。

[封包格式](../PROTOCOL.md) · [工程與接線](https://released.github.io/slide_boot_loader_for_RL78/xmodem-device.html#upgrade-f24-xmodem)
