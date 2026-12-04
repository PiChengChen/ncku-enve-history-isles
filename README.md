# 成大環工系歷史島 · NCKU EnvE History Isles

成功大學環境工程學系的黏土風 3D 互動模型。20 座六角形小島各代表一個專業主題或系上生活場景，現任與曾任師長、系辦同仁、學生、松鼠和麻鷺在島與島之間走動、搬運、交接；外圍還有 14 座與台南、成大相關的小島。

![歷史島全景](docs/screenshot.jpg)

**線上版本**：<https://ncku-enve-isles.netlify.app>

## 島上有什麼

| | |
|---|---|
| 主題島 | 20 座，共 87 個場景，例如水處理、空污控制、生命週期評估階梯教室、化學實驗室、卓群大樓、地瓜田、大榕樹草坪 |
| 人物 | 15 位專任師長（依「我們的師長」海報）、28 位曾任師長與職員、7 位系辦同仁，加上學生、研究員、清潔人員、松鼠與麻鷺，共約 169 個角色 |
| 協作關係 | 30 條協作線（送公文、講課、專題實作、系務會議、同學一起寫作業⋯），人物會沿最短路徑搬運物品 |
| 外圍小島 | 漁光島、台南科學園區、環境部、環保局、成大圖書館、水資源中心、焚化廠、沼氣廠、育樂街、台南火車站、那些年我們的系館、環研營、壘球場、工程顧問公司 |
| 動態 | 晝夜循環、福衛八號衛星過境、四節區間車進出台南車站、噴水池 |
| 音樂 | 瀏覽器即時合成的「活力」背景音樂（Web Audio，無音檔） |

## 怎麼逛

- 拖曳旋轉、滾輪或雙指縮放，方向鍵也能轉。
- 點一座島、一棟建物或一個人物，左側會打開卡片。
- 右側清單有四個分頁：專業主題、協作關係、系所成員、外圍小島；點外圍小島會把鏡頭飛過去。
- 底部工具列可切換時段、名牌、搬運、協作線、暫停、鳥瞰、音樂與系館日誌。
- 加上 `?lang=en` 切換英文介面。

## 其他頁面

| 頁面 | 內容 |
|---|---|
| [`faculty-heads.html`](faculty-heads.html) | 15 位專任師長的黏土頭像，島上教師角色使用的就是這套造型 |
| [`music.html`](music.html) | 四首即時合成配樂試聽：活力、蟲鳴鳥叫、古典弦樂、懷舊抒情 |

![師長頭像](docs/faculty-heads.jpg)

## 在本機執行

每個頁面都是單一 HTML 檔，Three.js 0.160 從 jsDelivr CDN 載入，不需要建置步驟。因為使用 ES module，請用本機伺服器開啟，不要直接雙擊檔案：

```bash
python3 -m http.server 8000
# 打開 http://localhost:8000
```

## 部署

- **GitHub Pages**：Settings → Pages → Deploy from a branch → `main` / root。
- **Netlify**：連結這個 repo 即可，`netlify.toml` 已設定直接發布根目錄。

## 程式結構

`index.html` 裡所有島嶼、場景、人物與協作線都放在最上方的 `DATA` 物件；修改內容通常只需要改這裡。

| 區塊 | 說明 |
|---|---|
| `DATA.islands` | 20 座主題島與各自的場景 |
| `DATA.faculty` / `DATA.alumni` / `DATA.staff` | 現任師長（含頭像外觀 `look`）、曾任師長與職員、系辦同仁 |
| `DATA.flows` | 協作線 F1–F30 |
| `DATA.outerIsles` | 外圍小島卡片的說明與資料來源 |
| `Kit` / `DynKit` | 以 InstancedMesh 批次繪製的零件庫，靜態場景與走動人物分開 |
| `buildLandmarks` | 外圍小島與台南地標 |
| `Music` | Web Audio 背景音樂 |

隨機配置一律使用固定種子的 `mulberry32`，每次載入的島嶼樣貌都相同。

## 資料來源與說明

- 專任師長姓名、職稱、學歷與研究領域：[成大環工系官網師資頁](https://ev.ncku.edu.tw/p/412-1184-26195.php?Lang=zh-tw) 與系上「我們的師長」海報。
- 系辦同仁稱謂與業務：[成大環工系官網行政人員頁](https://ev.ncku.edu.tw/p/412-1184-25660.php?Lang=zh-tw)。
- 曾任師長與職員名單：系史資料（民國年）。
- 外圍小島卡片：2026 年 10 月查證的新聞與官方資料，來源列在各卡片內。
- 師長頭像是依照片特徵捏成的 3D 模型，repo 內不含任何照片。
- 島上的場景數字、日誌事件與一般學生角色是示範用的虛構內容。

## 技術

[Three.js](https://threejs.org/) 0.160（OrbitControls、CSS2DRenderer、RoundedBoxGeometry、BufferGeometryUtils、SimplexNoise）· Web Audio API · 原生 HTML/CSS/JS
