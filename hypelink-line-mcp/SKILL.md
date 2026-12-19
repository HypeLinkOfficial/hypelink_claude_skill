---
name: hypelink-line-mcp
description: 透過 HypeLink MCP server 經營品牌的 LINE 官方帳號（line:*）——好友與會員綁定、群組與綁定序號、訊息中心（讀對話、回覆文字／品牌內容卡片／Flex、AI 智慧回覆建議、相關查詢、摘要）、分眾推播（試算、草稿、排程、發送）、基礎與自訂圖文選單及受眾規則、互動式 AI Bot（流程、平台查詢、上下班時間、AI 自動總結、AI 智慧回覆、AI 自動監控、變數與執行紀錄）、Flex 配色。當使用者要用 Claude 經 /mcp 回覆 LINE 訊息、發 LINE 推播、改圖文選單或調整 LINE Bot 時使用。
---

# Skill：HypeLink LINE 整合 MCP 操作

版本 2026.12.19

透過 **HypeLink MCP server** 幫品牌經營 **LINE 官方帳號**（`line:*`，81 支工具），對應後台「數位工具 › LINE 整合」的所有分頁。

## 何時使用

- 「今天 LINE 有哪些還沒回的訊息？幫我整理重點」
- 「這位客人在問退貨，幫我想三種回法，語氣要誠懇，順便推薦相關商品」
- 「這句話是什麼意思？跟他之前講的有關嗎？」
- 「發一則推播給有『VIP』標籤的好友，先告訴我會用掉幾則額度」
- 「圖文選單第 5 格改成連到商城，然後發佈」
- 「已綁定會員看 A 選單、沒綁定的看 B 選單」
- 「做一個流程：有人傳『報名』就回活動連結並貼上『有興趣』標籤」
- 「打開 AI 自動監控，每 30 分鐘檢查一次，有客訴就寄信給我」

## 重要前提與邊界

- Server：`POST https://api.hypelink.app/mcp`；token 綁定一個品牌，需含 **`line:read` / `line:write`**。
- **方案**：LINE 整合需 Creator 以上；訊息中心 AI、AI 自動總結、AI 智慧回覆、AI 自動監控需 **Pro** 以上（未達回 `PLAN_REQUIRED`）；檔案紀錄需 Max 以上。
- **先確認有沒有串接**：第一步呼叫 `line.overview`，`connection` 為 null 表示還沒串接——請使用者到後台「LINE 整合 › OA 串接」填 channel 資料。**MCP 不能填密鑰**，也不要請使用者把密鑰貼進對話。
- **送訊息與花錢要先問**（說明開頭標 ⚠️ 的工具）：
  - `line.conversations.reply`、`line.groups.push`、`line.broadcasts.send` 會用掉 LINE 官方帳號的訊息額度，送出就收不回。先把完整內容給使用者看，得到「送出」再呼叫。
  - 推播先 `line.broadcasts.preview_cost` 讓使用者看人數與則數。
  - AI 工具（`ai_compose`、`ai_context`、`ai_suggest`、`ai_build`、`simulate`、`ai_memory.analyze*`、`ai_monitor.run`、`ai_reply.preview`）會扣星砂（SP），失敗自動退回。先用 `line.conversations.ai_info` 查價格並告訴使用者。
- **破壞性操作**（刪除、解除連結、清除摘要等）都是兩段確認：第一次回 `confirmToken`，跟使用者確認後帶 token 與相同參數再呼叫。
- `line.conversations.messages` 跟後台一樣，讀取後該對話會標為已讀。

## 常用流程

### 回覆一則訊息
1. `line.conversations.list` 找到對話 → `line.conversations.messages { lineUserId }` 讀內容、拿 `messageId`。
2. （可選，扣 SP）`line.conversations.ai_compose { lineUserId, messageId, useSummary, note, tone, findContent:true }` 取得 3 則建議與 `items`（品牌內容卡片）。
3. 把選好的文字（和要附的卡片）給使用者確認 → `line.conversations.reply { lineUserId, text, items }`。
4. 處理完 `line.conversations.set_status { status:"resolved" }`。

