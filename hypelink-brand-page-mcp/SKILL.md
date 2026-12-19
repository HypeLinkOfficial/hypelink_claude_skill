---
name: hypelink-brand-page-mcp
description: 透過 HypeLink MCP server 製作 / 編輯品牌頁（首頁資訊：profile、folders、links、page modules、socials，設計主題 design/theme，以及 Webhook 出站事件管理 webhooks — Max 方案）。當使用者要用 Claude 經 /mcp 操作某個既有品牌的公開頁內容、外觀或 Webhook 時使用。
---

# Skill：HypeLink 品牌頁 MCP 操作

> 版本 2026.12.06 · 這版改了什麼見 repo 根目錄 `CHANGELOG.md`

透過 **HypeLink MCP server** 製作與維護一個品牌的**公開頁內容與外觀**：
首頁資訊（profile / folders / links / page modules / socials）＋ 設計主題（design / theme）＋ **品牌官網（site：頁面、範本、頁尾、發佈）**。

## 何時使用

- 「幫我把 IG / 官網連結加進品牌頁」
- 「新增一個『關於我們』分頁放在第一個位置，並放一段公司簡介」
- 「把首頁 bio 改成更專業的口吻」
- 「找出所有 dead link 並刪除」
- 「把品牌頁套成深色主題 / 換主題色」
- 「依『公司品牌』樣板把空品牌頁一次填好」
- 「幫我的官網套一個深色的作品集範本，然後把文案改成我的」
- 「官網多一頁『定價』，用 Lumina 範本的定價頁」
- 「頁尾換成跑馬燈版型，放巡演日期」

## 重要前提與邊界

- **MCP 操作的是「已存在的品牌」**。建立品牌實體本身（hypelink shell）走 dashboard / onboarding，**MCP 沒有 `hypelinks.create`**。先確認品牌已存在、且使用者已產生 token。
- **一個 token 預設綁定一個 brand**：server 由 token 解析 `hypeId`，呼叫工具時**不需**自己帶 hypeId。
- **多品牌連線**（claude.ai 連接器授權頁勾選多個品牌時）：工具清單會多出 `brands.list`，且**每個工具都多一個 `brand` 參數**（例 `"@handle"`，列舉授權的品牌）。沒帶＝預設品牌（`brands.list` 的 `isDefault`）。
  - 使用者沒講清楚是哪個品牌時**先問**，尤其是寫入與刪除；回應的 `_meta.brand` 是這次實際操作的品牌，轉述時一併說明。
  - 確認碼（`confirmToken`）綁定品牌：在 A 品牌拿到的確認碼只能在 A 品牌用（要帶同樣的 `brand`）；確認時 `warnings` 第一行會寫出品牌名稱，先跟使用者確認。
  - 不在清單內的品牌、或使用者已失去管理權限的品牌回 `SCOPE_DENIED`；要加品牌請使用者重新連線並在授權頁多勾選（之後新建的品牌不會自動加入）。
- Server 端點：`POST https://api.hypelink.app/mcp`，`Authorization: Bearer hl_pat_<token>`（HTTP transport，MCP 2025-03-26）。
- Token 在 dashboard `/dashboard/brands/[hypeId]/settings/api-tokens` 產生；scope 不足會回 `SCOPE_DENIED`。

## Scope

- `homeinfo:read` → 可讀（profile / folders / links / modules / socials / design / themes / webhooks）
- `analytics:read` → 唯讀 `analytics.ai_referrals.summary`（AI 引薦 session／轉換／營收，僅含可辨識來源的下限值；HL-41）
- `catalog:read` → 公開目錄唯讀工具 `catalog.*`（見 hypelink-commerce-mcp 第六節）
- `homeinfo:write` → 才能寫（含 webhooks；Webhook 建立 / 啟用 / test 另需 **Max 方案**）
- 部分寫入工具支援 `dry_run: true`（inputSchema 有 `dry_run` 才支援，不是每支都有）：**會跑完整驗證**（錯了一樣回 `VALIDATION_FAILED`），並回傳將變更的欄位與 `ignoredFields`（會被伺服器忽略的欄位）。
- 破壞性操作（刪除／還原／重設等，`tools/list` 標 `destructiveHint`）**一律兩段確認**：第一次呼叫只回 `confirmToken` 與將執行的內容，向使用者確認後 5 分鐘內帶 `confirmToken`＋**相同參數**再呼叫才執行（換參數會回 `CONFIRM_INVALID`）。
- 所有寫入都**嚴格驗證**：傳了不存在的欄位或不合法的值會直接報錯並列出可用欄位／可用值，不會再回 ok:true 卻沒寫進去。

## 可用工具

### 開場（先讀）
| Tool | Scope | 說明 |
|---|---|---|
| `homeinfo.get_overview` | read | **對話開場第一支**：一次取回 profile + folders + module 計數 + socials 計數 |
| `brand.overview` | read | 整個品牌一次看完：品牌頁（SEO、分享圖、分頁／模組數）、官網各頁（slug／標題／kind／showInMenu／是否啟用、有無未發佈變更）、課程（`source`: online_course＝courses.* 可改／mall_course＝商城微課程／digital_product＝舊版數位商品課程）、商品、專欄文章；每區附 `dashboardUrl`，某區失敗回 `{ error }` 不影響其他區。要判斷「這個品牌有沒有課／商品」先看這支，不要只看 courses.list |
| `mcp.info` | read | 伺服器版本／gitSha／工具數與 `schemaHash`。工具 schema 看起來跟實際行為對不上時先打這支：hash 變了＝你手上的 schema 是舊的，請重新連線取得新工具清單 |
| `homeinfo.pulse_todos` | read | 待處理清單：過期倒數／限時、空的系統模組、沒看的留言／提問、超過 2 天沒跟進的留單、太久沒更新；每項附 `link` |
| `homeinfo.module_activity` | read | 互動模組（留言板／Q&A／投票／快速 Pitch／洽詢／社交）自上次查看的新動態與最新 5 筆；`{ markSeen: "<實例id>" \| "all" }` 標已讀 |
| `homeinfo.weekly_report` | read | 每週成效：不帶參數＝本週預覽；`{ week: "YYYY-MM-DD" }`＝已寄出那週；`{ list: true }`＝歷史列表 |

> 使用者問「我的品牌頁最近怎樣」「有什麼要處理」「這週成效」時，先打 `pulse_todos` 與 `weekly_report`，把行動整理成待辦給他，並附 dashboard 連結。

### Profile（品牌基本資料）
| Tool | Scope | 說明 |
|---|---|---|
| `profile.get` | read | 完整 profile |
| `profile.update` | write | `name / description / mail / isPublic / publicEnabled / stickyNote / prefer3dFirst / seoTitle / seoDescription / seoKeywords / seoAiMarkdown / socialOgImageUrl / hideFooterBranding / avatarCarousel` 等任意子集；`avatarCarousel` 見下方「大頭照輪播」。寫入後回讀比對，沒寫進去／被截斷的欄位列在 `ignoredFields`（含原因）。公開文字含電話或 Email 時回 `warnings` 隱私提醒——**轉述給使用者確認要公開**（`profile.get`、`socials.set/update` 也會提醒） |
| `profile.set_image` | write | 設定 avatar / socialOgImage / brandLogo / footerLogo / favicon（瀏覽器分頁圖示，正方形 PNG/SVG；未設定時公開頁退回大頭貼）：`{ target, url }`（公開圖片 URL，後端 re-host）或 `{ target, assetId }`（`assets.upload` 取得） |
| `profile.discovery_tags` | read | 品牌探索可用的內建標籤清單（slug / label / group） |
| `profile.set_discovery` | write | 品牌探索設定：`{ enabled?, tags? }`，tags 最多 10 個，內建 slug（creator / food / travel…）或自訂 `#關鍵字`；省略 tags 保留既有 |

> **SEO 與分享圖**：`seoKeywords`（逗號分隔）、`seoAiMarkdown`（給 AI 搜尋引擎讀的品牌介紹 Markdown：定位、服務、FAQ、聯絡方式）直接用 `profile.update` 寫。分享預覽圖（OG 圖，建議 1200×630）用 `profile.set_image { target: "socialOgImage", url }`（下載並轉存 CDN），或 `assets.upload` 後填 `socialOgImageUrl`。

#### 大頭照輪播（`profile.update { avatarCarousel }`）
公開頁的大頭照可以多張自動輪播。**主頭貼永遠是第一張**（用 `profile.set_image { target: "avatar" }` 設定），`avatarCarousel.images` 只放之後的圖片。
```json
{ "avatarCarousel": {
    "images": [{ "url": "https://cdn…/a.jpg", "assetId": 123 }, { "url": "https://cdn…/b.jpg" }],
    "intervalMs": 4000,
    "effect": "fade" } }
```
- `images`：≤ 10 張；`url` 建議先 `assets.upload` 拿回的 `url`（`assetId` 選填，僅記錄）。
- `intervalMs`：切換間隔 1500～15000 毫秒，預設 4000。
- `effect`：`fade` 淡入淡出（預設）／`slide` 滑動插入／`rotate` 翻轉旋轉／`zoom` 縮放。
- 關閉輪播：`{ "avatarCarousel": null }`（或 `images: []`）。
- 流程：`profile.get` 看目前 `avatarCarousel` → `assets.upload` 每張新圖 → `profile.update` 帶**整組** images（整組取代，不是 append）→ 建議先 `dry_run: true`。
- 外掛主題：主題會收到 `profile.avatarImages`（含主頭貼的完整序列）與 `profile.avatarCarousel`，官方範本 Hero 已支援交叉淡入。

### Projects（作品專案，品牌內容 → 作品專案；公開頁 `/@id/projects`）
| Tool | Scope | 說明 |
|---|---|---|
| `projects.list` | read | 含草稿；可 `status`／`categoryUuid`（`"none"`＝未分類）／`q`（標題或 slug）過濾。**分頁**：`limit`（預設 50、最多 200）＋`offset`，回 `{ items, total, offset, limit, nextOffset }`（`nextOffset: null`＝最後一頁）。預設精簡欄位（uuid／title／slug／status／coverUrl／summary／日期／客戶／分類／區塊數）；`fields:"full"` 多標籤、團隊、前後對比圖等。全文與 sections 用 `projects.get` |
| `projects.get` | read | `{ uuid }` 完整內容（description、blocks、頁面編輯器 `sections`／`sectionsTheme`） |
| `projects.create` | write | `{ title, summary?, description?, coverUrl? | coverAssetId?, status?: draft|published, projectDate?, client?, team?: [{role,name}], teamGroups?: [{name,members:[{role,name,url?,icon?}]}], carousel?: {autoplay?,intervalSec?}, tags?, category? | categoryUuid?, sections?, sectionsTheme?, blocks?, sortOrder?, slug? }`；預設 draft。**`slug`**＝網址（搬家照原站填，例 `brand-film`；轉小寫、空白轉 -、可含中文；撞名回 `VALIDATION_FAILED` 不自動加 -2），不帶由標題自動產生（中文標題會變 `project-xxxx`）。**作品內容建議用 `sections`**（與官網 builder 頁同一套區塊，`site.blocks.catalog` 可查；有 sections 時公開頁忽略 blocks）；`blocks` 為舊版線性區塊 |
| `projects.update` | write | 部分更新；`sections`／`blocks` 為整組取代（sections 傳 null 清空，公開頁退回 blocks）；`sectionsTheme.projectDetail: { layout?, cover? }` 可覆寫這件作品的詳細頁版型／封面（官網作品頁的 `content.detail` 為預設，見 site.pages）；可帶 `slug` 改網址（舊網址不轉址）；改 title 時只有自動產生的 slug 會重算，手動指定的不變；分類四選一：`categoryUuids`／`categories`（多分類）或 `categoryUuid`／`category`（單一；null 取消）；`beforeImageUrl`／`afterImageUrl`（或 `beforeImageAssetId`／`afterImageAssetId`）＝施工前／後圖，官網 imageCompare 區塊可帶 `projectSlug` 自動使用；**會員限定**：`accessMode: "public"|"member"`＋`minTierKey`（`crm.tiers` 的等級 key，null＝任何有效會員）——列表仍列出，單篇與官網內作品詳細頁只給達等級的有效會員看內文（create／bulk_update 也收；鎖內容前要使用者明確同意） |
| `projects.set_category` | write | **批次指派分類**：`{ uuids:[…≤200], categoryUuids | categories | categoryUuid | category, mode?: set|add|remove }`（set＝整組取代、add 加入、remove 拿掉；清除全部＝`set`＋`categoryUuids: []`）。整批分類用這支，不要打 N 次 update |
| `projects.bulk_update` | write | **批次修改**：`{ items:[{ uuid \| slug, …projects.update 可改的欄位 }]（1–100）, dry_run? }`；先驗證全部，任何一筆有錯整批不寫並列出所有問題；回每筆 `{ uuid, ok, error? }`。大量改 tags／分類／狀態用這支，不要一件一件 update |
| `projects.reorder` | write | `{ orderedUuids }`，未列入的排後面 |
| `projects.delete` | write | 硬刪除，兩階段確認 |
| `projects.categories.list` | read | 分類清單（品牌自訂、依排序）：uuid / name / slug / count |
| `projects.categories.create` | write | `{ name }`（同品牌唯一，最多 30 個）；slug 自動產生 |
| `projects.categories.update` | write | `{ uuid, name }` 改名（slug 重算） |
| `projects.categories.delete` | write | 刪分類，所屬專案變未分類；兩階段確認 |
| `projects.categories.reorder` | write | `{ orderedUuids }` |

