---
name: hypelink-brand-site-design
description: 設計並製作 HypeLink「品牌官網」（/@id/site）的方法手冊 — 先定氛圍三件事（深淺／一個醒目色／材質），再用七段骨架排首頁、從 126 種區塊挑對的、背景三層規則、繁中文案、圖片提示詞、內容頁與頁尾、站內連結與表單、動畫與上線檢查；含「拆解參考網站變成範本」與「把現有網站搬進來」的流程與產業藍圖。當使用者要做／改版官網、要搬家、想要「像某某網站那樣」、要挑範本或排版、或覺得官網不好看時使用。工具參數見 hypelink-brand-page-mcp。
---

# Skill：品牌官網的設計與製作方法

把官網做得「像一套」而不是區塊拼貼。這份是**怎麼想、怎麼排、怎麼驗**的手冊；
每支工具的參數在 `hypelink-brand-page-mcp`（官網那一節：`site.*`）。

> **先確認方案：用 MCP 製作官網（`site.*`）限 Pro 方案以上**（品牌擁有者或建立 token 的帳號任一為 Pro／Max／Enterprise 即可；套範本另需品牌擁有者 Creator 以上）。第一支 `site.get` 若回 `PLAN_REQUIRED`，就停下來告訴使用者需升級 Pro，別繼續規劃整套官網；官網仍可在後台頁面編輯器手動製作。

## 何時使用
- 「幫我做一個官網」「把官網改得專業／好看一點」
- 「我想要像 https://… 那樣的網站」→ 走〈拆解參考網站〉
- 「我是 SaaS／餐廳／設計師／顧問…，官網要怎麼排？」→ 看〈產業藍圖〉
- 「哪個範本適合我？」「這段要用什麼區塊？」

## 分工
| 需求 | 用哪個 |
|---|---|
| 官網的設計方法、版面、區塊選擇（本 skill） | `hypelink-brand-site-design` |
| `site.*`／`assets.*`／`projects.*` 的參數與錯誤碼 | `hypelink-brand-page-mcp` |
| 品牌頁（link-in-bio，`/@id`）的分頁與模組 | `hypelink-rich-brand-page` |

參考檔（需要時再讀）：
- `references/blocks.md` — 126 種區塊：長什麼樣、建議項數、標籤字數（自動產生）
- `references/templates.md` — 207 個範本：產業、深淺、醒目色、用途（自動產生）
- `references/decompose-reference-site.md` — 把參考網站拆成區塊與範本的流程＋完整範例
- `references/blueprints.md` — 產業藍圖、內容頁設計與頁尾的搭配表
- `references/design-language.md` — 40 個參考站歸納的 12 條佈局語言、眉標／按鈕／標題／材質對照表、Menu 八種模式、動態與游標原則、40 站索引
- `references/migrate-existing-site.md` — 把客戶現有網站搬進來：讀原站的工具與備案、Framer 特性、圖片轉存、套範本陷阱、AI 補寫要標註

---

## 第 0 步：先問四件事（不要直接開做）
1. **給誰、做什麼生意**（產業、客群、價位）
2. **要訪客做什麼**：買東西／預約／留名單／申請試用／看作品／加 LINE ── 這決定每頁的主按鈕
3. **深色還淺色、既有品牌色**（沒有就從產業推薦，見〈氛圍三件事〉）
4. **手上有什麼素材**：照片、作品、商品、Logo、客戶評價、數字

問完先用 `site.get` 看現況（有沒有啟用、已有哪些頁），再決定走哪條路。

## 三條路，挑一條
| 路 | 什麼時候 | 怎麼做 |
|---|---|---|
| **A. 套範本再改字**（最快） | 使用者沒有特定參考、要快速上線 | `site.templates.list { category }` 挑 1–2 個 → `site.apply_template { key, dry_run:true }` 給他看會變成哪些頁 → 正式套用 → 逐頁改文案、換圖 |
| **B. 拆解參考網站** | 使用者給了想模仿的網址 | 讀 `references/decompose-reference-site.md`：逐段對到區塊、改寫文案與圖片，結構可微調 |
| **C. 從零拼** | 範本都不對、或只要加一兩頁 | 依下面的方法挑區塊，`site.blocks.catalog { q }` 拿 `blank` 改內容，`site.pages.create／update` 寫入 |
| **D. 搬家** | 客戶要把**自己現有的網站**（Framer／Wix／WordPress…）搬進來 | 讀 `references/migrate-existing-site.md`：先建作品／文章資料再做頁面、用瀏覽器擷取原站（不要用 WebFetch 搬）、圖片轉存 webp、AI 補寫的內容要標出來 |

就算走 C，也先找一個「氛圍最接近的範本」用 `applyTheme` 只拿外觀（主色、字體、背景、Menu、內容頁設計、頁尾），比自己調十個設定一致得多。

---

## 1. 氛圍三件事：先寫下來，再選區塊
| 決定 | 選項 | 會影響 |
|---|---|---|
| **深淺（tone）** | 淺／深／深淺交替 | 每頁 `theme.mode`、`footer.scheme`、區塊 `bg.textLight` |
| **一個醒目色** | 只有一個（SaaS 可主色＋副色兩個），其他全中性 | `theme.primary`（＋`theme.accent` 副色）、按鈕、眉標、強調字 |
| **材質語言** | 玻璃（深色半透明板）／紙（米白、細線、襯線字）／攝影（滿版照片）／場景（全站 3D／粒子背景透出）／產品 UI（白卡陰影、柔和漸層） | 區塊底 `bg` 用哪一種、內容頁設計、頁尾版型 |

加兩個小決定（40 站拆解，見 `references/design-language.md`）：**眉標格式**（`sx.eyebrowStyle: dot|bracket|square|slash|mono`，全站同一種）與**按鈕形狀**（`sx.btnStyle: pill|square|outline|underline`，作品集用 underline、企業用 square、SaaS 用 pill）。標題常用「後半降灰」（`sx.titleTone:"muted-tail"`，標題寫 `前半 | 後半`）。

三者一致就會「像一套」。最常見的失敗：深色 hero 接一段米白紙感、再接一段霓虹玻璃 ── 三種材質混用，看起來像拼貼。

產業起手式：SaaS＝淺＋靛藍／翡翠綠＋產品 UI；餐飲＝淺米＋番茄紅／橄欖綠＋攝影＋紙；設計工作室＝深＋一個燒橙／螢光色＋攝影；顧問／個人＝淺＋海軍藍＋紙；活動＝深＋螢光桃紅＋舞台攝影＋玻璃。

## 2. 首頁節奏：七段骨架（可刪，不要亂序）
| # | 段落 | 要回答 | 常用區塊 |
|---|---|---|---|
| 1 | **Hero**（約一屏） | 你是誰、能幫我什麼、下一步按哪裡 | `immersiveHero`、`wordmarkCardHero`、`imageFillWordmark`、`floatingUiHero`、`workflowHero`、`bentoHero`、`modelHero`、`wordmarkBleed`、`kineticHeadline` |
| 2 | **信任帶**（薄） | 有誰在用／合作過 | `marquee`、`logoGrid`、`integrationTiles`、`tileLinks`、`announcementBar`、`socialProof` |
| 3 | **是什麼／痛點** | 解決什麼問題、有哪些功能或服務 | `expandServiceRows`、`riseCards`、`serviceCategoryCards`、`serviceFinder`、`questionCards`、`splitFeature`、`bento`、`featureTabsPanel`、`tabsShowcase`、`serviceRows`、`featureLedger` |
| 4 | **證據** | 憑什麼相信你 | `cinemaCases`、`projectIndexGrid`、`caseResultCards`、`compareVsTable`、`statBand`、`statsPanel`、`portfolioCards`、`galleryTrack`、`imageCompare`、`compareWall`、`shoppableImage`、`catalogueList` |
| 5 | **人** | 誰在做、客戶怎麼說 | `partnerPortraits`、`team`、`testimonialSwitch`、`reviewCards`、`proof` |
| 6 | **怎麼開始／怎麼買** | 流程、價格、常見疑問 | `steps`、`timeline`、`pricing`、`pricingGuide`、`runMeter`、`faqList`、`spotlightRoadmap`（即將推出） |
| 7 | **收尾** | 現在就行動 | `glowCta`、`ctaBand`、`subscribeBar`、`form` ＋ 全站頁尾 |

