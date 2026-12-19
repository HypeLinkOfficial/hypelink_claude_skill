# HypeLink MCP 技能變更紀錄

每個技能開頭標「版本 YYYY.MM.DD」；版本不同時看這裡，就知道哪些工具改了。

## 2026.12.19（名單神器、電子合約：安全與一致性修正）

- 名單神器：`lead_pages.update` 的富文字 HTML 會被清洗；導向／下載網址只收 http(s) 與 `/` 開頭。表單欄位、送出後行為、追蹤設定要**發佈後才對訪客生效**。一般名單頁 `crmSync` 預設關（先前說明寫成預設開）。單選題答案必須是選項之一。
- 電子合約：`contracts.update` 的 `parties[]` 可帶 `uuid`；只換順序不帶 `signLayout` 時後端自動重排簽署框，對不到人回錯誤。完成後 2 分鐘內不能手動重試產檔（`contracts.get` 的 `canRetryFinalize`）；時戳重試不再重產文件，改為對原檔補時戳並重寄。擁有者指定的姓名／公司／統編，簽署人不能改。
- 兩者的後台入口移到側欄「數位工具」；MCP 仍只開放內部帳號。

## 2026.12.19（官網導覽列：語言切換樣式、會員頁按鈕）

- `site.update` 的 `theme.menu.actions` 新增 `languageStyle`（`globe` 預設／`globe_code`／`select`／`text`）與 `memberButton`（`false`＝會員不顯示「會員頁」按鈕）。
- 導覽列未登入的按鈕由「登入」改為「加入會員」：開入會彈窗，可勾「只登入，不加入會員」。

## 2026.12.19（會員等級：三項自動權益停用）

- `crm.tiers.update` 的等級不再接受 `welcomeCouponUuid`、`freeConsultations`、`newsletterSubscribersJoin`（帶了會被參數驗證退回）。升級送優惠券、預約扣免費諮詢、電子報訂閱者自動給等級三個功能已停用；等級權益請寫在 `perks`。

## 2026.12.19（CRM 分群／電子報：欄位比較條件）

- 分群條件新增 `{ type:"member_field", field, op, value }`：`field` 可用 `total_spending`／`interaction_score`／`intent_score`／`fan_score`／`custom:<自訂欄位 key>`，`op` 可用 `=` `!=` `>` `>=` `<` `<=` `contains`。`crm.segments.*` 的 `filterJson` 都能用。
- 電子報 `audienceSources` 的 `segment` 來源可以直接帶條件：`{ kind:"segment", segmentUuid?, filter?, label? }`。`filter` 與分群的 `filterJson` 同格式；和 `segmentUuid` 一起給＝同時符合。詳見 `hypelink-newsletter-mcp` 的「多來源」。
- LINE 群發的 `audienceFilter.segment` 同樣吃這個條件格式（`audienceType:"filter"`）；只會發給 Email 對得上、且仍是好友的人。

## 2026.12.18（名單神器：漏斗階段、名單進 CRM、送出後下一步）

- `formSchema.funnelStage`：`awareness`／`consideration`／`decision`，後台健檢與 CRM 標籤依此給建議。
- `formSchema.crmSync`：一般名單頁設 `true` 才會把填表人寫進 CRM（標籤「名單：頁名」＋「漏斗：…」）；快速問卷維持預設開啟。
- `submitAction.next`：`{ label, url }`，感謝畫面的下一步按鈕；網址不合規會在存檔時被移除。

## 2026.12.18（名單神器：預覽網址、送出加入電子報）

- `lead_pages.get`／`create`／`update` 回傳 `previewUrl`：免登入預覽目前工作副本（草稿也能開），30 天有效、不計瀏覽、不會真的送出。發布前請給使用者看。
- `lead_pages.update` 的 `formSchema` 新增 `newsletter`：`{ mode: "off"|"checkbox"|"auto", label? }`，送出時把填表人加入品牌電子報（照雙重確認與歡迎序列）。之前名單頁沒有這個功能，送出不會進電子報。
- `lead_pages.get` 新增 `newsletterStatus`（`mode`、`subscribedLeads`、`doubleOptIn`、`welcomeEnabled`、`replyToSet`、`warnings`），用來確認設定有沒有生效。
- `newsletter.settings.get` 新增 `warnings`（例如回覆信箱沒填，讀者回信會收不到）。

## 2026.12.17（CRM：解除 PDF 使用限制）