> `blocks` 依序渲染：`{ type:'image', url | assetId, caption? }`、`{ type:'video', embedUrl }`（YouTube / Vimeo）、`{ type:'audio', url }`、`{ type:'text', text }`。
> **分類（category）是獨立欄位，不是 tags，且一件作品可屬於多個分類**：`projects.create / update` 收 `categoryUuids: string[]` 或 `categories: string[]`（名稱，不存在自動建立；第一個是主分類），舊的單一 `categoryUuid` / `category` 仍可用；回傳 `categories[]`（`category` 為主分類）。多筆一次用 `projects.set_category`。若 client 的工具清單裡看不到這些參數，是連接器快取了舊的 tools/list，請在 claude.ai 連接器設定移除後重新加入（或重新整理工具）。
> **分類 vs 標籤**：`category` 是品牌事先定義的固定清單（一件作品一個分類），公開頁 `/@id/projects` 上方有分類篩選列（`?category=slug`）；`tags` 是自由關鍵字，只顯示在卡片上。幫使用者整理作品集時先建分類（`projects.categories.create`）再指派，或在 `projects.create` 直接給 `category` 名稱自動建立。
> 展示：分頁放 `modules.add { slug:'projects-list' }`（作品專案（自動同步））即可自動列出已發布作品；`data.category` 填分類 slug 可只列該分類。不要再用手動的 portfolio-gallery / album-wall 重複貼同一批圖。
> 批次匯入作品的流程：每件先 `assets.upload` 取 assetId（封面與內容圖），再 `projects.create` 帶 `coverAssetId` 與 `blocks[].assetId`，最後 `projects.reorder` 排序。
> **多團隊（2026-10-26）**：一件作品可掛多個團隊（例：設計團隊／開發團隊各自成員）——用 `teamGroups: [{ name, members: [{role,name,url?,icon?}] }]`（≤10 組，整組取代；寫入時 `team` 會自動同步為成員攤平，舊消費端不壞）。單一團隊沿用 `team` 即可。
> **作品輪播牆（2026-10-26）**：快速模式的媒體清單在公開詳細頁以輪播牆呈現——`carousel: { autoplay?: boolean（預設 true）, intervalSec?: 2–30（預設 5） }`；瀏覽者手動切換後自動輪播即停（重新整理才恢復）。

### Decks（極速簡報，數位工具 → 極速簡報；公開頁 `/@id/decks/<token>`）

| Tool | 用途 |
|---|---|
| `decks.list` / `decks.get` | 列出簡報／取單份完整設定（`get` 含自訂頁面的 `sections`、`theme`），回傳都帶 `urls`（public / preview / pdf / publicPdf） |
| `decks.sources` | 可放進簡報的作品、分類、服務、商品、活動、品牌頁（取 `items` 的 uuid） |
| `decks.create` / `decks.update` | 建立／部分更新；`items` 是播放順序（type：project / category / service / product / event / brand(uuid=`self`) / page），`pages`、`items` 整組取代；`layout` 版型＋`mediaMode` 圖片排法（auto / carousel 輪播 / grid 格狀 / mosaic 隨機拼貼，換 `layoutSeed` 重新排列） |
| `decks.pages.upsert` | 新增（不帶 `page.uuid`，自動加入播放順序，可給 `position`）或整頁取代一個自訂頁面 |
| `decks.pages.delete` ⚠️ | 刪自訂頁面並移出播放順序 |
| `decks.export_pdf` | 回列印版網址（瀏覽器「另存為 PDF」，每頁 16:9）；伺服器不直接產 PDF 檔 |
| `decks.delete` ⚠️ | 兩階段確認刪除簡報 |

> **自訂頁面**＝官網頁面編輯器的區塊（與 `site.*` builder 頁同一套，用 `site.blocks.catalog` 查型別與欄位），只屬於這份簡報。`decks.create` 一次帶頁面時：自己產生 UUID 放 `pages[].uuid`，items 用同一個 uuid `{ type:'page', uuid }`；指向不存在頁面的 item 會回 VALIDATION_FAILED。表單、商店牆、品牌模組等需官網情境的區塊不要放。
> 畫布 1600×900：一頁內容盡量控制在一屏（標題＋2～3 個區塊）；超過時播放可捲動、PDF 會等比縮小到一頁，字會變小。新頁面主題預設跟簡報深淺色、區塊高度隨內容、寬版。
> **PDF**：`urls.pdf`（`?preview=1&print=1`）需品牌編輯者登入開啟；要讓觀看者也能存 PDF 設 `allowPdf: true`，公開頁右上角出現「轉存 PDF」，`urls.publicPdf` 才有值。

### Assets（圖片上傳）
| Tool | Scope | 說明 |
|---|---|---|
| `assets.upload` | write | 把圖片上傳到品牌 R2，回 `{ assetId, url }`。來源二選一：`data`（base64，可含 `data:image/png;base64,` 前綴，**≤ 2MB**；大檔改 `url` 或直傳）或 `url`（公開網址，≤ 10MB）。支援 png / jpeg / gif / webp / svg / avif，後端以檔頭驗證。拿到的 `assetId` 給 `links.set_image` / `links.set_background` / `profile.set_image`；`url` 可放進 `design.put`、`modules.*` 任何吃圖片網址的欄位 |
| `assets.upload_video` | write | 影片網址轉存（原檔直存、不轉檔），回 `{ uuid, assetId, url, mimeType, bytes, warnings? }`；`url` 填官網影片欄位（`mediaUrl`／video 區塊 `url`／`videoUrl`）、作品或模組。只收 https 直連網址（不是 YouTube 頁）；格式以檔頭判斷 mp4（建議 H.264）／webm／mov，HEVC 會回 `warnings`。單支上限（原始檔）依品牌擁有者方案：Free 10MB、Creator 30MB、Pro 50MB、Max 以上 100MB，超過回 `VALIDATION_FAILED`。一次呼叫完成（下載逾時 60 秒） |
| `assets.create_upload_url` | write | **直傳第 1 步**（給能發 HTTP 請求的 agent：Claude Code／腳本／n8n）：`{ kind: image\|video, mimeType, bytes, fileName? }` → `{ uploadUrl, key, method:'PUT', headers, maxBytes, expiresAt }`。拿到後把檔案原始 bytes 直接 `PUT` 到 `uploadUrl`（1 小時內有效，**Content-Type 必須與 mimeType 相同**），大檔不經 base64、幾十 MB 也只要幾秒。image ≤16MB；video 上限依方案（同 `assets.upload_video`） |
| `assets.confirm_upload` | write | **直傳第 2 步**：`{ kind, key, fileName?, sha256?, expectedBytes? }`。後端讀回 R2 實際檔案驗證（檔頭格式／大小／圖片完整性與 sha256），合格才入庫：image 回 `{ assetId, url, bytes, sha256, width, height }`（用法同 `assets.upload`）；video 回 `{ uuid, url, mimeType, bytes, warnings? }`（用法同 `assets.upload_video`）。不合格會刪檔並回 `VALIDATION_FAILED`；`sha256`／`expectedBytes` 僅 image 支援、強烈建議帶 |
| `assets.list_videos` | read | 品牌的影片（後台上傳與轉存的都在內，新到舊），另回目前方案單支上限 `maxBytes` |
| `assets.upload` 的 `transform` | — | 上傳時處理圖片：`{ crop?: { aspect: 1:1\|4:3\|16:9\|3:4\|9:16, focusX?, focusY? } \| { x,y,width,height }, maxWidth? ≤4096, blur? 0.3–100, brightness? 0.2–3, grayscale?, format?: webp\|jpeg\|png, quality? }`（依 EXIF 轉正）。做模糊背景、裁成橫幅不需要外部圖片服務 |
| `assets.list` | read | 列出經 MCP 上傳過的檔案：`{ limit?, offset?, mimeType? }` → `assetId／url／mimeType／bytes／width／height／createdAt`（只含此功能上線後的上傳） |
| `assets.inspect` | read | `{ assetId }`：從 R2 讀回檔案，回 `mimeType / bytes / sha256 / width / height / complete`；`complete:false` 表示被截斷 |

> 使用者直接在對話貼圖片時：把圖片轉 base64 丟給 `assets.upload` 即可，不需要先找公開網址。
> **base64 傳輸完整性**：自己產生的圖先算 `sha256` 與 bytes，上傳時帶 `expectedSha256` / `expectedBytes`，後端不符會拒絕儲存（也會擋掉缺結尾標記的截斷檔）。回傳的 `sha256 / width / height / complete` 可直接比對，**不需要**把檔案下載回來驗證；已上傳的舊 asset 用 `assets.inspect` 回頭檢查。**base64 上限 2MB**（超過直接回 `VALIDATION_FAILED`）：base64 是把檔案當文字輸出，越大越慢也越容易截斷——大圖先縮到 1600px 內，或改走 `url` 模式／`assets.create_upload_url` 直傳。

> **直傳（presigned PUT，推薦給有執行能力的 agent）**：在 Claude Code、自動化腳本、n8n 等能發 HTTP 請求的環境，大檔一律走 `assets.create_upload_url` → `PUT` → `assets.confirm_upload`，不要用 base64。範例：
>
> ```bash
> # 1. 先算好大小與 sha256
> BYTES=$(wc -c < photo.png); SHA=$(shasum -a 256 photo.png | cut -d' ' -f1)
> # 2. assets.create_upload_url { kind:'image', mimeType:'image/png', bytes:$BYTES } → uploadUrl, key
> curl -sS -X PUT -H 'Content-Type: image/png' --data-binary @photo.png "$UPLOAD_URL"
> # 3. assets.confirm_upload { kind:'image', key, sha256:$SHA, expectedBytes:$BYTES } → assetId, url
> ```
>
> 影片同理（`kind:'video'`、mimeType 為 video/mp4|webm|quicktime；confirm 不收 sha256）。PUT 的 Content-Type 一定要和申請時相同，否則簽章驗證會失敗；`uploadUrl` 一小時過期，過期重新申請即可，未 confirm 的檔案不會進素材庫。

### Folders（分頁 / 分類）
| Tool | Scope | 主要參數 |
|---|---|---|
| `folders.list` | read | — |
| `folders.create` | write | `{ name, iconKey?, description?, accessMode?, password?, memberTierIds?, acknowledgeAccessChange? }` |
| `folders.update` | write | 部分更新 |
| `folders.reorder` | write | `{ orderedIds }` |
| `folders.delete` | write | 預設 `dry_run=true`；實刪需兩階段 |

> **存取門檻變更**（`accessMode !== 'public'`，例如鎖密碼 / 會員限定）一定要使用者**明確同意**才帶 `acknowledgeAccessChange: true`，避免不小心把公開分頁鎖起來。
> **至少保留一個分頁** —— 後端會擋下刪除最後一個分頁（避免空殼）。

### Links（連結卡）
| Tool | Scope | 說明 |
|---|---|---|
| `links.list` | read | 支援 `?folderId` 過濾 |
| `links.create` | write | 連結卡欄位：name / url / description / size / type / redirectType，加上樣式 `backgroundType`（color｜gradient｜image）/ `backgroundColor` / `backgroundGradient`（完整 CSS gradient 字串）/ `backgroundAssetId` / `imageAssetId` / `buttonSize`（small｜medium｜large）/ `textPosition`（九宮格）/ `textStyle`（showTitle、showDescription、titleSize、titleColor、descriptionSize、descriptionColor）。只給 `backgroundGradient` 沒給 `backgroundType` 會自動補成 gradient |
| `links.update` | write | 部分更新（同上所有欄位）。隱藏連結傳 `isVisible: false`（或 `enabled: false`），回傳欄位是 `enabled` |
| `links.set_background` | write | 一次設定卡片背景：`{ id, type:'color', color }`、`{ id, type:'gradient', gradient }`、`{ id, type:'image', url | assetId }`；可順帶 `textPosition` / `buttonSize` / `textStyle` |
| `links.set_image` | write | 設定連結卡封面：`{ id, url }`（公開 URL）或 `{ id, assetId }`；`clear:true` 清除 |
| `links.reorder` | write | `{ orderedIds }` |
| `links.delete` | write | 兩階段 |

> `textPosition` 九宮格：`top-left / top-center / top-right / center-left / center / center-right / bottom-left / bottom-center / bottom-right`（預設 `bottom-left`）。
> 漸層配方（直接抄）：一對一諮詢 `linear-gradient(135deg,#89CFF0 0%,#2563EB 100%)`、IG `linear-gradient(135deg,#F58529 0%,#DD2A7B 50%,#8134AF 100%)`、主持邀約 `linear-gradient(135deg,#F59E0B 0%,#7C2D12 100%)`；更多見 hypelink-rich-brand-page。
> 回傳的 `image` / `backgroundAsset` 已是完整 URL 字串。

### Page Modules（首頁內容模組）
| Tool | Scope | 說明 |
|---|---|---|
| `modules.catalog` | read | 內建模組目錄：所有可用 `moduleId`、分類（含 `game` 小遊戲）與每個模組的 `data` 欄位 schema；陣列欄位附 `itemFields`（每個項目的欄位，例 `logo-wall` 的 `logos` 項目是 `{ imageUrl, name, url }`）；可 `category` / `q` 過濾，`withSchema:false` 省 token |
| `modules.list` | read | — |
| `modules.add` | write | `{ folderId, moduleId, data }`；**`data` schema 隨 `moduleId` 動態變化**，先 `modules.catalog` 查。`moduleId` 不存在、`data` 有未知欄位或不合法值都會直接 `VALIDATION_FAILED`（列出可用值）。預設只回新模組；要整份 profile 帶 `returnProfile:true` |
| `modules.update` | write | 同上驗證；預設只回該模組（`returnProfile:true` 回整份） |
| `modules.reorder` | write | — |
| `modules.delete` | write | — |
| `modules.sheet_preview` | read | 讀公開 Google 試算表（`{ url, gid?, range?, maxRows? }`）→ 分頁清單、前幾列、總列數、`liveAllowed`；私人試算表會回「沒有公開」 |
| `modules.sheet_refresh` | write | `{ id }`：立即重新讀取某個已設 `data.source` 的模組（20 秒內重複呼叫回快取） |

