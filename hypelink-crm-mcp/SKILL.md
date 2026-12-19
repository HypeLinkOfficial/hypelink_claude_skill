---
name: hypelink-crm-mcp
description: 透過 HypeLink MCP server 經營品牌的 CRM（商業工具 › CRM）與會員經營——客戶主檔與跟進（備註、互動、銷售階段、關心程度、下次跟進）、標籤庫、CRM 分類、自訂欄位、分群（segments）、儀表板與行事曆、把名單神器的名單轉成客戶，以及會員等級與權益（crm.tiers.*）、品牌點數（設定／規則／流水／發點／點數碼 crm.points.*）、優惠券查詢、加入方式設定。當使用者要用 Claude 經 /mcp 查客戶、記錄拜訪、推進銷售階段、整理標籤與分群時使用。也能管理客戶的個人小硬碟（檔案上傳、備註、標籤、資料夾 crm.files.*）。會扣 SP 的 AI 功能與群發送出仍在 dashboard。
---

# Skill：HypeLink CRM MCP 操作

> 版本 2026.12.19 · 這版改了什麼見 repo 根目錄 `CHANGELOG.md`

透過 **HypeLink MCP server** 經營一個品牌的 **CRM**（dashboard：商業工具 › CRM），scope `crm:read` / `crm:write`。

> 名單神器（名單匣）、商城、課程、聯盟見 `hypelink-commerce-mcp`；活動報名者見 `hypelink-event-mcp`。

## 何時使用

- 「把銅牌會員的權益改成生日禮＋95 折」「新增一個金卡等級，門檻 3000 點」→ `crm.tiers.*`（**不要用 design.put 改 memberTiers**，那不會生效）
- 「發 50 點給這三位會員」「建一個 SUMMER 點數碼」→ `crm.points.*`

- 「幫我查采婕這個客戶，最近有哪些互動」
- 「把丈量表單進來的名單建成客戶，標成『已聯絡』」
- 「今天拜訪完王小明，記一筆互動並把階段改成報價中」
- 「列出本週要跟進的客戶」「哪些客戶超過 30 天沒聯絡」
- 「建一個『高意向 + 台北』的分群，看有幾個人」
- 「把所有 tag 為 inquiry 的客戶加上『Q4 活動』標籤」

## 重要前提與邊界

- token 綁定單一品牌，呼叫工具**不需**帶 hypeId。
- Server：`POST https://api.hypelink.app/mcp`，`Authorization: Bearer hl_pat_<token>`。
- **不開放**（請引導到 dashboard）：CRM AI 助理、身份調查、名片 OCR、個人化群發生成與送出、生日禮物建議（皆扣 SP）；CSV 匯入；提醒設定。
- 客戶資料屬個資：只在使用者明確要求時輸出 email／電話，摘要時以姓名與階段為主。

## Scope

| Scope | 範圍 |
|---|---|
| `crm:read` | 客戶列表與詳細、標籤庫、分類、自訂欄位定義、分群與人數、儀表板、行事曆、會員等級、品牌點數設定／流水／排行、點數碼、優惠券、加入設定 |
| `crm:write` | 建立／更新／刪除客戶、備註與互動、標籤庫／分類／欄位／分群管理、名單轉客戶、會員等級與升級規則、品牌點數設定與發點、點數碼、加入設定 |

**客戶數上限（每個品牌）**：Free 100、Creator 300、Pro 9,999、Max 30,000、Enterprise 100,000。新增或匯入回「客戶數已達方案上限」時不要重試，請使用者升級方案或自行決定刪除哪些客戶；大量匯入先用 `dry_run` 看有幾筆會超過。

部分寫入工具支援 `dry_run: true`（inputSchema 有才支援）；破壞性操作一律兩段 `confirmToken`（5 分鐘內帶回＋相同參數）。

---

## 一、客戶（`crm.members.*`）

