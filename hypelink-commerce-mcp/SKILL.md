---
name: hypelink-commerce-mcp
description: 透過 HypeLink MCP server 經營品牌的變現與成長功能——名單神器（投廣 Landing Page 與名單匣 leads）、線上商店（商品/庫存/訂單出貨 mall）、線上課程（課程/章節/單元/學員 courses）、聯盟行銷（夥伴/歸因訂單/出金查詢 affiliates）。當使用者要用 Claude 經 /mcp 操作某品牌的商品、訂單、課程、投廣頁名單或聯盟分潤時使用。（另含 PayConnect 唯讀查詢 payconnect:*：外部系統以 email 查會員資格／付款狀態、查商城／數位商品／訂閱訂單）
---

# Skill：HypeLink 變現與成長 MCP 操作

> 版本 2026.12.18 · 這版改了什麼見 repo 根目錄 `CHANGELOG.md`（重點：名單頁 `previewUrl` 預覽網址、`formSchema.newsletter` 送出加入電子報、`funnelStage`／`crmSync`／`submitAction.next`）

透過 **HypeLink MCP server** 經營一個品牌的**變現與成長**功能：
名單神器（`leads:*`）、線上商店（`mall:*`）、線上課程（`courses:*`）、聯盟行銷（`affiliates:*`）。

> 品牌頁（首頁資訊 / 設計主題 / Webhook）見 `hypelink-brand-page-mcp`；活動見 `hypelink-event-mcp`。

## 何時使用

- 「幫我上架一個新商品 / 補庫存 / 把訂單標成已出貨並填單號」
- 「幫我開一門課，加兩個章節各三個單元」
- 「看名單神器投廣頁的名單，把成交的標成 won」
- 「新增一位聯盟 KOL 並寄邀請、給他專屬折扣碼」
- 「查這個月待出金的聯盟夥伴有哪些」

## 重要前提與邊界

- **操作對象是「已存在的品牌」**；token 綁定該品牌（呼叫工具**不需**自帶 hypeId）。
- Server：`POST https://api.hypelink.app/mcp`，`Authorization: Bearer hl_pat_<token>`（HTTP transport）。
- 這些是 **Pro / 付費方案** 功能；token 需含對應 scope，缺 scope 回 `SCOPE_REQUIRED`（一般 scope 的工具不會出現在 `tools/list`；`payments:*` 例外——沒授權也會列出並標「需另外勾選」，避免 AI 以為功能不存在）。
- **工具清單會更新**：每次回應帶 `_meta.toolsVersion`；跟你一開始拿到的不同、或呼叫回 `Unknown tool`，代表伺服器工具已更新——請使用者重新連線（claude.ai 連接器）或重新 `tools/list`。也可呼叫 `mcp.info` 比對 `schemaHash`。
- **錯誤一律帶 `nextStep`（建議下一步）與 `askUser`**：`askUser: true` 時（`SCOPE_REQUIRED`、`PLAN_REQUIRED`、`NEEDS_USER_CONSENT`、`CONFIRM_REQUIRED`…）先把狀況告訴使用者，不要自行重試或繞路；`details` 會指出是哪個欄位。
- **說明開頭有「⚠️ 需使用者本人同意」的工具**（`courses.publish`、`payments.providers.apply`、`mall.orders.mark_cod`、`affiliates.payouts.mark`）涉及法律或金錢：先說明並取得使用者明確同意，不可替使用者決定。
- **名單神器（`lead_pages.*`／`leads.*`）與 PayConnect（`payconnect.*`）的 MCP 目前只開給內部帳號（名單神器的後台入口已移到側欄「數位工具」）**：其他人建立的 token 在 `tools/list` 看不到、呼叫回 `Unknown tool`（`NOT_FOUND`），與 scope 無關。遇到時告訴使用者「此功能尚在測試、暫不開放 MCP」，改用 dashboard。
- **金錢敏感操作一律不開放 API**（見下方各節），請引導使用者到 dashboard 完成。

## Scope