**呼吸段**：每兩個資訊密集段之間，插一個少字、滿版的段落（`bigStatement`、`statement`、`wordBand`、`pixelPanel`），節奏感就出來了。
**一頁最多一個「重互動」區塊**（3D、游標效果、拖曳環），兩個以上會互搶注意力，手機也會變慢。

挑區塊時先讀 `references/blocks.md` 的「長什麼樣」，項數照「建議項數」，項目標題不超過「標籤字數」，超過容易換行難看。

## 3. 背景三層：全站背景 → 區塊底 → 內容
- 全站背景用 **3D／粒子場景** 時，區塊底一律透明或半透明玻璃，**不要再鋪照片**，否則場景白做。
- 用 **攝影** 時，照片只放三處：hero、一個中段滿版、收尾。其他段用純色或淡色（`tint`），照片太多會像相簿。
- 照片上的字：overlay 0.2–0.35 保留照片、0.45–0.6 以字為主；白字（`textLight:true`）只在 overlay ≥ 0.3 或深色照片上。
- 亮照片配白字時用「文字所在側」漸層：文字靠左＝`overlayStyle:"left"`，比整片加深好讀又不壓暗照片。直式照片放橫幅用 `focusY`（0＝保留上緣）決定保留哪一段。
- 淺色場景上的區塊用白玻璃 `{ color:"rgba(255,255,255,0.72)" }`，不要用深玻璃。
- 「產品 UI」類區塊（`floatingUiHero` 的漂浮卡、`questionCards`、`spotlightRoadmap` 的卡列）本身就是白卡，放在白底或淡色底上最好看。

## 4. 文案：繁中改寫，不是翻譯
- **標題兩行**：第一行主張、第二行收尾（`headline2` 或換行）。「交接的工作，／自己跑完。」勝過一行長句。
- **數字要具體**：「91 件施工紀錄」「平均 6 小時」，不要「多年經驗」「大幅提升」。
- **英文眉標可以留**（"From plan to payroll."、"(02) — Catalogue"），編輯感來源；中英雙眉標（`eyebrow`＋`eyebrowEn`）適合 SaaS／品牌敘事。
- **一個站一種口氣**：工匠＝短句事實；生活風格＝詩意換行；SaaS＝問句痛點＋具體成果。
- 痛點用**問句**（「這週的班，誰又跟誰撞了？」），比「排班衝突偵測」更讓人有感。
- 按鈕用動詞＋結果：「免費試用 14 天」「預約丈量」「看作品」，不要「了解更多」。

## 5. 圖片：同一種攝影語言
- 先用使用者自己的照片；沒有就請他用會生圖的 AI 或圖庫（Unsplash／Pexels）取得，拿到公開網址後 `assets.upload { url }` 存進品牌空間再用。
- 生圖提示詞五要素：**主體＋材質＋光線＋色調＋構圖**；hero 圖要寫「留白給標題」（例：large calm negative space on the left）；結尾加 `no text, no logos, no watermarks`。
- 全站同一種攝影語言（同色溫、同光線、同後製），例如「全部 warm greige backdrop, soft side light」。
- 比例跟著區塊：hero 16:9／21:9、卡片 4:3、人像 4:5／3:4、頭像 1:1、產品截圖 16:10。
- 放在光暈或彩色底上的**人物去背圖**要真的透明（PNG／WebP alpha）；生圖的「白底」常是 #F3F5F5 之類的淺灰，直接放會出現方框。
- 圖片不能留空 URL ── 公開頁會出現「加入圖片」佔位。

## 6. 內容頁與頁尾：跟材質一致
內容頁（作品專案、商店、專欄、最新消息、課程、服務項目）由 `site.update { theme:{ contentDesign } }` 決定長相；頁尾由 `footer.layout` 決定。搭配表見 `references/blueprints.md`。原則：
- 作品集用 `list: editorial` 或 `masonry`（作品要大），文字類用 `rows`，產品／SaaS 用 `card: lift`＋`radius: xl`＋`header: band`。
- **首尾呼應**：深色滿版 hero 配 `mega`／`photo` 頁尾；淺色紙感配 `minimal`／`stacked`；SaaS 配 `minimal`／`newsletter`／`panel`。

## 6.5 頁面種類怎麼配：內容頁、小工具頁、子頁面

- **內容頁**（`kind:"content"`）撈系統資料，不用自己拼區塊：作品專案、商店、專欄、最新消息、課程、3D 展、服務項目、**活動**（`content.source:"events"`，公開中＋已結束的活動牆，卡片連到活動頁；活動多的品牌把它放進 Menu，首頁再用 `hlContent` 區塊只露 3 張）。內容頁的頁首帶、卡片、列表排法跟著全站 `theme.contentDesign`，單頁可用 `content.style` 固定一種。
- **小工具頁**（`kind:"widget"`）是 HypeLink 管理員做好的現成工具（試算器、表單、特殊互動版面），品牌在後台「頁面設計 › 新增頁面／新增子頁面 › 小工具」挑；MCP 建不了它，但可以 **用 `site.pages.get` 讀到完整原始碼，再用 `site.pages.update { widgetCss }` 寫覆蓋 CSS** 讓它跟官網材質一致——改色用 `var(--site-accent)`、圓角對齊 `theme.contentDesign.radius`、字體跟 `--site-font`，不要整份重寫。
- **只有詳細頁、沒有列表頁**：作品／文章的列表想自己用 `hlContent` 排在首頁或別頁（而不是系統內容頁），但詳細頁仍要官網導覽與頁尾——建一個 `kind:"content"` 頁（source projects／articles）設 `content.detailOnly:true`、`showInMenu:false`，`backSlug` 填「返回」要回的頁（例首頁或 `works`）；再把 `hlContent` 區塊的 `detailBase` 設成這一頁的 slug，卡片就會連到 `/site/<detailBase>/<作品 slug>`。列表頁本身 `/site/<slug>` 會回「找不到頁面」，屬正常。
- **子頁面**：官網 Menu 只有一層下拉。把「相關但不值得佔 Menu 一格」的頁面（活動攻略、計算機、FAQ、小工具）用 `parentId` 掛到主題頁底下；內容頁也可以用 `categoriesInMenu` 讓分類自動變子目錄。原則：Menu 一排 5–7 個主項，其餘收進下拉。

## 7. 讓訪客「做事」：連結、表單、會員
- **站內連結**：區塊按鈕的網址寫 `/site/<頁面 slug>`（例：`/site/apply`、`/site/pricing`），會自動換成官網實際網址（自訂網域也正確），同分頁開啟。外部網址會開新分頁。**站台層（頁尾 links／columns、Menu 的 buttons／cta／topBar／dock.links）同一條規則**，不要再填 `/@id/site/…` 或絕對網址。
- **頁內錨點**：任何區塊加 `anchor:"pricing"`（英數與連字號）就成為 DOM id，連結寫 `#pricing`（Menu 按鈕、頁尾、其他區塊的 `ctaUrl` 都可）會平滑捲到那一段。單頁式官網（長首頁＋Menu 按鈕跳段）就靠這個，不必拆頁。
- **表單區塊** `form`：官網上可直接送出（姓名、公司、Email／電話至少一項、需求說明），進後台「服務報價 › 詢價」收件匣、寄站內通知＋Email、自動建立 CRM 潛在客戶。`title` 會附在留言前面，讓品牌分得出是哪個表單（例：「申請試用」「預約丈量」）。品牌在服務報價設定關閉「接受詢價」時表單會被拒。
  - **表單直接建會員** `form.createMember { enabled:true, mode: "invite"|"direct", tierKey? }`：送出的人除了進 CRM 名單，還會轉成品牌會員——`invite`＝寄「完成註冊」連結讓對方自己加入（已有 HypeLink 帳號的寄登入連結）；`direct`＝填表 Email 已是 HypeLink 帳號就直接加入品牌會員，否則退回寄邀請信。`tierKey`＝加入後授予的會員等級 key（`crm.tiers`；空＝品牌最低等級）。會員招募頁、課程報名頁用；`direct` 要使用者明確同意。