| Tool | Scope | 說明 |
|---|---|---|
| `crm.members.list` | read | 分頁列表；`q` 關鍵字、`status`、`kind`(person/company)、`careLevel`、`stage`、`category`、`tag`、`followUp`(overdue/today/due/week/scheduled/none)、`fanLevel`(normal/regular/super/ultra/none)、`fanMin`(0~100)、`tier`（等級 key 或名稱）、`sort`（含 `fan_desc` 鐵粉指數高→低）；每筆帶 `fanScore`／`fanLevel`。欄位排序與篩選見下方「任意欄位排序與篩選」 |
| `crm.members.get` | read | `{ memberUuid }` 完整資料：標籤、分類、自訂欄位、備註、互動紀錄、活動時間軸、購買紀錄、關係人 |
| `crm.members.create` | write | `{ name, email?, phone?, lineId?, instagram?, kind?, description?, preferences?, birthday?, careLevel?, salesStage?, tags?, categories?, customFields?, nextFollowUpAt?, nextFollowUpReason?, city?, source?, referrerMemberUuid?, companyMemberUuid?, companyInfo?, newsletterOptIn?, avatarUrl?, photos?, relationContacts?, purchasedProducts?, addReferenceLinks? }`；寫入「資料」欄位見下方說明 |
| `crm.members.update` | write | `{ memberUuid, ...同上, status?, tier? }` 部分更新；`tier`＝等級 key（`crm.tiers.get`）或名稱，等同後台「設定等級」（手動授權；付費／自動升級授權不受影響，生效等級取最高者）；`tags` / `categories` 整組取代；`salesStage: null` 清除；`customFields` 只更新給定 key |
| `crm.members.add_note` | write | `{ memberUuid, content }` |
| `crm.members.update_note` / `delete_note` | write | `{ memberUuid, noteId, content }` 修改、`{ memberUuid, noteId }` 刪除；`noteId` 來自 `crm.members.get` 的 `notes[].id`。刪除為兩階段確認、無法復原，先跟使用者確認是哪一則 |
| `crm.members.add_interaction` | write | `{ memberUuid, type, note?, occurredAt? }`；type 例 call / meeting / email / line / visit / other；會更新最近互動與互動分數 |
| `crm.members.delete` | write | 兩階段確認 |
| `crm.members.import` | write | `{ members: [{ name?, email?, phone?, lineId?, birthday?, tier?, tags?, categories?, source?, note? }], updateExisting?, dry_run? }` **批次匯入或更新（upsert）**，一次最多 **2000 筆**，與後台「會員 › 匯入 CSV」同一套邏輯。判重 email → phone → lineId；新會員 status=active、joinSource=import；既有會員 `updateExisting:true` 才更新（只覆寫有給的欄位，`tags`／`categories` **合併**不洗掉、`note` 追加為備註、潛在客戶／審核中升為正式會員），否則略過。`tier` 可填等級 key 或名稱。回 `{ created, updated, skipped, errors, rows:[{ row, action, memberUuid?, reason? }] }`。**建議先 `dry_run:true`** 看每列動作再正式執行。匯入的 email 若有 HypeLink 帳號，該使用者登入後即為品牌會員 |
| `crm.members.bulk_create` | write | `{ members: [...], dry_run? }` 一次最多 **500 筆**，每筆欄位同 `create`；逐筆執行、逐筆回報（`results[].ok`），某筆失敗不影響其他筆。超過 500 筆請分批 |
| `crm.members.bulk_update` | write | `{ updates: [{ memberUuid, ...欄位 }], dry_run? }` 一次最多 500 筆，逐筆回報；`tags`／`categories` 整組取代，先 `get` 讀現值合併 |
| `crm.members.bulk_delete` | write | `{ memberUuids: [...] }` 兩階段確認，一次最多 500 筆 |