| Scope | 範圍 |
|---|---|
| `leads:read` / `leads:write` | 名單神器：投廣 Landing Page、A/B 變體、名單匣 |
| `mall:read` / `mall:write` | 線上商店：商品、庫存、訂單出貨 |
| `courses:read` / `courses:write` | 線上課程：課程/章節/單元、學員名單、數據 |
| `affiliates:read` / `affiliates:write` | 聯盟行銷：夥伴、歸因訂單、出金查詢 |
| `payconnect:read` | PayConnect（唯讀）：訂單查詢、會員資格／付款狀態查詢；品牌需先在 dashboard「PayConnect」頁啟用 |
| `payments:read` / `payments:write` | 金流（Pro 以上、僅擁有者或管理員）：金流申請與審核狀態、貨到付款收款／拒收、聯盟出金標記已付／作廢。與 `mall:write` 分開；OAuth 授權頁預設不勾、「全部開放」也不含，需個別勾選 |

部分寫入工具支援 `dry_run: true`（inputSchema 有才支援）；**不支援的寫入工具帶了 `dry_run` 會回 `DRY_RUN_UNSUPPORTED` 且不執行**（不會再被當一般欄位吞掉而真的寫入）。破壞性操作（`*.delete` 等）一律兩段 `confirmToken`。

---

## 一、名單神器（`leads:*`）

投廣 Landing Page 的建立、發布、A/B 測試與名單回收。頁面內容為結構化 `sections` JSON（hero／賣點／見證／FAQ／比較表／好評輪播／LINE 按鈕／倒數／表單…19 種基本區塊＋7 種設計工作室風格區塊（liquidHero／statement／wordBand／portfolioCards／serviceRows／statsPanel／ctaFooter）＋6 種咖啡館／零售風格區塊（brewHero／productCards／clockLocations／philosophyCup／receiptOrder／brandFooterBand；brewHero、philosophyCup 可上傳 .glb 3D 模型），任一區塊可設 `bg` 背景圖）。

| Tool | Scope | 說明 |
|---|---|---|
| `lead_pages.templates` | read | 列出 9 種模板 |
| `lead_pages.list` | read | 列出投廣頁（含瀏覽 / 送出 / 轉換） |
| `lead_pages.get` | read | 取單一頁完整 `sections`；另回 `previewUrl`（免登入預覽）與 `newsletterStatus`（送出加入電子報的設定與成效） |
| `lead_pages.create` | write | 建立投廣頁（可帶 `templateKey`） |
| `lead_pages.update` | write | 更新；`status: "published"` 即發布。`sections` 建議先 `get` 取回、改完整組回寫 |
| `lead_pages.delete` | write | 兩階段確認 |
| `lead_pages.create_variant` | write | 複製為 A/B 變體（權重分流） |
| `lead_pages.survey_stats` | read | 快速問卷回覆統計：回覆數、完成率、每題答案分布、各結果頁人數 |
| `leads.list` | read | 名單匣（狀態管線＋標籤）；**回應含個資** |
| `leads.update` | write | 改單一名單狀態 / 標籤 |

