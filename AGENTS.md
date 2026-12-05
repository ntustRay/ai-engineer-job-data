# AI Engineer Job Data 協作指南

- 開始擴充資料前，先以 [README.md](README.md) 和 [TODO.md](TODO.md) 確認範圍與來源。
- 新增資料時記錄來源、抓取或觀測日期及欄位定義。用可公開分享的範例驗證匯入流程。
- 將登入憑證與個人聯絡資料留在 repository 之外。新增資料格式或指令後，在 README 補上實際用法。

## 架構與交接

先讀[專案架構](agents/architecture/README.md)找出要改的資料流。看板從 [project.json](project.json) 讀取入口與驗證指令。程式流程變更後，以已啟用 RepoTrail 的 CodeGraph 執行 `codegraph sync`，核對 `.repotrail/workflow.json` 再一併提交。
