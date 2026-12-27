# 智慧排課系統 (Smart Course Scheduler)

一套基於 **Google Apps Script (GAS)** 與 **Google 試算表** 的智慧排課與選課管理系統，整合學生線上選課網頁、Google 日曆同步、學費帳單寄送、請假審核、自動備份與 Gmail AI 信件解析功能。

## 檔案結構

```text
smart-course-scheduler/
├── Code.gs          # 後端 Google Apps Script 程式碼
├── index.html       # 前端選課與管理介面（對應 doGet 的 'index'）
├── appsscript.json  # GAS 專案資訊清單檔（時區、V8 執行環境、Web App 設定）
└── README.md        # 專案介紹與部署教學
```

## 主要功能

- **試算表快捷選單（`智慧排課系統`）**：一鍵開啟網頁、設定 Web App 網址、完整重新授權、同步行事曆、備份資料、發送學費繳費單。
- **線上選課與排課網頁（Web App）**：支援多語系（中／英）切換、課表時段瀏覽、一週課表快速套用、個人課表與學費查詢。
- **Google 行事曆同步**：支援手動強制同步、一鍵清除排課活動，以及每 6 小時自動同步排程。
- **課前提醒與帳單寄送**：透過 Gmail 自動寄發上課提醒信與學費繳費單。
- **Gmail AI 信件解析**：串接 Gemini API，自動爬取學生信件至 `GmailInboxAI` 工作表、解析待處理項目，並可於同意後自動執行。
- **請假審核與跨季結轉**：管理 `Leaves`、`Registration Successful`、`Signups` 與下一季學費餘額結轉初始化。
- **自動備份**：可依 `Config` 設定自動備份 `MasterTimetable` 與試算表資料至 Google 雲端硬碟。

## 快速部署教學

1. **建立 Google 試算表**
   - 新增一份空白的 Google 試算表。
2. **開啟 Apps Script 編輯器**
   - 點選試算表上方選單：**擴充功能** → **Apps Script**。
3. **貼上程式碼**
   - 將本專案的 `Code.gs` 內容貼入 Apps Script 預設的 `Code.gs`（`程式碼.gs`）。
   - 點擊左側「檔案」旁的 **`+`** → **HTML**，建立名為 **`index`** 的檔案，並貼入 `index.html` 內容（檔名必須為 `index`，以對應 `Code.gs` 內的 `HtmlService.createHtmlOutputFromFile('index')`）。
   - （選填）於左側「專案設定」勾選「在編輯器中顯示 `appsscript.json` 資訊清單檔案」，再貼入本專案的 `appsscript.json` 內容。
4. **儲存並重新整理試算表**
   - 儲存所有檔案後，回到 Google 試算表重新整理頁面，上方會出現 **「📅 智慧排課系統」** 選單。
5. **完成授權與初始化設定**
   - 執行選單中的 **「🔐 系統：完整重新授權 (Permissions)」**，完成 Google 帳號授權（試算表、行事曆、Gmail、雲端硬碟、翻譯與外部 API）。
   - 系統會自動建立 `Config` 工作表，請依需求填寫起始日、結束日、老師 Gmail（`B12`）、管理員密碼（`B19`）、Gemini API Key（`B21`，使用 AI 功能時必填）等欄位。
6. **部署為網頁應用程式 (Web App)**
   - 在 Apps Script 右上角點選 **「部署」** → **「新增部署作業」** → 類型選 **「網頁應用程式」**。
   - 設定執行身分與誰可以存取後，點選部署並複製 `/exec` 網址。
   - 回到試算表，點選 **「🔗 設定/更新選課網址 (Web App URL)」** 貼上該網址即可開始使用。

## 安全性提醒

- **管理員密碼**：`Code.gs` 中的預設管理員控制台密碼為 `admin123`（見 `Config!B19`），**部署後請務必立即修改**。
- **切勿提交機密資料**：公開或分享程式碼／試算表範本時，請確認已清空 `Gemini API Key`、個人 Gmail、Web App 網址、試算表 ID 以及所有學生個資。

## 授權

本專案建議搭配 MIT License 或你選擇的開源授權條款使用。上傳至 GitHub 時，可直接於建立 Repository 頁面勾選 **Choose a license**（例如 `MIT License`）。