- 公開頁網址：`https://hypelink.app/{hypeId}/lp/{slug}`（品牌若已綁自訂網域，會以該網域 `/lp/{slug}` 為主）
- **預覽網址**：`lead_pages.get`／`create`／`update` 回傳 `previewUrl`（`…/lp/{slug}?preview=…`），看的是目前工作副本，草稿也能開；30 天有效、不計瀏覽、表單按送出只會顯示感謝畫面。**發布前把 previewUrl 給使用者看**，不要說「沒有預覽網址」。
- **送出加入電子報**：`formSchema.newsletter.mode` = `off`（預設）／`checkbox`（整頁表單多一個勾選框，訪客勾了才加入；`label` 可改文字）／`auto`（送出即訂閱，表單下方自動註明）。快速問卷沒有勾選框，要加入請用 `auto`。表單要有 Email 欄位；會照電子報設定走雙重確認與歡迎序列，名單帶「電子報訂閱」標籤，訂閱者來源為 `lead_page`。設定後用 `lead_pages.get` 的 `newsletterStatus` 確認：`mode`、`subscribedLeads`（實際帶進幾人）、`doubleOptIn`、`welcomeEnabled`、`replyToSet`、`warnings`。
- **漏斗階段**：`formSchema.funnelStage` = `awareness`（認識：冷流量，表單 3 欄內、送免費資源）／`consideration`（考慮：說明會、試用、案例，5 欄內）／`decision`（決定：諮詢、報價、預約，可到 7 欄，一定要有見證或數據）。建頁前先問使用者這頁接的是哪種訪客。
- **名單進 CRM**：一般名單頁要 `formSchema.crmSync: true` 才會建立／更新 CRM 客戶（標籤「名單：頁名」，有階段再加「漏斗：認識／考慮／決定」）；快速問卷預設就開。
- **送出後下一步**：`submitAction` 為 `message` 或 `download` 時可帶 `next: { label, url }`，感謝畫面多一顆按鈕（加 LINE、預約、看活動…）。網址只收 http(s)／mailto:／tel:／站內 `/@id/...`，不合規會被丟掉；LINE 網址要問使用者，不要自己編。
- **別把模板示範數字上線**：模板裡的「120+ 服務品牌」之類是示範，發布前換成使用者提供的真實數據或刪掉，不可自己編數字。
- **回覆信箱屬於聯絡資訊，不要自己填**：`newsletterStatus.replyToSet=false` 或 `newsletter.settings.get` 的 `warnings` 提到回覆信箱時，請使用者到後台「電子報 › 設定」填（有「使用我的帳號 Email」按鈕），或請使用者告訴你信箱後再用 `newsletter.settings.update`。
- 每個 section 可另帶：`entrance`（進場動畫 `none / fade-up / fade / slide-left / slide-right / zoom / blur`，未設＝該區塊類型預設）、`minHeight`（`"auto"`／`"100vh"`／px 數字，預設 600）、`bg`。
- `theme.animation`：`{ blocksEnabled?, durationSec?(0–10，預設 0.7), defaultEntrance?, transition?: none/stack/fade/horizontal }`（`transition` 為區塊之間的滾動切換）；`theme.layout.sectionMinHeight` 為全頁預設高度。
- `seo` 除 title／description／OG 外可帶 GEO 欄位：`geoSummary`、`geoKeyPoints[]`、`geoFaq[{q,a}]`、`geoEntities`（輸出成 JSON-LD 供 AI 搜尋引擎引用）。
- **僅 dashboard**：版本紀錄（草稿／已發布版本還原，creator 以上）、「表單與數據」（UTM／點擊數據；互動熱點圖 creator 以上、滑鼠軌跡 Pro 以上，資料依方案保留 30–365 天）、GEO AI 助手（扣 SP）。
- **AI 生成 / AI 調整版面 / AI 建問卷需扣 SP，不開放於 API** —— 請走 dashboard。

### 快速問卷（沿用 `lead_pages.*`）

快速問卷和投廣頁是同一種資源，差別在模板與 `formSchema.mode`。

1. `lead_pages.templates` 找 key 以 `survey` 開頭的模板（`survey`、`survey-csat`、`survey-nps`、`survey-event`、`survey-market`），`lead_pages.create` 帶該 `template`
2. `lead_pages.get` 取回 `formSchema`，改完用 `lead_pages.update` **整組回寫**（欄位會逐項驗證，打錯會列出可用欄位）
3. `status: "published"` 發布；回覆統計用 `lead_pages.survey_stats`，個別回覆用 `leads.list` 帶 `pageUuid`

`formSchema` 欄位：

- `mode: "survey"`（逐題填答）、`anonymous`（匿名：回覆只進統計、不進 CRM）、`oncePerPerson`（同一 Email／電話限填一次）、`crmSync`（回覆同步到 CRM，預設開）、`welcomeImageUrl`
- `fields[]`：`{ key, label, type, required?, options?, description?, imageUrl? }`；`type` 為 `text`／`textarea`／`email`／`tel`／`select` 單選／`multi` 多選／`rating` 1–5 星／`nps` 0–10 分／`date`
- 跳題（單選題）：`jump: { "選項": "下一題 key" | "__result:<結果 id>" | "__end" }`
- 計分：`scores: { "選項": 分數 }`；依累計分數跳題：`scoreRules: [{ min?, max?, target }]`
- 寫回 CRM：`crm: { asTag: true }` 把答案加成客戶標籤，`crm: { field: "<自訂欄位 key>" }` 寫進自訂欄位
- `results[]`：結果頁 `{ id, title, description?, imageUrl?, min?, max? }`，可由跳題指定，或依總分落在 `min`～`max` 決定