- `crm.files.remove_pdf_password` 也能解除「可以開啟、但限制列印／複製／編輯」的 PDF，`pdfPassword` 改為選填。PDF 有數位簽章時簽章會失效，執行前請向使用者確認。

## 2026.12.17（CRM：客戶數量上限）

- 每個品牌的客戶數依方案有上限：Free 100、Creator 300、Pro 9,999、Max 30,000、Enterprise 100,000。達到上限時 `crm.members.create`／`bulk_create`／`import`、`leads.convert_to_member`、`deal.contacts.create` 會回「客戶數已達方案上限」；`import` 仍會更新既有客戶，並匯入到額滿為止。

## 2026.12.17（CRM：欄位篩選新增 gt／lt）

- `crm.members.list` 的 `colFilters` 新增 `gt`（大於）、`lt`（小於），數字與日期欄位可用；其餘不變。

## 2026.12.16（活動：匯款資訊顯示時機；刷卡最低 100 元）

- `events.tickets.create`／`update` 新增 `bankInfoTiming`：`before` 報名前顯示帳號並填後五碼（預設）、`after` 報名完成後才顯示；`events.tickets.list` 會回傳目前的值。
- 課程 `fiatPrice`、數位商品 `price` 等刷卡金額至少 100 元，低於時回 400；沒改價格的舊資料不受影響。

## 2026.12.16（CRM：備註修改／刪除、個人小硬碟、欄位寫入、欄位排序與篩選）

**CRM（crm，`hypelink-crm-mcp`）**
- 新增 `crm.members.update_note`、`crm.members.delete_note`（`noteId` 來自 `crm.members.get` 的 `notes[].id`）。
- 新增個人小硬碟 8 支：`crm.files.list`／`get`／`upload`／`update`／`delete`、`crm.files.folders_create`／`folders_update`／`folders_delete`。每個檔案可加備註與自訂標籤；上傳的檔案預設會員看不到。
- `crm.members.create`／`update`／`bulk_*` 可寫入「資料」分頁的欄位：`city`、`source`、`referrerMemberUuid`、`companyMemberUuid`、`companyInfo`、`newsletterOptIn`、`avatarUrl`、`photos`、`relationContacts`、`purchasedProducts`、參考連結，以及 `customFields` 裡的銷售檔案、投保資料與自訂欄位。
- `crm.members.list` 新增 `sortBy`／`sortDir`／`colFilters`，任何欄位（含 `cf:<自訂欄位 key>`）都能排序與篩選。
- **回傳格式改變**：`crm.fields.list` 由陣列改為 `{ fields, presetKeys }`；`presetKeys` 是系統內建的銷售檔案／投保資料 key。
- **驗證變嚴格**：客戶相關工具遇到不認得的欄位會回 `VALIDATION_FAILED`（以前會被忽略、看起來像成功）；`customFields` 的 key 必須是已定義的欄位、`presetKeys`，或該客戶身上已有的 key。

## 2026.12.16（CRM：客戶的 HypeLink 紀錄）

**CRM（crm，`hypelink-crm-mcp`）**
- 新增唯讀工具 `crm.members.hypelink_activity`：一次讀取某位客戶的問卷作答、購買、看過的文章、活動、課程、預約、電子報與互動。

## 2026.12.16（連線指引：mcp.guide）

- 新增唯讀工具 `mcp.guide`：不帶參數回傳文件網址與官方 skill 清單，帶 `skill` 讀取該 skill 的 SKILL.md（分頁，`nextOffset`）。已安裝本 repo 的 skill 就不需要再讀。
- 連線時的伺服器說明會附上 https://hypelink.app/docs/ai/mcp ，並建議先載入對應的 skill。

## 2026.12.16（CRM：PDF 密碼移除、小硬碟總容量）

**CRM（crm，`hypelink-crm-mcp`）**
- 新增 `crm.files.remove_pdf_password`；`crm.files.upload` 新增 `pdfPassword`。有密碼但沒帶密碼的 PDF 照原檔存，回傳 `pdfLocked: true`。
- `crm.files.list` 多回傳 `storage`（品牌小硬碟總用量與上限）。容量改為整個品牌合計：Free 50MB、Creator 1GB、Pro 5GB、Max 10GB、Enterprise 30GB；不再有每位客戶的上限。用 SP 擴充只能在後台操作。

## 2026.12.16（活動票券：每張票各自設定收費方式）

