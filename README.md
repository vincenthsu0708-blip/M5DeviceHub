# M5DeviceHub

M5DeviceProjects 與 T33_SmartVCI_Suite 下載與網頁燒錄中心（Android Auto APK & ESP32/M5Stack 韌體，不含機密原始碼）。

## 網頁分頁結構（`docs/index.html`）
- **📦 韌體與 APK 下載（`#downloads`）**：由 [`docs/firmware/catalog.json`](./docs/firmware/catalog.json) 驅動，提供 Android APK 下載、純 App `.bin`（OTA 用）、`0x0 merged.bin` 與 Chrome Web Serial 網頁燒錄。
- **📋 專案進度與待辦（`#progress`）**：由 [`docs/firmware/project_status.json`](./docs/firmware/project_status.json) 驅動，呈現整體 Phase 開發進度與「需要使用者親自執行」的操作步驟提醒（含 5 分鐘雲端部署指南）。

## 發布規範（摘要，詳見 [`AGENTS.md`](./AGENTS.md)）
1. 每次更新 `.apk` 或 `.bin` 時，必須同步更新 `docs/firmware/catalog.json`、`manifest_*.json` 與 **`docs/firmware/project_status.json`**（更新整體專案進度與使用者待辦提醒）。
2. 所有顯示時間欄位（`updated_at`、`built_at`）統一使用台灣時間 **`UTC+8`**（`YYYY-MM-DD HH:MM UTC+8`）。
3. 公開倉庫禁止包含私人金鑰、帳密或實車機密資料。
