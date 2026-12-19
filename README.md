# IE Chair 組裝線即時監控中心 · 融合版 V1

融合老師版「IE Chair 組裝線即時監控中心」與同學版「智椅工坊」**兩邊都具備的功能**，重新設計介面的純前端儀表板。

**線上觀看：** 見本 repo 的 GitHub Pages 網址。

## 功能
- 組別 Gxx／場次 T1–T10・正式切換，網址鎖定：`?group=G03&round=T5&lock=1`
- KPI：總 WIP、瓶頸站、超標站數、推估前置時間、全線稼動率、不良／重工率、產出組數、Takt
- WIP：站別 WIP vs 上限、WIP 階梯時間軸（>600 秒空窗折疊）、In/Out 累積差額
- 拓撲流向燈號、工站 CT／等待／稼動率、重工／報廢柏拉圖、事件明細多維篩選
- 資料來源：**雲端 Supabase（唯讀，每 15 秒同步）**、範例資料、CSV 上傳、貼上 Excel 表格
- 匯出：Event CSV、WIP 時間軸 CSV、Relay 3.0 JSON
- 亮色系預設，可切換深色；支援手機

## 本機執行
```
python -m http.server 8765
```
開啟 http://localhost:8765

## 結構
| 檔案 | 說明 |
|---|---|
| `index.html`, `css/styles.css`, `js/app.js` | 版面與互動 |
| `js/data.js` | 統一資料模型、匯入防呆、分析公式（`// [HOOK]` 標示可調參數） |
| `js/charts.js` | Chart.js 圖表與 SVG 拓撲 |
| `js/cloud.js` | Supabase 唯讀讀取（只發 GET） |
| `CONTRACT.md` | 模組介面與計算口徑 |