- **詢價單**：有作品專案或服務項目內容頁時，Menu 右上自動出現「詢價」；不想佔 Menu 位置可 `menu.actions.inquiry:false`（訪客詢價單有項目時仍會出現）。
- **Menu 右側按鈕**：主要行動做成 `menu.buttons`（最多 4 個，例「預約諮詢」實心＋「官方 LINE」外框），不必為了一顆按鈕新增頁面；最多一顆實心，其餘外框／文字。登入鈕在精簡風格的站用 `menu.actions.account:"icon"`，純形象站用 `"hidden"` 或直接關 `memberPageEnabled`。
- **數據與報表**：要展示成果、進度、據點、流向時用 `dataViz` 區塊（品牌頁同款 11 種圖表／表格／數字卡／地圖／3D），一頁最多 2–3 個、每個配一句標題說明重點；資料常更新的接公開 Google Sheet（保持同步）。
- **會員**：`site.update { memberPageEnabled }`（預設開）＝右上角登入／帳號選單＋官網內會員中心 `/site/member`；不做會員的品牌（純形象、B2B）可關掉。
- **電話**：B2B 或電腦訪客多的站用 `contact.phoneLinkMode: "mobileOnly"`，電腦上不會跳 FaceTime。

## 7.5 進階樣式 `sx`：最後一哩的微調
任何區塊都能帶 `sx`，用來做出參考站的細節，而不必新開區塊：
- **出血圓角卡**（深色段落浮在淺色頁上）：`sx: { inset: 8, radius: 28 }` 配深色 `bg`。
- **只圓上緣的面板**（深色作品區蓋在淺段上）：`sx: { radius: 32, radiusMode: "top" }`。
- **藍圖格線／底片顆粒**：`sx: { texture: "grid" | "grain", textureOpacity: 0.07–0.12 }`。
- **細框線**：`sx: { borderWidth: 1, borderColor: "rgba(255,255,255,0.12)" }`。
- **單段換醒目色**：`sx: { accent: "#E5241B" }`（只影響這個區塊）。
- **錯位、傾斜**：`translateX/Y`、`rotate`（±15°）——少量使用，一頁一兩處就好。
- **背景光效**：`backdrop: curtain`（直條光幕，AI／SaaS 深色站）、`aurora`、`spotlight`（裝置截圖下方的光暈）、`mesh`。
- **直條紋玻璃／點陣**：`texture: flute | dots`（SaaS hero 背景）。
- **藍圖導軌**：`guides: frame`（新創站的虛線導軌與段落交界）。
- **巨字被下一段壓住**：下一段 `overlapTop: -80`，巨字段 `edgeFade: bottom`。
- **漸層大數字**：`gradFrom`／`gradTo`。
- **整段放大縮小**：`zoom`（字與元件一起）；字距 `letterSpacing`、行高 `lineHeight`、全大寫 `textTransform`。
- **動態**（公開頁才動，訪客「減少動態」時自動關閉）：
  - `delay`（0–2 秒）：讓並排的兩段錯開進場。
  - `scrollFx: parallax | zoom | fade | tilt | recede`＋`scrollFxAmount`（0.2–2）：捲動連動。宣言段用 `fade`、作品大圖用 `zoom`、下一段要蓋上來的段落用 `recede`。
  - `imgHover: zoom | gray | lift`：區塊內所有圖片的滑過效果；攝影／藝廊用 `gray`（黑白轉彩色），商品格用 `zoom`。
  - `loop: float | breathe | sway`：圖片循環動態，只給去背物件或裝飾圖，一頁最多一處。
- 進場種類（`section.entrance` 或 `theme.animation.defaultEntrance`）另有 `clip-up`／`clip-left`（布幕揭開，海報感、藝術祭）、`rise`（長距離緩升，高端）、`tilt`（3D 立起）、`drop`。
- **造型邊緣**（2026-10-21）：`edgeTop`／`edgeBottom: wave | waves | scallop | arch | curve | tilt`＋`edgeSize`（12–160px，預設 56）。凹下去的地方露出**頁面底色**；相鄰區塊底色不同時加 `edgeOverlap: true`（疊進相鄰區塊、露出它的底色，相鄰區塊內距要大於邊緣高度）；`edgeFlip` 左右鏡像。甜點／花藝常用：hero 下緣 `wave`、內頁標頭下緣 `scallop`（一排半圓）。內距會自動多留邊緣高度，內容不會被切到。和 `edgeFade` 二選一（有造型邊緣時 edgeFade 不作用）。
- **圖片形狀**：`imgShape: circle | oval | arch | blob1 | blob2 | blob3`（區塊內**所有** `img` 都套用，挑主圖區塊用：splitFeature、image、imageTextOverlap）；圓／橢圓／拱門可加細框線 `imgRing:"#C9A27E"`＋`imgRingWidth`（1–4）。
- **標題裝飾**：`headingDeco: leaf`（h2 兩側葉飾）／`squiggle`（下方波浪線）／`line`（下方短線）／`sparkle`（兩側星芒），顏色＝醒目色；自訂兩側圖用 `headingDecoUrl`（https 的 SVG／PNG）。
- **手工紙質感**：`texture: "paper"`（multiply，搭淺色底；`textureOpacity` 0.2–0.35）。
- **上下兩色底**：`splitColor`＋`splitAt`（10–90%）＋`splitFrom: top|bottom`——例：上半紙紋、下半粉色，中間壓一張大圖輪播。
- **文字（2026-10-29）**：`eyebrowStyle`（眉標符號＋等寬字）、`titleTone: muted-tail|accent-word`（雙色標題）、`titleFx: rise|words|blur|scramble|typewriter|shiny|chars|blur-words|shuffle|gradient-flow|glitch|fuzzy|scroll-reveal|scroll-float|stroke|proximity`（標題效果；後十種是 2026-12-06 加的 React Bits 系列：逐字升起／逐詞模糊／洗牌翻字／漸層流動／故障／毛邊／捲動顯影／捲動浮起／描邊填色／游標靠近放大；減少動態／暫停動態／AAA 時直接顯示）、`displayFont`（本段標題字體）、`cursorLabel`（滑過本段時跟隨游標的字，需 `effects.cursor:"follow"`）。
- **卡片與互動**：`hoverFx: lift|zoom|glare|tilt|spotlight|glow-border|dim-others|star-border|electric|border-glow|magnet|pixels`（區塊內卡片／圖片連結；後五種＝邊框流光／電流邊框／邊框光暈跟隨游標／磁吸／像素閃過）、`imgReveal: halftone|pixel`（圖片進場的網點／馬賽克揭露）、`clickSpark: true`（區塊內點擊火花）、`edgeBlur: top|bottom|y`（邊緣漸進模糊）、`texture: "noise"`（會跳動的底片雜訊）、`btnStyle`、`cardShadow`／`cardRadius`／`cardBorder`＋`cardBorderColor`、`gap`（欄間距）、`padY`（上下內距一次設）。
- 真的不夠再用 `customCss`（只作用在該區塊，`&` 代表區塊本身）。
- 列舉值以 `site.blocks.catalog` 的 `enums.page["section.sx.*"]` 為準（`section.sx.edgeTop`／`imgShape`／`headingDeco`／`texture`）。
原則：`sx` 是微調，不是重做版面；同一頁的圓角、陰影、質感要一致。