**銷售階段**：`new → contacting → scheduled → visited → quoting → won / lost`。
**關心程度**：`low / medium / high`。列表回傳另含系統算的 `intentTier`（visitor / engaged / lead / high_intent / priority_lead）與 `lifecycleStage`，這兩個是唯讀。

### 寫入「資料」分頁的欄位

1. 先 `crm.fields.list`：`fields` 是品牌自訂欄位（key、型別、選項），`presetKeys` 是系統內建的銷售檔案（方案、痛點…）與投保資料 key。
2. 用 `crm.members.update { memberUuid, customFields: { "方案": "Pro 年繳", "budget": 50000 } }` 寫入；只動有給的 key，`null` 清除。
3. key 或值不合規會整筆擋下並說明原因，不會靜默略過。沒有的欄位先用 `crm.fields.create` 建立。
4. `companyInfo` 是合併更新；`photos`、`relationContacts`、`purchasedProducts`、`tags`、`categories` 是整組取代，先 `get` 讀現值。

### 任意欄位排序與篩選

`crm.members.list { sortBy:'totalSpending', sortDir:'desc', colFilters:[{ key:'city', op:'contains', value:'台北' }] }`

- key：name、contact、email、phone、lineId、instagram、city、company、kind、birthday、description、preferences、member、status、stage、care、tags、lastTouch、followUp、followUpReason、source、newsletter、fan、points、brandPoints、totalSpending、interactionScore、level、joinedAt，或 `cf:<自訂欄位 key>`。`tier`、`funnel` 只能排序（篩等級用 `tier` 參數）。
- op：`contains`、`eq`、`gt`、`gte`、`lt`、`lte`、`in`（value 為陣列，`"none"`＝未填）、`empty`、`not_empty`。多個條件同時成立；最多 20 個。
- 空值一律排最後。

### 個人小硬碟（`crm.files.*`）

| Tool | Scope | 說明 |
|---|---|---|
| `crm.files.list` | read | `{ memberUuid, tag?, q? }` 檔案（備註、標籤、資料夾、會員是否可見、`pdfLocked`）與資料夾清單；`storage` 是品牌總容量（所有客戶合計） |
| `crm.files.get` | read | `{ fileUuid }` 單一檔案與短效下載連結；文字檔附內容 |
| `crm.files.upload` | write | `{ memberUuid, url 或 data(base64) 或 text, fileName?, pdfPassword?, notes?, tags?, folderUuid?, visibleToMember? }` 三種來源擇一（`data` 必填 fileName）：網址 25MB、base64 2MB、文字 1MB。**預設會員看不到** |
| `crm.files.update` | write | `{ fileUuid, fileName?, notes?, tags?, folderUuid?, visibleToMember? }`；`tags` 整組取代。設 `visibleToMember:true` 前先跟使用者確認 |
| `crm.files.remove_pdf_password` | write | `{ fileUuid, pdfPassword? }` 解除 PDF 的開啟密碼與使用限制（列印／複製／編輯）；只有使用限制時不用帶密碼。PDF 有數位簽章時簽章會失效，先向使用者確認；密碼錯誤時檔案不變。上傳時也可直接帶 `pdfPassword`。**密碼只能由使用者提供，不要猜**；平台不儲存密碼 |
| `crm.files.delete` | write | 兩階段確認，無法復原 |
| `crm.files.folders_create` / `folders_update` / `folders_delete` | write | 資料夾新增／改名／刪除（刪除兩階段確認，裡面的檔案與子資料夾移到上一層） |

## 二、標籤庫、分類、自訂欄位

