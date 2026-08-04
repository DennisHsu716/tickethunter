# Tickets Hunter 搶票機器人（執行檔版）

本專案為 [bouob/tickets_hunter](https://github.com/bouob/tickets_hunter) 的執行檔打包版本，僅供個人合法使用。

> ⚠️ 僅支援 **Windows**。本軟體僅供個人使用，禁止商業黃牛、批量搶票或違反票務平台使用條款的行為，使用造成的後果由使用者自行承擔。

---

## 🚀 快速開始

1. **下載**：點擊本頁面右上角 `Code` → `Download ZIP`，或直接抓取 [Releases](../../releases) 中的壓縮檔
2. **解壓縮**到任意資料夾（**不要**只解壓縮部分檔案，`_internal/` 資料夾一定要跟執行檔在同一層）
3. **雙擊 `settings.exe`**，瀏覽器會自動開啟設定介面
4. 在網頁介面設定：
   - **homepage**：票務平台網址（例如 `https://tixcraft.com`）
   - **ticket_number**：購票張數
   - **日期 / 區域關鍵字**：想要的場次、票區
5. 點擊網頁上的 **「搶票」** 按鈕，系統會自動啟動搶票引擎（`nodriver_tixcraft.exe`）

> 首次執行會自動下載 Chrome（約 100–200MB），請耐心等候。

---

## 📁 資料夾結構

```
tickethunter/
├── settings.exe            設定介面（主要入口，雙擊執行這個）
├── nodriver_tixcraft.exe   搶票引擎（由 settings.exe 自動啟動，不需手動執行）
├── _internal/              共用依賴函式庫（請勿刪除或搬移）
├── assets/                 圖示、音效資源
├── www/                    網頁設定介面前端檔案
└── CHANGELOG.txt           版本更新紀錄
```

---

## ❓ 常見問題

| 問題 | 解法 |
|---|---|
| 點擊執行檔沒反應 | 確認 `_internal/` 資料夾在同一目錄；防毒軟體是否擋住 |
| 出現「找不到 python310.dll」 | `_internal/` 被刪除或搬移，請重新解壓縮 |
| Windows Defender 顯示「威脅已阻止」 | 屬於誤判（無數位簽章），點「詳細資訊」→「仍要執行」 |
| 驗證碼常常辨識錯 | 內建 OCR 準確率約 80–90%，失敗時請手動輸入 |
| 需不需要自己執行 `nodriver_tixcraft.exe`？ | 不需要，`settings.exe` 會自動幫你啟動 |

---

## 🔄 更新到新版本

之後有新版本時，直接回到這個頁面重新下載最新版覆蓋即可，`settings.json`（你的個人設定）不會被覆蓋掉。

---

## 📚 更多資源

完整教學文件請參考原始專案：
- [安裝與首次執行指南](https://github.com/bouob/tickets_hunter/blob/main/guide/installation.md)
- [詳細設定說明](https://github.com/bouob/tickets_hunter/blob/main/guide/settings-guide.md)
- [關鍵字與回退機制](https://github.com/bouob/tickets_hunter/blob/main/guide/keyword-mechanism.md)