## 7.6 Menu 與第一段的關係
首段是滿版主視覺（immersiveHero／projectPlateHero／deviceHero…）或有背景圖時，`theme.menu.overlay: true` 讓 Menu 透明疊在上面（不在 hero 上方留白），捲動後才補回背景；孤島形式（`island`）預設就是疊加。其他選項：
- `overlayText: "light" | "dark"`：透明時的文字色，深色首屏用 light。
- `navAlign: "center"`：連結置中（建築、攝影、精品）。
- `height: "compact" | "tall"`：攝影／藝術祭用 compact，高端住宅用 tall。
- `hideOnScroll: true`：往下捲收起、往上捲出現，長篇作品頁更沉浸。

## 7.7 進站載入畫面與切頁過場
- 頁面 `theme.intro.style`：`curtain`／`counter`／`wordmark`／`split`（上下對開）／`stairs`（階梯升起）／`iris`（圓形收合）／`type`（打字機，`text` 填標語）／`logo`（字首圓標脈動）。通常只放首頁。
- 站內切頁 `theme.animation`（站台層級）：`fade`／`slide`／`zoom`／`blur`（模糊聚焦）／`wipe`（醒目色幕上掀）／`columns`（直欄收合）／`slate`（顯示目的頁標題的字卡）。
- 搭配建議見 document/site-template-design-guideline.md §10.8；一個站各選一種，別每頁不同。
- 頁面 intro 另有 `lift`（巨大品牌字逐字升起、整片帶弧上掀）；整站版本＝`site.update { theme:{ motion:{ enter:"wordmark", wordmarkText, wordmarkBg } } }`（整個官網每次造訪只播一次，比逐頁 intro 更適合工作室／作品集）。

## 7.8 工作室感的互動細節（bkhole／beardbt 那種）
- **全螢幕覆蓋選單**：`menu { alwaysMobile:true, burgerStyle:"lines" }`＋`mobileMenu { preset:"stage", footerNote:"hello@…", footerNoteRight:"© 2026 …" }`——桌機也只留兩線漢堡，打開白幕落下、巨大置中連結＋右上編號、滑過翻字。
- **選單再多一點個性（2026-12-06）**：漢堡鈕切換動畫 `menu.burgerAnim`（工作室／作品集配 `spin`、`collapse`、`text`；事務所、電商用安靜的 `three`、`cross`；`arrow` 適合抽屜式選單）。版型挑法——作品集、攝影：`magazine`（每頁配一張代表圖 `images`）；頁面多、想讓人一眼看完：`bento` 或 `mega`；以手機訪客為主：`sheet`（＋`pageMotion:"scale"`）；極簡品牌：`lobby`（`showContact`、`showSocials` 補上資訊列）；活動、快閃、票券感：`ticket`；頁面 5–8 個而且想要記憶點：`radial`。開啟動畫與版型的搭配：`circle`（從漢堡鈕擴散）配 lobby／radial，`diagonal`／`curtain-v` 配 magazine／mega，`sheet` 配 sheet，`flip` 配 ticket，`stairs`／`rows` 只在全螢幕版型有效；項目進場 `staggerStyle` 大字用 `mask` 或 `chars`、卡片用 `rise`。一個站只選一組，別每種都開。想要完全自己排（導覽旁邊放形象圖、營業時間、預約按鈕）就用 `mobileMenu.content { mode:"custom", sections }`，以 `menuLinks` 區塊為主再加兩三個區塊；選單要快，內容不要超過一屏半。
- **桌機連結**：`menu { linkHover:"roll", linkNumbers:true }`（文字上下翻＋右上 01／02）。
- **跟隨游標**：`effects { cursor:"follow", followLabel:"View" }`；觸控裝置自動不顯示。只配作品型網站，電商／事務所別用。
- **底部漸進模糊**：`effects { bottomBlur:true }`，長頁捲動時內容沉進霧裡；到頁底自動淡出。
- **頁尾**：`footer.layout:"monolith"`（超大底線信箱＋右半巨型品牌字＋黑色版權列，`headline` 是信箱上方小字）／`"hatch"`（斜紋面板＋`footer.imageUrl` 橫幅、編號導覽、`giantWord` 跑馬）。品牌 email 要先填在 contact，信箱才會出現。
- **區塊**：`objectHero { scene:"smoke", sceneColor }` WebGL 煙霧（滑鼠拖出煙流）；黑底 3D 渲染圖用 `objectBlend:"screen"` 免去背。`windowWorks { source:"projects", category, limit, filterChips:true }` 直接讀作品專案＋分類篩選籤。
- 這些一個站挑 2–3 個就好；全開會吵，也拖慢手機。

## 7.9 柔和手作（甜點、烘焙、花藝、手作品牌）
範本 `hl-sucre`（Sucré 糖霜甜點）是完整示範：粉膚色＋金棕、柔邊造型。拆解自法式甜點店官網，區塊都是通用的：
- **`spotlightCarousel`**（商品聚焦 Hero）：左標語＋細框膠囊鈕（`buttonStyle: outline|solid`），右側有機形色塊（`blobColor`）上輪播商品，`slides[{ imageUrl, watermark, caption, url }]`，`watermark` 是商品後方的白色襯線大字（換行分行，例 `Berry\nGarden tart`）。**沒有去背 PNG 時開 `knockoutWhite:true`**：白底／淺灰底商品照會自動去白融進色塊。`ornament`（光圈＋星芒，預設開）、`autoplay`／`interval`。配 `sx.edgeBottom:"wave"`。
- **`ornamentHeader`**（內頁標頭）：`word`（英文大字 About／Dessert）＋`subtitle`（中文）＋`icon: leaf|sparkle|none`＋右側 `imageUrl`（`imageShape: blob|circle|arch`）。配 `sx: { edgeBottom:"scallop", edgeSize:34 }`。
- **`photoSlider`**（單張圓角輪播）：`images[{ url, caption }]`、`ratio: wide|cinema|classic`、`radius`，圓形箭頭壓在下緣中央；店內環境、場地照。
- **`badgeCards`**（圓形徽章卡）：`items[{ label:"service", title, imageUrl（線稿插圖）, text }]`、`ringStyle: linen|line|dashed`、`ringColor`；五個會排成 3＋2 置中。
- **`storeLocator`**（門市據點）：`stores[{ name, address, hours, phone, mapQuery, lineUrl, instagramUrl, facebookUrl }]`、`layout: stack|tabs`、`cardColor`、`decoImageUrl`（卡片右上角插圖）。每間店一張卡：左 Google 地圖、右店名膠囊與資訊、社群圓鈕。
- **`hlContent` 圖形卡片**：`style.imageShape: circle|oval|arch`＋`imageRing`（金色細框）、`textAlign:"center"`、`titleFont:"serif"`、`titleAccent:true`、`columns: 2|3|4`；區塊加 `eyebrow`（例 EVENT），置中時標題列也置中。
- **左側分類欄**：`hlContent { filterTabs:true, filterLayout:"sidebar", sidebarImageUrl }`——桌機左側直排分類（頂端小插圖、分類間短線、目前分類醒目色），手機自動改成上方橫排。商品／甜點／作品型錄用。
- **浮動快捷按鈕（小工具）**：`site.update { theme:{ floatingActions:{ enabled:true, items:[{ kind:"facebook", url }, { kind:"instagram", url }, { kind:"line", url }], position:"right", style:"outline" } } }`——全站右下（或左下）固定的社群／聯絡圓鈕，自動疊在「回到頂端」上方；`kind` 還有 threads／youtube／tiktok／whatsapp／phone（填號碼）／email（填信箱）／map／custom（＋`iconUrl`）；`collapsed:true` 收成一顆、`mobile:false` 手機不顯示、`hideOn:[slug]`。後台在「品牌官網 › 小工具」。
- **頁尾地圖與版權**：`footer { layout:"contact", mapQuery:"地址或店名", copyright:"Copyright © {year} 品牌. All rights reserved." }`（地圖只在 contact 版型右欄；`{year}` 自動換今年）。
- 頁尾底色要夠深（白字在淺棕底上會看不到），`bgColor` 用 `#7A5A43` 這類深棕。