| Tool | Scope | 說明 |
|---|---|---|
| `crm.tags.list` / `create` / `update` / `delete` | read / write | 品牌標籤庫：`{ label, tagKey?, color?, category?, description? }`；客戶身上的 `tags` 用 label 或 tagKey。建立受方案配額限制 |
| `crm.categories.list` / `create` / `update` / `delete` | read / write | CRM 分類：`{ name, color? }`；改名會同步客戶身上的值；客戶的 `categories` 用 name |
| `crm.fields.list` / `create` / `update` | read / write | `list` 回 `{ fields, presetKeys }`。自訂欄位定義：`{ label, key?, type?, config?, required?, description?, visibleInList?, visibleToMember?, editableByMember? }`；type：text / longtext / richtext / number / date / select / multiselect / boolean / url / email / phone；key 與 type 建立後不可改。寫值用 `crm.members.update { customFields:{ key: value } }` |

## 三、分群（`crm.segments.*`）

| Tool | Scope | 說明 |
|---|---|---|
| `crm.segments.list` | read | name / filterJson / memberCountCache |
| `crm.segments.preview` | read | `{ filterJson }` 不存檔直接算人數 |
| `crm.segments.create` / `update` / `delete` | write | `{ name, description?, filterJson }` |
| `crm.segments.recipients` | read | `{ uuid, limit? }` 目前符合的客戶（userUuid / name / email，最多 500） |

`filterJson` 條件樹，組合節點 `{ op:'and'|'or'|'not', children:[...] }`。葉節點（2026-09-23 大幅擴充）：

| 葉節點 | 用途 |
|---|---|
| `{ type:'tag', tagKey }` | 有某個標籤 |
| `{ type:'tier', tiers:['vip','tier_a1b2c3'] }` | 會員等級（填 `crm.tiers.get` 的 key 或名稱） |
| `{ type:'sales_stage', stages:['quoting','won'] }` | 銷售階段 |
| `{ type:'care_level', levels:['high'] }` | 關心程度 |
| `{ type:'category', categories:['老客戶'] }` | CRM 分類 |
| `{ type:'fan_score', op:'>=', value:60 }` | 鐵粉指數 0~100（尚未計算的客戶不符合；條件用到鐵粉指數時會先自動補算過期分數） |
| `{ type:'fan_level', levels:['super','ultra'] }` | 粉絲等級：normal（普通）／regular（常客）／super（鐵粉）／ultra（超級鐵粉） |
| `{ type:'member_field', field:'total_spending', op:'>=', value:3000 }` | 欄位比較：`field`＝`total_spending`／`interaction_score`／`intent_score`／`fan_score`／`custom:<自訂欄位 key>`；`op`＝`=` `!=` `>` `>=` `<` `<=` `contains`（`contains` 只能用在自訂欄位）。自訂欄位比大小只比內容是數字的值；`!=` 包含沒填的客戶；這裡尚未計算的鐵粉指數以 0 計 |
| `{ type:'days_since_last_purchase', op:'>=', days:180, includeNeverPurchased? }` | **沉睡喚醒**：多久沒再買 |
| `{ type:'days_since_last_interaction', op:'>=', days:90, includeNeverInteracted? }` | 多久沒互動 |
| `{ type:'purchase_item_like', keyword:'窗簾', withinDays? }` | 買過什麼（品名模糊比對） |
| `{ type:'intent_score', op, value }`／`{ type:'intent_tier', tiers }`／`{ type:'lifecycle_stage', stages }` | Lead Scoring 相關 |

先用 `preview` 確認人數再 `create`。沉睡名單的正確定義是「沒再買」而不是「沒互動」，兩者都設會更準。

## 四、儀表板與行事曆

| Tool | Scope | 說明 |
|---|---|---|
| `crm.dashboard` | read | 客戶數、階段分佈、待跟進、近期互動統計 |
| `crm.calendar` | read | `{ from, to }`（ISO 日期）區間內的跟進排程、生日／紀念日提醒、活動 |

## 五、案源與介紹人（`crm.sources.*`）

案源要能統計，選項就得先定死——自由文字會讓同一個來源被寫成「朋友介紹」「介紹」「朋友」三種。