> **資料視覺化模組讀 Google Sheet**（`data-table` / `data-chart` / `stat-cards` / `chart-gauge` / `mapbox-map` / `d3-treemap` / `d3-sankey` / `d3-heatmap` / `bar-3d` / `globe-3d` / `markdown-card`）：
> 1. `modules.sheet_preview` 確認讀得到、看欄位；2. `modules.update` 寫入 `data.source = { type:"gsheet", url, gid?, range?, headerRow:true, mode:"snapshot"|"live", columns?:number[] }`，**同時把轉好的文字寫進主要欄位當快照**（表格類＝Markdown 表格；`stat-cards`／`chart-gauge`／`mapbox-map`／`globe-3d`＝`A | B | C` 一行一列，`columns` 是各欄位對應的 Sheet 欄號、-1＝不用）。`markdown-card` 的快照放 `source.snapshot`，正文用 ```` ```sheet legend ```` 或 ```` ```sheet chart line ```` 區塊引用。
> `mode:"live"` 需 Creator 以上（快取 Creator 15 分、Pro 以上 5 分），公開頁會讀最新資料、讀不到時沿用快照；Free 只能 `snapshot`。

> 常見 `moduleId`：`richtext`（`{ content }`，**content 用 HTML**：`<h2>`／`<p>`／`<ul><li>`／`<strong>`，不要寫 Markdown）、`text-btn`（`{ text, url, style }`）、`bio`、`inquiry-form`、`video`、`logo-wall`…。
> **不確定某模組的 `data` 形狀時，先 `modules.catalog { q }` 查權威 schema，或 `modules.list` 看既有模組的 data，不要憑記憶猜。**
> 各模組的中文名稱、後台說明與「什麼情境該用哪個」見 `hypelink-rich-brand-page` 的「展示模組總覽」一節（依後台分類：展示內容／蒐集互動／販售轉換／個人檔案／媒體嵌入／小遊戲／社交互動／HypeLink 系統模組／其他擴充）。
> 小遊戲（`tetris` / `snake` / `basketball` / `gameboy`）自帶排行榜（訪客留暱稱即可上榜、每人取最高分），適合放在「互動」分頁當停留時間的鉤子。

### Socials（社群列）
| Tool | Scope | 說明 |
|---|---|---|
| `socials.list` | read | — |
| `socials.set` | write | 新增一筆（依 `type` + `data`）。type：0 Instagram、1 Facebook、2 YouTube、3 LINE、4 官網、5 TikTok、6 X、7 LinkedIn、8 Threads、9 Pinterest、10 Spotify、11 Podcast、12 GitHub、13 Behance、14 Dribbble、15 一般連結、16 自訂（customLabel/customIcon）、17 WhatsApp、18 WeChat；**功能性按鈕**：20 打電話（data=電話）、21 寄 Email（data=email）、22 傳簡訊（data=手機）、23 加入聯絡人（data=電話，公開頁下載 vCard）、24 加入 LINE 好友（data=LINE ID 含 @） |
| `socials.update` | write | 編輯既有 `id` |
| `socials.reorder` | write | — |
| `socials.delete` | write | 兩階段確認 |

### 設計 / 主題（外觀）
| Tool | Scope | 說明 |
|---|---|---|
| `design.get` | read | 取得目前 `designSettings` |
| `design.put` | write | **整包替換** `designSettings`（`{ settings }`）—— 風險高，務必先 `design.get` 再做最小變更。`memberTiers`（會員等級）**不會經此寫入**：內容有變時回 `ignoredFields`，改等級請用 `crm.tiers.update`（見 `hypelink-crm-mcp`） |
| `design.set_colors` | write | 只改顏色、其他設定不動：`{ brandColor?, titleColor?, handleColor?, bioColor? }`；`brandColor` 為 `#RRGGBB`，三個文字顏色可填 `#RRGGBB`（自訂）、`"brand"`（跟隨品牌色）或 `"auto"`（清除覆寫） |
| `design.set_theme` | write | 套用內建主題（`{ themeId }`，例如 `builtin-original` / `builtin-dark` / `builtin-notion`…）；**換主題會保留品牌色與文字顏色覆寫** |
| `design.publish` | write | **發佈設計**：`design.put`／`set_colors`／`set_theme` 都只存草稿（同後台「儲存」），訪客看不到；改完呼叫 `design.publish`（等同後台「更新發佈」）才上線。`design.get` 與寫入回傳的 `hasUnpublishedChanges` 告訴你是否還有未發佈變更 |
| `themes.list` | read | 列出可用內建主題 |

> 品牌色單一來源：`accentColor`（後端同時鏡射到 `brandColors[0]`），全站按鈕／分頁／模組主色／底部 dock／所有子頁都用它。要改顏色一律用 `design.set_colors`，不要為了一個顏色 `design.put` 整包。hypeID 的顏色就是 `handleColor`（使用者常問「hypeID 顏色在哪改」）。

### 品牌官網（Brand Site，`/@id/site`；scope 仍為 `homeinfo:*`）

> **方案門檻：所有 `site.*` 工具限 Pro 方案以上（Pro／Max／Enterprise；2026-11-20 自 Enterprise 下修）。** 看的是**帳號**方案：品牌擁有者帳號或建立這個 token 的操作者帳號，任一為 Pro 以上即可（Pro 以上帳號替其他方案客戶的品牌做官網也能用）；都未達時 tools/call 回 `PLAN_REQUIRED`。另外品牌官網本體全方案可用；`site.apply_template`／`site.apply_page_template` 另限品牌擁有者 Creator（含）以上（Free 回 `CREATOR_PLAN_REQUIRED`）。遇到這個錯誤不要重試，請使用者到 HypeLink「方案與帳單」升級；官網仍可在後台頁面編輯器手動製作。
> **範本可能被平台限制：** 平台可設定某些範本／分類只開放給特定方案或帳號。`site.templates.list` 只會列出這個品牌看得到的範本；套用沒開放的範本會回 `NOT_FOUND`（「未開放給此品牌的方案」），改挑清單裡的範本即可。
官網是「頁面系統」：每頁是 **builder**（頁面編輯器頁，區塊陣列）／**content**（接後台資料：作品專案、商店、專欄、最新消息、課程、3D 展、關於、聯絡、會員中心）／**html**／**link**。所有寫入都是**存草稿**，要 `site.publish` 公開頁才會變。