## 7.10 工作室檔案（品牌設計／創意工作室、建築、攝影工作室）
範本 `hl-lowtide`（Lowtide 退潮設計室）是完整示範：淺灰底＋白卡、等寬小字、無陰影，Menu 在左下角。拆解自台北品牌設計工作室官網（流程見 `references/decompose-reference-site.md` 最後一個範例）：
- **`menu.layout:"dock"`**：桌機左下角白卡堆——`dock.intro`（第一行粗體、其餘灰字）、品牌列（＋／−收合）、橫排導覽、`dock.timezone`（IANA，例 Asia/Taipei）＋`dock.city` 的在地時間與 `dock.links` 社群。捲動 160px 後只剩品牌列，滑過展開；手機（<768px）自動用一般頂欄。
- **`captionReel`**：滿版橫向圖軌，`items[{ imageUrl, videoUrl, width:"normal"(3:4)|"wide"(4:3), title, text, url }]`、`height`（vh，40–90）、`autoplay`、`speed`（px/秒）；滑過暫停，AAA／減少動態改可手動橫捲。當首屏用時 `padTop:0`。
- **`newsMasonry`**：`title`、`linkText`／`linkUrl`（右上等寬小連結）、`items[{ variant:"tall"|"side"|"text", imageUrl, title, text, date, ctaText, url }]`、`columns:2|3`。三種卡型交錯才有瀑布流感。
- **`tagProjectGrid`**：`items[{ imageUrl, videoUrl, title, subtitle, tags[], url }]`、`ratio: wide(3:2)|cinema|square`、`columns`；`source:"projects"`＋`limit` 直接讀作品專案（分類變膠囊、年份變副標）。
- **`fragmentStream`**：`items[{ imageUrl, title, date, year }]` 一張一屏、靠右／置中／靠左輪流；`scrubber`（右上年份＋點點捲軸，預設開）。
- **`strategyLoop`**：`stages[]`（上緣黑色膠囊，最多 4）、`nodes[{ label, title, text }]`（3–7 個）、`interval` 秒（0＝不自動）。手機改成膠囊清單。
- **`studioDossier`**：`images[{ url, caption }]`（左欄固定輪播）、`intro`、`sectionNav`、`panels[{ id, kind, title, … }]`：`people`→`groups[{ label, people[{ name, role, note }] }]`；`list`→`items[]`；`columns`→`groups[{ label, items[] }]`；`jobs`→`jobs[{ title, text, date, ctaText, url }]`；`contact`→`cells[{ label, text, linkText, url }]`。
- 顏色：白卡讀 `--dossier-card`、膠囊讀 `--dossier-chip`（深色站用 `sx.customCss:"&{--dossier-card:#1c1c1c;--dossier-chip:#2a2a2a}"`）。
- 全站同一個淺灰底（全站 background、每段 `bg.color`、`footer.bgColor`），頁面 `layout.containerWidth:"full"`。

## 7.11 大字留白工作室（作品集、設計／影像工作室、藝術家）
40 站裡最多的一型：純黑或純白、零圓角、無陰影、標題 100px 以上、段間 200px。做法：
- 全站：`theme.fontFamily` 用 Inter／Space Grotesk／Switzer 類；`containerWidth:"wide"|"full"`；頁底純色（深色用帶色相近黑）。
- Menu：§3 模式擇一——透明頂欄＋`shrinkOnScroll`、`alwaysMobile`＋`burgerPos:"bottom"`＋`mobileMenu.preset:"stage"`、或 `preset:"drawer"`；`linkHover:"flip"`；想要角落資訊加 `clock`／`status`。
- Hero：`giantWordmarkHero`（字標撐滿，`fill:"outline"` 更輕）或 `cornerInfoHero`（四角資訊）。
- 作品：`pinnedCaseScreens`（一案一屏）／`tagProjectGrid`／`ledgerRows`（細線列表＋`hoverImage`）／`projectIndexGrid`。
- 關於：`studioDossier`／`profileRail`／`awardsTable`。
- 每段 `sx { eyebrowStyle:"mono", btnStyle:"underline", cardRadius:0, cardShadow:"none", gap:8, padY:160 }`；標題 `titleTone:"muted-tail"`、進場 `titleFx:"rise"`。
- 動態只挑兩個：例如 `iconPillMarquee`＋`motion.progressRail`。

## 7.12 SaaS 暗色產品站（AI 工具、軟體）
verrity／nexra／sanjaya 一型：暖黑或紫黑底、米白字、16–24px 圓角、毛玻璃卡、一個低飽和醒目色。
- 全站背景一張攝影或 `bg.rich` 動態背景透出；Menu `glass:true, island:true` 或 `shrinkOnScroll`。
- Hero 置中＋下方產品圖（`floatingUiHero`／`deviceHero`），四角可放 `cornerInfoHero` 式資訊。
- 功能：`uiFeatureCarousel`（上截圖下說明）、`featureTabsPanel`、`statPills`（數據膠囊）／`photoStat`、`logoGrid { statCell }`。
- 卡片一律 `sx { cardRadius:20, cardBorder:1, cardBorderColor:"rgba(255,255,255,.08)", hoverFx:"glow-border" }`；眉標 `eyebrowStyle:"dot"`；按鈕 `pill`。

