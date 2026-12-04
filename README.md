# 生管系統儀表板

**[開啟網站：生管系統儀表板](https://dashboard.j.standtools.com/)**（需符合公司既有存取限制）

提供生管人員查看最新完工訂單與製程資料、管理共用待辦，並開啟常用工作系統的首頁。資料卡片讀取 Google Sheets，本站待辦存入 PostgreSQL；前端使用 React，後端使用 Express。

## 與其他專案的關係

本 Repo 提供儀表板本身。常用系統導覽中的 1F／2F 訂單排程、[同事需求管理系統](https://github.com/Johnny6891/colleague-request-system)、週工時統計、2F 生產排程甘特圖及報工異動記錄，由各自的專案維護；儀表板透過連結開啟這些系統。

本站的「共用待辦」由本 Repo 自己管理，與導覽連結開啟的同事需求系統分別保存資料。VPS3 部署及存取設定由維護者另行管理。

## 功能與入口

- 訂單與製令卡片：依來源資料的最新日期顯示內容、筆數與未交數量。
- 共用待辦：新增、修改、完成、刪除及拖曳排序。
- 常用系統導覽：透過導覽列開啟設定好的系統連結。
- 定期更新：儀表板每 5 分鐘、待辦每 2 分鐘重新讀取資料。

網站由根路徑 `/` 進入；`/api/dashboard` 提供卡片資料，`/api/dashboard/config` 提供顯示設定，`/api/todos` 處理待辦。實際資料來源由維護者管理。

## 目錄

| 路徑 | 用途 |
|---|---|
| [client/src/](client/src/) | React 畫面、卡片、待辦與導覽列 |
| [server.js](server.js) | Express 入口與正式模式的靜態檔案服務 |
| [routes/](routes/) | 儀表板與待辦 API |
| [services/sheetsService.js](services/sheetsService.js) | Google Sheets 讀取、日期篩選與快取 |
| [services/dbService.js](services/dbService.js) | PostgreSQL 連線與待辦資料表初始化 |
| [config.js](config.js) | 卡片來源、欄位與常用系統連結設定 |
| [Dockerfile](Dockerfile) | 前後端映像建置 |
| [.github/workflows/docker.yml](.github/workflows/docker.yml) | `master` 的應用程式、依賴或建置輸入變更時建置並發布 GHCR 映像 |

## 本機開發

需要 Node.js、可供開發使用的 PostgreSQL，以及具備來源試算表讀取權限的 Google 服務帳號。先在私人環境設定資料來源及憑證，再安裝前後端依賴：

```sh
npm ci
cd client
npm ci
cd ..
```

分別在兩個終端機從儲存庫根目錄啟動：

```sh
npm run dev:server
```

```sh
npm run dev:client
```

後端預設使用 `3000`，前端的 `/api` 由 Vite 代理到後端。瀏覽器網址以 Vite 輸出為準。後端啟動時可能建立 `todos` 資料表，請使用開發資料庫。

PostgreSQL 設定使用 `PG_HOST`、`PG_PORT`、`PG_DATABASE`、`PG_USER`、`PG_PASSWORD`、`PG_SSL`；Google 服務帳號使用 `GOOGLE_SERVICE_ACCOUNT_PATH` 或 `GOOGLE_SERVICE_ACCOUNT_JSON`。正式模式另外使用 `NODE_ENV=production`，由 Express 提供已建置的前端。

## 維護文件

專案架構與歷史說明見 [CLAUDE.md](CLAUDE.md)。其中的舊平台部署方法及網址須由維護者重新核對；本儲存庫目前沒有隨預設分支提供的 VPS3 維運手冊。

映像自動建置涵蓋根目錄 JavaScript、前端 `client/`、後端 `routes/`／`services/`、npm 套件與鎖定檔、npm 設定、Dockerfile 及 Docker ignore 設定。Markdown、MDX、reStructuredText、`docs/` 內文件，以及僅修改 workflow 的提交不會觸發映像建置。新增其他程式或建置輸入目錄時，請同步調整 workflow 的 `paths`。

後續功能說明更新本頁；逐次發布、驗證與回復紀錄放在對應維運文件。公開文件只記錄設定名稱與操作原則，實際帳密、資料來源識別碼及業務資料保存在私人設定中。
