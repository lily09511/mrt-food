# 雙北捷運美食地圖（網頁 App）

可安裝到手機主畫面、離線可用的版本。所有路徑都是相對路徑，放在任何資料夾都能運作。

## 放上 GitHub Pages

1. 打開 `lala-food` 的 GitHub repo，點 **Add file → Upload files**。
2. 把這個資料夾裡的檔案全部拖進去，路徑前面加一層資料夾名稱，例如 `mrt/`
   （或先在 repo 建好 `mrt` 資料夾再上傳）。
3. 按 **Commit changes**，等一兩分鐘，網址會是 `https://2xin15.github.io/lala-food/mrt/`。

## 安裝到手機

- **iPhone**：用 Safari 打開網址 → 下方「分享」→「加入主畫面」。
- **Android**：用 Chrome 打開，頁面上會出現「安裝」按鈕；或從 Chrome 選單選「安裝應用程式」。

## 檔案

| 檔案 | 用途 |
| --- | --- |
| index.html | 地圖本體 |
| shops.json | 店家資料（每家店對到最近的捷運站） |
| manifest.webmanifest | App 名稱、圖示、全螢幕設定 |
| sw.js | 離線快取 |
| icon-192.png / icon-512.png / apple-touch-icon.png | App 圖示 |

## 之後更新

改了 `index.html` 或 `shops.json` 後，把 `sw.js` 第二行的 `mrt-food-v5` 改成 `mrt-food-v6`（每次加一），
手機上的 App 才會換成新版。

「我去過」紀錄存在每支手機的瀏覽器裡。換手機前，到清單最下方按「匯出備份」，再到新手機按「匯入備份」。