**活動（events，`hypelink-event-mcp`）**
- `events.tickets.create`／`events.tickets.update` 新增 `paymentMode`：`free`／`offline`（線下匯款，顯示品牌預設匯款帳號）／`fiat`（信用卡，`price` 即刷卡金額，至少 100 元）。收費方式由每張票決定，同一場活動可混用；品牌金流沒設定完成時不能選 `fiat`。

## 2026.12.07（官網範本 137 → 207：品牌商店、課程教育、活動社群、餐飲空間、身心健康）

**品牌官網（site）**
- `site.templates.list` 多了 70 個範本（`hl-*`，3–5 頁、各自的照片與配色）：品牌商店 +15（陶器、花藝、眼鏡、香氛皂、寵物、童裝、露營、銀飾、文具、蜂蜜、單車、唱片行、球鞋、植物、機械鍵盤）、課程／教育 +10（語言、程式、音樂、兒童美術、企業培訓、烘焙、設計、升學家教、攝影、幼兒園）、活動／社群 +15（音樂祭、市集、馬拉松、婚禮、設計年會、黑客松、影展、登山社群、同人展、講座、慈善晚會、電競、親子營隊、劇場、產業展）、餐飲／空間 +15（拉麵、手搖飲、精釀啤酒、早午餐、火鍋、居酒屋、麵包坊、冰淇淋、蔬食、義式餐酒館、民宿、精品旅店、共同工作空間、活動場地、豪華露營）、身心／健康 +15（瑜伽、皮拉提斯、心理諮商、牙醫、中醫、物理治療、皮膚科、美甲美睫、髮廊、溫泉 SPA、冥想 App、營養諮詢、健身房、產後護理、抱石館）。
- 工具與參數沒有變；`hypelink-brand-site-design/references/templates.md` 已重新產生。

## 2026.12.06（官網小工具：Cookie 確認、飲酒警語／年齡確認）

**官網（homeinfo，`hypelink-brand-page-mcp`）**
- `site.update` 的 `theme` 新增 `cookieConsent`：Cookie 確認視窗。三種樣式（`bar` 底部橫條／`card` 角落卡片／`modal` 置中彈窗）、標題／說明／按鈕文字（留空用平台預設文案，依訪客語系）、隱私權政策連結、記住天數 `days`。`blockTracking: true` 時訪客按「接受」之前不載入 GA／GTM／Meta Pixel／TikTok Pixel／Google Ads，按「拒絕」就一直不載入；平台自己的瀏覽統計不受影響。頁面上連到 `#cookie-settings` 的連結會重新打開視窗。
- `site.update` 的 `theme` 新增 `ageGate`：飲酒警語／年齡確認（酒類網站）。進站全螢幕遮罩＋置中卡片（官網 LOGO、標題、警語、確認／離開），`minAge`、`leaveAction: block|redirect`＋`leaveUrl`、`rememberDays`（0＝每次進站都問）、`background: blur|solid|image`＋`imageUrl`、`warningBar`（每頁最下方固定警語帶）＋`warningBarText`。和 `cookieConsent` 同時開時先年齡確認、再 Cookie 確認。
- 兩個都預設關閉、欄位嚴格驗證（未知欄位或不合法的值回 `VALIDATION_FAILED`），改完要 `site.publish`。

## 2026.12.06（電子合約：簽署位置）

**電子合約（contract，`hypelink-contract-mcp`）**
- `contracts.create`／`contracts.update` 新增 `signLayout`：`placement: "block"`（簽署頁，預設）或 `"fields"`（簽名蓋在文件指定位置，`fields[]` 用頁面比例座標，`party` 是簽署人索引）。送出時檢查每位簽署人至少一處、頁碼不超過文件。`contracts.get` 回傳 `signLayout`。

## 2026.12.06（官網特效、選單改版、18 種新區塊、動態背景 14 款）