| Tool | Scope | 說明 |
|---|---|---|
| `site.get` | read | **官網開場第一支**：enabled／publishedAt／hasUnpublishedChanges／theme／footer／seo＋頁面摘要 |
| `site.update` | write | 整站設定 merge：`{ enabled?, logoUrl?, memberPageEnabled?, theme?, footer?, seo?, contact?, about?, home?, modules?, tracking? }`（theme 內的 motion／loading／menu／contentDesign 也是 merge）。**嚴格驗證**：未知欄位或不合法值回 `VALIDATION_FAILED` 並列出可用值；寫入後若有欄位被正規化掉會回 `ignoredFields`。常用：`theme.motion.blocks:false`＝整站關閉區塊進場動畫；`theme.loading { enabled, style: spinner\|logo\|text\|dots, text }`＝載入指示器；`theme.contentWidth`；`theme.a11y { level: off|A|AA|AAA }`＝**無障礙模式**（公開官網自動隱藏 `site.blocks.catalog` 裡 `a11y.level` 未達的區塊；AAA 另關閉進站／視差／區塊進場／轉場動畫與游標特效、動態預設暫停）；`memberPageEnabled`（預設 true）＝右上角登入／帳號選單＋官網內會員中心 `/site/member`，false 則都不顯示（舊的 `showMemberJoin` 已停用）。footer 可帶 `layout`（11 種：columns／mega／cta／minimal／newsletter／stacked／ticker／contact／index／panel／photo）與版型欄位 `headline／giantWord／marquee／hours／newsletter／showClock`，另有 `mapQuery`（contact 版型右欄嵌 Google 地圖）、`copyright`（版權列，`{year}` 換今年）；`theme.floatingActions { enabled, items[{ kind: facebook|instagram|line|threads|youtube|tiktok|whatsapp|phone|email|map|custom, url, label?, iconUrl? }], position: right|left, style: outline|solid|soft, color?, size: md|lg, mobile, collapsed, hideOn[] }`＝全站角落浮動快捷按鈕（小工具）。`theme.chatbot { enabled, name?, avatarUrl?, greeting, quickReplies[≤8], position: bottom-right|bottom-left, color?, launcherLabel?, autoOpenSec: 0–120, rules[{ keywords[], match: contains|exact, reply, buttons[{label,url}≤3], askLead }≤50], fallback, ai { enabled, instructions, useKnowledge, maxPerVisitor, dailyCap }, lead { enabled, title, buttonLabel, onFallback, askPhone, askEmail, successText }, channels[{label,url}≤4], hideOn[], mobile }`＝官網角落 **Chatbot 對話視窗**（小工具）：規則（不扣 SP）→ AI（Pro 以上、每則扣擁有者 1 SP、`ai.instructions` 不會出現在公開頁）→ fallback；留單進官網表單收件與 CRM（附對話紀錄）。`theme.cookieConsent { enabled, style: bar|card|modal, position: bottom-right|bottom-left（card 用）, title?, text?, acceptLabel?, declineLabel?, showDecline, policyLabel?, policyUrl?（/site/<slug> 或 https://）, blockTracking, days: 1–730（預設 180） }`＝**Cookie 確認視窗**（小工具，預設關閉）：文字留空用平台預設文案（依訪客語系）；`blockTracking:true` 時訪客按「接受」之前不載入 GA／GTM／Meta Pixel／TikTok Pixel／Google Ads，按「拒絕」就一直不載入（平台自己的瀏覽統計不受影響）；頁面上連到 `#cookie-settings` 的連結點了會重新打開視窗（建議在頁尾放一個）。`theme.ageGate { enabled, minAge: 1–99（預設 18）, title?, text?, warning?, confirmLabel?, leaveLabel?, leaveAction: block|redirect, leaveUrl?（https://，redirect 用）, rememberDays: 0–365（預設 30，0＝每次進站都問）, background: blur|solid|image, imageUrl?, warningBar, warningBarText? }`＝**飲酒警語／年齡確認**（小工具，預設關閉；酒類網站用）：進站全螢幕遮罩＋置中卡片（官網 LOGO、標題、警語「禁止酒駕　未滿十八歲禁止飲酒」、確認／離開），確認前看不到也不能操作頁面，搜尋引擎照常讀得到內容；`warningBar:true` 另在每頁最下方固定一條警語帶（其他浮動小工具自動讓位）。兩個同時開時先年齡確認、再 Cookie 確認。兩者在品牌官網都要 `site.publish` 才上線。`contact { email, phone, phoneLinkMode, address, fax, hours, lineId }`＋`footer.showContact:true`＝品牌欄下方分行顯示聯絡資訊（所有頁尾版型）。**寫入不帶版本鎖**，會讓草稿版本 +1；後台編輯器同時開著會跳「有新版本」提示（見下方〈版本與衝突〉） |
| `site.pages.list` | read | 頁面清單（＝Menu 順序）：id／slug／title／kind／sectionTypes／contentSource／parentId（子頁面的上層 id）／widgetUuid |
| `site.pages.get` | read | `{ id | slug }` 單頁完整內容（builder 的 sections／theme）；kind=widget 的小工具頁多回 `widget`（小工具完整原始碼 html／css／js 或 sections，唯讀）與 `widgetCss`（品牌樣式覆蓋） |
| `site.pages.create` | write | `{ title, kind?, slug?, sections?, theme?, content?, link?, html?, showInMenu?, visibility?, position?, parentId? }`（`visibility: "member"`＝會員限定頁，搭配 `allowedTiers` 限定會員等級、`password` 密碼鎖——鎖頁前要使用者明確同意；`parentId`＝掛在某上層頁面底下成為子頁面，只允許一層；首頁不能當上層）。`dry_run:true` 回 `{ valid, invalidFields, ignoredFields, warnings }`（見〈catalog fields 與 dry_run〉） |
| `site.pages.update` | write | 部分更新；可帶 `parentId`（改掛到別的上層或 null 升回上層頁面）；`pageCss`＝**這一頁自己的 CSS**（所有頁面種類都可用，只在這一頁注入；選擇器掛 `[data-site-page="<slug>"]`，導覽列 `[data-site-header]`、內容區 `#site-main`、頁尾 `[data-site-footer]`；`<` 會被拿掉，null＝清空；全站共用樣式請用 `site.update { theme }`）；kind=widget 可帶 `widgetCss`（覆蓋 CSS，接在小工具 CSS 之後，null＝清空；先用 site.pages.get 看原始碼找 selector）；`sections` 整組取代（區塊 type 不存在會被拒；沒見過的欄位列在 `warnings`）；`theme.animation { blocksEnabled, defaultEntrance, durationSec, transition }`＝這一頁的區塊動畫（blocksEnabled:false 關閉）；`theme.intro.style`＝進站動畫（none\|curtain\|counter\|wordmark）；`theme.layout.containerWidth`（narrow\|standard\|wide\|full；不設＝跟全站，預設 wide）；`content.style` 固定內容區樣式（null＝跟隨範本）；`content.loadMode` 更多內容載入方式（`pagination` 頁碼＝預設／`infinite` 捲動載入／`loadmore` 載入更多按鈕）＋`content.pageSize`（3–60，預設 12）；`kind:"builder"` 把內容頁轉成頁面編輯器頁；`password`（null 移除）；content 頁（projects／articles）`content.detailOnly:true`＋`content.backSlug`＝只有詳細頁、沒有列表頁（`/site/<slug>` 本身回「找不到頁面」，`/site/<slug>/<作品 slug｜文章 uuid>` 照常；搭配 `hlContent.detailBase:"<slug>"` 把卡片連到這一頁底下；`backSlug` 是詳細頁「返回」要回的頁面，空＝首頁） |
| `site.detail_templates.get` | read | `{ kind? }`（projects｜articles｜products）讀**詳細頁範本**：每種內容的 `site`（官網詳細頁）／`public`（公開頁）範本 `{ enabled, sections, theme }`、`publicSameAsSite`，並附 `reference`：可用的欄位插槽 `slots`、文字欄位 `fields`、套用的網址 `appliesTo` |
| `site.detail_templates.update` | write | `{ kind, target?: site\|public, enabled?, sections?, theme?, publicSameAsSite?, starter?, dry_run? }` 像 WordPress／Elementor 的單篇範本：排一次版面，每件作品／每篇文章／每個商品自動套用。`sections` 是頁面編輯器區塊（整組取代），文字可寫 `{item.<欄位>}`（如 `{item.title}`、圖片網址填 `{item.cover}`）；**欄位插槽**＝`{ type:"richtext", html:"<p>{item:<slot>}</p>" }`，在那個位置放動態內容（作品內文、文章付費牆、商品購買區…）。`starter:true`＝套預設版面並啟用；`publicSameAsSite`（預設 true）＝公開頁也用官網範本，false 時用 `target:"public"` 另編；`enabled:false`＝回原本版面（範本保留）。插槽不適用該種內容會列在 `warnings`。存草稿，要 `site.publish` |
| `site.pages.delete` | write | 兩階段 confirmToken；首頁不可刪 |
| `site.pages.reorder` | write | `{ orderedIds | orderedSlugs }` |
| `site.sections.style_set` | write | `{ id|slug, uid|index, box?, el?, replace? }`。區塊用 `uid` 指定（固定代號，`site.pages.get` 的 `sections[].uid`，也是後台「複製區塊 ID」複製到的值；順序調動不會指錯），沒有才用 `index`；`site.sections.unlock`、`site.nodes.patch` 相同。只改一個區塊的樣式：`box`＝外框四邊間距與各裝置隱藏；`el`＝元素樣式（鍵＝eyebrow／title／subtitle／text／button／image／card）。預設合併，`replace:true` 整個取代，給 null 清掉 |
| `site.sections.unlock` | write | `{ id|slug, index, dry_run? }`。把現成區塊解鎖成自由排版（`type:'layout'`）。有樣板的拆成容器與元件；其他（表單、3D、捲動場景等）整塊包成 `block` 節點。解鎖後不能鎖回去，要還原用 `site.versions.restore` |
| `site.nodes.patch` | write | `{ id|slug, uid|index, ops:[…], dry_run?, returnRoot? }`。逐節點改自由排版：`set`（改欄位）、`insert`（加進容器）、`remove`、`move`（before／after／inside）。任何一步失敗整批不寫入。**回應只回改到的節點**（`changed`，容器附 childCount），要整棵樹帶 `returnRoot:true` |
| `site.sections.patch` | write | **改現成區塊的單一欄位（最常用）**：`{ id|slug, uid|index, ops:[{ op:set|unset|insert|remove|move, path:"items.2.title", value?, index?, to? }], dry_run? }`。不必整頁 sections 重送、不會誤改其他區塊；改完跑同一套區塊驗證，回每個路徑的 before／after。路徑錯（例：陣列只有 3 項卻改 items.5）回 `VALIDATION_FAILED`，`details.path` 與 `nextStep` 會講怎麼修 |
| `site.pages.outline` | read | `{ slug? }` 每頁的區塊簡表：index／type／uid／一行摘要（標題）。定位區塊先用這支，不必讀整頁 |
| `site.search` | read | `{ q, pages?, caseSensitive?, includeContent?, limit? }` 在**草稿**裡找文字：頁面標題／SEO／頁首文字／widgetCss、所有區塊字串（含自由排版節點、連結）、選單、頁尾、整站 SEO；`includeContent:true` 也找作品與專欄文章。回 page／sectionIndex／uid／path／snippet，path 可直接給 `site.sections.patch` |
| `site.replace_text` | write | `{ replacements:[{ from, to }], pages?, includeContent?, expectedCount?, dry_run? }` 全站純文字取代（區分大小寫，不是正規表示式；不動 uid／id／type）。**先 dry_run** 看所有命中與 total，使用者確認後帶 `expectedCount: total` 執行（期間內容被改過回 `CONFLICT`）。官網改在草稿要再 publish；作品與文章是直接改正式內容 |
| `site.templates.list` | read | 官網範本庫（92 個）：`category`／`q` 過濾；回每頁 slug 與區塊型別 |
| `site.apply_template` | write | `{ key, mode?: replace|append, applyTheme?: true }`——跟 dashboard「使用官網範本」一樣：replace 取代所有 builder 頁（首頁保留 id／slug）、內容頁不動；applyTheme 連主色／字體／背景／Menu／內容頁設計／頁尾版型一起換 |
| `site.apply_page_template` | write | `{ key, templateSlug, id | slug }` 把範本某一頁套到目前某一頁（只換區塊與頁面主題） |
| `site.blocks.resolve` | read | `{ section }`：解析帶 `source` 的區塊，回 `{ items, rows, available, hidden, warnings }`，不寫入（見下方〈區塊資料連動〉） |
| `site.blocks.catalog` | read | **省流量：查單一區塊欄位用 `{ type, compact:true }`**（只回 type／label／desc／fields／binding／limits，不附 blank、enums、notes）。完整模式回全部區塊的 type／label／desc／`blank`（含所有欄位的空白預設）／**`fields`（欄位 schema：`{ 欄位: { type, enum?, required?, nullable?, items?, fields? } }`，含 items／tabs 巢狀欄位與圖示列舉；`includeFields:false` 可省）**；附 hlContent 的 sources／layouts／sorts、footerLayouts，以及 **`enums`＝所有可設定欄位的合法值**：`enums.site`（字體、contentDesign、footer.layout，以及 theme.menu.*／theme.mobileMenu.*／footer.socials[].icon／contact.phoneLinkMode）與 `enums.page`（content.style、intro.style、defaultEntrance、containerWidth、overlayStyle、section.sx.*）。不確定值就先查這裡，不要猜 |
| `site.preview` | read | `{ slug? }` → `hasUnpublishedChanges`、`editorUrl`（後台編輯器，已登入可看草稿即時預覽）、`publishedUrl`。**沒有免登入的草稿網址**：要截圖驗草稿請使用者在 editorUrl 看，或發佈後截 publishedUrl，改壞用 versions.restore |
| `site.check_readability` | read | `{ slug?, minRatio?=4.5, includeUnknown? }` 靜態檢查草稿各區塊文字／背景對比（WCAG）：`status: fail`＝確定看不清（例：深色模式頁裡放白底區塊→白底白字），`unknown`＝背景圖／漸層／動態背景要截圖確認。**發佈前跑一次** |
| `site.publish` | write | 發佈草稿到公開頁；回 `cache`：`revalidated:true`＝公開頁快取已清除、重新整理即可；`false`＝約 1–3 分鐘內更新，截圖請在 `expectedBy` 之後 |
| `site.versions.list` / `site.versions.restore` | read / write | 版本紀錄與還原成草稿（還原後要再 `site.publish`；還原前的草稿會另存一版）。`restore { versionUuid, pageSlug }`＝**只還原一頁**，其他頁與整站設定不動。改壞了先 list → diff → restore |
| `site.versions.diff` | read | `{ from?, to?, slug? }`：from／to 填版本 uuid、`draft` 或 `published`，預設 published→draft＝「這次發佈會改什麼」。回每頁 added／removed／changed，changed 列出區塊層級變化（用 uid 配對，含改到的欄位路徑）與整站設定改到的路徑。**發佈前跑一次給使用者看** |