## 7.13 區塊選用補充（2026-11 新增欄位與新區塊）
欄位型別與列舉以 `site.blocks.catalog` 的 `fields` 為準；寫入前 `dry_run` 看 `invalidFields`／`ignoredFields`。
- **方案比較矩陣 `tierMatrix`**：`plans[{ name, price?, period?, desc?, ctaText?, ctaUrl?, highlight?, badge? }]`（2–4 個方案當欄；`highlight` 整欄淡主色底＋`badge` 標籤）＋`features[{ label, values[] }]`（每列一個權益，`values` 依方案順序填 `true|false|"文字"`：true 畫 ✓、false／空字串畫 —、文字原樣顯示）；`note` 表下小字。功能多（≥8 列）或要「同一功能各方案限制不同」時用它；只有三張價格卡、功能列短的用 `pricing`。
- **軌道環繞圖 `orbitSystem` 2.0**（產業星系／生態圖）：`center`（中央文字）＋`centerImageUrl`（有圖時圖在上、文字變小字在下）、`items[{ label, imageUrl?, ring?: "1"|"2"|"3", count?, children?: [{ label, count? }], clients?: [作品 slug] }]`——`count` 顯示客戶數（沒填＝children 加總，再沒有＝clients 數）、`children` 細分領域、`clients` 填作品專案 slug，點節點開側欄列出；`clientBase` 是側欄客戶連去的官網頁 slug（`/site/<clientBase>/<slug>`，預設 `projects`）；`speed` 內圈一圈秒數 20–120。用在「我們服務過哪些產業」「生態系」；一頁只放一個（有互動與動畫）。
- **對開欄 `splitFeature` 輪播**：`items[].images[]` 多張時該側自動輪播（單張照舊）；區塊層 `moreText`＋`moreUrl` 在最後補一顆「看全部」。產品線或服務各有多張照片時用，不必每項再拆區塊。
- **大字卡片環 `ringCarousel`**：`images[{ url, title?, link?, alt? }]`——**`url` 是圖片、連結欄叫 `link`**（填成 `url` 會被當圖片、`link` 進 ignoredFields）；`title` 顯示在卡片上、`alt` 替代文字。
- **圖片跑馬 `imageMarqueeRows`**：`images[]` 可以是純網址字串或 `{ url, caption?, alt? }`；**`masonryLightbox`** 的 caption 滑過才顯示（手機點開燈箱可見），所以圖說寫短句。
- **巨型字標 `giantWordmarkHero`**：`logoUrl` 搭配 `word` 內的 `{logo}` 佔位（例 `"{logo} STUDIO"`），Logo 會以字高內嵌在字標裡、baseline 對齊；`word` 沒寫 `{logo}` 時 Logo 放在字標前面。深色背景只有深色 Logo：區塊設 `logoTint:"light"`（或 `auto` 依 `bg.textLight`、`#hex` 品牌色），或整站 `site.update` 的 `logoLightUrl` 放白色版（深底自動換圖、保留原配色）。voidHero／ledgerRows／quoteScaleSlider 的 logo 同樣吃 `logoTint`。
- **主色底收尾 `ctaBand`**：`bg.color` 直接用品牌主色即可——主按鈕與底色對比不足時自動改白底主色字（≥ 4.5:1），不必再換淺灰底避開。
- **全螢幕選單**：半透明淺色面板（例 `mobileMenu.backgroundColor:"rgba(255,255,255,0.92)"`）打開時頂欄 LOGO／✕ 會自動變深色；選單只想放頁面連結就設 `mobileMenu.showButtons:false`、`showAccount:false`。
- **左右面板選單**（品牌感強的事務所、工作室）：`mobileMenu { layout:"split", columns:2, brand:{ slogan:"加減乘，\n都為人。", showSocials:true }, eyebrow:"index", closeStyle:"thin-x", panelGutterColor:"#EDEDE8" }`——左卡放 LOGO＋標語＋社群，右卡兩欄導覽，主項目上方自動「01 — ABOUT」小標；要自訂小標用 `eyebrow:"custom"`＋各頁 `menuEyebrow`。
- **桌機只蓋右側 3/4**：`mobileMenu { menuWidth:{ d:"75%" }, menuAlign:"right", uncoveredStyle:"dim" }`，左側露出暗化的原頁面、點了就關；平板與手機自動全螢幕。手機想要更緊湊用分裝置值，例 `itemGap:{ d:14, m:6 }`、`fontSize:{ d:40, m:28 }`、`panelInset:{ d:24, m:8 }`。
- **頁尾 contact 版型去重複**：`footer.showHoursColumn:false`＋`footer.contactFields`（不放 `line` 就不露出 LINE），有 `footer.columns` 時照自訂連結欄排。
- **地圖據點 `mapCard`**：`useSiteContact:true` 直接帶入 `site.update { contact }` 的地址／電話／傳真／Email／LINE／營業時間（一處維護）；要個別覆寫再填 `fax`／`email`／`lineId` 等欄位。
- **音樂／Podcast `trackListPlayer`**：`embed { provider: spotify|apple|youtube, url }` 貼一般分享網址（Spotify playlist／album／track、Apple Music、YouTube 播放清單或影片）就改成 iframe 播放器、不自動播放；沒有 embed 時用內建波形播放器播 `tracks[{ title, artist?, audioUrl（mp3 直連）, coverUrl?, duration?, peaks? }]`。有 embed 時 `tracks[].url` 變成「點曲目開新分頁」的連結（例該首歌的 Spotify 頁）；`links[]` 每行「平台名｜網址」做外部平台按鈕。
- **圖文重疊 `imageTextOverlap`**：`panelColor`／`panelTextColor` 指定文字板底色與字色（預設跟主色），深色照片上用淺板、淺色照片用深板。
- **比較表格 `table`**：`highlightIcon: "check"|"none"`——`check` 只把 ✓／v／true／yes／空字串畫成綠勾，其餘文字原樣顯示；`none` 全部顯示原文。
- **方案卡 `pricing` 權益比較＋訂閱**（2026-11-06）：`matrix { rows:[權益…], values:[[方案1 各列…],[方案2…]] }`（`values[方案][列]`，true→✓、false→—、字串如 `"每月 5 張"` 原樣）——有填就取代 `features`、三張卡逐列對齊、手機多一個「方案卡／比較表」切換；**三張價格卡＋6 列以內的權益用它，不必再另放 `table`／`tierMatrix`**。`plans[].ctaType:"subscribe"` 讓該卡底部變成 Email 輸入框（訂閱品牌電子報並進 CRM，標籤依電子報設定、預設「L1 訂閱者」；`placeholder`／`successText`／`ctaText` 選填），適合「L1 免費訂閱」那張卡。
- **地圖 `mapCard` 按鈕**：`showMapButton:false` 隱藏「在 Google 地圖開啟」（內嵌地圖照常）。
- **音樂播放清單 `musicPlaylist`**（新區塊）：`items[{ url, title?, subtitle?, imageUrl? }]` 每項貼 Spotify／Apple Music 分享連結（曲目／專輯／歌單／Podcast），前台變官方播放器；`layout: list|grid|featured`、`size: standard|compact`。多首／多位客戶的音樂用它；單一專輯＋自家音檔波形用 `trackListPlayer`。可連動作品專案（`url←fields.spotifyUrl|fields.appleMusicUrl`，`subtitle←fields.role`）。
- **訂閱膠囊 `subscribeBar`**：`successText`／`pendingText` 自訂訂閱成功／待 Email 確認的訊息（同頁尾 newsletter）。
- **內容元件 `hlContent`**：`detailBase:"<slug>"` 讓卡片連到 `/site/<slug>/<項目 slug>`（搭配 `content.detailOnly` 頁，見 §6.5）。
- **展開服務列 `expandServiceRows`**：項目沒有 `imageUrl` 時文字自動撐全寬，不會留空欄。**段落索引列 `sectionIndexBar`** 的 `right` 預設空（要年份才填 `©2026`）。
- **開業路線圖 `entityRouteMap`**：幾何已修正，可以直接用原生區塊（不必再用 code 區塊自畫）。
- **自訂程式 `code`**：script 在公開頁掛載時執行一次、切頁卸載時清除——第三方 widget 初始化放這裡沒問題；但**編輯器畫布不執行 script**，驗證要看公開預覽。不要依賴全域變數跨區塊共用。
- **背景固定 `bg.fixed:true`**：桌機 `background-attachment: fixed` 視差（手機關閉）；跟 `sx.scrollFx:"parallax"` 擇一，不要疊加。

## 7.14 會變動的內容用「連動資料」，不要手抄

客戶牆、作品輪播、精選專案、團隊、產業星系這類「之後還會增減」的內容，先放進資料模組（作品專案＋分類＋自訂欄位），區塊用 `source` 連動（欄位見 `hypelink-brand-page-mcp` 的〈區塊資料連動〉）。判斷：同一批資料會出現在兩個以上區塊、或品牌會自己新增 → 一律連動；一次性的文案卡片 → 手動 items。身份／產業這類小字放 `customFields`（如 `role`、`industry`），封面以外的多張照片放 `gallery`，首頁精選用 `featured` 篩，不要另開分類。詳細頁網址交給 `@detailUrl`，不要手寫 `/site/...` 連結。

