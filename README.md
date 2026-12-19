# IE Chair 組裝線即時監控中心 · 融合完整版 V2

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

## V2：老師版全部功能
- **🏭 生產監控（老師版）**：工站燈號看板、統計摘要與瓶頸、活動 Takt、WIP／Starved 時間軸（無限 Buffer）、Buffer 平均／最大 WIP、齊套待開工、線外 Rework 成本、Event Log、CSV／Relay JSON 3.0／WIP CSV 匯出
- **🛠 管理中心**（PIN 解鎖，預設 1688，15 分鐘自動上鎖）：測試／正式模式、開工防呆與完工冷卻、組別設定、各組 QR 連結、自訂工站拓撲（初始備料、WIP 上限、附加零件、重工支線）、刪除紀錄、清空場次／整組、重建 WIP、結束 Run
- ⚠️ 管理中心的寫入會直接修改與老師版共用的 Supabase 資料庫
- 開發測試：網址加 `&dryrun=1` 會攔下所有寫入（只在 console 記錄）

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
| `js/cloud.js` | 儀表板資料讀取（只發 GET） |
| `js/sb.js` | 共用 Supabase 讀寫層（含 dryrun 開關） |
| `js/production.js` | 生產監控頁（老師版功能） |
| `js/admin.js`, `js/flowEditor.js` | 管理中心、工站拓撲編輯器 |
| `js/views.js` | 頁面切換 |
| `CONTRACT.md` | 模組介面與計算口徑 |