| Tool | Scope | 說明 |
|---|---|---|
| `crm.sources.list` | read | 案源選項（含 `monthlyCost` 每月投入，供 ROI 計算） |
| `crm.sources.create` | write | `{ name, monthlyCost?, color? }`；`monthlyCost` 是廣告費／平台月租等固定投入，0＝免費來源 |
| `crm.sources.update` | write | `{ sourceUuid, name?, monthlyCost?, color?, enabled? }`；改名會同步搬移客戶身上的值 |
| `crm.sources.delete` | write | 標記此案源的客戶會被清空案源欄位（客戶本身不受影響） |
| `crm.source_analytics` | read | `{ months? }` 每個來源的客戶數／案件／成交額／客單價／毛利／取得成本／淨利／ROI |
| `crm.referrer_analytics` | read | 介紹人排行：誰介紹了幾位、帶來多少營收（只計直接介紹） |

客戶身上用 `crm.members.update { source, referrerMemberUuid }` 設定。**毛利需要專案有登錄成本才算得出來**，沒登錄時 `source_analytics` 的毛利欄位不具參考價值。

## 六、案件與業績目標

| Tool | Scope | 說明 |
|---|---|---|
| `crm.members.projects` | read | `{ memberUuid }` 這位客戶在專案管理（HL-30）的所有案件與加總：成交總額、成本、毛利、已收／未收、往來期間。**回頭客價值看這支** |
| `crm.goals.get` | read | `{ month? }`（YYYY-MM，省略＝本月）目標／實際／達成率；沒設定過回 `null` |
| `crm.goals.set` | write | `{ month, targetAmount, actualAmount? }`；`actualAmount` 省略時不動既有值 |

## 七、鐵粉指數（活動 × 商城交叉分析）

鐵粉指數 0~100＝活動參與 25＋消費貢獻 25＋回購忠誠 20＋近期活躍 15＋交叉黏著 15（參與與消費以品牌平均的 2 倍為滿分）。
等級：`normal` 普通 <30、`regular` 常客 30+、`super` 鐵粉 60+、`ultra` 超級鐵粉 80+（2026-10-24 由五級鐵粉指數改為四級鐵粉指數；舊鍵 potential/light→normal、loyal→regular 仍接受）。
客戶 ↔ 紀錄的對應：活動報名比 email／電話末 9 碼；商城訂單比 email／平台帳號。只算已付款訂單、已開始的活動。

| Tool | Scope | 說明 |
|---|---|---|
| `crm.members.analysis` | read | `{ memberUuid }` 這位客戶參加過的活動（次數、出席）、買過的商城商品與訂單、活動後 30 天內購買率、活動帶動消費、活動到下單天數、偏好類別、近 12 個月趨勢、與品牌平均比較，以及鐵粉指數明細與洞察建議 |
| `crm.members.hypelink_activity` | read | `{ memberUuid, category?, limit? }` 這位客戶在品牌 HypeLink 上的紀錄，新的在前：`form`（快速問卷／表單作答）、`purchase`、`view`（看過的文章與頁面）、`event`、`course`、`reservation`、`newsletter`、`interaction`。`limit` 預設 100、最多 500。`linkedAccount:false`＝客戶沒有 HypeLink 帳號，看不到瀏覽紀錄；`failed` 有值＝那幾類這次沒讀到，不要說成「沒有紀錄」。匿名問卷不列出 |
| `crm.fan_scores.recompute` | write | `{ dry_run? }` 立即重算整個品牌的鐵粉指數快取（平常每晚自動重算；`crm.members.list` 用鐵粉指數排序／篩選時若超過 6 小時未更新也會自動重算） |

## 八、名單匣 → 客戶

| Tool | Scope | 說明 |
|---|---|---|
| `leads.convert_to_member` | `crm:write` | `{ leadUuid }` 以 email 比對建立或連結客戶，回 `{ memberUuid, created }`；名單需有 email（名單本身用 `leads.list` 查，見 commerce skill）。本工具屬 CRM 正式工具、不受測試分類限制；但 `leads.list` 等其餘 `leads.*` 仍在「測試」分類只開給內部帳號，其他 token 會回 `Unknown tool` |