**品牌官網（site）**
- 區塊進階樣式 `sx`：`titleFx` 新增 chars、blur-words、shuffle、gradient-flow、glitch、fuzzy、scroll-reveal、scroll-float、stroke、proximity；`hoverFx` 新增 star-border、electric、border-glow、magnet、pixels；新欄位 `texture: "noise"`、`edgeBlur`、`clickSpark`、`imgReveal`。
- `site.update` 的 `theme.effects` 新增 `clickSpark`、`noise`；游標效果 `cursorLab.id` 新增 blob、target、glow、ribbons、splash、swarm、cursor-grid。
- 選單：`theme.menu.burgerAnim`（11 款）＋`burgerText`／`burgerCloseText`；`mobileMenu.animation` 新增 circle、curtain-h、curtain-v、stairs、rows、diagonal、sheet、blur、flip、push；`exitAnimation` 可指定任一種動畫；`staggerStyle`、`pageMotion`；版型 `preset` 新增 magazine、bento、sheet、lobby、mega、ticket、radial；`images`、`showSocials`、`showContact`；`mobileMenu.content = { mode: "auto" | "custom", sections }` 用頁面區塊自訂展開內容（搭配新區塊 `menuLinks` 自動列出選單頁面）。
- 區塊目錄 295 → 313 種：展示類 flyingPosters、chromaGrid、cardSwap、photoStack、morphSlider、spiralGallery、driftWall、depthCarousel；卡片與互動類 glowBento、spotlightCards、flowingLinks、popList、stepWizard、holoProfiles、lanyardBadge、folderReveal、tearCoupon；導覽 menuLinks。`reactBits` 區塊的 `textFx` 增加到 26 種，`bgFx: "library"`＋`bgLib` 可用任何動態背景。
- 動態背景 `bg.rich.animatedVariant` 新增 14 款：antigravity、crt-warp、flux-lines、ghost-fibers、gradient-ascii、heatwave、holo-mosaic、line-spiral、magic-rings、magnet-lines、micro-slats、neon-glyphs、pattern-waves、shape-waves。
- 多個官網範本加上標題效果、卡片 hover、動態背景與新的選單款式。

## 2026.12.05（官網區塊功能分類、61 種新區塊、6 個新範本）

**品牌官網（site）**
- `site.blocks.catalog` 新增 `category` 參數，回傳的每個區塊也帶 `category`／`categoryName`。23 個功能分類：hero、heading、about、features、services、process、works、gallery、media、commerce、pricing、stats、proof、logos、people、faq、posts、event、location、cta、deco、model、basics。先依用途縮小範圍再挑版型。
- 區塊目錄 234 → 295 種：新增 61 種（流程 Bento、巨字表單、玻璃方塊 Hero、時刻表、名額格狀圖、儀表板 Hero、小工具 Bento、樓層選取、月份時間軸、句子表單、熱點診斷、票券系列、訂閱方案選擇、釘住捲動的章節舞台等），說明與欄位以 `site.blocks.catalog { type }` 為準。
- 範本 131 → 137 個：hl-boyu、hl-hengku、hl-lian、hl-yanxu、hl-mianyu、hl-liubei。
- `hypelink-brand-site-design/references/blocks.md`、`templates.md` 已重新產生，改依功能分類分組。
- 既有區塊有多處版面修正（欄數隨項目數、深色頁對比、手機版面）；資料欄位不變。`consultForm` 新增選填的 `cardStyle`、`replyNote`、`phone`、`phoneLabel` 與欄位型別 chips／checks／date／number／url；`processAccordion` 的項目新增選填 `facts`。

## 2026.12.05（官網 Chatbot 小工具）

**官網（homeinfo，`hypelink-brand-page-mcp`）**
- `site.update` 的 `theme` 新增 `chatbot`：官網角落的對話視窗。自動回覆規則（關鍵字 → 回覆＋連結按鈕，不扣 SP）、AI 回覆（Pro 以上，每則扣品牌擁有者 1 SP，`ai.instructions` 不公開）、預設回覆、留言留單（進官網表單收件與 CRM，附對話紀錄）、轉 LINE 等其他管道。改完要 `site.publish`。

## 2026.12.05（預約系統 MCP、預約 Webhook 事件）

**預約（reservation，新技能 `hypelink-reservation-mcp`）**
- 新 scope `reservation:read`／`reservation:write`，10 支工具：`reservation.types.list／get`、`reservation.availability`、`reservation.reservations.list／get／update_status／cancel／reschedule／create`、`reservation.waitlist.list`。
- 取消、改期、代客預約標「需使用者本人同意」；取消另有兩階段確認，`refund` 可選 `full`／`policy`／`none`。寫入工具不支援 `dry_run`。
- 類型、時段規則、表單欄位、收費設定只在後台編輯。

**Webhook（homeinfo）**
- 新事件 `reservation.created／confirmed／cancelled／rescheduled／completed／no_show`；payload 不含預約者個資（只有 uuid、類型／資源名稱、時間、狀態、付款狀態與金額、來源；改期另帶 previousStartAt／previousEndAt）。