### Flex 訊息
- `line.flex_theme.get` 取品牌配色、`line.flex.sources` 取商品／活動資料，組出 bubble 或 carousel，經 `line.conversations.reply { flex:{ altText, contents } }` 送出。

### 商店／預約／會員自動通知
- `line.settings.update { commerce:{ shop:{ productUuids, notify:{paid,shipped,delivered,refunded}, cartReminder:{enabled,afterHours,couponCode} }, booking:{ typeSlugs, notify:{confirmed,cancelled}, reminder:{enabled,hoursBefore} }, member:{ tierUp, event:{registered,checkin,lottery}, course:{enabled,inactiveDays} } } }` 只帶要改的欄位。
- 通知由排程送出（訂單 2 分鐘、預約／活動 5 分鐘、購物車／升級 15 分鐘、課程每小時），每則只送一次；好友需已綁定會員（以會員 Email 對應訂單／預約／報名）。會用推播額度。
- 卡片連結都帶 `utm_source=line_oa`，結帳後計入 LINE 營收。

### 分眾推播
0. AI 建議受眾：`line.broadcasts.audience_presets { keyword? }` → 把選定的 `filter` 放進 `audienceFilter.segment`（`audienceType:"filter"`），送出時才解析名單。也可以自己寫 CRM 條件放進 `audienceFilter.segment`，例如 `{op:"and",children:[{type:"member_field",field:"total_spending",op:">=",value:3000}]}`（欄位與比較方式見 `hypelink-crm-mcp` 的分群條件表）。
1. `line.broadcasts.preview_cost { audienceType, audienceFilter, messageCount }`。
2. `line.broadcasts.create { title, messages, audienceType, audienceFilter, scheduledAt? }`（建立草稿不會送出；有 `scheduledAt` 會到時自動送）。
3. 使用者同意後 `line.broadcasts.send { broadcastUuid }`。

### 圖文選單
- 基礎選單：`line.rich_menus.basic_get` → `basic_update { layout, slots }` → `basic_publish`。
- 自訂選單：圖片先用 `assets.upload` 上傳拿網址 → `line.rich_menus.save { name, size, areas, imageUrl }` → `line.rich_menus.publish`。
- 預設選單歷史紀錄：`line.rich_menus.snapshot_current` 把 LINE 上目前的預設選單存一份（kind=history）；`line.rich_menus.restore { menuUuid }` 還原成預設（會改變好友看到的選單，需使用者同意）。
- 受眾客製化選單：`line.rich_menus.save { kind:"audience", … }` 建立 → `line.rich_menus.publish { menuUuid, asDefault:false }` 只上傳不設預設 → `line.rich_menu_rules.save { name, richMenuUuid, conditions }`（條件：分類／標籤／等級／積分／是否綁定／LINE 標籤，以及流程變數 `vars:[{ scope:"local|global", name, op:"gte", value:"100" }]`）→ `line.rich_menu_rules.apply { dry_run:true }` 看各選單人數 → 確認後不帶 dry_run 再套用。流程改了變數或標籤時，該好友的選單會立即重新判斷。

