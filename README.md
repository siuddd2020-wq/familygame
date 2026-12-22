# 香港跨代家庭聚會遊戲（familygame）

專為 7 歲至 93 歲跨代家庭聚會設計的兩個多人即時同步網頁遊戲，免安裝 App，手機／平板／電腦瀏覽器即開即玩，共用 Firebase 專案 `familygame01`。

## 遊戲入口

* **遊戲一：跨代問答大挑戰（1,000 題）**
  * 網址：`https://siuddd2020-wq.github.io/familygame/`
  * 檔案：`index.html` + `questions_extra.json`
  * 特色：五大組別各 200 題（粵語歇後語、香港懷舊舊事、成語燈謎、各年代香港潮語・俗語、現代香港潮語）、預設每局 20 題／每題 60 秒、作答期無括號提示、歸零自動鎖定答案並將主持掣轉成「揭曉答案」、隨時改名保留分數。
* **遊戲二：10 秒靈魂畫家（你畫我估・72 題）**
  * 網址：`https://siuddd2020-wq.github.io/familygame/draw.html`
  * 檔案：`draw.html`
  * 特色：由淺到深 72 題（淺 24／中 24／深 24）另支援自訂題目、10 秒極速畫 → 自動鎖畫布 → 估唔到加時 30 秒 → 再鎖畫布、**排隊清單搶答（伺服器時間排序、支援答錯跳過與清除重搶）**、龍虎榜 **`+1 / -1`** 微調分數、主持畫面預設隱藏題目方便投屏、支援下載畫作 PNG 留念。

## 兩個遊戲已整合互通

* 兩個網頁頂部及首頁均有切換按鈕，可一鍵互相跳轉（`./index.html` ↔ `./draw.html`）。
* 共用玩家名稱、頭像、字體大小（標準／大字／特大字）及靜音偏好（預設靜音，避免嘈親同場嬰兒）。
* 資料庫路徑分開：問答遊戲用 `rooms`，你畫我估用 `draw_rooms`（含 `players`、`strokes`、`secret`、`buzzes` 子集合），互不干擾。

## 上線與聚會前檢查清單

1. 將 `index.html`、`questions_extra.json`、`draw.html`、`README.md` 全部放在 repo 最外層（root 目錄）。
2. 確認 **Settings → Pages** 已設定從 `main` 分支 `/ (root)` 部署。
3. 確認 Firebase `familygame01` 的 **Authentication → 匿名（Anonymous）** 已啟用，並且 **Firestore → 規則** 已按「發布」（到期日需晚於聚會日期）。
4. 建議用電腦開房，另一部手機（或無痕視窗）掃 QR Code 試玩一次兩個遊戲；聚會完成後記得鎖回 Firestore 規則或刪除專案。