## 九、會員經營：等級與權益（`crm.tiers.*`）

對應後台「會員經營 › 等級與權益」。等級清單是全站唯一一份（存在 `designSettings.memberTiers`，但**只能經這組工具寫入**——`design.put` 帶 `memberTiers` 不會生效，會回 `ignoredFields`）。其他工具的等級欄位（`allowedTiers`、`minTierKey`、`tierKey`、`crm.members.update.tier`、分群 `tier`）都填這裡的 `key`。

| Tool | Scope | 說明 |
|---|---|---|
| `crm.tiers.get` | read | `tiers`（由低到高：`key`／`name`／`rank`／`threshold`／`perks`／`color`／`imageUrl`／`description`）、`rules`（`metric: off\|points\|spend`、`downgrade`、`notifyOnUpgrade`）、`memberCounts` |
| `crm.tiers.update` | write | `{ tiers?, rules?, allowRemove?, dry_run? }`。`tiers`＝**完整清單、由低到高**（最多 10）：既有等級帶 `key`，沒給的欄位沿用現值（`null`＝清除）；沒帶 key 但名稱與既有等級相同會自動對回該等級；新等級不帶 key。第一級門檻固定 0、之後須遞增、名稱不可重複、`perks` 最多 8 條各 ≤ 60 字。**沒列到的既有等級會被刪除**（會員與授權改歸較低等級）——必須帶 `allowRemove:true`，請先 `dry_run` 看 `removed` 並向使用者確認。只改規則可只帶 `rules`。儲存後背景重算全部會員等級 |
| `crm.tiers.recompute` | write | 依目前規則立即重算全部會員等級，回 `{ evaluated, changed }` |

> 改一個等級的權益：`crm.tiers.get` → 把全部等級（帶 key）放進 `tiers`，只在要改的那列加 `perks` → `crm.tiers.update`。

## 十、會員經營：品牌點數（`crm.points.*`）

對應後台「會員經營 › 品牌點數」。點數只存在有 HypeLink 帳號的會員身上（沒帳號的 CRM 客戶無法持有）。

| Tool | Scope | 說明 |
|---|---|---|
| `crm.points.settings.get` | read | `settings`（enabled、name、unitLabel、圖示、color、decimalPlaces、`rules` 自動發點規則）、`summary`（流通中、持有人數、本月發出／使用）、`ruleStats`（各規則 id 的發放次數／人數） |
| `crm.points.settings.update` | write | 部分更新；`rules` 整組取代（保留既有規則 `id` 才不會重置領取次數）。規則：`{ event: member_join\|event_register\|event_checkin\|referral_bound…, delta, enabled?, perUserLimit?, triggerBy?: member\|referee, referrerDelta?, couponUuid?, referrerCouponUuid?, filter? }`。凍結狀態由平台管理，不能改 |
| `crm.points.ledger` | read | `{ memberUuid?, direction?: earn\|spend, page?, pageSize? }` 流水（帶 user 名稱／email）；給 memberUuid 時另回 `balance` |
| `crm.points.leaderboard` | read | `{ period?: all\|30d\|7d, limit? }` |
| `crm.points.grant` | write | `{ memberUuids?, emails?, delta, reason, dry_run? }` 手動發點／扣點（負數＝扣），合計最多 500 人；單次上限依方案。**執行前向使用者確認對象與點數**，先 `dry_run` 看誰會被略過 |
| `crm.points.codes.list` / `create` / `update` / `delete` | read / write | 臨時點數碼：`{ code?, title?, points, totalLimit?, perUserLimit?, enabled?, startsAt?, endsAt? }`；code 留空自動產生；刪除兩段確認 |

## 十一、會員經營：優惠券與加入方式