注意：題目的 `key` 建立後不要改，否則舊回覆會對不上；非匿名問卷至少要有一題 Email 或電話才能辨識填答者。
- `leads.list` 回傳 Email／電話／表單答案等個資，比照名單匯出處理（勿貼公開處）。

---

## 二、線上商店（`mall:*`）

| Tool | Scope | 說明 |
|---|---|---|
| `mall.products.list` | read | 列出商品 |
| `mall.products.get` | read | 單一商品（含規格 / 庫存） |
| `mall.products.create` | write | 上架商品 |
| `mall.products.update` | write | 編輯商品 |
| `mall.products.set_status` | write | 上 / 下架 |
| `mall.products.restock` | write | 補庫存 |
| `mall.orders.list` | read | 訂單列表 |
| `mall.orders.get` | read | 單一訂單（**含買家個資**） |
| `mall.orders.update_fulfillment` | write | 更新出貨狀態（可帶物流單號）；**買家會收到通知信** |

- **結帳、金流與退款不開放於 API**（金錢敏感）—— 請走 dashboard「收款管理」。
- 商品文字欄位分工：`description`＝**簡介**（1–3 句純文字摘要，「商品介紹」區塊開頭的導言，不要放 HTML）；`intro`＝**詳細介紹**（HTML 富文字，接在簡介後）。description 帶 HTML 時工具會回 `warnings` 提醒改放 intro。
- **SEO 與商品 Feed 欄位（HL-41，2026-11-07）**：`mall.products.create / update` 可帶 `seoTitle`／`seoDescription`／`seoNoindex`（商品頁 metadata），以及 Feed 欄位 `brandName`、`compareAtPrice`（原價；`basePrice` 為售價）、`currency`（預設 TWD）、`gtin`、`mpn`、`condition`（new|refurbished|used）、`availabilityOverride`（in_stock|out_of_stock|pre_order|backorder；GMC 輸出時 `pre_order`→`preorder`，且 preorder／backorder 必附 `availabilityDate`）、`availabilityDate`、`googleProductCategory`、`productType`、`shippingDaysMin/Max`、`returnDays`、`feedExcluded`、`weightGrams`；規格 `variants[].options {color,size,material,…}`、`gtin`、`mpn`、`compareAtPrice`。商品異動會自動排程重產 Feed（5 分鐘合併）。Feed 匯出本身（GMC／OpenAI 規格／CSV）在 dashboard「AI 搜尋與曝光 › 商品 Feed」（Pro 起）；OpenAI 僅為「規格匯出」，不等於已提交或收錄。
- `mall.orders.update_fulfillment` 會**對外寄通知信**：先 `dry_run`（回傳狀態前後對照與 `willEmailBuyer` 收件人）、使用者確認後再送。

---

### 一頁商店（🧪 測試中，僅內部帳號；沿用 `mall:*`）

把商品介紹、方案選擇、收件與付款放在同一頁（`/@id/buy/<slug>`，有自訂網域則是 `https://<網域>/buy/<slug>`），訂單一樣進線上商店。

| Tool | Scope | 用途 |
|------|-------|------|
| `mall.onepages.list` | read | 頁面列表＋成效摘要（瀏覽／訂單／營收／轉換率／投報率／貨到付款待收款） |
| `mall.onepages.get` | read | 單一頁面完整設定（商品、內容、促銷、貨到付款、追蹤、SEO） |
| `mall.onepages.create` | write | 建立草稿；必填 `title`、`productUuids`（先 `mall.products.list` 查 uuid） |
| `mall.onepages.update` | write | 更新；`status: "published"` 發布 |
| `mall.onepages.duplicate` | write | 複製；`asVariant: true` 建立 A/B 版本（共用網址） |
| `mall.onepages.delete` | write | 刪除頁面（兩階段確認） |
| `mall.onepages.analytics` | read | 成效（`days` 7～90）含 A/B 版本比較 |
| `mall.onepages.orders` | read | 這一頁的訂單（**含買家個資**）；`filter`：all／cod_pending／paid |
| `mall.cod_blocks.list` / `add` / `remove` | read / write | 貨到付款限制名單（**含買家手機／Email**） |