### 互動式 AI Bot
- 先 `line.automations.list` 看現有流程的 `flow` 格式；複雜流程可用 `line.automations.ai_build { prompt }`（扣 SP）產生。
- 存檔前 `line.automations.simulate { flow, event:{ kind:"text", text } }` 試跑，再 `line.automations.save`。
- **Flex 卡片節點**：message 節點用 `{ kind:"flex", altText, cards:[{ badge?, title, subtitle?, body?, imageUrl?, buttons?:[{ label, text? | uri? }] }], quickReplies? }`，`save`／`simulate`／`ai_build` 會依品牌 Flex 配色展開成 bubble（1 張）或 carousel（2~10 張）；每張最多 3 個按鈕，`text` 按鈕送出文字（可接關鍵字或等待回覆）、`uri` 只能 https。也可以直接給 `flex`（bubble／carousel JSON）。文字可用 `{{變數}}`。
- **API 請求節點** `http_request`：`{ method, url, headers:[{key,value}], bodyType:"json|form|text", body, timeoutSec, mappings:[{ path:"data.items[0].name", saveAs, scope:"local|global" }], saveRaw }`，出口 `ok`／`fail`，另寫入 `{{local.api_status}}`、`{{local.api_error}}`。只能呼叫公開網址；金鑰會明文存在流程裡。
- **商品卡／預約卡／品牌點數節點**：`shop { productUuids?, max? }` 送商品輪播卡（好友按「立即購買」在 LINE 內開商品頁直接結帳）、`booking { typeSlugs? }` 送預約卡、`points { op:"add|deduct|check", amount, reason }`（出口 ok／fail，之後可用 `{{local.points}}`、`{{local.tier}}`；好友需已綁定會員且有 HypeLink 帳號）。商品 uuid／預約 slug 用 `line.commerce.catalog` 查。
- **流程成效**：`line.automations.stats { ruleUuid, days }` 回執行次數、人數、每個節點觸及數（nodeHits）與流程卡片帶來的營收；全品牌 LINE 營收用 `line.commerce.revenue`。
- **自動推播**：觸發節點 `data.allowPush`（預設 true）。設 false＝只用免費回覆，超過 5 個對話框、或沒有回覆權杖（例如綁定會員觸發）的訊息直接不送，不扣訊息額度；`simulate` 會照這個規則顯示實際送出的訊息。
- 設定（平台查詢、上下班時間、AI 自動總結／智慧回覆／自動監控、喚醒詞、歡迎訊息）：`line.settings.get` → `line.settings.update` 只帶要改的段落與欄位，其餘沿用；陣列欄位整組取代。
- AI 自動監控：`line.settings.update { aiMonitor:{ enabled:true, intervalMinutes:30, rules:{ negative:true }, notify:{ email:true } } }`；看結果用 `line.ai_monitor.get { alertsOnly:true }`。

## Tools

| 分組 | Tools |
|---|---|
| 總覽／串接 | `line.overview`、`line.connection.get`、`line.connection.test`、`line.connection.remove`、`line.quota.get`、`line.push_limit.set`、`line.login_config.get`、`line.login_config.remove` |
| 配色與素材 | `line.flex_theme.get`、`line.flex_theme.set`、`line.flex.sources` |
| 好友 | `line.identities.list`、`line.identities.bind`、`line.identities.set_tags` |
| 群組／聊天室 | `line.groups.list`、`line.groups.update`、`line.groups.push`、`line.groups.messages`、`line.group_bind_codes.list`／`create`／`delete`、`line.chats.list`、`line.chats.unbind`、`line.messages.media_url` |
| 訊息中心 | `line.conversations.list`、`messages`、`reply`、`set_status`、`ai_info`、`ai_compose`、`ai_context`、`ai_suggest` |
| 推播 | `line.broadcasts.list`、`preview_cost`、`create`、`send`、`delete` |
| 圖文選單 | `line.rich_menus.basic_get`／`basic_update`／`basic_publish`、`current_line`、`import_current`、`list`、`save`、`publish`、`duplicate_variant`、`delete`；`line.rich_menu_rules.list`／`save`／`reorder`／`delete`／`apply` |
| 互動式 AI Bot | `line.automations.list`／`save`／`delete`／`ai_build`／`simulate`／`runs`／`answers`／`vars_list`／`vars_set`／`vars_delete`；`line.settings.get`／`update`／`query_preview` |
| AI 功能 | `line.ai_memory.get`／`candidates`／`analyze`／`analyze_batch`／`clear`；`line.ai_monitor.get`／`run`；`line.ai_reply.get`／`catalog`／`preview` |

## 錯誤處理

- `PLAN_REQUIRED`：品牌方案不足（AI 功能需 Pro）。告訴使用者需要升級，不要重試。
- `SCOPE_REQUIRED`：token 沒勾 `line:*`，請使用者重新授權並勾選 LINE 整合。
- `NOT_FOUND`：uuid／lineUserId 錯誤，先用對應的 list 工具查。
- AI 回「AI 暫時無法產生結果，已退回 SP」或 `AI_UNAVAILABLE`：AI 服務暫時無法使用，SP 已退回；請使用者稍後再試或聯絡 service@hypelink.app。