> **頁面種類與結構（2026-10-13 起）**：
> - `kind` 四種可用 MCP 建立：`builder`（區塊頁）／`content`（撈系統資料；`content.source` 可選 projects／services／mall／articles／news／courses／spaces／**events（活動：公開中與已結束的活動牆，卡片連到活動頁）**／about／contact／member／home）／`html`／`link`。
> - **小工具頁 `kind:"widget"`**：由 HypeLink 管理員維護的現成小工具（計算機、表單、特殊版面…），品牌在後台「頁面設計 › 新增頁面／新增子頁面 › 小工具」挑選；MCP **不能建立**小工具頁，但 `site.pages.get` 會回它的完整原始碼（`widget.html.{html,css,js}` 或 `widget.sections`），`site.pages.update { widgetCss }` 可寫品牌自己的覆蓋 CSS（接在小工具 CSS 之後，用同樣或更高權重的 selector 覆蓋；`null` 清空）。要改小工具外觀的標準流程：`site.pages.get` 讀原始碼找 selector → 寫 `widgetCss` → `site.publish`。
> - **區塊背景**：每個區塊的 `bg` 支援 `{ color?, imageUrl?, library?, rich? }`；`rich`＝動態／漸層／純色背景設定（與品牌頁「設計 › 背景」同一套 RichBackgroundConfig），有值（type≠none）時優先於 `library` 與 `imageUrl`。
> - **子頁面**：任何非首頁的頁面（含小工具頁）都可用 `parentId` 掛到一個上層頁面底下（只允許一層），Menu 會收成上層的下拉；內容頁另可用 `content.categoriesInMenu` 把分類做成子目錄。
> **SEO 欄位**：`site.update { seo: { title, description, keywords（逗號分隔）, ogImageUrl（1200×630）, geoSummary（給 AI 搜尋引用的品牌摘要，150–400 字事實句）, faq:[{q,a}]（≤20，輸出 FAQPage） } }`；單頁 `site.pages.update { slug, seo: { title?, description? } }`（`seo.title` 會整串取代該頁標題，沒填則自動組「全站標題 · 頁面名稱」）。沒有單頁分享圖。寫法與字數見 `hypelink-brand-site-design` §9。
>
> **建議流程**：`site.get` → `site.templates.list { category }` → `site.apply_template { key, dry_run:true }` 給使用者看會變成哪些頁 → 正式套用 → **改文案用 `site.pages.outline` 定位、`site.sections.patch` 逐欄位改**（不要整頁 sections 重送：首頁常 15KB，容易誤改其他區塊）→ `site.versions.diff` 給使用者看 → `site.publish`。
> **全站換字（例：品牌符號 `+-x` 換成 `+−×`）**：`site.search { q, includeContent:true }` 看分布 → `site.replace_text { replacements, includeContent:true, dry_run:true }` 給使用者看所有命中 → 帶 `expectedCount` 執行 → `site.publish`。品牌符號建議設 `site.update { brandMark }` 換成 LOGO 圖，就不必到處改字。
> **平台限制（做不到的事，先跟使用者說清楚，不要反覆嘗試）**：瀏覽器不允許有聲音的自動播放——背景／封面影片只能靜音自動播放；Spotify／Apple Music／YouTube 是官方嵌入播放器，無法由程式觸發播放、暫停、切歌或讀播放狀態（`trackListPlayer` 的曲目清單只是顯示用）；浮動播放器要訪客先互動才會出聲。各區塊的限制見 `site.blocks.catalog` 的 `limits`。
> **`brandMark.text` 給陣列**：第一個存成 `text`，其餘併進 `aliases`，讀回時看到 text 是字串是正常的，不是被忽略。
> 要把品牌頁某分頁的模組放進官網：區塊 `{ type:"brandModules", folderId:<分頁 id 或 null＝全部>, layout:"bento"|"grid"|"two"|"stack"|"masonry", moduleIds?:[] }`，內容直接同步品牌頁（`folders.list` 取分頁 id）。
> **資料視覺化區塊**（官網專屬一份資料，不連動品牌頁）：`{ type:"dataViz", module, data, eyebrow?, title?, width?: narrow|normal|wide }`。`module` 為 `data-chart`／`stat-cards`／`data-table`／`chart-gauge`／`markdown-card`／`d3-treemap`／`d3-sankey`／`d3-heatmap`／`mapbox-map`／`bar-3d`／`globe-3d`；`data` 與 `modules.add` 該模組的 data 同格式（嚴格驗證：未知欄位、enum、型別錯會回 `VALIDATION_FAILED`）。接公開 Google Sheet：先 `modules.sheet_preview` 讀資料→轉成主要欄位的文字當快照→`data.source { type:"gsheet", url, gid, range, headerRow, mode }` 一起寫入；`mode:"live"`（Creator+）只在官網生效，`vid` 由系統自動產生，不要自己帶。
> **站台層連結規則（footer／menu.buttons／menu.cta／menu.topBar／menu.dock.links／mobileMenu 都適用）**：站內頁一律寫 `/site/<slug>`（例 `/site/pricing`），前台會解析成 `/@id/site/<slug>`，自訂網域也正確；**不要填 `/@id/site/…` 或 `https://hypelink.app/…` 絕對網址**（以前客戶被迫這樣填，現在不需要）。`#anchor` 可連到區塊的 `anchor`（平滑捲動）；mailto:／tel:／https:// 照寫。外部 https 連結預設另開分頁，站內頁同分頁；要明確指定用 `target: "newTab"|"same"`（menu.buttons[]／menu.dock.links[]／footer.columns[].items[] 都收）。
> **導覽列右側按鈕**（`site.update { theme: { menu: {...} } }`）：`menu.buttons:[{ text, url, style?: solid|outline|text, newTab?, target?: newTab|same }]`＝最多 4 個純按鈕（不建頁面；url 可填 https、`/site/<slug>`、#anchor、mailto:、tel:），有設定就取代舊的單一 `menu.cta`；`menu.actions { cart?, inquiry?, language?: boolean, languageStyle?: globe|globe_code|select|text, account?: full|icon|hidden, memberButton?: boolean }`＝系統按鈕顯示（未設＝有功能就顯示；詢價關掉後訪客詢價單有項目仍會出現；語言切換預設是地球圖示 `globe`；account:icon 只剩圖示／頭像，未登入的按鈕是「加入會員」、彈窗內可只登入；`memberButton:false`＝會員不顯示「會員頁」按鈕）；`menu.alwaysMobile:true`＝桌機也預設收成漢堡。頁面不想出現在 Menu：`site.pages.update { slug, showInMenu:false }`（網址照樣能開；作品、商店頁還空著時就用這個先藏起來，不必重設整個選單；要整頁關掉用 `enabled:false`）。
>
> **寫入是深合併**（2026-12-01 起）：`site.update` 的 theme／footer／seo… 與 `site.pages.update` 的 theme／seo／content，每層物件都只更新有傳的欄位，沒帶的版面、動畫設定保留；**陣列整組取代**（`sections`、`menu.buttons`、`footer.columns`…），要清掉某欄位傳 `null`。回應的 `diff` 列出實際改到的路徑（`dry_run` 也有）——寫入前先 `dry_run` 看 diff，確認沒有動到不該動的。
> **淺色版 LOGO（整站）**：`site.update` 頂層 `logoLightUrl`——深色背景區塊（giantWordmarkHero 的 `{logo}`、voidHero 等）遇到官網 LOGO 會自動換用；區塊另有 `logoTint: auto|light|dark|#hex`（auto 依 `bg.textLight`）把深色 LOGO 壓白／著色。沒有白色版時可用 `assets.upload` 的 `transform: { tint: "#ffffff", format: "png" }`（或 `invert:true`）從透明背景 LOGO 產生。
> **透明 Menu 的 LOGO**：`menu.overlay:true`＋`overlayText:"light"` 時深色 LOGO 會看不見——`menu.overlayLogo: "auto-invert"`（只對 LOGO 圖套反白濾鏡，頭像不受影響）或 `"url"`＋`menu.logoLightUrl`（自己上傳的淺色版）；捲動補回背景後恢復原 LOGO；`"none"`＝不處理。
> **Menu 布林欄位可明確關閉**：`menu.linkNumbers`／`hideOnScroll`／`shrinkOnScroll` 傳 `false` 會存成 false（範本預設開的也能關），不再被當成「未設定」。
> **手機（漢堡）選單版面** `theme.mobileMenu`：`layout: single|columns2|columns3`（單欄對齊 Menu 內容容器與 logo 左緣／兩欄／三欄）、`dividers: none|container|full`（分隔線只到內容容器或滿版）、`equalRowHeight:true`（每列等高，以最高列為準）、`childrenMode: show|accordion|hide`（子頁面全部列出／收合點箭頭展開／不列）、`childCount: boolean`（名稱後的子頁數量 (2)，未設定＝只有 drawer 版顯示）、`childFontSize: 11–32`、`backdropBlur: 0–40`（px；搭配 rgba 半透明 `backgroundColor` 做毛玻璃）；其餘 preset／animation／align／numbering／fontFamily／footerNote 等照舊。`showButtons:false`／`showAccount:false`＝選單裡不再列 `menu.buttons` 與會員中心（桌機頂欄不受影響）。全螢幕選單打開時頂欄 LOGO／✕ 依 `backgroundColor` 亮度自動切深淺色（淺色面板＝深色 LOGO 與 ✕），只有一顆關閉鈕（頂欄 ✕），Esc 可關。
> **選單款式、動畫與自訂內容（2026-12-06）**：`theme.menu.burgerAnim: cross|three|spin|collapse|elastic|offset|arrow|minus|dots|plus|text`（漢堡 ↔ ✕ 的切換動畫；`text` 款用 `burgerText`／`burgerCloseText`，各 ≤12 字，預設 MENU／CLOSE；外框有無仍看 `burgerStyle`；沒設＝舊行為）。`theme.mobileMenu.preset` 新增 `magazine`（巨字編號清單＋右側預覽圖）｜`bento`（每頁一張卡）｜`sheet`（底部抽屜）｜`lobby`（置中大字＋底部資訊列）｜`mega`（左導覽＋右精選卡）｜`ticket`（票券卡）｜`radial`（環狀，3–12 項）；`animation` 新增 `circle|curtain-h|curtain-v|stairs|rows|diagonal|sheet|blur|flip|push`，`exitAnimation` 除 `auto|fade|none` 也可填任一 animation 值；`staggerStyle: auto|rise|fade|slide|mask|chars|blur`；`pageMotion: none|scale`（背後頁面縮小，配 sheet／ticket／drawer）；`images: { 頁面 slug: https 圖片 }`（magazine／bento／mega 的代表圖，沒設用該頁分享圖或頁內第一張圖）；`showSocials`／`showContact`（資訊列帶入頁尾社群／site.contact）。**自訂內容**：`mobileMenu.content = { mode:"custom", sections:[…] }`——sections 和頁面的 sections 同一種格式（同一套區塊與驗證，最多 40 個），面板外殼、底色、開關動畫與漢堡鈕不變；用專用區塊 `{ type:"menuLinks", variant:"stack|columns|numbered|detailed", size:"sm|md|lg|xl", align, showChildren, stagger, dividers, eyebrow?, title? }` 自動列出官網選單的頁面（不用填 items），再混排 image／cta／mapCard（`useSiteContact:true`）／richtext 等區塊；`mode:"auto"` 或拿掉 content＝回到依 preset 自動產生。`menuLinks` 也能放在一般頁面當站內目錄。合法值都在 `site.blocks.catalog` 的 `enums.site`。
> **頁尾聯絡與電子報**：`footer.showContact:true`＝品牌欄下方分行顯示 `contact` 的地址／電話／傳真（`contact.fax`）／Email／營業時間（`contact.hours`，可多行）／LINE，所有版型通用；`footer.contactFields: ["address","phone","fax","email","hours","line"]` 決定頁尾聯絡資訊顯示哪些欄位與順序（例：不放 `line` 就不露出 LINE）；contact 版型 `footer.showHoursColumn:false`＝不另開「營業時間」欄（時間併進聯絡欄，不重複），有 `footer.columns` 時聯絡欄旁照自訂連結欄排、不再列選單頁；`footer.socials[].icon` 新增 `whatsapp|telegram|discord`（`line` 已改官方風格圖示）；`footer.newsletter { placeholder, buttonText, actionUrl?, note?, successText?, pendingText? }`——沒有 `actionUrl` 時直接訂閱品牌電子報（進 CRM），`successText`＝訂閱成功訊息、`pendingText`＝待 Email 確認時的訊息（空＝前端預設）。
> 要自己拼頁面：`site.blocks.catalog { q:"hero" }` 拿 blank，改內容後放進 `sections`。圖片先 `assets.upload`。區塊可帶 `bg: { color?, imageUrl?, overlay 0–0.9, overlayStyle: flat|left|right|top|bottom, focusX?, focusY?, textLight?, parallax? }`——亮照片配白字時用「文字所在側」的漸層（例：文字靠左＝`overlayStyle:"left"`），比整片加深好讀又不會把照片壓暗；直式照片放橫幅用 `focusY` 決定保留哪一段（0＝上緣）。
> immersiveHero／ctaBand 的按鈕連結是 `ctaUrl`／`secondaryUrl`。hlContent 可帶 `category`（只顯示某分類）與 `sort: latest|oldest|title|random`。imageCompare 帶 `projectSlug` 會自動用該作品專案的施工前／後圖（`projects.update` 的 `beforeImageUrl`／`afterImageUrl`）。
> **詢價單**：官網有 `content.source:"projects"` 或 `"services"`（服務項目，資料來自後台「服務報價」）的內容頁時，Menu 右上會出現「詢價」按鈕；訪客可把服務（含加購選項）與作品（當參考、可寫備註）放進同一張詢價單，留姓名＋電話或 Email 送出，品牌在後台「服務報價 › 詢價」收到（站內通知＋Email，可轉報價單）。詢價者會**自動建立 CRM 客戶**（狀態「潛在客戶 prospect」，不是會員、不解鎖會員內容；以 email 或電話去重；案源「官網詢價」、標籤「詢價」、銷售階段 new、互動紀錄＋今天待跟進）；本人之後加入會員／買會員證／付費升級時沿用同一筆升級。服務報價設定關閉「接受詢價」時按鈕隱藏、送出也會被拒。
> **轉換／信任區塊（7 種）**：`compareWall` 前後對比牆（items[{projectSlug|beforeUrl+afterUrl, caption}]、columns 1–3）、`faqList`（`source:"seoFaq"` 直接顯示 site.seo.faq，或 manual items；accordion|twoColumn）、`serviceArea` 服務區域（areas[{name,count,primary,note}]；chips|list|map 台灣縣市方塊圖，新竹／嘉義請寫全名「新竹市／新竹縣」）、`pricingGuide` 價格與流程（factors／steps，不需標價）、`reviewCards` 屋主評價（items[{quote,name,rating,projectSlug}] 帶專案連結與封面；grid|carousel）、`glossary` 材質圖鑑（items[{term,imageUrl,desc}]、collapsible、columns 2–4）、`categoryCards` 分類導覽卡（自動讀作品分類與件數，點進去就是篩選過的作品頁）。`site.blocks.catalog` 每種區塊附 `desc`（樣貌描述）、`items`（建議項數）、`labelMax`（標籤字數上限），選版型前先看 desc。
> **hlContent 視覺樣式** `style`（所有 layout 通用，數值伺服端夾緊）：`imageBlur` 0–20px、`hoverEffect` none|sharpen|zoom|both（sharpen＝滑過變清晰；觸控裝置一律清晰）、`divider` none|line|gap、`dividerColor`（#RRGGBB／rgba）、`radius` none|sm|lg|xl、`aspect` 21/9|3/1|16/9|4/3|1/1、`overlay` 0–0.9（strip 文字底漸層）、`bleed: true`（strip 延伸到視窗左右邊緣）。`gap` 0–48（項目間距 px，設定後覆蓋版型預設；0＝完全貼齊，不必再靠 divider:"none"）。hlContent 的 `limit` 可到 48（目錄的 items 是建議範圍，不是上限）。例：作品滿版橫幅、預設模糊滑過清晰、白色半透明分隔線＝`{ layout:"strip", style:{ imageBlur:8, hoverEffect:"sharpen", divider:"line", dividerColor:"rgba(255,255,255,.4)", radius:"none", bleed:true } }`。
> **電話連結** `site.update { contact: { phoneLinkMode } }`：link（預設，所有裝置可撥）／mobileOnly（只有手機平板產生 tel:，電腦顯示文字不會跳 FaceTime；區塊按鈕的 tel: 在電腦上改成複製號碼）／text（只顯示）。
> **官網內作品詳情**：`/site/<作品頁 slug>/<作品 slug>` 會套官網導覽列、頁尾與主題（作品彈窗右上「在新分頁開啟」就是這個網址）。
> **容器寬度** `theme.layout.containerWidth` 多了 `xwide`（1440px），介於 wide 1200px 與 full 之間。
> **柔和手作區塊（5 種，2026-10-21）**：`spotlightCarousel`（商品輪播 Hero，`slides[{imageUrl, watermark, caption, url}]`、白底照片 `knockoutWhite:true`）、`ornamentHeader`（內頁大字標頭 `word`／`subtitle`／`imageUrl`）、`photoSlider`（`images[{url, caption}]`）、`badgeCards`（`items[{label, title, imageUrl, text}]`）、`storeLocator`（`stores[{name, address, hours, phone, mapQuery, lineUrl, instagramUrl, facebookUrl}]`）。任何區塊的 `sx` 另有 `edgeTop／edgeBottom`（wave／waves／scallop／arch／curve／tilt）＋`edgeSize`／`edgeOverlap`／`edgeFlip`、`imgShape`（circle／oval／arch／blob1–3）＋`imgRing`、`headingDeco`（leaf／squiggle／line／sparkle）、`texture:"paper"`、`splitColor`＋`splitAt`＋`splitFrom`。`hlContent` 另有 `eyebrow`、`filterLayout:"sidebar"`＋`sidebarImageUrl`、`style.imageShape／imageRing／textAlign／titleFont／titleAccent／columns`。設計用法見 hypelink-brand-site-design §7.9。
> **SaaS 產品敘事區塊（5 種，版面拆解自 kickflo.app）**：`floatingUiHero`（柔和漸層面板＋四周漂浮傾斜的產品 UI 卡；`cards[{kind: stat|list|progress|table, title, value, badge, tone: accent|ok|warn|danger, note, rows}]`，rows 每列以「｜」分欄，進度列＝`名稱｜說明｜68%｜右下字`，表格第一列是表頭）、`questionCards`（`eyebrow`＋副色 `eyebrowEn`、三張照片問句卡）、`featureTabsPanel`（淡色面板＋圖示膠囊分頁；`tabs[].icon`：calendar／clock／calculator／chart／alert／hourglass／wallet／users／file／bell／shield／zap／layers／sparkles）、`spotlightRoadmap`（去背人物＋光暈＋卡列、`badge` 如「即將推出」）、`glowCta`（深靛光暈卡）。雙色：頁面 `theme.primary`＝主色、`theme.accent`＝副色。
> **區塊按鈕連到官網自己的頁**：`ctaUrl:"/site/<頁面 slug>"`（例 `/site/apply`）會換成實際官網網址（自訂網域也正確）、同分頁開；外部網址開新分頁。
> **表單區塊 `form` 在官網可送出**：姓名、公司、Email／電話（至少一項）、需求說明 → 進「服務報價 › 詢價」收件匣（source=brand_site）＋站內通知＋Email＋自動建 CRM 潛在客戶；`title` 會附在留言前面區分是哪個表單。
> **事務所區塊（6 種，拆解自台灣會計師／記帳事務所官網）**：`serviceCategoryCards`（服務大類卡：`items[{eyebrowEn, title, icon, imageUrl, subItems[], ctaUrl}]`，icon：audit／tax／calculator／registration／company／government／advisory／growth／legal／court／family／wealth／deal／global／team／compliance）、`serviceFinder`（「當公司…」情境→服務，`stages[]` 篩選膠囊、`items[{stage, situation, service, desc, ctaUrl}]`）、`compareVsTable`（我們 vs 一般做法：`usLabel／themLabel`、`rows[{group, item, us, them}]`）、`officeDirectory`（多據點：`offices[{tag, name, address, phone, fax, email, hours, mapUrl, imageUrl}]`＋`mainPhone／lineUrl`）、`partnerPortraits`（錯落直式人像：`members[{imageUrl, name, role, credential, bio}]`、`stagger`）、`resourceLinks`（常用連結：`groups[{title, links:["名稱｜網址"]}]`）。範本分類 `firm`（事務所）：`hl-meridian`、`hl-kite`、`hl-atlas`。
> **進階樣式 `sx`（每個區塊都可帶）**：外框 `inset`（左右外距 0–160，做成浮起卡片）、`radius` 0–64＋`radiusMode:"top"`（只圓上緣）、`borderWidth` 0–8＋`borderColor`、`shadow: sm|md|lg|glow`、`opacity` 0.1–1、`blend: multiply|screen|overlay|difference|luminosity`、`translateX/Y` ±200、`rotate` ±15、`scale` 0.6–1.4、`texture: grain|grid`＋`textureOpacity` 0.02–0.4；內容 `accent`（覆寫這個區塊的醒目色）、`textColor`、`textAlign`、`textTransform:"uppercase"`、`zoom` 0.7–1.4（字與元件一起縮放）、`letterSpacing` -0.05–0.3em、`lineHeight` 1–2.4、`maxWidth` 320–1800、`padX` 0–160；`customCss`（只作用在這個區塊；直接寫宣告或用 `&` 代表區塊本身）。超出範圍會被夾住、不合法的值會被丟掉。
> **工作室／作品集／活動區塊（10 種，拆解自 Framer 範本）**：`giantWordHeader`（巨字段標 word＋count 上標＋sub＋aside、style plain|invert）、`projectIndexGrid`（設計師專案索引：projects[{name, category, year, description, images[], url}]、columns、densityToggle）、`ticketStrip`（票根：cells[{label, value, tone: light|dark|accent}]、ctaText、code）、`agendaStairs`（議程階梯：days[{tag, date, sessions:["時間｜場次｜講者"]}]）、`cinemaCases`（一案一屏：items[{imageUrl, title, date, location, client, tags[], url}]）、`expandServiceRows`（展開服務列：items[{title, tagline, body, imageUrl, price, metric, metricLabel, subItems[], ctaText, ctaUrl}]、defaultOpen）、`riseCards`（升起編號卡：items[{title, desc, imageUrl}]、tint）、`caseResultCards`（成果見證：items[{company, quote, metrics:["數值｜說明"], name, role, avatarUrl, url}]）、`wordmarkCardHero`（巨字＋人物預約卡：line1, line2, cardImageUrl, cardName, cardRole, availability, priceNote, ctaText, rating, statement）、`imageFillWordmark`（圖填大字：word, fillImageUrl, cornerLeft/Right, subheadline, stats[], tags[]）。新範本：`hl-index`、`hl-shutter`（作品集）、`hl-fabrica`、`hl-mugen`、`hl-ember`（工作室）、`hl-tenora`（活動）。
> **第二批區塊（11 種）**：`deviceHero`（真機外框 Hero：device phone|tablet|laptop、landscape、screenImageUrl、crop 0–60、glow）、`integrationHub`（中央圖示＋左右工具曲線連線：centerLabel、nodes[{name, initials, imageUrl}]）、`quoteMetricRows`（橫式見證長卡：items[{imageUrl, quote, name, role, company, metrics:["數值｜說明"]}]）、`launchSplash`（預告單屏：brand, date, headline, headlineAccent, actionUrl 帶 ?email=, socials）、`imageMarqueeRows`（images[], rows 2|3, speed）、`programSpecRows`（items[{imageUrl, title, desc, specs:["標籤｜內容"], price, badge, ctaText}]）、`waveSteps`（items[{title, desc}] 3–5）、`popoutCards`（items[{title, desc, bullets[], imageUrl 去背, ctaUrl}]）、`profileDeck`（ghostText、items[{imageUrl, name, role, bio}]）、`videoTestimonials`（items[{posterUrl, videoUrl, name, result}]）、`inlineImageHeadline`（lines 每行一句、{1}{2} 膠囊圖、*字* 主色、~字~ 灰；images[]、avatars[]、trustText）。`pricing` 新增 `billing { monthlyLabel, yearlyLabel, note }` 與方案 `priceYearly／periodYearly`（有任一方案填了就出現月繳／年繳切換）。`sx` 新增：`texture: flute|dots`＋`textureScale`、`backdrop: curtain|aurora|spotlight|mesh`＋`backdropColor／backdropPos／backdropIntensity`、`edgeFade: top|bottom|y|x`＋`edgeFadeSize`、`guides: rails|frame`、`overlapTop`（-320–0）＋`zIndex`、`gradFrom／gradTo／gradAngle`（標題漸層字）。
> 官網的設計方法（氛圍三件事、七段骨架、拆解參考網站、產業藍圖）見 **`hypelink-brand-site-design`** skill。
> 動畫出問題要「先關掉先上線」：整站 `site.update { theme:{ motion:{ blocks:false } } }`，或單頁 `site.pages.update { theme:{ animation:{ blocksEnabled:false } } }`；關閉後所有標題與區塊直接顯示。
> 範本的圖片是 HypeLink 自有素材（R2 `library/site-templates/…`），可直接保留；要換成品牌自己的照片就改區塊裡的 `imageUrl`／`bg.imageUrl`。
>
> **區塊資料連動（`source`）**：會一直變的內容（客戶、專案、文章、活動、商品）不要手抄進 items——catalog 帶 `binding` 的區塊（ringCarousel／projectMosaic／masonryLightbox／splitFeature／pinnedCaseScreens／imageMarqueeRows／ledgerRows／team／orbitSystem，以及 2026-11-24 加入的常用清單型區塊 portfolioCards／productCards／cardsStack／timeline／accordionColumns／badgeCards／newsMasonry／postShelf／serviceRows／riseCards／iconToolCards／stickyStackRail／ribbonCurveGallery／cinemaCases／captionReel／uiFeatureCarousel／fragmentStream／archImageStrip／questionCards／marquee）可加 `source: { kind: projects|articles|news|events|products|courses, filter: { categories, tags, featured }, pick, exclude, sort, limit, map, overrides, mode: bound|mixed, detailBase, empty, liveData }`，公開頁在伺服器端解析成 items（SSR 有內容）；**資料發佈即反映，不必 `site.publish`**（`liveData:false` 則隨發佈存快照）。`map` 省略用 `binding.defaultMaps`；token 例 `title`、`summary`、`coverUrl`、`gallery`、`category.parent`、`fields.<key>`、`@detailUrl`、顯示格式 `date:ymd`（2026.11.24）／`date:year`／`price:nt`（NT$1,200），`a|b` 取第一個有值、`"Project {@index:02}"` 樣板、`"=查看專案"` 字面值。orbitSystem 用 `groupBy`（例 `fields.industry`）＋`childrenBy` 自動分組計數。寫入時分類不存在或 token 無效回 `warnings`（source 照存）；先用 **`site.blocks.resolve { section }`** 看解析結果。作品專案配套欄位：`featured`、`gallery`、`customFields`（定義用 `projects.fields.list／set`）、`externalUrl`＋`linkMode: detail|external|none`；分類兩層用 `projects.categories.create／update { parentUuid }`。舊的 `fields`（創意領域字串陣列）與 `customFields` 是不同欄位。