- **整組覆寫**：`content`、`promo`、`checkout`、`tracking`、`seo` 每一組都是整組取代。改任何一項之前先 `mall.onepages.get`，在回傳的那一組上修改後整組送回，否則其他設定會被清成預設值。
- **促銷 `promo`**（金額一律整數元）：
  - `tiers`：多件優惠。`{minQty, mode, value, badge?}`，`mode`＝`unit_price`（每件 value 元）／`percent_off`（折掉 value%，打 85 折填 15）／`amount_off`（總價折 value 元）；達到多階時取件數最高的一階。
  - `addons`：加價購 `{productUuid, variantUuid, price, maxQty}`，不算進多件優惠的件數。
  - `gifts`：贈品 `{type: amount|qty, threshold, name, variantUuid?}`；有 `variantUuid` 會扣庫存出貨，沒有就只註記在訂單上。滿額以折扣後金額判斷。
  - `freeShipping`：`{mode: none|always|amount|qty, threshold}`。
  - `countdown`：`{enabled, endsAt(ISO), label}`；到期後多件優惠、贈品、免運由伺服器自動停止（加價購不受影響）。
  - `scarcity`、`allowDiscountCode`、`maxQtyPerOrder`。
- **貨到付款 `checkout.cod`**：`{enabled, channels: [cvs|home], maxAmount, maxPendingPerPhone, fee, note}`。`fee` 是手續費（元），買家選貨到付款時加在總額上；`maxAmount` 以不含手續費的金額判斷。只適用實體商品。
- **已發布的頁面改了立即生效**（正在結帳的買家會被要求重新確認）。改價格類設定（多件優惠、加購價、手續費）前先把要改的內容講給使用者確認。
- 標記已收款／拒收改用 `mall.orders.mark_cod`（`payments:write`，見「七、金流」）；Conversions API 權杖（機密，`get` 只回遮罩，`update` 帶 `tracking` 時沿用原本的權杖）。
- `adSpend` 是使用者自己填的廣告花費，用來算投報率——不要自己估，請使用者提供數字。

## 三、線上課程（`courses:*`）

| Tool | Scope | 說明 |
|---|---|---|
| `courses.list / get` | read | 課程列表 / 單一課程。`courses.list` 只含「線上課程」；商城微課程與數位商品課程（含外部連結型）用 `brand.overview` 查 |
| `courses.create / update / delete` | write | 課程 CRUD（`delete` 兩階段）；`update` 可改 `slug`、`instructor { name, title, avatarUrl, bio }`、`instructorAuthorized` 等 |
| `courses.publish` | write | ⚠️ `action: publish｜unpublish`＝上架（status active）／下架（inactive）；講師授權未確認回 `NEEDS_USER_CONSENT`。上架成功回 `suggestions`（品牌頁／官網／電子報下一步，轉述給使用者，不要自動執行） |
| `courses.import` | write | **一份 JSON 建好整門課**：`course`＋`chapters[{ title, requiredTier?, lessons[] }]`；帶 `courseUuid`＝加到既有課程最後。最多 50 章／每章 100／總計 500 單元；不會自動上架。先 `dry_run` 看計畫；中途失敗不回滾，`details` 帶 `courseUuid` 與失敗位置 |
| `courses.lessons.replace_links` | write | 整門課批次換連結（內文／videoUrl／附件網址；純文字取代），先 `dry_run` 看每個單元換幾處 |
| `courses.chapters.add / update / delete` | write | 章節（`title`，也接受 `name`） |
| `courses.lessons.add / update / delete` | write | 單元：`add` 可一次帶齊 `type／videoSource／videoUrl／content／durationMin／isPreview／price／drip*／activityConfig／attachments` |
| `courses.students` | read | 學員名單（**含個資**） |
| `courses.analytics` | read | 不帶參數＝每門課報名／完課／完課率；帶 `courseUuid`＝單元漏斗（每單元開始人數、完成率、平均最後觀看位置秒數、相對上一單元流失、`biggestDropOff`） |

