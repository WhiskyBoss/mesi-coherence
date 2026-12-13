# MESI 快取一致性模擬器

2–4 核心、私有快取、單一匯流排 snooping 的 MESI 協定真實狀態機模擬。

## 功能
- 每核心 4 行全相聯快取、LRU 淘汰（M 行淘汰時 writeback）。
- 完整交易：`BusRd`、`BusRdX`（read-for-ownership）、`BusUpgr`、flush/writeback、E→M 靜默升級、M→S / E→S 降級、失效廣播。
- 位址 X/Y 同屬快取行 L0、A/B 同屬 L1，藉此重現 **false sharing**。
- 預設軌跡：False Sharing、Producer–Consumer、Ping-Pong、唯讀共享，可逐步或自動播放。
- 統計：命中/未命中、匯流排交易、invalidations、writebacks、匯流排流量（行 = 64B）。
- 內建不變量檢查器（至多一個 M/E、乾淨副本與記憶體一致）供測試驗證。

## Caveats（簡化）
單一匯流排（真實系統多用 directory 協定與片上網路）、無 store buffer、無 MOESI Owned 狀態、無多層快取/預取、交易視為原子。教育用途、非營利。

單一 `index.html`，無外部相依；`window.__app` 暴露 `createMESI` 核心邏輯供測試。