> **catalog `fields` 與 dry_run 的 `invalidFields`**：`site.blocks.catalog` 每個區塊都回 `fields`（欄位型別／enum／required／nullable，陣列用 `items`、巢狀物件用 `fields`，例 `ringCarousel.images[].link`、`tierMatrix.features[].values`）。`site.pages.create／update { dry_run:true }` 會依 `fields` 遞迴驗證並回 `{ valid, invalidFields, ignoredFields, warnings }`：`invalidFields`＝型別或 enum 不符（**正式寫入會被擋**，照訊息改）；`ignoredFields`＝巢狀物件裡沒定義、前台不會用的欄位（不擋但不會生效，通常是欄位名打錯，例 ringCarousel 的連結欄叫 `link` 不是 `url`）；`warnings`＝未見過的頂層欄位或必填缺漏。流程：拿 `blank` 改內容 → dry_run → 清掉 invalid／ignored → 正式寫入。
> **區塊共用欄位（每種區塊都可帶）**：`anchor`（輸出成該區塊的 DOM id；站內連結寫 `#<anchor>` 會平滑捲到這一段，Menu 按鈕、頁尾、其他區塊的 ctaUrl 都能用；只用英數與連字號）、`bg.fixed:true`（桌機 `background-attachment: fixed` 視差，手機自動關）、`bg.parallax`、`entrance`、`minHeight`、`sx`。
> **`code` 區塊的 script**：公開頁掛載時執行一次、區塊卸載（切頁）時清除，所以可以放第三方 embed／widget 初始化；**後台編輯器畫布不會執行 script**（只渲染 HTML／CSS），要看效果請用公開預覽。
>
> **版本與衝突（樂觀鎖）**：後台頁面編輯器儲存走 `PUT brand-site` 帶 `baseVersion`，伺服器比對草稿的 `configVersion`，不符回 `409 SITE_CONFIG_CONFLICT`（附最新草稿）讓編輯器提示「有新版本」。**MCP 的 `site.update`／`site.pages.*`／`site.apply_template` 不帶 `baseVersion`**，一律直接寫入並讓版本 +1——所以使用者若同時開著後台編輯器，下一次儲存會被擋並要求重新載入。開工前提醒使用者先存檔或關掉編輯器，MCP 寫完再回去編輯；MCP 端本身不會收到 409。

#### 官網範本目錄（`site.templates.list` 的 92 個；選範本先看「特色與用途」再對品牌的產業與深淺偏好）

選法：先問使用者產業／想要深色或淺色／有沒有要賣東西或收名單，再從下表挑 1–2 個用 `site.apply_template { key, dry_run:true }` 給他看會變成哪些頁。每個範本都自帶：主色、字體、全站背景（部分是 3D／粒子場景）、內容頁設計（作品／商店等列表長相）與頁尾版型。

