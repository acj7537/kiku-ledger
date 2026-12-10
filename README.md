# 菊帳 Kiku Ledger

日式手帳風格的個人收支記帳 PWA，支援桌面與手機，資料保存在使用者自己的瀏覽器。

## 功能

- 收入／支出新增、修改與刪除
- 日期、項目、類別、金額
- 每月結餘與存款目標進度
- 近六個月收支趨勢與月分類圖表
- 關鍵字、類別與日期區間篩選
- JSON／CSV 匯入匯出
- PWA 安裝與離線快取

## 隱私與資料

此專案沒有後端、帳號系統或雲端資料庫。帳本資料只存放在各自裝置瀏覽器的 localStorage；不同裝置不會自動同步。請定期匯出備份，清除瀏覽器資料前先備份。

## 原始碼與版本

完整可執行網站原始碼與資產收錄於 `kiku-ledger-v1.0.0-source.zip`。Git bundle 備份收錄初始 Git commit 與版本標籤。每次正式版本請更新 `VERSION`、`CHANGELOG.md` 與來源 ZIP，並建立對應 Git tag。

目前版本：**v1.0.0**

## GitHub Pages 部署

本儲存庫使用 GitHub Actions 部署 Pages。工作流程會將版本 ZIP 解壓到 `_site` 再發布。推送至 `main` 或手動執行 workflow 即會觸發部署。

部署網址（Pages 啟用後）：
https://acj7537.github.io/kiku-ledger/

## 本機預覽

下載並解壓 `kiku-ledger-v1.0.0-source.zip`，在該資料夾執行：

```bash
python -m http.server 8080
```

瀏覽 http://localhost:8080
