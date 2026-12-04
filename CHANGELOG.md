# HypeLink MCP 技能變更紀錄

每個技能開頭標「版本 YYYY.MM.DD」；版本不同時看這裡，就知道哪些工具改了。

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