| key | 名稱 | 分類／深淺 | 特色與用途 | tags |
|---|---|---|---|---|
| `studio-noir` | Noir 設計工作室 | 工作室 / 代理商／深色 | 黑底、一個燒橙強調色、超大標題與跑馬燈。適合設計／品牌工作室、影像團隊。 | 深色、編輯式、作品集、工作室 |
| `saas-launch` | Launch 軟體產品 | 軟體 / SaaS／深色 | 3D 場景 Hero、Bento 功能格、方案價格與 FAQ。適合 SaaS、App、工具型產品。 | 深色、科技、3D、定價 |
| `relay-automation` | Relay 自動化平台 | 軟體 / SaaS／深色 | 黑底、螢光青檸與一條貫穿全站的 3D 粒子流（會跟著捲動流動）。工作流程產品、開發者工具、SaaS。 | 深色、青檸、粒子流、SaaS、GetLayers |
| `gl-aerra` | Aerra 山屋房產 | 專業服務／淺色 | 單棟高端住宅銷售頁：藍調時刻滿版照、去背房屋 hero、數字、地點、六種買家、預約看房表單。 | 淺色、房地產、極簡、滿版照片 |
| `gl-ai-studio` | Superconscious AI 工作室 | 工作室 / 代理商／深色 | 黑底紫極光的 showreel 型著陸頁：3D 輪播、粒子場景、作品影片軌、人像圖牆、鉻星 CTA。 | 深色、紫色、AI、showreel、3D |
| `gl-altitude` | Altitude 山屋旅宿 | 餐飲 / 空間／深色 | 星空滿版 hero＋名單表單的旅宿策展站：襯線大標、毛玻璃數據條、精選住宿卡。 | 深色、襯線、旅宿、星空 |
| `gl-artefakt` | Artefakt 機能服飾 | 品牌商店／深色 | 黑底像素格＋虹彩外套的 techwear 電商頁：規格清單、四款商品、五層材質、FAQ、電子報。 | 深色、電商、科技、全大寫 |
| `gl-clarix` | Iris 生成藝術 | 軟體 / SaaS／淺色 | 白底極細字＋彩虹漸層線的 AI 創作平台：鉻黑 3D 物件 hero、大字流、玻璃統計卡、訂閱頁尾。 | 淺色、AI、極簡、全息 |
| `gl-codescan` | Codescan 復古訊號工作室 | 工作室 / 代理商／深色 | CRT 電視牆與霧氣的深色創意工作室站：薄荷色空心大標、案例電視輪播、可拖曳團隊卡、關於三卡。 | 深色、復古、CRT、工作室 |
| `gl-creative-director` | Creative Director 個人作品集 | 個人品牌／深色 | 黑底熔岩橘紅的藝術總監個人站：影片 hero、亂碼解碼大標、玻璃卡作品、服務清單、聯絡面板。 | 深色、橘紅、作品集、玻璃 |
| `gl-dantora` | Dantora 整合診所 | 身心 / 健康／淺色 | 薄荷綠的整合式診所站：DNA 場景 hero、五大服務滑軌、視差 banner＋數字、醫師卡、回電表單。 | 淺色、醫療、薄荷綠、圓角 |
| `gl-flora` | Stemline 隱私協議 | 軟體 / SaaS／深色 | 夜藍色蒲公英粒子的敘事式協議站：逐句飛入的故事、數據帶、接入節點 CTA。 | 深色、Web3、詩意、粒子 |
| `gl-forma` | Forma 單屏詢價 | 工作室 / 代理商／淺色 | 淺灰紫的 bento 式單屏：雙行大標、詢價表單、紫色山谷主圖、三張底卡（數據／文案／作品 CTA）。 | 淺色、紫色、極簡、bento |
| `gl-halden` | Halden 北歐家具 | 品牌商店／淺色 | 奶油底、紅色巨字的編輯風家具型錄：宣言、九個分類、商品卡、實景房間、一年四封信。 | 淺色、家具、編輯式、紅色 |
| `gl-house` | Keld 建築工作室 | 專業服務／深色 | 霧中海岸木屋的電影式建築站：三段巨字、Echo 專案、三個數字、showreel、客戶故事、木屋照頁尾。 | 深色、建築、電影感、霧 |
| `gl-longplay` | long.play 錄影帶數位化 | 專業服務／深色 | 晚霞草原上的復古電視 hero：手寫體標題、格式清單、流程、價格、隱私承諾。 | 深色、懷舊、服務、手寫 |
| `gl-lumea` | Lumea 創意工作室 | 工作室 / 代理商／深色 | 深色 void 裡的漂浮岩島與體積光：襯線大標、玻璃導覽、作品三欄、提案輸入 CTA。 | 深色、襯線、體積光、工作室 |
| `gl-new-era` | New Era 數據平台 | 軟體 / SaaS／深色 | 深空粒子的 SaaS 敘事：球體 hero、三張玻璃數據卡、成長宣言、生態系 CTA。 | 深色、粒子、SaaS、玻璃 |
| `gl-ridgeline` | Ridgeline 屋頂工程 | 專業服務／淺色 | 真實工地攝影的在地承包商站：狀態列、宣言＋數字、四項服務、四步驟、近期作品、預約勘查表單。 | 淺色、工程、在地服務、表單 |
| `gl-stride` | Stride 金融科技 | 軟體 / SaaS／淺色 | 藍色電漿 hero 與鉻金屬的 fintech 站：logo 跑馬燈、宣言、bento 數據、四欄揭圖、3D 作品堆疊、產品卡、表單。 | 淺色、藍色、fintech、3D |
| `gl-vesper` | Vesper 互動引擎 | 軟體 / SaaS／深色 | 深紫粒子的 HUD 式產品發表頁：粒子球 hero、四欄數據、四角標題、白色說明卡、FAQ、聯絡藥丸。 | 深色、紫色、HUD、粒子 |
| `gl-wanderlust` | Wanderlust 精品旅遊 | 餐飲 / 空間／深色 | 北歐荒野的電影感旅遊站：空拍 hero、拍立得目的地牆、哲學宣言、四種旅行方式、分層山景 CTA。 | 深色、旅遊、拍立得、襯線 |
| `gl-artist` | Nomura 生成藝術家 | 作品集／淺色 | 白底單色的藝術家作品集＋限量版畫販售：襯線大標、黑白作品、原則、流程、收藏購買與 FAQ。 | 淺色、黑白、藝術家、襯線、版畫 |
| `gl-dringle` | Dringle 品牌工作室 | 工作室 / 代理商／淺色 | 淡藍灰底＋紫色玻璃面板的單屏 hero，接服務、作品、團隊與見證。 | 淺色、紫色、工作室、玻璃 |
| `gl-gring-x` | GringX 數據決策 | 軟體 / SaaS／深色 | 純黑＋電光藍星雲球的 AI 決策層 landing：hero 指標、服務、流程、團隊、見證、CTA。 | 深色、藍色、AI、SaaS |
| `gl-helion` | Helion 品牌重力 | 工作室 / 代理商／深色 | 藍黑深空粒子的品牌工作室：鏡像漸層大標、四格服務、橫向時間軸、案例卡與收尾表單。 | 深色、藍色、粒子、工作室 |
| `gl-lumen` | Lumen 數位銀行卡 | 軟體 / SaaS／深色 | 夜海月光中的紫色簽帳卡：海報式 hero、卡片特寫、服務 bento、流程、數據與 CTA。 | 深色、紫色、fintech、卡片 |
| `gl-lumora` | Lumora 精準工作室 | 工作室 / 代理商／淺色 | 暖灰編輯風工作室：游標揭露的雙色人像 hero、宣言、We/Build/Better、作品、服務清單、數據。 | 淺色、編輯式、燒橙、工作室 |
| `gl-marcus-vane` | Vane 創辦人個人站 | 個人品牌／深色 | 近黑底＋電光橘的創業家個人主頁：出血人名 hero、跑馬燈、原則、四家公司、數據、推薦語。 | 深色、個人品牌、橘紅、大字 |
| `gl-northwall` | Northwall 建築營造 | 專業服務／深色 | 暮光混凝土建築攝影的營造公司站：滿版 hero＋數據、分類清單、三大案型、五步流程、團隊、表單。 | 深淺交替、建築、營造、攝影 |
| `gl-vexon` | Vexon AI 系統 | 軟體 / SaaS／深色 | 深色科技 AI 產品頁：粒子光球 hero、Signal / Pattern / Action 三特色、團隊與 CTA。 | 深色、青色、AI、粒子 |
| `gl-gravity` | Gravity 數位工作室 | 工作室 / 代理商／淺色 | 白底上掉落彈跳、聚成心形的 pastel 玻璃球（捲動驅動 3D 場景）：極簡大標、動力學卡、作品、CTA。 | 淺色、3D、玩味、工作室 |
| `hl-dash` | Dash 外送菜單 | 餐飲 / 空間／淺色 | 外送／自取餐飲的菜單型首頁：俯拍餐點 hero、分類磚、附圖餐點卡、送達數字、三步驟、據點時鐘。適合便當、丼飯、輕食、飲料店。 | 淺色、餐飲、外送、菜單 |
| `hl-encore` | Encore 演唱會 | 活動 / 社群／深色 | 單場演唱會／巡演售票頁：舞台攝影滿版 hero、開演倒數、城市跑馬、早鳥／一般／VIP 票種、歷年場次、卡司、FAQ。 | 深色、演唱會、倒數、票種 |
| `hl-lumina` | Lumina 課程平台 | 課程 / 教育／淺色 | 多課程的線上學習平台首頁：書桌攝影 hero、課程分類磚、影片／直播／社群三分頁展示、學習方式帳本、學員聲音、月／年／終身方案。 | 淺色、課程、訂閱、平台 |
| `hl-margin` | Margin 電子報 | 個人品牌／淺色 | 個人寫作／電子報的首頁：宣言式 hero、訂閱條、最新一期節錄、往期軌道、讀者數字與回信。米紙底、宋體、深綠單色。 | 淺色、電子報、寫作、宋體 |
| `hl-ripple` | Ripple 募款 | 專業服務／淺色 | 非營利／募款頁：田野攝影 hero、成果數字、三個影響力故事、每月捐款滑桿（拉到想支持的棵數直接看金額）、透明度 FAQ。 | 淺色、非營利、募款、定期定額 |
| `hl-corner` | Corner 街角小店 | 品牌商店／淺色 | 有實體店的選物小店：店內攝影 hero、可點貨架（熱點標價）、商品卡、店主故事、地圖卡與營業時間、小店日常。 | 淺色、選物店、實體店、在地 |
| `hl-inko` | Inko 插畫家 | 作品集／淺色 | 插畫家作品集：扁平編輯插畫 hero、客戶跑馬、六格作品、關於、委託項目與流程、客戶聲音。奶油紙底、珊瑚粉單色。 | 淺色、插畫、作品集、委託 |
| `hl-frame` | Frame 動畫師 | 作品集／深色 | 動畫／動態設計師作品集：定格序列 hero、動態標題、分鏡對完成畫面的滑桿對比、作品軌道、製作流程、數字與客戶。近黑底、電光黃單色。 | 深色、動畫、動態設計、作品集 |
| `hl-poly` | Poly 3D 建模師 | 作品集／深色 | 3D 建模／渲染師作品集：可轉動的 .glb 模型 hero、數字、三個可互動模型的畫廊、渲染欄、製作管線、白模對完成的滑桿。石墨黑底、青色單色。 | 深色、3D、建模、作品集 |
| `hl-ink` | Ink 文字工作者 | 作品集／淺色 | 文案／撰稿／編輯的作品集：以字為主的 hero、服務字帶、作品清單（類別／年份／標籤）、一段節錄、宣言、客戶聲音與合作流程。紙白底、酒紅單色、宋體。 | 淺色、文字、文案、宋體 |
| `hl-atelier` | Atelier 室內設計師 | 作品集／淺色 | 室內設計工作室作品集：空間攝影 hero、hover 預覽的住宅／商業／餐旅分類清單、三個專案欄、設計流程、數字、改造前後滑桿。灰米底、陶土單色。 | 淺色、室內設計、空間、作品集 |
| `hl-lens` | Lens 影像創作者 | 作品集／深色 | 攝影／影像創作者作品集：置中大字滿版 hero、照片皮帶、系列拍立得牆、關於、拍攝方案。近黑底、琥珀單色。 | 深色、攝影、影像、作品集 |
| `hl-orbit` | Orbit 顧問個人品牌 | 個人品牌／淺色 | 企業顧問／講師的個人站：窗邊人像 hero、三個服務、數字、演講與著作、客戶聲音、預約諮詢。海軍藍、紙感。 | 淺色、顧問、講師、個人品牌 |
| `hl-halo` | Halo 健身教練 | 個人品牌／深色 | 一對一／小班健身教練：暗房聚光 hero、訓練方式、方案、學員改變、常見問題。近黑、琥珀單色。 | 深色、健身、教練、個人品牌 |
| `hl-quill` | Quill 作家 | 個人品牌／淺色 | 小說家／散文作者的個人站：書桌靜物 hero、著作清單、節錄、活動行程、訂閱。紙白、鼠尾草綠、宋體。 | 淺色、作家、書籍、宋體 |
| `hl-pulse` | Pulse 音樂人 | 個人品牌／深色 | 獨立音樂人／製作人：夜間工作室 hero、最新發行、演出行程倒數、作品牆、合作洽詢。近黑、紫紅。 | 深色、音樂、製作人、演出 |
| `hl-bloom` | Bloom 插花老師 | 個人品牌／淺色 | 花藝老師／工作室：工作桌 hero、課程、作品、季節花材、報名。奶白、腮紅粉。 | 淺色、花藝、課程、工作室 |
| `hl-pixel` | Pixel 獨立開發者 | 個人品牌／深色 | 獨立開發者／indie hacker：夜間桌面 hero、產品清單、數字、開發日誌訂閱、聯絡。深色、青色、等寬字。 | 深色、開發者、產品、等寬 |
| `hl-reel` | Reel 影片創作者 | 作品集／深色 | 影片導演／剪接師：攝影機剪影 hero、作品影格軌道、服務、客戶跑馬、合作。近黑、橙色、電影感。 | 深色、影片、導演、作品集 |
| `hl-canvas` | Canvas 畫家 | 作品集／淺色 | 畫家／視覺藝術家：畫室 hero、作品瀑布、展覽紀錄、關於、收藏洽詢。灰白、赭色、襯線。 | 淺色、繪畫、藝術家、作品集 |
| `hl-thread` | Thread 時尚設計師 | 作品集／淺色 | 獨立服裝設計師：工作室 hero、系列 lookbook、細節、訂製流程、預約。象牙白、純黑、襯線大字。 | 淺色、時尚、服裝、Lookbook |
| `hl-voice` | Voice 配音員／Podcaster | 作品集／深色 | 配音員或 Podcast 主持人：麥克風 hero、節目／作品、聲音類型、合作方案、訂閱。深褐、琥珀。 | 深色、配音、Podcast、聲音 |
| `hl-forge` | Forge 陶藝／手作職人 | 作品集／淺色 | 陶藝或手作職人：拉坯 hero、作品、窯燒紀錄、工作坊課程、線上購買。米白、陶土色。 | 淺色、陶藝、手作、工作坊 |
| `hl-lumeo` | Lumeo UI／UX 設計師 | 作品集／淺色 | 產品設計師：工作桌 hero、案例研究卡、流程、工具、客戶聲音、聯絡。白底、薰衣草紫。 | 淺色、UI/UX、產品設計、案例 |
| `hl-ledger` | Ledger 財務 SaaS | 軟體 / SaaS／淺色 | 中小企業財務／發票 SaaS：產品截圖 hero、信任帶、三個功能分頁、數字、客戶、三方案、FAQ。白底、翡翠綠。 | 淺色、SaaS、財務、B2B |
| `hl-beacon` | Beacon 客服 SaaS | 軟體 / SaaS／淺色 | 客服／Help desk SaaS：收件匣截圖 hero、整合磚、功能、數字、客戶、定價。白底、天藍。 | 淺色、SaaS、客服、B2B |
| `hl-nimbus` | Nimbus 開發者工具 | 軟體 / SaaS／深色 | Developer tool／平台：終端機 hero、程式碼感跑馬、三個功能、工作流程 hero、用量定價滑桿、文件 CTA。黑底、紫色、等寬字。 | 深色、SaaS、開發者、等寬 |
| `hl-canopy` | Canopy 團隊協作 SaaS | 軟體 / SaaS／淺色 | 專案／團隊協作工具：看板 hero、分類磚、三個功能、數字、團隊聲音、每人計價、FAQ。暖白、珊瑚。 | 淺色、SaaS、協作、團隊 |
| `hl-signal` | Signal 數據分析 SaaS | 軟體 / SaaS／深色 | 產品分析／數據平台：數據牆 hero、儀表板 widget 區塊、三個功能、整合、客戶、定價。黑底、青色。 | 深色、SaaS、數據、分析 |
| `hl-harbor` | Harbor 預約排程 SaaS | 軟體 / SaaS／淺色 | 給沙龍／診所／工作室的預約 SaaS：桌面 hero、三步驟、功能、產業磚、客戶、定價。白底、藍綠。 | 淺色、SaaS、預約、店家 |
| `creator-portfolio` | Folio 創作者作品集 | 作品集／淺色 | 白底編輯式版面、襯線大標與 3D 輪播作品牆。適合攝影師、插畫家、建築與設計師。 | 淺色、編輯式、作品集、襯線 |
| `cafe-brew` | Brew 咖啡館 | 餐飲 / 空間／淺色 | 暖色、3D 產品 Hero、菜單卡片與據點時鐘。適合咖啡館、烘焙、小型零售。 | 暖色、餐飲、3D、零售 |
| `course-academy` | Academy 線上課程 | 課程 / 教育／淺色 | 課程列表、學習路徑時間軸、講師與學員見證。適合線上課程、工作坊、顧問培訓。 | 淺色、教育、課程、見證 |
| `event-conference` | Summit 活動／論壇 | 活動 / 社群／深色 | 強烈的影片 Hero、議程時間軸、講者牆與倒數。適合年會、論壇、快閃活動與社群聚會。 | 深色、活動、倒數、講者 |
| `ecommerce-drop` | Drop 品牌商店 | 品牌商店／淺色 | 亮色玩趣、商品格與新品發售倒數。適合 D2C 品牌、選物店、周邊商品。 | 淺色、玩趣、商城、新品 |
| `agency-motion` | Motion 行銷代理商 | 工作室 / 代理商／深色 | 高速流光 Hero、超大字跑馬燈、成果數據與服務展開欄。適合行銷／廣告代理商、成長顧問。 | 深色、強烈、數據、代理商 |
| `wellness-calm` | Calm 身心空間 | 身心 / 健康／淺色 | 柔和自然、留白多、預約導向。適合瑜伽、冥想、按摩、心理諮商與診所。 | 淺色、自然、預約、沉靜 |
| `restaurant-fine` | Ember 餐廳 | 餐飲 / 空間／深色 | 火光影片 Hero、金色強調、菜單與訂位。適合餐廳、酒吧、私廚與宴會空間。 | 深色、精品、餐飲、訂位 |
| `personal-brand` | Voice 個人品牌 | 個人品牌／淺色 | 顧問／講者／創作者的個人官網：關於、服務、專欄與訂閱。清爽淺色。 | 淺色、顧問、專欄、訂閱 |
| `real-estate` | Aerra 建築／房產 | 專業服務／淺色 | 白底、大量照片、玻璃感卡片。適合建案、建築事務所、室內設計與不動產。 | 淺色、攝影、建築、精品 |

