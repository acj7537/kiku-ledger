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

完整網站原始碼與資產收錄於版本備份檔 `kiku-ledger-v1.0.0-source.zip`，另有 Git bundle 保存初始 Git commit 和 v1.0.0 標籤。

目前版本：**v1.0.0**

## GitHub Pages 首次部署

1. 將 `kiku-ledger-v1.0.0-source.zip` 上傳至此 Repository 的根目錄（與本 README 同一層）。
2. 到 **Settings → Pages → Build and deployment → Source**，選擇 **GitHub Actions**。
3. 每次更新根目錄的來源 ZIP 並推送至 `main`，或手動執行 Deploy Kiku Ledger to GitHub Pages workflow，即會重新部署。

工作流程會從來源 ZIP 解出網站檔案，只發布 HTML、CSS、JavaScript、PWA manifest、Service Worker 與圖示，不會公開帳本資料。

部署網址：
https://acj7537.github.io/kiku-ledger/

## 本機預覽

下載並解壓來源 ZIP，在該資料夾執行：

```bash
python -m http.server 8080
```

瀏覽 http://localhost:8080