- **所有課程寫入工具都支援 `dry_run`**，回 `changes`（before／after），不寫入。
- schema 列出全部欄位、未列出的直接 `VALIDATION_FAILED`（例如 `status` 只能 `draft｜active｜inactive`，不是 `published`）。
- 寫入後回 `course`（整門課最新內容含章節／單元）＋ `dashboardUrl`（後台編輯頁）＋ `previewUrl`（公開課程頁）；章節／單元工具另回該筆 `chapter`／`lesson`。
- **講義檔**：`assets.create_upload_url { kind: "file", mimeType, bytes }` → PUT 上傳 → `assets.confirm_upload { kind: "file", key, fileName }`，把回傳的 `key`（或 `url`）放進單元 `attachments: [{ name, key }]`（整組取代，最多 20 個）。支援 PDF／PowerPoint／Word／Excel／ZIP，上限 100MB。
  - **附件是私有的**：HypeLink 儲存的檔案只存 key，只有能看這個單元的學員（試看單元除外需報名／購買）拿得到 **1 小時有效的簽名下載連結**；公開 CDN 網址不會外流。
  - 外部網址（Dropbox、舊站…）照存但**無法限制誰能下載**，回應會提醒；收費課程請改上傳到 HypeLink。舊站連結可用 `courses.lessons.replace_links` 一次換掉。
- **SEO 與分享**：`courses.update` 可設 `seoTitle`／`seoDescription`／`seoNoindex`／`ogImageUrl`（分享預覽圖，沒填用封面）。改 `slug` 後舊網址自動 301 到新網址（`previousSlugs` 記錄舊代稱），canonical 一律指向新網址。
- 優惠碼、早鳥價、組合方案：MCP 目前沒有專用工具——優惠碼走聯盟行銷／後台「優惠碼」，請引導使用者到 dashboard。通知學員：用 `newsletter.issues.create` 建草稿，寄送留在後台。
- **影片檔上傳（multipart）不開放於 API** —— 請走 dashboard；外部影片用 `videoSource: "embed"`＋`videoUrl`。
- 建課標準順序：**`courses.import { dry_run: true }` → 使用者確認 → `courses.import`** → `courses.get` 檢查 → 使用者確認講師授權與上架 → `courses.publish`。只改少量內容時才用 `courses.chapters.*`／`courses.lessons.*` 逐筆操作。
- `courses.students` 含學員個資，比照名單匯出處理。

---

## 四、聯盟行銷（`affiliates:*`）

| Tool | Scope | 說明 |
|---|---|---|
| `affiliates.list / get` | read | 夥伴（KOL）列表 / 單一夥伴 |
| `affiliates.create` | write | 新增夥伴；可同時建專屬優惠碼與折扣；`sendInvite: true` 會**寄邀請信** |
| `affiliates.update` | write | 編輯夥伴 |
| `affiliates.orders` | read | 歸因訂單（該夥伴帶來的訂單） |
| `affiliates.payouts.pending` | read | 待出金彙總 |
| `affiliates.payouts.list` | read | 出金單列表 |
| `affiliates.payouts.get` | read | 單一出金單 |

- **出金單的建立不開放於 API**（金錢敏感，請走 dashboard「聯盟行銷 > 出金」）；**標記已付／作廢**用 `affiliates.payouts.mark`（`payments:write`，見「七、金流」）。
- `affiliates.create` 帶 `sendInvite: true` 會寄信：先 `dry_run`（檢查重複 Email／優惠碼、回 `willSendInviteTo`）確認再送。

---

## 五、PayConnect（`payconnect:read`，唯讀）

付款在 HypeLink 品牌頁完成，**開發者自己的產品**用這組工具查會員資格與付款狀態來解鎖功能（不經手金流、不碰卡號）。品牌需先在 dashboard「PayConnect」頁啟用，否則即使 scope 正確也回 `SCOPE_DENIED`。

| Tool | Scope | 說明 |
|---|---|---|
| `payconnect.orders.list` | read | `{ source?: all/mall/digital/subscription, email?, status?, limit?(1–200，預設 50，每來源各自計) }`：統一格式 `{ source, orderNo, buyerEmail, amount, currency, status, createdAt, … }`；商城另有 `fulfillmentStatus`、數位商品有 `productName`、訂閱有 `intervalMonths / period / nextChargeAt` |
| `payconnect.member.status` | read | `{ email }`（完全比對）：`isMember`、`member.tier`、有效等級授權 `tierGrants[]`（`tierKey / source / expiresAt`）、`subscriptions[]`、`hasActiveSubscription` |