## 2026.12.05（官網詳細頁範本、單頁 CSS）

**品牌官網（site）**
- 新工具 `site.detail_templates.get`／`site.detail_templates.update`：作品專案（projects）、專欄文章（articles）、商品（products）的詳細頁範本。用頁面編輯器區塊排版，文字寫 `{item.<欄位>}` 帶入資料，`{item:<slot>}` 插槽放動態內容；`starter:true` 套預設版面；`publicSameAsSite` 控制公開頁是否沿用官網範本（false 時用 `target:"public"` 另編）。`site.update` 也接受整組 `detailTemplates`。
- `site.pages.update` 新增 `pageCss`：這一頁自己的 CSS（所有頁面種類），選擇器掛 `[data-site-page="<slug>"]`。
- 說明見 `hypelink-brand-page-mcp/SKILL.md` 官網工具表與 `hypelink-brand-site-design/SKILL.md` §7.15。

## 2026.12.04（電子合約 MCP，測試中）

**電子合約（contract，新技能 `hypelink-contract-mcp`）**
- 新 scope `contract:read`／`contract:write`，10 支工具：`contracts.list／get／create／update／send／remind／void／duplicate／retry_finalize／delete`。
- 送出與作廢標「需使用者本人同意」；送出要帶 `acknowledgeExclusions: true`（使用者確認文件不屬於遺囑、票據、不動產物權等不適用類型）。
- 簽署只能由簽署人本人在簽署頁完成，MCP 不能代簽。目前是測試分類，只開放內部帳號。

## 2026.12.04（MCP 一個連線授權多個品牌）

- claude.ai 連接器授權頁可勾選多個品牌（最多 20 個，只能選當下已有的品牌），並可指定預設品牌。
- 多品牌連線：新工具 `brands.list`；每個工具多一個 `brand` 參數切換品牌；回應 `_meta.brand` 標出實際操作的品牌；確認碼綁定品牌。
- 說明見 `hypelink-brand-page-mcp/SKILL.md`「重要前提與邊界」。

## 2026.12.04（LINE 流程：Flex 卡片、API 請求節點、自動推播開關）

**LINE 整合（line）**
- `line.automations.ai_build` 可以產生與修改 Flex 訊息節點了：AI 寫卡片規格，系統依品牌 Flex 配色轉成 bubble／carousel；調整既有流程時小型 Flex 卡片會給 AI 看完整內容、可直接改文字，沒改的原樣保留。
- `line.automations.save`／`simulate` 也接受 message 節點的 `cards` 卡片規格（自動展開成 Flex）。
- 新節點 `http_request`（API 請求）：呼叫外部 API、解析 JSON 存變數，出口 ok／fail。
- 觸發節點新增 `allowPush`（預設 true）：設 false 時只用免費回覆，需要推播的訊息不送出。
- LINE 商店／預約／會員自動通知：`line.settings.update` 新增 `commerce` 段；新工具 `line.commerce.catalog`、`line.commerce.revenue`、`line.automations.stats`、`line.broadcasts.audience_presets`（共 81 支）；流程新節點 `shop`／`booking`／`points`；群發 `audienceFilter.segment` 可用 CRM 分群。
- 圖文選單：新增 `line.rich_menus.snapshot_current`（預設選單存進歷史紀錄）與 `line.rich_menus.restore`（還原成預設）；`line.rich_menus.save` 新增 `kind:"audience"`、`line.rich_menus.publish` 新增 `asDefault`（false＝只上傳不設預設）；受眾規則 `conditions.vars` 可依互動式 AI Bot 的區域／全域變數指派選單。

## 2026.12.03（LINE 整合全面開放 MCP）

**LINE 整合（line，新技能 `hypelink-line-mcp`）**
- 新 scope `line:read`／`line:write`，75 支工具，涵蓋後台「LINE 整合」所有分頁：總覽與額度、好友與會員綁定、群組與綁定序號、訊息中心（回覆文字／品牌內容卡片／Flex、AI 智慧回覆建議 `ai_compose`、相關查詢 `ai_context`、快速建議 `ai_suggest`）、分眾推播、基礎／自訂圖文選單與受眾規則、互動式 AI Bot（流程、AI 製作流程、測試、設定、AI 自動總結／智慧回覆／自動監控、變數與執行紀錄）、Flex 配色。
- 送訊息（回覆、群組推播、發送推播）與扣 SP 的 AI 工具都標「需使用者本人同意」；AI 工具需 Pro。
- 不開放：填 channel 密鑰、即時串流、webhook。
- `line.settings.update` 只帶要改的欄位即可，同段其他欄位沿用現值。

