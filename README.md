# 香港跨代家庭聚會遊戲（familygame · 四合一版 v10）

專為 7 歲至 93 歲跨代家庭聚會設計的四款網頁遊戲，免安裝 App，手機／平板／電腦瀏覽器即開即玩。前兩款多人即時同步遊戲共用 Firebase 專案 `familygame01`，新增的兩款 3D 益智／手感遊戲免連線即可單機或輪流傳手機挑戰。

## 遊戲入口

* **遊戲一：跨代問答大挑戰（1,600 題 · 八大組別）**
  * 網址：`https://siuddd2020-wq.github.io/familygame/`
  * 檔案：`index.html` + `questions_extra.json`
  * 特色：八大組別各 200 題（共 1,600 題）、開局自動洗牌、60 秒鎖定、主持控制台「✅ 全員已作答」提示與幽靈分頁清理。
* **遊戲二：10 秒靈魂畫家（你畫我估・250 題）**
  * 網址：`https://siuddd2020-wq.github.io/familygame/draw.html`
  * 檔案：`draw.html`
  * 特色：由淺到深 250 題（含超級 50 題）、10 秒極速畫與 30 秒加時自動鎖畫布、排隊搶答、下載 PNG 留念。
* **遊戲三：重力平衡滾球（3D 迷宮球 · 5 關挑戰）**
  * 網址：`https://siuddd2020-wq.github.io/familygame/ball.html`
  * 檔案：`ball.html`
  * 特色：Three.js 3D 木質迷宮棋盤，支援**手機觸控盤／畫面拖曳**、**體感陀螺儀傾斜（附水平校正）**及電腦鍵盤；內置 5 關由淺入深關卡（含金幣解鎖與移動木塊）、計時、星級評分與本機最佳紀錄。
* **遊戲四：視角錯覺解謎（幾何幻境 · 5 大關）**
  * 網址：`https://siuddd2020-wq.github.io/familygame/illusion.html`
  * 檔案：`illusion.html`
  * 特色：Three.js 正交等距視角（紀念碑谷風格），點擊石磚即可自動尋路行走；透過旋轉石橋、升降光柱與金色機關，利用正交視角錯覺連接看似分離的高低平台，內置 5 個手工設計關卡與即時提示。

## 四款遊戲已整合互通

* 四個網頁頂部及首頁均有 2×2 切換卡片與快捷按鈕，可一鍵互相跳轉（`index.html` ↔ `draw.html` ↔ `ball.html` ↔ `illusion.html`）。
* 共用字體大小（標準／大字／特大字）及靜音偏好（預設靜音，避免嘈親同場嬰兒）。
* `ball.html` 與 `illusion.html` 純前端運行，無需修改 Firebase 規則，直接放上 GitHub Pages 即可暢玩。

## 上線與更新步驟

1. 解壓縮 `familygame-all-in-one-v10.zip`，將全部 6 個檔案（`index.html`、`questions_extra.json`、`draw.html`、`ball.html`、`illusion.html`、`README.md`）上傳覆蓋至 repo 最外層（root 目錄）。
2. 等待 GitHub Pages 部署完成後，按 `Ctrl + F5`（手機請重新整理或用無痕視窗）即可在首頁看到四款遊戲切換按鈕。