- 典型用法：外部 app 登入後以 email 呼叫 `payconnect.member.status`，`hasActiveSubscription` 或 `tierGrants` 含指定 `tierKey` 即放行。
- 訂閱訂單只存會員 uuid，帶 `email` 查訂閱時會先反查會員；查無會員回空陣列。
- 回傳含買家 email／姓名等個資，比照名單匯出處理。

---

## 六、公開目錄（`catalog:read`，唯讀；HL-41 Agent Commerce API）

| Tool | Scope | 說明 |
|---|---|---|
| `catalog.brand.get` | read | 品牌公開資訊（名稱、簡介、SEO、canonical 網址、各目錄連結） |
| `catalog.products.search` | read | 公開商品搜尋（`q`／`category`／`channel`／`cursor`／`updated_since`）；只回上架、非會員限定隱藏 |
| `catalog.products.get` | read | 單一商品（規格、價格、庫存狀態、canonical 網址） |
| `catalog.cart.checkout_link` | read | 回商品頁結帳連結（帶 `utm_source=agent&utm_medium=api`）；**不建購物車、不付款** |
| `catalog.events.list` / `catalog.courses.list` | read | 公開活動／課程 |

- 同資料亦有免授權 REST：`GET https://api.hypelink.app/api/v1/public/brands/:hypeId[/products|/products/:uuid|/events|/courses]`（IP 限流 60/min，`Cache-Control` 60 秒），OpenAPI 在 `/api/v1/openapi.json`。
- 交易型操作（建購物車、代付款）未開放；付款狀態一律以金流驗證為準。

---

## 七、金流（`payments:*`，Pro 以上；僅品牌擁有者或管理員）

| Tool | Scope | 說明 |
|---|---|---|
| `payments.providers.status` | read | `{ provider?: "payuni", includeSubmissions? }`：統一金流（PAYUNi 代理商開店）申請人資料（身分證字號／統編只回遮蔽值）、各商店狀態（`platform_review` 平台審核中 → `pending` 已送件金流商 → `active` 已開通；`platform_rejected`／`need_info`／`rejected` 附 `statusReason`）、`currentStatus`、`canApply`、品牌頁完備度清單 |
| `payments.providers.apply` | write | `{ applicant?, store? }`（至少一項）：`applicant`＝申請人（`applicantType` personal/company、`name`、`ubn`、`email`、`mobile`、`lineId`、`productDescription`；公司另需主聯絡人與負責人 `mcName`/`mcId`），`store`＝開店（`features`、`contactName`、`merAddr`、`merAddrPost`、`merUnitPrice`…）。送出後先進 HypeLink 平台審核，核准才送件統一金流；會寄「已收到申請」信 |
| `mall.orders.mark_cod` | write | `{ orderUuid, status: "paid"｜"rejected", block?, note? }`：貨到付款（一頁商店）待收款訂單。`paid`＝轉已付款（等級授予、品牌通知、`order.paid` webhook；不寄買家信）；`rejected`＝取消訂單、釋放庫存，`block` 預設 true 把收件手機／Email 加入限制名單。🧪 跟一頁商店一樣僅內部帳號 |
| `affiliates.payouts.mark` | write | `{ payoutUuid, status: "paid"｜"void", paidAt?, reference?, method?, note? }`：只限 `pending`。`paid` 會通知夥伴（站內＋Email），`reference` 併入備註；`void`＝作廢、所含分潤（商城訂單＋非商城付費）回未結池 |

- **寫入一律兩段確認**：第一次呼叫（不帶 `confirmToken`）**不執行**，回 `changes`（由真實資料算出的全部副作用，例如拒收：訂單取消、回補 N 件、限制名單新增或拒收次數 +1）＋ `confirmToken`；把 `changes` 唸給使用者確認後，5 分鐘內帶 `confirmToken` 與**完全相同的參數**再呼叫。`dry_run: true` 只回 `changes`。成功後回更新後的完整紀錄（訂單／出金單／金流狀態）。
- 身分：一般協作者（editor）一律 `SCOPE_DENIED`；管理員需品牌擁有者在「設定 > 協作者」開啟財務權限。方案未達 Pro 回 `PLAN_REQUIRED`。
- 稽核：每次呼叫寫 `mcp_audit_log`（token、操作者、遮蔽後參數；身分證字號／統編只留前 3 碼、銀行帳號只留末 4 碼）。
- 仍不開放：結帳、退款、出金單建立、金流金鑰設定、PAYUNi 商店取消／重查（請走 dashboard）。

