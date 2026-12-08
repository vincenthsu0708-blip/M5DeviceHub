# M5DeviceHub 工作規則 (AGENTS.md)

本倉庫為公開 GitHub Pages 下載與網頁燒錄中心（`docs/`），每次上架或更新 `.apk`、純 App `.bin`、`0x0 merged.bin` 時，AI 必須嚴格遵守以下發布清單：

## 一、 每次發布 APK / 韌體 `.bin` 必做檢查清單 (Release SOP)
1. **產物與校驗更新**：
   - 更新 `docs/firmware/<project>/` 下的純 App `.bin`、`0x0 merged.bin`、`.apk` 與 `manifest_*.json`（並清理舊版已淘汰之 `.bin` / `.apk`）。
   - 更新 `docs/firmware/catalog.json`：同步檔名、版本號、檔案大小（bytes）、SHA-256 雜湊值與更新說明。
2. **時間格式統一使用台灣時間（`UTC+8`）**：
   - `catalog.json` 的 `updated_at`、`built_at` 以及 `project_status.json` 的 `updated_at` 一律採用 `YYYY-MM-DD HH:MM UTC+8` 格式（不可使用未換算之 UTC）。
3. **強制同步更新專案進度與「需要使用者執行」提醒（`docs/firmware/project_status.json`）**：
   - 每次更新 `.apk` 或 `.bin` 檔案時，**必須同步更新 `docs/firmware/project_status.json`**（對應網頁「📋 專案進度與待辦」分頁）：
     - 更新 `updated_at`（`UTC+8`）、`branch`、`commit`、`current_version` 與 `summary`。
     - 更新 `phases` 陣列中各階段狀態（`done` / `in_progress` / `planned`）、版本號與最新摘要，確保整體專案進度一目了然。
     - 檢視並更新 `user_actions` 陣列：**凡需要使用者親自執行的項目（如雲端後端／儀表板部署、首次 USB 燒錄或手機 OTA 更新、實車整合驗證、保養廠實測回填等），必須明確加註步驟與提醒**；若某項已由使用者確認完成，須同步標記完成或移出待辦。
4. **公開倉庫資安紅線**：
   - `M5DeviceHub` 為公開網站，嚴禁寫入私人原始碼、API Key、密碼、實車 VIN／車型機密資料或個人信箱。
5. **驗證與推送**：
   - 推送前必驗證 `catalog.json`、`project_status.json`、`manifest_*.json` 皆為合法 JSON，且 `catalog.json` 內所有檔案大小、SHA-256 與 ESP32 `0xE9` / `0xAA 0x50` 標頭皆吻合。
   - 完成後立即 `git commit` 並 `git push origin main`。
