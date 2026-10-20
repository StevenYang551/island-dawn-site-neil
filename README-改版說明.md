# 島嶼曙光文教基金會網站 — 視覺改版

## 部署方式

把本資料夾的檔案直接覆蓋到 repo 根目錄即可，GitHub Pages 不需要任何建置步驟。

- 9 個頁面（index、about、concept、practice、leadership、chair、ceo、team、partners）檔名與網址都和原本相同，既有連結不會失效。
- `style.css`、`script.js` 整份替換。
- 新增 `assets/` 內的檔案；原本的 `assets/logo-mark.svg` 已不再使用，可刪除。
- `doc/` 資料夾不需更動。

## 改了什麼

- **Logo**：原網站的 logo 是手繪近似版，已改用設計師 .ai 原始檔中的正式向量圖形（`assets/emblem.svg` 彩色版、`emblem-reverse.svg` 深底反白版、`favicon.svg`）。
- **配色**：取自 logo 的曙橙與島藍，搭配曙前夜靛、苧麻布色與薯榔紅（原住民織布常用的天然染色）。
- **字體**：標題用 Noto Serif TC（明體），內文用 Noto Sans TC，皆由 Google Fonts 載入。
- **織紋帶**：`assets/weave-*.svg` 是依織布經緯格繪製的階梯菱形紋，用於區塊交界。
- **影像**：首頁影像帶使用原 repo 內的 `wenssss-sunset` 照片（Pixabay），已轉成曙光雙色調並壓縮為 `assets/img/dawn-run.jpg`（約 200KB）。
- **文案**：沿用原網站內容，未改寫；僅首頁按鈕「合作夥伴」改為「認識合作夥伴」，頁尾新增名片上的 email 與地址。

## 其他

- 已檢查 1440／1024／820／390px 寬度，手機版選單支援鍵盤與 Esc 關閉。
- 動畫只有首頁 logo 升起一次，並尊重系統的「減少動態效果」設定。
