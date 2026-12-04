# RL78_F24_Xmodem_Transfer

[繁體中文](README.zh-TW.md) | [English](README.md)

[完整指南（繁體中文）：Markdown](docs/PROJECT_GUIDE.md) | [HTML](docs/PROJECT_GUIDE.html) | [PDF](docs/PROJECT_GUIDE.pdf)

R7F124FPJ5xFB 的獨立 XMODEM-CRC128 通訊測試範例，測試期間不擦寫 Flash。此專案包含自己的來源碼、設定與建置工具。

## 配對範例

- [Transfer](https://github.com/released/RL78_F24_Xmodem_Transfer)
- [Boot](https://github.com/released/RL78_F24_ISP_Boot_loader_Xmodem)
- [App](https://github.com/released/RL78_F24_ISP_Boot_loader_Xmodem_app)

## 硬體與介面

| 項目 | 設定 |
| --- | --- |
| 時脈 | X1 4 MHz／CPU 40 MHz |
| 更新連線 | UART1 TX／RX P74／P75，115200 8-N-1 |
| 診斷 Log | UART0 TX／RX P15／P16，115200 8-N-1 |
| 更新中斷 | UART1 RX vector 0x40 |
| Timer vector | 0x2E |
| Flash 操作 | 通訊測試不擦除或寫入 Flash |

- Vector 值為實體向量的 byte address，不是通道編號。
- UART0 僅傳送文字。
- 二進位資料 UART 的 TX／RX 交叉連接，並確認共地與相容的邏輯電位。

## 映像與中斷所有權

- 以燒錄器安裝此專案的獨立 HEX。
- 通訊測試在 RAM 執行，不使用 App 更新 BIN。
- 247 KiB App BIN 上限屬於另外配對的 Boot／App 範例。

## 設定與應用程式編輯

- `image_metadata_config.h`：MCU／Flash／格式／Boot identity。
- `isp_transport_config.h`：所選的 ISP bus／protocol，metadata reader 使用相同數值。
- `boot_app_handoff.h`：保留 RAM 與 AA／55 owner。
- `hal/isp/`：協定引擎與 transport services。
- `hal/image/`：獨立的 metadata parser 與預期 profile。

ISR 不執行封包解析、Flash 操作或格式化 Log。

## Smart Configurator

1. 從 CS+ 的 Smart Configurator 節點開啟此專案同名的 `.scfg`。
2. 編輯後執行 **Generate Code**，再回到 CS+ 執行 **Rebuild**。
3. UART0 保持為獨立的文字 Log。

- Pre-build 檢查 MCU、腳位、時脈、serial contract 與實際產生的暫存器值。
- 檢查後產生此專案的 `sc_peripheral_config.generated.h`，供 runtime 初始化。此 header 是輸出，不是手動編輯的輸入。
- 更新連線設定變更時，配對 Boot 的 `isp_transport_config.h` 以及 Boot／App／Transfer 的 SC 設定也須相容。

既有 runtime 保留 ISR、queue、mailbox、protocol 與 vector 處理。設定步驟見 [SC workflow](https://released.github.io/slide_boot_loader_for_RL78/serial-device.html#serial-scfg-workflow)。

## 建置與檔案

以 CS+ 與已安裝的 CC-RL toolchain 開啟 `RL78_F24_Xmodem_Transfer.mtpj`，執行 **Build／Rebuild**。

專案鉤子會產生並檢查所選映像。[`build.ps1`](build.ps1) 是選用的命令列入口。

| DefaultBuild 內的檔案 | 用途 |
| --- | --- |
| `RL78_F24_Xmodem_Transfer.hex` | 以燒錄器安裝、由自己的 reset 入口啟動的獨立診斷映像 |

此檔不是 App 更新 BIN，也不是 Boot-only HEX。它回報 Device／protocol identity，不回報已安裝的 Boot／App metadata。

## Tool 操作與協定

- App／Transfer 可透過選用的 command 0x25 提供 UART 診斷。
- Device RX errors／drops、TX timeouts 與 queue snapshot，和 Bridge counter 分開計算。
- 欄位說明見 [diagnostic fields](https://released.github.io/slide_boot_loader_for_RL78/serial-device.html#serial-uart-diagnostics)。

1. 以燒錄器安裝 standalone HEX。
2. 在 Tool 選擇 **UART / Xmodem > Xmodem Transfer**，再執行 **Discover Test Target > Transfer Test**。

- 測試不需要 BIN。
- Flash 更新命令與 ENTER 會被拒絕。
- INFO capability 0x10 識別此角色。

- App／Transfer 的診斷 command 24 啟動 RAM CRC32 sink，不進行 Flash programming。
- Tool 核對 389 bytes，包含最後不足一個 block 的資料，並執行 PING、96-byte ECHO 與 counter 測試。
- Receiver 精確比對重複 block。診斷資料不擦寫 Flash，也不要求 reset。

本地 [協定參考](PROTOCOL.md) 說明 byte layout 與 transport 行為。[Tool 操作與接線](https://released.github.io/slide_simple_renesas_isp_tool/#uart-device-operation) 提供共用流程與報告入口。

離線建置與 model 結果，不能代表電氣、實體 IRQ／Flash、動態 stack、restart 或斷電情境已通過實板驗證。

## 工程入口

- `custom_func.c` 提供 `hardware_init()` 初始化與 `loop()` 前景服務。應用程式的初始化與前景工作放在這些 callback，保留既有通訊 service 呼叫。
- 所選的 main／startup adapter 管理入口與交接。
- 產生的周邊原始檔留在 `src/`。使用 Code Generator 或 Smart Configurator 後，保留 MTPJ 的來源檔選擇，再重建檢查映像與向量。

## 專案配置與獨立建置

- 此專案包含自己的來源碼、設定 header 與建置工具，不需要相鄰的 Boot、App 或 Transfer checkout 才能編譯。
- 專案資料夾名稱須與 `.mtpj` 檔名相符。從 ZIP 解壓縮時，必要時移除下載附加的資料夾尾碼。
- 在 CS+ 開啟專案並選擇 **Rebuild**。本地 build hooks 不依賴相鄰 checkout。

| 位置 | 責任 |
| --- | --- |
| `custom_func.c` | `hardware_init()` 初始化、`loop()` 週期工作與 runtime orchestration |
| `hal/device` | Device、clock、peripheral 與 CPU handoff APIs |
| `hal/image` | Metadata parser／profile、映像驗證與軟體 CRC |
| `hal/flash` | 所選映像需要的 Flash 存取與 geometry APIs |
| `hal/isp` | Update／Transfer protocol 與 transport APIs |
| 根目錄設定 header | 本地 MCU／Flash、handoff 與通訊契約 |
| `tools` 與根目錄 PowerShell helpers | 本地 metadata／IRQ 產生與已連結映像檢查 |
| `src` | Code Generator 或 Smart Configurator 周邊原始碼 |

- 只有目前 CS+ 專案設定註冊的原始檔會參與連結。
- 產生的 main／vector 實作不得成為第二個有效入口。
- 程式碼產生後，保留 `custom_func.c` callbacks 與所選 startup adapter。

- Boot 與 App 各自持有本地契約。安裝配對映像時，MCU、Flash layout、image format、IRQ ABI、handoff 與通訊設定須相容。
- App release 在 App 專案的 `app_image_config.h` 與 `app_irq_handlers.h` 編輯。重建所選 App 後，重新產生 metadata、vectors、update BIN 與 timing BINs。
- App-only 建置不需要 Boot sources，也不改寫 Boot。選用的合併映像封裝可在 validated Boot artifacts 存在時讀取它們。

## UART0 診斷 console

- 獨立診斷 UART0 terminal 使用 115200／8-N-1。開機宣告韌體與 console，UART1 保持為二進位通道。
- 有效的 framed ISP request／reply 會列印 sequence、command、length 與 payload，十六進位資料每行八個 bytes，以 CRLF 分隔。CRC128 data block 由獨立 stream receiver 管理，不當作 framed trace。
- UART0 z／Z 在二進位 bus 閒置，且沒有 stream、update 或 partial frame 時要求一般 MCU reset。串流期間延後按鍵動作，不要求 Tool ENTER。
- 診斷輸出有界。文字遺失會明確回報，不改變二進位 wire bytes 或 CRC 接受條件。

## Standalone 驗證

- 燒錄後離開 debug mode，移除 E2 Lite，再進行 standalone 檢查。

## 角色與啟動流程

- 角色：Transfer。
- [F24／Xmodem Boot／App 流程與平台差異](https://released.github.io/slide_boot_loader_for_RL78/architecture.html#boot-flow-f24-xmodem)。
- Transfer 使用自己的 programmer HEX，不進入 Flash 更新路徑。
- Boot 與 App 維持配對的映像及 IRQ 契約。