---

## 推薦工作流程

1. **開場先讀**：對應 `*.list`（`lead_pages.list` / `mall.products.list` / `mall.orders.list` / `courses.list` / `affiliates.list` / `payconnect.orders.list`）看現況，再動作。
2. **有 `dry_run` 的寫入先預覽**（inputSchema 有 `dry_run` 才支援）→ 摘要給使用者確認 → 同意後正式執行。
3. **破壞性操作一律兩段**（`*.delete`、`*.restore` 等，伺服器強制）：第一次回 `{ confirmToken }` + 摘要 → 5 分鐘內帶 `confirmToken` 與**相同參數**再呼叫。
4. **會對外寄信 / 通知的動作**（`mall.orders.update_fulfillment`、`affiliates.create` 帶 `sendInvite`）一律先預覽 + 明確同意。
5. **整組覆寫型欄位**（如 `lead_pages.update` 的 `sections`）先 `get` 取基底，改最小子集再回寫。
6. 回錯誤 → 照 `error.nextStep` 做；`askUser: true` 就先停下來問使用者。

## 安全規則（務必遵守）

1. **金錢敏感操作不要嘗試繞道**：結帳 / 退款 / 出金建立一律不在 API，直接告知使用者到 dashboard 操作；`payments:write` 的工具每次都要讓使用者看過 `changes` 再帶 `confirmToken` 執行，不可自行確認。
2. **個資保護**：`leads.list`、`mall.orders.*`、`courses.students`、`payconnect.*` 回傳含個資，不要貼到公開頻道 / 檔案；必要時遮罩 Email / 電話。
3. **永遠 dry-run 後才寫**（除非使用者明確說直接執行）。
4. **不存 token**：只走 MCP transport，不要印到 chat / 寫檔 / 進 git。
5. **schema 不確定** → `tools/list` 拉最新，不要猜。

## 常見錯誤碼

| Code | 處理 |
|---|---|
| `SCOPE_REQUIRED` | 連線沒授權這個 scope；請使用者重新連線（授權頁勾選）或到後台「API 金鑰」重新產生。`payments:*` 需另外勾選 |
| `SCOPE_DENIED` | 帳號角色沒有這個動作的權限。金流工具：「非擁有者／管理員」或「管理員未開財務權限」，看 message |
| `NEEDS_USER_CONSENT` | 需使用者本人同意（例：講師授權）；把要同意的內容告訴使用者，同意後帶 `details.field` 指定的欄位重試，不可替使用者同意 |
| `PLAN_REQUIRED` | 方案未達門檻（金流工具需 Pro 以上）；請擁有者或操作者帳號升級 |
| `CONFIRM_INVALID` | `confirmToken` 過期（5 分鐘）或參數與第一次不同；不帶 token 重新呼叫 |
| `RATE_LIMIT` | 約 60 req/min；等 30 秒重試 |
| `VALIDATION_FAILED` | 看 message；多為欄位格式（價格 / 庫存 / URL / enum） |
| `NOT_FOUND` | product/order/course/affiliate id 不存在；先對應 `list` 確認。訊息是 `Unknown tool` 且工具屬名單神器／PayConnect → 測試中功能，非內部帳號不開放 |
| `CONFIRM_REQUIRED` | delete 未帶 `confirmToken`；先 dry-run 取得 |

## 與 dashboard 的關係

MCP 的寫入與 dashboard 對應後台共用同一套 entities 與快取失效 pipeline，並寫 `mcp_audit_log`；AI 與後台的修改**立即互相反映**、可在審計頁追溯。

> 完整 tool schema：client 端 `tools/list`（MCP）。REST（`/api/v1/tools/*`）自 2026-10-21 全平台只開放 `payconnect.*` 查詢，其他工具回 410 `REST_DISABLED`，一律改走 MCP。官方文件：<https://hypelink.app/docs/ai/tools>