> 範本的區塊順序見 `site.templates.list` 回傳的 `pages[].sectionTypes`；要改文案用 `site.pages.get` 取 sections 改字後 `site.pages.update` 整組寫回。

### Webhook 出站事件（🪄 Max 方案，scope 仍為 `homeinfo:*`）
讓 HypeLink 在事件發生時反向推 HTTP 給你的 endpoint（訂單、報名…）。**這是 Max 方案功能**。

| Tool | Scope | 說明 |
|---|---|---|
| `webhooks.list` | read | 列出 endpoints |
| `webhooks.event_types` | read | 可訂閱的事件型別清單 |
| `webhooks.create` | write | 新增 endpoint（`{ url, eventTypes[] }`）—— 非 Max 方案回 `403 SCOPE_DENIED` |
| `webhooks.update` | write | 更新（改訂閱 / 啟停）—— 啟用同樣需 Max |
| `webhooks.delete` | write | 刪除（兩階段確認） |
| `webhooks.rotate_secret` | write | 輪換簽章密鑰 |
| `webhooks.test` | write | 發測試事件 —— 需 Max |
| `webhooks.list_deliveries` | read | 投遞紀錄 |
| `webhooks.redeliver` | write | 重送某筆投遞 |

> 非 Max 方案：`list / list_deliveries / event_types` 仍可讀（只是不會有事件 fire）；`create / update(enable) / test` 會回 `SCOPE_DENIED`。
> 事件共 13 種：活動 7 種（`event.*`）、連結／profile 4 種、以及 **`module.comment.created`**（留言板／Q&A 有新留言）與 **`module.lead.created`**（洽詢表單／E-mail 訂閱／快速 Pitch 有興趣，payload `tag` 區分）。想「有人留言就通知我」就訂這兩個。另有預約事件 `reservation.created／confirmed／cancelled／rescheduled／completed／no_show`（payload 不含預約者個資；完整清單以 `webhooks.event_types` 為準）。
> 出站事件規格與簽名格式見官方文件 <https://hypelink.app/docs/ai/webhook>。

## Resources（自動上下文）

可用 `@hypelink://...` attach 讓 Claude 自動拉完整狀態：
`hypelink://brand/profile`、`hypelink://brand/overview`、`hypelink://brand/folders`、`hypelink://brand/folders/{id}`（該分頁的 links + modules）。

## 推薦工作流程

1. **開場先 `homeinfo.get_overview`** —— 沒有上下文不要直接 mutate。
2. **任何寫入前先 `dry_run: true`** → 把 changes 摘要給使用者確認 → 同意後移除 dry_run 正式執行。
3. **`*.delete` 兩階段**：第一次回 `{ confirmToken }` + 將刪除的摘要 → 第二次帶 `confirmToken` 執行。
4. **調順序用 `*.reorder { orderedIds }`**，不要用 N 次 update。
5. **`design.put` 一律先 `design.get`** 取基底，只改必要欄位；設計改完記得 **`design.publish`**，否則公開頁不會變。
6. 回 `SCOPE_DENIED` → 請使用者在 dashboard 重新產生帶足 scope 的 token。

### 範例：一鍵把空品牌頁填成「公司品牌」雛形
1. `homeinfo.get_overview` 看現況（避免重複）。
2. `profile.update`（dry-run → 確認）寫 name / description / seo。
3. `folders.create` ×3：關於我們 / 產品與服務 / 聯絡我們（記下回傳的 folderId）。
4. 每個分頁 `links.create` 放示範連結、`modules.add` 放 richtext / text-btn / inquiry-form。
5. `socials.set` 補社群。
6. 最後 `homeinfo.get_overview` 複查。
> 後台已有「公司品牌」內容樣板（新建品牌時套用）；MCP 這裡是對既有品牌補內容時的等價流程。

## 安全規則（務必遵守）

1. **永遠 dry-run 後才寫**（除非使用者明確說直接執行）。
2. **不要產生「整個改掉」的提案**：例如「重寫所有連結」應拆成「先 list → 逐項精準改」。`design.put` 尤其危險（整包替換）。
3. **存取門檻變更**需使用者明確同意才設 `acknowledgeAccessChange: true`。
4. **不存 token**：只走 MCP transport；不要把 token 印到 chat / 寫檔 / 進 git。
5. **schema 不確定** → `tools/list` 拉最新，不要猜。

## 常見錯誤碼

| Code | 處理 |
|---|---|
| `SCOPE_DENIED` | token 缺 scope；請使用者重新產生 |
| `RATE_LIMIT` | 約 60 req/min；等 30 秒重試 |
| `VALIDATION_FAILED` | 看 message：會列出「未知欄位＋可用欄位」或「不是有效值＋可用值」，照著改即可；enum 也可查 `site.blocks.catalog` 的 `enums` |
| `NOT_FOUND` | id 不存在；先 `list` 確認 |
| `CONFLICT_DIRTY_BASELINE` | 後台被他人同時改；先 `get_overview` 重抓再試 |
| `CONFIRM_REQUIRED` | delete 未帶 `confirmToken`；先 dry-run 取得 |

## 與 dashboard 的關係

MCP 對首頁資訊 / 設計的任何寫入都會：寫入既有 entities、觸發 `revalidateBrandPublicCache`（與 dashboard 儲存同 pipeline）、寫一筆 `mcp_audit_log`（owner 可在後台查）。CLI / AI 與 dashboard 的修改會**立即互相反映**。

> 活動（events）相關操作見另一支 skill：`hypelink_claude_skill/hypelink-event-mcp/SKILL.md`。

## 無障礙設計（WCAG 2.2）

客戶想讓官網「符合無障礙 A／AA／AAA」時，全程都能用 MCP 完成：

1. `site.blocks.catalog`（可 `includeBlank:false`）：每個區塊有 `a11y: { level, aaa, note }`。`level`＝預設呈現的等級（幾乎都是 AA；`code` 自訂 HTML 為 none）；`aaa: true`＝AAA 模式下會切換成該區塊的 AAA 版本。
2. **圖片替代文字**：區塊加 `alts: { "<圖片原始網址>": "替代文字" }`，`""` ＝裝飾性圖片。網址要跟區塊欄位裡的原始網址完全一致（不是 /_next/image）。描述圖片傳達的內容；Logo 寫品牌名。
3. **影音字幕／逐字稿**（有人聲的影片是 A 級必要）：區塊加 `mediaA11y: { "<影音原始網址>": { captionsUrl, captionsLang, transcript, audioDescUrl, signUrl } }`。`captionsUrl` 要是 WebVTT 的 https 網址（.srt 檔請客戶在前台上傳，會自動轉 vtt）；沒有字幕檔時至少填 `transcript`（逐字稿純文字）。YouTube／Vimeo 字幕在該平台開啟，這裡補逐字稿。
4. **內容語言**：`site.update` 的 `theme.lang`（zh-Hant、en、ja…）→ `<html lang>`（3.1.1）。
5. **模式**：`site.update` 的 `theme.a11y.level`，再 `site.publish`。
   - `A`／`AA`：隱藏 `a11y.level` 未達的區塊。
   - `AAA`：區塊切換成 AAA 版本（不隱藏）——無自動動態（輪播全部列出、3D 改靜態圖）、按鈕 44px、對比 7:1、子頁麵包屑、表單送出前確認；只有 `aaa:false` 的區塊被隱藏。
6. 平台已自動處理：焦點框、「暫停動態」按鈕、減少動態、跳到主要內容、表單標籤、主色按鈕對比（不足時自動微調主色明度）。
7. 內容層仍需配合：自訂文字／背景色對比、連結文字避免「點此」、richtext 可用 `<abbr title>`（縮寫）、`<ruby>`（讀音）、`<span lang="en">`（外語段落）。

## 自動帶入數字與年份（token）＋發佈前檢查（2026.12.02）

區塊任何文字欄位、自由排版節點文字都能寫 token，公開頁由伺服器用品牌真實資料換掉：
- 數量：`{count:projects}`、`{count:projects|category=講座分享}`（分類名稱或 slug）、`{count:projects|tag=日本}`；`articles`／`events`／`products`／`courses`／`news` 同樣寫法。
- 年份：`{years:projects}`（例 2019–2025）、`{since:projects}`、`{until:projects}`、`{year}`。
- 單筆欄位（一張卡片綁一件專案）：`{project:<slug或uuid>.title|summary|coverUrl|url|date|year|client|category}`，也有 `article:`／`event:`／`product:`／`course:`／`news:`。
- 冒號後不能有空格；寫錯會原樣顯示。**寫入或試跑後看回應的 `displayPreview.shows`**（實際顯示的文字）與 `unresolved`，不要只看 ok。
- 可綁資料的區塊要指定哪幾件：`source.pick: ["slug", …]`。

發佈流程：`site.check`（修掉 error：斷連結、找不到的錨點、按鈕沒連結、空圖、換不掉的 token、對比不足）→ `site.publish`（回應的 `preflight` 再確認一次）→ 打開公開頁截圖看過。後台寫入成功不代表畫面正確。

