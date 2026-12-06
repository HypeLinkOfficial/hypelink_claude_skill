---
name: hypelink-reservation-mcp
description: 透過 HypeLink MCP server 經營品牌的預約系統（reservation）——查預約類型與資源、找可預約時段、列出與查看預約、核准／標記完成／標記未到、取消（可選退款方式）、改期、代客預約（電話或現場），以及候補名單。當使用者要用 Claude 經 /mcp 處理「今天有誰預約」「幫客人改到週五下午」「把這筆標成未到」「幫電話來的客人訂位」時使用。預約類型、時段規則、表單欄位與收費設定只在後台編輯。
---

# Skill：HypeLink 預約系統 MCP 操作

版本 2026.12.05

透過 **HypeLink MCP server** 幫品牌**管理預約**（`reservation:*`）。

## 何時使用

- 「今天／這週有哪些預約？誰還在待審核？」
- 「王小姐想改到週五下午，有空的時段嗎？幫她改」
- 「剛才那位沒來，標成未到」「上完課了，這三筆標成完成」
- 「有位客人打電話來，幫他訂下週二 10 點的剪髮」
- 「老師請假，把明天的預約都取消並全額退款」
- 「週六那個時段候補的人有幾位？」

## 重要前提與邊界

- 操作對象是「已存在的品牌」；token 綁定該品牌（多品牌連線可帶 `brand` 參數）。Server：`POST https://api.hypelink.app/mcp`。
- Token 需含 **`reservation:read` / `reservation:write`**。預約系統不分方案。
- **只在後台編輯**：新增／修改預約類型、資源（人員、場地、桌位）、每週時段與封鎖時段、表單自訂欄位、收費與取消政策、通知信範本、線上會議設定。
- 預約資料含預約者姓名、Email、電話、備註與自訂欄位填答，屬**個資**：轉述時只給使用者要的部分，不要整批貼出。
- 時間一律用 ISO 8601 並帶時區（台灣用 `+08:00`）。`reservation.availability` 回的 `timezone` 是品牌時區，回覆使用者時換成當地時間。
- 所有工具走 `inputSchema` 嚴格驗證，欄位打錯會回 `VALIDATION_FAILED`。寫入工具**不支援 `dry_run`**，請先把要做的事講給使用者確認。

## Tools

| Tool | Scope | 說明 |
|---|---|---|
| `reservation.types.list` | read | 預約類型、狀態（active 公開中／draft 未公開）、收費、是否審核、公開預約頁網址 |
| `reservation.types.get` | read | 單一類型完整設定（規則、收費與取消政策、表單欄位）＋資源列表（拿 `resourceUuid`） |
| `reservation.availability` | read | 某資源的可預約時段；預設今天起 7 天，最長 31 天 |
| `reservation.reservations.list` | read | 預約列表；可依 `typeUuid`、`status`、`from`／`to` 篩選，最多 500 筆；**含個資** |
| `reservation.reservations.get` | read | 單筆完整資料（自訂欄位、付款、票券、會議連結） |
| `reservation.reservations.update_status` | write | `confirmed` 核准（寄核准信、建會議）／`completed` 完成（票券扣堂）／`no_show` 未到 |
| `reservation.reservations.cancel` | write ⚠️ | 品牌取消：寄取消信、釋出時段、通知候補；`refund`＝`full`（預設）／`policy`／`none`；需本人同意＋兩階段確認 |
| `reservation.reservations.reschedule` | write | 改時段（可換資源），寄改期通知；需本人同意 |
| `reservation.reservations.create` | write | 代客預約，寄確認信給預約者；收訂金的類型會留待付款；需本人同意 |
| `reservation.waitlist.list` | read | 候補名單與狀態（waiting／notified／booked／expired） |

狀態：`pending` 待審核、`confirmed` 已確認、`completed` 已完成、`no_show` 未到、`cancelled` 已取消。

## 推薦工作流程

**看今天的預約**
1. `reservation.reservations.list { from: 今天 00:00+08:00, to: 今天 23:59+08:00 }`
2. 依時間排好，列出時間、類型、資源、姓名、人數、狀態；待審核與未付款的另外標出來

**改期**
1. `reservation.reservations.get` 看原本的類型、資源與時間
2. `reservation.availability { typeUuid, resourceUuid, from, to }` 找新時段，挑 2–3 個給使用者選
3. 使用者選定並同意後 `reservation.reservations.reschedule`

**代客預約**
1. `reservation.types.list` → `reservation.types.get` 拿 `resourceUuid`，並看表單有哪些必填自訂欄位
2. `reservation.availability` 確認時段還有名額
3. 跟使用者確認：時段、姓名、Email（確認信會寄到這裡）、電話、人數、必填欄位 → `reservation.reservations.create`
4. 收訂金的類型：回報「已建立，待預約者從確認信付款」

**取消**
1. 先問清楚取消原因（會寫進取消信）與退款方式：品牌主動取消通常 `full`；預約者要求取消且超過取消時限時可用 `policy` 或 `none`
2. `reservation.reservations.cancel` 第一次呼叫回 `confirmToken` 與摘要，給使用者看過再帶 `confirmToken` 執行

**完成／未到**：課程結束後用 `update_status`；有用課程票券的預約，`completed` 會扣堂、`no_show` 依票券方案照扣。

## 常見錯誤

- `NOT_FOUND`：typeUuid／slug 或 resourceUuid 不對 → 先 `reservation.types.list`／`types.get`
- `容量已滿`／`該時段已被封鎖`（VALIDATION_FAILED 訊息）：時段被別人訂走 → 重新 `reservation.availability`
- `已超過可取消時限`：預約者自助取消才受限；品牌取消請改用 `reservation.reservations.cancel`
- `NEEDS_USER_CONSENT`／`CONFIRM_REQUIRED`：先問使用者，取得同意後再呼叫
