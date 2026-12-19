# IE Chair 組裝線即時監控中心

教學用椅子組裝線的完整系統：工站掃碼計時 → 即時監控 → 產線分析 → 管理設定，資料存在自己的 Supabase。

## 頁面
| 頁面 | 用途 |
|---|---|
| `index.html` → 📊 分析儀表板 | KPI、站別 WIP vs 上限、WIP 階梯時間軸（>600 秒空窗折疊）、In/Out 累積、拓撲燈號、CT／等待／稼動率、重工／報廢柏拉圖、事件明細篩選、CSV/JSON 匯出 |
| `index.html` → 🏭 生產監控 | 工站燈號看板、統計摘要與瓶頸、活動 Takt、WIP／Starved 時間軸、Buffer 平均／最大 WIP、齊套待開工、線外 Rework 成本、Event Log、Relay JSON 3.0 匯出 |
| `index.html` → 🛠 管理中心 | PIN 解鎖（預設 1688，15 分鐘自動上鎖）、測試／正式模式、開工防呆與完工冷卻、組別設定、各組專屬網址、工站拓撲編輯器、刪除／清空、重建 WIP、結束 Run |
| `qrcode.html` | 產生各組各工站的 QR 桌牌（可列印） |
| `timer.html` | 學生掃工站 QR 後開啟的計時器，寫入開工／完工紀錄 |

網址參數：`?group=G03&round=T5&lock=1`（鎖定組別場次）、`&view=production|admin`、`&dryrun=1`（攔下所有寫入，安全測試用）。

## 建立自己的資料庫
1. 在 https://supabase.com 建立專案。
2. SQL Editor → New query → 貼上 `supabase/schema.sql` → Run。
3. Project Settings → API Keys，把 Project URL 與 **publishable** key 填進 `js/config.js`（不要填 secret / service_role key）。

## 本機執行
```
python -m http.server 8765
```
開啟 http://localhost:8765

## 結構
| 檔案 | 說明 |
|---|---|
| `js/config.js` | 資料庫設定（全站唯一） |
| `js/sb.js` | 共用 Supabase 讀寫層（含 dryrun 開關） |
| `js/cloud.js` | 儀表板資料讀取 |
| `js/data.js` | 統一資料模型、匯入防呆、分析公式（`// [HOOK]` 標示可調參數） |
| `js/charts.js` | Chart.js 圖表與 SVG 拓撲 |
| `js/app.js`, `js/views.js` | 儀表板互動、頁面切換 |
| `js/production.js` | 生產監控頁 |
| `js/admin.js`, `js/flowEditor.js` | 管理中心、工站拓撲編輯器 |
| `js/qrcode.js`, `js/timer.js` | QR 桌牌、掃碼計時 |
| `supabase/schema.sql` | 建表腳本 |
| `CONTRACT.md` | 模組介面與計算口徑 |