| Tool | Scope | 說明 |
|---|---|---|
| `crm.coupons.list` | read | 品牌優惠券與領取／使用統計；`uuid` 用在點數規則的 `couponUuid`。建立／修改優惠券目前在 dashboard |
| `crm.join_settings.get` | read | 加入方式設定：`fields`、`customQuestions`、`requireApproval`、`consentRequired`／`consentText`、`welcome`、`templates`（歡迎信／生日信…）、`memberProfile`、`joinPayment`（唯讀）。從未設定過回 `null` |
| `crm.join_settings.update` | write | 部分更新：`welcome`／`memberProfile` 只改給的欄位；`fields` 依 `key`、`templates` 依 `id` 合併；`customQuestions` 整組取代。付費加入（`joinPayment`）留在 dashboard |

## 推薦工作流程

1. **表單進件後跟進**：`leads.list { status:'new' }` → `leads.convert_to_member` → `crm.members.update { salesStage:'contacting', nextFollowUpAt }` → `leads.update { status:'contacted' }`。
2. **拜訪紀錄**：`crm.members.list { q }` 找到人 → `crm.members.add_interaction { type:'visit', note }` → 視情況 `update { salesStage:'quoting' }`。
3. **每日待辦**：`crm.members.list { followUp:'today' }` 或 `crm.calendar { from, to }`。
4. **整理客群**：先 `crm.tags.list` 對照既有標籤，避免同義標籤重複；批次貼標時一位一位 `crm.members.update { tags }`（整組取代，先 `get` 再合併）。
5. **沉睡喚醒**：`crm.segments.preview { filterJson: { op:'and', children:[ {type:'days_since_last_purchase',op:'>=',days:180}, {type:'days_since_last_interaction',op:'>=',days:90} ] } }` 確認人數 → `create` 存成名單 → 到 dashboard 發 EDM。
6. **案源檢討**：`crm.source_analytics { months:12 }` 看哪個來源淨利為負 → `crm.sources.update` 調整每月投入，或停用該來源。
7. **回頭客盤點**：`crm.members.projects { memberUuid }` 看這位客戶做過幾個案子、毛利多少，再決定要不要投資源經營。
8. **找鐵粉／經營粉絲**：`crm.members.list { sort:'fan_desc', fanMin:60 }` 列出鐵粉 → 對感興趣的人 `crm.members.analysis { memberUuid }` 看是活動帶動還是直接購買、偏好哪類商品 → 再決定邀請活動或推薦商品（例如「有參加活動但沒買過」的人適合會後優惠）；要固定追蹤就 `crm.segments.create { filterJson:{ type:'fan_level', levels:['super','ultra'] } }` 存成分群。

## 安全規則（務必遵守）

- 貼標、改階段等批次動作先列出將影響的客戶清單讓使用者確認，再逐筆執行。
- `tags` / `categories` 是整組取代：更新前先讀取現值合併，不要把既有標籤洗掉。
- 刪除客戶不可逆，務必走 `confirmToken` 並複述姓名。
- 不主動把客戶 email／電話貼進對話摘要或外部工具。

## 常見錯誤碼

| code | 意思 |
|---|---|
| `SCOPE_DENIED` | token 缺 `crm:*` scope |
| `VALIDATION_FAILED` | 欄位錯誤（同名分類／標籤、找不到客戶、filterJson 格式） |
| `CONFIRM_INVALID` | confirmToken 過期或不符 |
| `QUOTA_EXCEEDED`／400 | 標籤庫或自訂欄位達方案上限 |

## 與 dashboard 的關係

MCP 與 dashboard 讀寫同一份資料，互相即時可見。

以下留在 dashboard，MCP 刻意不開放：
- **AI 助理**（對話式操作、條件式批次與復原、名片辨識、圖表與匯出）——那是互動式流程，需要人看著確認清單再執行
- **名片 OCR**、**身份調查**、**個人化群發**——會扣 SP
- **CSV／Excel 匯入精靈**、**群發送出**