## 2026.12.03（會員經營：等級與權益、品牌點數、加入方式）

**CRM／會員經營（crm）**
- 修正：用 MCP 設定／更新會員等級沒有生效。以前只能用 `design.put` 寫 `designSettings.memberTiers`，但等級只准由等級服務寫入，`design.put` 會沿用線上等級卻回 ok。現在 `design.put` 帶不同的 `memberTiers` 會回 `ignoredFields` 並不送出這個 key；改等級一律用新工具：
  - `crm.tiers.get`：等級清單（key／名稱／門檻／權益／顏色／升級禮券）、升級規則、各級會員數。
  - `crm.tiers.update`：完整清單由低到高；帶 key 的列沒給的欄位沿用現值、只給名稱會自動對回同名等級；會刪除既有等級時必須 `allowRemove:true`（先 `dry_run` 看 `removed`）。可只改 `rules`。
  - `crm.tiers.recompute`：依規則重算全部會員等級。
- `crm.members.update`／`create`／`bulk_*` 新增 `tier`（等於後台「設定等級」）；`crm.members.list` 新增 `tier` 篩選；分群 `tier` 條件說明改為填等級 key 或名稱。
- 品牌點數：`crm.points.settings.get`／`settings.update`（部分更新、凍結狀態不可改）、`crm.points.ledger`、`crm.points.leaderboard`、`crm.points.grant`（發點／扣點，最多 500 人，支援 dry_run）、`crm.points.codes.list／create／update／delete`。
- `crm.coupons.list`（唯讀，含領取統計）、`crm.join_settings.get`／`update`（入會表單、審核、個資同意、歡迎區塊、通知信範本；付費加入仍在後台）。
- 修正：後台「加入方式」存檔會用載入當下的舊快照蓋掉「等級與權益」剛改的升級規則；現在升級規則一律保留現值。

## 2026.12.02（電子發票需 Creator 方案）

**電子發票（einvoice）**
- `einvoice.invoices.list`／`einvoice.invoices.import` 需品牌擁有者為 Creator 方案（含）以上，Free 方案回 `CREATOR_PLAN_REQUIRED`；後台「電子發票」「報價單」工具同步加上 Creator 門檻。

## 2026.12.02（電子報：一定要用自訂網域寄、信譽提醒信）

**電子報（newsletter）**
- 寄出電子報（立即寄、排程）與「詢問訂閱意願」一律要先綁定並驗證自訂寄件網域，不能再用 hypelink.app 寄大量信；測試信、訂閱確認信不受影響。沒綁網域時 dashboard 會擋下並提示去「自訂網域」，用 MCP 準備草稿時請先提醒使用者。
- 信譽度提醒（退信 2%／檢舉 0.1%）與自動暫停（退信 5%／檢舉 0.3%）除了站內通知，現在也寄 Email 給品牌擁有者；電子報頁首顯示提醒或暫停橫幅。

## 2026.12.02（官網 v11：選單寬度與分裝置、token 別名、回應瘦身）

**品牌頁／官網（brand-page、brand-site-design）**
- 左右面板選單新增 `menuWidth`（px 數字、"480px"、"75%"，可分裝置；平板與手機沒設一律 100%）、`menuAlign: right|left|center`、`uncoveredStyle: dim|page|blur|dim+blur`、`uncoveredClose`（點沒蓋到的區域關閉，預設 true）。
- 分裝置寫法 `{ d, t, m }`（桌機 ≥1024／平板 768–1023／手機 <768）：`fontSize`、`itemGap`、`childFontSize`、`panelGutter`、`panelInset`、`menuWidth`；沒給的平板沿用桌機、手機沿用平板（`panelInset`／`panelGutter` 手機預設 8）。`panelInset` 也可寫四邊 `{ top, right, bottom, left }`。
- `brand.showSocialsMobile`：手機在右卡最下方放社群圖示。
- 修正：手機右卡被鎖在一屏、內容溢到底色上；左右面板開著時頂欄的關閉鈕仍可聚焦（現在只剩面板裡那一顆）；用滑鼠或手指開啟時關閉鈕出現藍色焦點圈（現在只在鍵盤操作時出現，顏色跟選單主色）。
- 數量／年份 token 別名：`{yearMin:projects}`／`{yearMax:projects}`（＝since／until）、網址參數寫法 `{count:projects?categories=實習生分享&tags=日本}`，值用逗號列多個＝符合任一。
- 頁面層 `site.pages.update` 的 `theme.headerTone: auto|light|dark`：蓋過整站 `theme.menu.overlayText`；首段沒設背景色時 auto 判斷不了，淺色頁首請直接設 `dark`。
- `site.update` 預設不再回整份 config（約 15KB），只回 `diff`；要整份帶 `returnConfig: true` 或用 `site.get`。
- 部署時會比對前端選單型別快照與 MCP 欄位定義，不一致就停止部署。

