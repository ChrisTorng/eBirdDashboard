# eBird Dashboard

<img src="docs/project-preview.webp" width="360" alt="Project preview" />

使用 16 張虛構鳥單與 8 種鳥的實際本機預覽。

個人賞鳥紀錄儀表板，以 eBird 官方分類名錄統計鳥種與個體數、依日期／清單／區域／地點篩選。繁體中文、手機優先；GitHub Pages 前端、Cloudflare Worker／D1 API。

## 使用

1. 從 [eBird 下載個人資料](https://ebird.org/downloadMyData)（ZIP／CSV）。
2. 使用「匯入資料 → 本機預覽」在瀏覽器分析，不上傳資料。
3. 自行部署獨立私人實例後可「同步至雲端」，依 Submission ID 更新且不重複新增。
4. 鳥名可顯示官方全名、內建 [eBirdScripts 簡稱](https://github.com/ChrisTorng/eBirdScripts/blob/main/counter/aliases.mjs) 加自訂簡稱，或僅自訂。簡稱在瀏覽器保存、可匯入／匯出。
5. 支援日期區間、日週月統計、地圖地點、可縮放圖表與清單檢視。

## 本機執行

Node.js 22+：
```sh
npm install
npm test
npm run build
npx --yes http-server site -p 8080
```

開啟 http://localhost:8080/。本機匯入不需 eBird API key。

## 私人部署

使用自己的 Cloudflare 帳戶、D1、Access Application 和網域。複製 `wrangler.example.jsonc`，填入自己的資源識別碼與 Access 驗證設定；依序測試並套用自己的 D1 migrations、部署 Worker 和 GitHub Pages（修改 `site/CNAME`）。API 維持同來源 `/api/*`，禁止公開快取及 workers.dev／Preview URLs。不可直接沿用維護者的資源，也不可將個人資料、Token 或備份提交 Git。

單一使用者實例沒有多租戶資料隔離。eBird API key 只供公開 API 查詢，不是個人資料授權。支援已驗證的單一鳥單增量同步（與 eBirdScripts 整合）；完整歷史匯出仍由使用者提供。分類依官方代碼與 REPORT_AS 歸併，未對應與未計數資料不猜測；年度分類變動需明確遷移。

[官方分類名錄](https://api.ebird.org/v2/ref/taxonomy/ebird?fmt=csv&locale=zh) · [分類更新](https://www.birds.cornell.edu/clementschecklist/introduction/updateindex/october-2026/)

## 授權

[MIT License](LICENSE) 僅適用原創程式與文件，第三方分類資料與個人紀錄依各自權利。