## 7.15 詳細頁範本：作品／文章／商品的單篇版面（2026.12.05）
作品專案、專欄文章、商品的詳細頁預設是固定版面；要跟官網一致時，用**詳細頁範本**排一次、所有資料自動套用（概念同 WordPress／Elementor 的單篇範本）。
- `site.detail_templates.get { kind }` 先看 `reference.slots`（可放的動態區）與 `reference.fields`（可帶的文字欄位）。
- 起手 `site.detail_templates.update { kind, starter:true, dry_run:true }` → 確認後正式寫入，再 `site.detail_templates.get` 取 sections 改。
- 在插槽之間穿插一般區塊：標題大字（`<h1>{item.title}</h1>`）、圖片區塊網址填 `{item.cover}`、CTA 區塊、品牌標語。插槽本身（`{item:content}`、`{item:buybox}`…）由系統渲染，維持付費牆、會員鎖、購買流程，**不要把內文或價格手抄進區塊**。
- 公開頁（`/@id/projects/<slug>`、`/@id/articles/<uuid>`、`/@id/mall/<slug>`）預設沿用官網範本；公開頁要維持原本樣子或另一套版面，設 `publicSameAsSite:false`，再 `target:"public"`（`enabled:false`＝公開頁用原本版面）。
- 只改單一頁的細節用 `site.pages.update { slug, pageCss }`（這一頁的 CSS），不要為了一頁去動全站 theme。

## 8. 動畫與效能
- 進站動畫 `theme.intro.style`（counter／curtain／wordmark）一個站選一種，文字用品牌名；不需要就 none。
- 發佈前跑 `site.check_readability`：深色模式頁面裡的淺色底區塊、或淺色底勾了 `bg.textLight`，會變白底白字；有背景圖的區塊回 unknown，要截圖確認。
- 發佈前再跑 `site.versions.diff`（預設比對已發佈版與草稿），把這次會改到的頁與區塊唸給使用者確認；只改壞一頁時用 `site.versions.restore { versionUuid, pageSlug }` 單頁還原。
- 改文案不要整頁 sections 重送：`site.pages.outline` 定位區塊 → `site.sections.patch` 只改那個欄位。換品牌符號或統一用字用 `site.search`／`site.replace_text`（先 dry_run）。
- 做不到的需求先講清楚：有聲音的自動播放（瀏覽器禁止，影片只能靜音自動播）、由程式控制 Spotify／YouTube 嵌入播放（官方 iframe 不開放）。
- 區塊進場預設開；客戶回報「標題不見」「捲動卡」時先關掉再查：整站 `site.update { theme:{ motion:{ blocks:false } } }` 或單頁 `theme.animation.blocksEnabled:false`。
- 毛玻璃 Menu（`menu.glass`）好看但吃效能；圖多的長頁可改實色 Menu。
- 載入指示器 `theme.loading { enabled, style }` 與品牌一致（logo 脈動最不突兀）。

---

## 9. SEO 與 GEO：讓搜尋引擎和 AI 找得到、說得對

官網上線前一定要把 SEO 寫好。系統會自動處理 canonical（含自訂網域）、sitemap、會員限定頁不索引；**能寫的內容要由你寫**，不要留預設值。

### 9.1 系統怎麼組出每一頁的 SEO（先懂規則再寫）
| 項目 | 來源（左邊優先） |
|---|---|
| 首頁標題 | `seo.title` → 首頁 Hero 標題（`home.heroTitle`）→「@id 品牌官網」 |
| 其他頁標題 | 該頁 `seo.title`（**整串取代**）→ 自動組成「全站 `seo.title` · 頁面名稱」 |
| 描述 | 該頁 `seo.description` → 全站 `seo.description` → `seo.geoSummary` → 首頁副標 → 系統預設句 |
| 分享圖 | 全站 `seo.ogImageUrl` → 品牌頁分享圖 → 品牌頭像（**沒有單頁分享圖**，所以全站這張一定要做好） |
| 關鍵字 | `seo.keywords`（逗號分隔） |
| 結構化資料 | 首頁自動輸出 Organization（描述優先用 `geoSummary`、logo 用 `ogImageUrl`）；`seo.faq` 有內容時再輸出 FAQPage |
| 作品／文章詳情頁 | 標題＝「項目標題｜全站 seo.title」，描述＝項目摘要（summary），分享圖＝封面 |
| 不索引 | 官網未啟用、`visibility:"member"` 的頁面（自動 noindex） |

### 9.2 全站 `site.update { seo }` 怎麼寫
- **`title`**：品牌名＋一句定位，20–30 個中文字以內。例：「拾問書房｜說書影片與線上讀書會」。**不要**只寫品牌名，也不要塞一串關鍵字。它也是其他頁標題的前綴，太長會讓每頁標題都被截斷。
- **`description`**：70–110 字，寫「為誰、提供什麼、有什麼不同、在哪裡」，帶一個行動。例：「拾問書房用說書影片和每月線上讀書會，陪你把一本書讀深、把煩惱想清楚。從台中出發，和書友、圖書館一起共讀。」
- **`keywords`**：5–10 個，逗號分隔，寫使用者真的會搜的詞（「台中 讀書會」「說書 YouTube」），不要重複品牌名。
- **`ogImageUrl`**：1200×630 橫圖，主體放中間（LINE 會裁成接近正方形），圖上不要放小字。用 `assets.upload` 上傳後填網址。
- **`geoSummary`**（給 AI 搜尋引擎引用的品牌摘要，GEO）：150–400 字、第三人稱、事實句，像百科條目第一段。包含：品牌全名與別名、做什麼、服務對象、地區、成立時間或規模（數字）、代表作品或服務、聯絡方式所在頁。**不要寫口號和形容詞**。例：「拾問書房是由說書人阿拾經營的閱讀社群，2022 年起在 YouTube 發布說書影片，至今 164 支；每月與台中在地圖書館合辦線上讀書會，已舉辦 26 場……」
- **`faq`**（最多 20 題）：寫潛在客戶真的會問的問題，一題一個重點，答案 40–120 字、直接回答。會被輸出成 FAQPage 結構化資料；再放一個 `faqList` 區塊（`source:"seoFaq"`）讓訪客也看得到，內容才一致。

### 9.3 每一頁 `site.pages.create／update { seo }`
- 首頁以外的每一頁都填 `seo.description`（70–110 字，講這一頁有什麼）；預設會沿用全站描述，結果每頁描述都一樣，搜尋結果分不出來。
- 頁面標題要特別吸引點擊時才填 `seo.title`（整串取代，記得自己帶品牌名，例「線上讀書會紀錄與報名｜拾問書房」）；一般情況讓系統自動組「全站標題 · 頁面名稱」即可。
- **slug** 用短的英文小寫與連字號，描述內容（`salon`、`about`、`notes`），不要用拼音長串或日期；上線後不要改 slug（舊網址會失效）。
- 頁面名稱（`title`）同時是 Menu 文字與標題後綴，用 2–6 字的清楚名詞（「讀書會」比「閱讀星世界讀書會活動」好）。

### 9.4 頁面內容本身
- **一頁只放一個 Hero 類區塊**：Hero 會輸出這頁的主標（H1），同一頁放兩個會出現兩個 H1。頁中的段落改用其他區塊的標題（輸出 H2）。
- 主標寫出這頁「是什麼」，含一個核心詞（「台中線上讀書會」），不要只有氣氛句；氣氛句放副標。
- 每頁至少有一段 120 字以上的實質文字（服務說明、方法、地點、價格範圍），只有大圖和短句的頁面很難排上去。
- **圖片的標題／名稱欄位就是替代文字**（例如影片書架的影片標題、作品專案名稱），寫清楚內容，不要寫「圖1」。
- 內部連結：各頁互相連（`/site/<slug>`），首頁連到每個重要頁；作品、文章、讀書會紀錄要有自己的詳情頁（用作品專案／專欄內容，不要全部塞在區塊裡），每一篇才有獨立網址被收錄。
- 作品專案、專欄文章的 **摘要（summary）一定要填**，它就是詳情頁的搜尋描述。
- **AI 搜尋要看得到的答案**：首頁或「關於」頁放一個 `aeoAnswers` 區塊（關於／文字類）——眉標「AI 搜尋摘要」＋ 2–4 句直接回答段落＋ `<details>` 常見問題，區塊會同步輸出 FAQPage；`useSiteSeo:true` 直接帶入 `site.seo.geoSummary`／`seo.faq`（一處維護、不重複輸出 schema）。只放 JSON-LD 而頁面上沒有對應文字，AI 與 Google 都不採用（細節見 `hypelink-brand-seo` skill「可見 AEO 區塊」）。
- 在地生意：聯絡頁寫完整地址、電話、營業時間（`site.update { contact }`），並和 Google 商家資料一致。