## 2026.12.02（官網 MCP 細粒度修改）

**品牌頁／官網（brand-page、brand-site-design）**
- 新 `site.sections.patch`：用路徑（`items.2.title`）只改區塊裡的單一欄位，任何區塊類型都能用；回每個路徑的 before／after，不回整頁。
- 新 `site.pages.outline`（區塊簡表）、`site.search`（草稿全文搜尋，含選單、頁尾、SEO、widgetCss、自由排版節點，可加作品與文章）、`site.replace_text`（全站純文字取代，先 dry_run、帶 expectedCount 執行）。
- 新 `site.versions.diff`（比較版本／草稿／已發佈）；`site.versions.restore` 可帶 `pageSlug` 只還原一頁。
- `site.nodes.patch` 只回改到的節點（`returnRoot:true` 才回整棵）；`site.blocks.catalog` 新增 `compact`。
- 修正：整頁寫入時每個區塊都報「uid 是未見過的欄位」的誤報；`brandMark.text` 給陣列被誤報成「未被接受」（其實已存成 text＋aliases）。
- 區塊目錄新增 `limits`（平台做不到的事：有聲自動播放、程式控制 Spotify／YouTube 嵌入等）。

**官網渲染與資料（brand-site）**
- 文字 token 自動帶入（任何區塊欄位與自由排版節點文字都可用，公開頁由後端換好、編輯器畫布即時預覽）：
  - 數量：`{count:projects}`、`{count:projects|category=講座分享}`（分類名稱或 slug）、`{count:projects|tag=日本}`、`{count:articles}`／`events`／`products`／`courses`／`news`
  - 年份：`{years:projects}`（2019–2025）、`{since:projects}`、`{until:projects}`、`{year}`；別名 `{projects.count}`、`{projects.years}`
  - 單筆欄位（卡片綁一件專案）：`{project:<slug或uuid>.title|summary|coverUrl|url|date|year|client|category}`，也有 `article:`／`event:`／`product:`／`course:`／`news:`
  - 寫錯的（例 `{count: projects}`、`{stats.total}`）與找不到的資料會原樣顯示，發佈前檢查會列出來。
- 可綁資料的區塊要「指定哪幾件」用 `source.pick: ["slug", …]`（依順序、只取這些）。
- 透明 Menu `theme.menu.overlayText` 新增 `auto`（未設也視為 auto）：首屏是淺色純色底（沒勾白字、頁面不是深色）時自動用深色字與一般 LOGO；照片／素材庫背景維持白字。明確設 light／dark 照設定。
- 自由排版按鈕預設只包住文字寬度（不再被 row 等分或手機版拉滿）；設了 `widths` 比例或行內寬度照設定。
- 自由排版文字 class 加 `hl-latin` 可讓 + - × 等符號用西文字體顯示（自訂 cls 會取代預設 class，要一起寫例 `hl-h2 hl-latin`）。
- dock／側欄選單時，浮動播放器在桌機改放右下，不再蓋住選單的收合鈕。
- 選單新增「左右面板」版型 `theme.mobileMenu.layout: "split"`：左邊品牌卡（`brand: { logo, logoHeight, slogan（可 \n 換行）, sloganSize, links[≤6], showSocials }`）、右邊導覽卡（欄數 `columns: 1|2|3`），兩張圓角卡四周露出 `panelGutterColor`（點了關閉）；另有 `panelInset`／`panelGutter`／`panelRadius`／`panelBg`／`brandWidth`（px 或 "30%"）、`eyebrow: none|index|custom`（custom 用各頁 `site.pages.update` 的 `menuEyebrow`）、`eyebrowStyle: mono|text`、`closeStyle: box|thin-x`。手機左卡收成上方一列。
- 選單開關動畫：`animation` 新增 `slide-in`（整片從 `slideFrom: right|left|top` 邊緣滑入）；`exitAnimation: auto|fade|none`（auto＝開啟動畫反向播完才消失，現在是預設行為）、`duration: 200–800`、`easing`（CSS 關鍵字或 cubic-bezier）、`pushContent`（開啟時頁面主體往反方向推 12%）。動畫播放中不接受再次開關；減少動態設定下直接顯示／隱藏。
- `site.update` 的 `theme.mobileMenu` 有未知欄位或不合法的值（例 `layout:"foo"`）時整筆擋下、回 `invalidFields`，原本的設定不變（以前會靜默存成 null）。
- 發佈前檢查函式（後端 `checkSiteBeforePublish`）：斷掉的站內連結與錨點、按鈕沒連結、空圖片、沒被換掉的 token、對比不足。