### 9.5 上線後
- `site.publish` 後用 LINE 或 Facebook 分享首頁和一個內頁，確認標題、描述、縮圖正確（爬蟲有快取，改圖要換檔名）。
- 綁自訂網域後，canonical 會自動改用自訂網域，不需另外設定。
- 提醒使用者到 Google Search Console 提交 sitemap：`https://hypelink.app/@<id>/sitemap.xml`（含品牌頁、官網各頁與專欄文章）。

## MCP 施作流程
1. `site.get` → 了解現況；`site.blocks.catalog` 的 `enums` 是所有可設定值（字體、內容頁設計、頁尾、動畫、區塊 `sx` 的 `section.sx.*`…），**不確定的值先查，不要猜**。
   有作品專案、專欄文章要放上官網時，**先把資料建好**，列表區塊一開始就用 `hlContent` 讀資料（`filterTabs:true` 可加分類切換標籤），不要先寫死卡片。
2. 走 A：`site.templates.list { category }` → `site.apply_template { key, mode, applyTheme:true, dry_run:true }` → 使用者同意後正式套用。
   走 B／C：`site.pages.create { title, slug, sections, theme }`；區塊從 `site.blocks.catalog { q:"<type>" }` 的 `blank` 起手改內容。
3. 改文案：`site.pages.get { slug }` 取 sections → 改字 → `site.pages.update { slug, sections }`（**sections 是整組取代**，務必帶回全部區塊）。
4. 換圖：`assets.upload { url }` → 用回傳的網址填進區塊或 `bg.imageUrl`。
5. 全站外觀：`site.update { theme, footer }`（merge）。
6. SEO：`site.update { seo: { title, description, keywords, ogImageUrl, geoSummary, faq } }`，再逐頁 `site.pages.update { slug, seo: { description } }`。寫法見 §9，不要留預設值。
7. 寫入都先 `dry_run:true` 看 `ignoredFields`／`warnings`，有被忽略的欄位就照訊息修正。
8. 給使用者看草稿（後台「品牌官網 › 頁面設計」即時預覽）→ 確認後 `site.publish`。改壞了用 `site.versions.list`／`site.versions.restore`。

## 上線前檢查
- [ ] 三件事一致（深淺／一個醒目色／一種材質），沒有混搭
- [ ] 首頁有 hero 與收尾 CTA，中間兩個密集段之間有呼吸段
- [ ] 每頁一個主要行動，按鈕都連到東西（`/site/<slug>`、表單、外部網址），沒有空 `ctaUrl`
- [ ] 沒有空圖片網址；同一種攝影語言；去背圖真的透明
- [ ] 項目數在建議範圍內、標籤沒超過字數
- [ ] 文案是繁中改寫、數字具體、標題在標點換行
- [ ] 手機看過（漂浮卡、表格、大字在 390px 寬是否正常）
- [ ] 內容頁設計與頁尾跟材質一致
- [ ] SEO：全站 title／description／keywords／ogImageUrl（1200×630）／geoSummary 都填了，faq 至少 5 題（見 §9）
- [ ] 每個非首頁頁面都有自己的 `seo.description`；slug 是短英文；每頁只有一個 Hero
- [ ] 作品／文章都有摘要（詳情頁的搜尋描述）
- [ ] 照參考／原站確認過 Menu（固定、透明疊首屏、捲動收起、桌機漢堡）與進站載入畫面（有沒有、長相、離場方式）
- [ ] AI 補寫的內容（FAQ 答案、擴充描述、問不到的數字）已逐條標出，請使用者確認
- [ ] `site.publish` 後打開公開頁確認，分享到 LINE／FB 看預覽

## 常見坑
| 症狀 | 原因與解法 |
|---|---|
| 區塊寫進去不見了 | `site.pages.update` 的 `sections` 是整組取代，只帶一個區塊會把其他刪掉；先 `site.pages.get` 再整組寫回 |
| 回 `VALIDATION_FAILED` | 訊息會列出可用欄位或可用值，照改；enum 查 `site.blocks.catalog` 的 `enums` |
| 公開頁沒變 | 寫入都是草稿，要 `site.publish` |
| 照片上的字看不清 | 加 overlay 或改 `overlayStyle` 為文字那一側；淺色照片別配白字 |
| 一頁好幾個 3D／游標效果，很卡 | 一頁只留一個重互動區塊，其他換成靜態區塊 |
| 按鈕連到 hypelink.app 首頁 | 站內頁要寫 `/site/<slug>`，不是 `/<slug>` |
| 換了圖但畫面還是舊的 | 圖片網址有長期快取，換圖要用新網址（重新 `assets.upload`），不要覆蓋同一個檔 |
| 套範本後出現 `contact-2` 這種 slug | `apply_template` 的 replace 不會刪舊的 content 頁；先停用或改掉舊頁 slug 再套 |
| 中文出現莫名錯字（「狀牛盾」） | 用了 `\uXXXX` 跳脫又打錯；中文直接寫字元，寫完從 API 回傳抽查 |
| 套範本後版面變窄／Hero 捲動會縮小 | 範本預設 `containerWidth: wide`、`sx.scrollFx: recede`；依需求改 `full`、拿掉 recede |
| Logo 列寫著「合作夥伴 1」 | 佔位文字沒換；問使用者真實客戶名稱，或先拿掉這段 |
| SVG 圖示在官網破圖 | 2026-10-19 前上傳的 SVG 網址沒有 `.svg`，被送去圖片壓縮；重新 `assets.upload`（不帶 transform），不要轉 PNG |
| `site.publish`／`folders.list` 被擋下 | 是 MCP 客戶端（Claude）的工具確認擋的，不是 HypeLink 拒絕（HypeLink 拒絕會回 `SCOPE_DENIED`／`PLAN_REQUIRED` 錯誤碼）。不要重試；發布請使用者在後台自己按「更新發布」，或請他在客戶端允許該工具 |

## 自動帶入數字與年份（token）＋發佈前檢查（2026.12.02）

區塊任何文字欄位、自由排版節點文字都能寫 token，公開頁由伺服器用品牌真實資料換掉：
- 數量：`{count:projects}`、`{count:projects|category=講座分享}`（分類名稱或 slug）、`{count:projects|tag=日本}`；`articles`／`events`／`products`／`courses`／`news` 同樣寫法。
- 年份：`{years:projects}`（例 2019–2025）、`{since:projects}`、`{until:projects}`、`{year}`。
- 單筆欄位（一張卡片綁一件專案）：`{project:<slug或uuid>.title|summary|coverUrl|url|date|year|client|category}`，也有 `article:`／`event:`／`product:`／`course:`／`news:`。
- 冒號後不能有空格；寫錯會原樣顯示。**寫入或試跑後看回應的 `displayPreview.shows`**（實際顯示的文字）與 `unresolved`，不要只看 ok。
- 可綁資料的區塊要指定哪幾件：`source.pick: ["slug", …]`。

發佈流程：`site.check`（修掉 error：斷連結、找不到的錨點、按鈕沒連結、空圖、換不掉的 token、對比不足）→ `site.publish`（回應的 `preflight` 再確認一次）→ 打開公開頁截圖看過。後台寫入成功不代表畫面正確。