**發佈前檢查與試跑預覽（MCP）**
- 新 `site.check`：發佈前檢查（broken_link／missing_anchor／empty_link／empty_image／unresolved_token／low_contrast），每筆帶 page、sectionIndex、path、severity。
- `site.publish` 回應附 `preflight`（錯誤摘要與前 5 筆），不擋發佈。
- `site.sections.patch`、`site.nodes.patch`、`site.pages.update` 的試跑與寫入回 `displayPreview`：含 token 的字串用品牌真實資料換字後的實際顯示文字（`shows`）與換不掉的寫法（`unresolved`，並發 warning）。
- `theme.menu.overlayText` 接受 `auto`。

## 2026.12.01

**全部工具共用**
- 錯誤回應一律帶 `error.nextStep`（建議下一步）、`error.askUser`（true＝先回頭問使用者），以及 `details`（哪個欄位、為什麼）。
- 新錯誤碼：`SCOPE_REQUIRED`（連線沒授權這個 scope，請使用者重新授權）、`NEEDS_USER_CONSENT`（需使用者本人同意）。`SCOPE_DENIED` 改為只表示「帳號角色沒有權限」。
- 說明開頭有「⚠️ 需使用者本人同意」的工具涉及法律或金錢，必須先取得使用者明確同意。
- 每次回應帶 `_meta.toolsVersion`；和連線時不同（或遇到 `Unknown tool`）＝工具已更新，請重新連線或重新 `tools/list`。
- `payments:*` 沒授權時工具仍會列出（標「需另外勾選」），呼叫回 `SCOPE_REQUIRED`。
- 不支援 `dry_run` 的寫入工具帶了 `dry_run` 會回 `DRY_RUN_UNSUPPORTED`，不會真的寫入。

**課程（commerce）**
- 新 `courses.import`（一份 JSON 建整門課，支援 dry_run）、`courses.lessons.replace_links`（批次換連結）。
- `courses.analytics` 帶 `courseUuid` 回單元漏斗（流失點）。
- 附件改私有：只存 key，學員拿 1 小時簽名連結；外部網址會提醒無法保護。
- `courses.update` 新 `ogImageUrl`；改 slug 後舊網址 301 到新網址。
- `courses.publish` 未確認講師授權回 `NEEDS_USER_CONSENT`；上架成功回 `suggestions`。

**專欄（content）**
- create／update 可寫 `faq`、`aeoSummary`、`publishAt`（排程）、`seriesKey`／`seriesOrder`、`authorName`／`authorUrl`、`coverFromUrl`。
- 公開網址改用 slug（uuid 網址仍可開，canonical 指向 slug）。
- 新 `content.articles.seo_check`、`content.articles.search_performance`；`content.articles.list` 可依 SEO 分數／缺漏篩選。
- 新 `assets.upload_from_url`（伺服器下載外部圖片／文件）。

**品牌頁／官網（brand-page）**
- `profile.update` 可寫 `seoKeywords`、`seoAiMarkdown`；寫入後回讀比對，沒寫進去的列在 `ignoredFields`。
- 新 `brand.overview`（品牌頁、官網、所有課程來源、商品、文章一次看）、`site.preview`、`site.check_readability`（對比度檢查）。
- `site.update`／`site.pages.update` 的巢狀物件改深合併（只更新有傳的欄位），回 `diff`；陣列仍整組取代。
- `site.publish` 會通知前端清快取並回 `cache` 狀態。
- 公開電話／Email 時回 `warnings` 提醒和使用者確認。
