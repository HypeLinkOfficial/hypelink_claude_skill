---
name: hypelink-contract-mcp
description: 透過 HypeLink MCP server 操作品牌的電子合約（contract）——建立合約草稿（文字、圖片、PDF 混排）、設定簽署區（個人簽名或公司大小章、幾人簽、同時或依序、期限）、送出簽署、追蹤每位簽署人進度、提醒、作廢、複製重送、查稽核紀錄與下載簽署完成的 PDF。當使用者要用 Claude 經 /mcp 起草或追蹤合約時使用。簽署只能由簽署人本人在簽署頁完成，MCP 不能代簽。
---

# Skill：HypeLink 電子合約 MCP 操作

版本 2026.12.06

透過 **HypeLink MCP server** 管理一個品牌的電子合約（`contract:*`）。後台入口在側欄「數位工具」；MCP 工具目前仍只開放內部帳號。

## 何時使用

- 「幫我起草一份合作合約，甲方是我們公司（大小章），乙方是王小明，請他們依序簽」
- 「把這份 PDF 加上一段補充條款，寄給兩位簽」
- 「上週寄出的合約誰還沒簽？幫我提醒他」
- 「這份合約內容寫錯了，作廢後改好重寄」
- 「給我簽署完成的 PDF 下載連結，順便看稽核紀錄有沒有問題」

## 重要前提與邊界

- Token 需含 **`contract:read` / `contract:write`**；操作者需有品牌的服務項目／商務寫入權限。
- **法律定位**：一般電子簽章。簽署人以 Email 驗證碼確認身分、捲完整份文件、勾選同意後簽署；平台記錄時間、IP、裝置，全員完成後產出含簽署頁與稽核紀錄的 PDF，並加第三方 RFC 3161 文件時戳。沒有「推定本人親簽」效力（那需要自然人／工商憑證，尚未支援）。**不要對使用者宣稱比這更強的效力。**
- **不適用**：遺囑、票據，以及不動產物權的設定或移轉等（其他法律對形式另有規定）。使用者的文件屬於這類時，請直接說明不適用。
- **MCP 不能代簽**：簽署只能由簽署人本人在簽署頁完成。
- **送出、作廢需使用者本人同意**（`requiresUserConsent`）：
  - `contracts.send` 前，把簽署人清單（姓名、Email、個人／公司）、內容摘要與不適用類型唸給使用者，使用者確認後才帶 `acknowledgeExclusions: true`。
  - `contracts.void` 不能復原，第一次呼叫會回 `confirmToken`，使用者同意後再帶回。
- 送出後內容鎖定，不能再改；要改請 `contracts.void` → `contracts.duplicate` → `contracts.update` → `contracts.send`。

## Tools

| Tool | Scope | 說明 |
|---|---|---|
| `contracts.list` | read | 合約列表與進度（`signedCount`／`partyCount`、`expired`） |
| `contracts.get` | read | 內容、簽署人狀態、簽署紀錄、稽核紀錄（`auditChainOk`）、SHA-256、時戳、1 小時有效的 `documentPdfUrl`／`finalPdfUrl` |
| `contracts.create` | write | 建立草稿（不會寄出） |
| `contracts.update` | write | 修改草稿；`blocks`、`parties` 整組取代 |
| `contracts.send` | write | 送出簽署（⚠️ 需使用者同意＋`acknowledgeExclusions: true`） |
| `contracts.remind` | write | 再寄邀請給待簽署的人（同一人 10 分鐘一次） |
| `contracts.void` | write | 作廢簽署中的合約（⚠️ 兩段確認＋使用者同意） |
| `contracts.duplicate` | write | 複製成新草稿 |
| `contracts.retry_finalize` | write | 完成檔沒產生或時戳失敗時重試 |
| `contracts.delete` | write | 刪除草稿／已作廢／拒簽（已完成的不能刪；兩段確認） |

## 內容區塊 `blocks`

- 文字：`{ "type": "text", "text": "# 第一條 合作內容\n甲方委託乙方…" }`。行首 `# ` 大標、`## ` 小標，空行分段，純文字（不收 HTML／Markdown 其他語法）。
- 圖片／PDF：`{ "type": "pdf", "url": "https://…/附件.pdf", "name": "報價單.pdf" }`，或用 `base64`（大檔請用 url）。單檔 20MB；PDF 不可有密碼。
- 更新時要保留原本的檔案：把 `contracts.get` 回傳區塊裡的 `key` 原樣帶回，例如 `{ "type": "pdf", "key": "contract-src/12/ab….pdf" }`。
- 依陣列順序合成一份定稿 PDF。

## 簽署人 `parties`

```json
[
  { "partyType": "company", "roleLabel": "甲方", "companyName": "大文科技股份有限公司", "taxId": "12345678", "name": "陳大文", "email": "boss@corp.tw" },
  { "partyType": "person", "roleLabel": "乙方", "name": "王小明", "email": "ming@example.com" }
]
```

- 1 到 20 位，Email 不可重複。公司以大章（必填）＋負責人小章（選填）簽，`name` 填代表人。
- `signMode`：`parallel` 同時簽（預設）、`sequential` 依陣列順序，上一位簽完才寄給下一位。
- `expireDays`：送出後幾天內要簽完（1–365，null＝不限）。
- `signLayout`：簽署位置。省略或 `{ "placement": "block" }`＝簽名放在文件後面的簽署頁（最簡單）。`{ "placement": "fields", "fields": [...] }`＝簽名蓋在文件指定位置：每個欄位 `{ party, page, x, y, w, h }`，`party` 是 `parties` 的索引（0 起），`page` 是定稿 PDF 第幾頁（1 起），`x/y/w/h` 是頁面寬高比例（0–1、左上原點，常用 `w: 0.25, h: 0.08`）。每位簽署人至少一處，頁碼不能超過文件頁數，否則送出會被擋。不確定頁數時先 `contracts.get` 看 `documentPdfUrl` 或請使用者在後台用滑鼠放框。改了 `parties` 順序要一起調整 `party` 索引；只送 `parties` 沒送 `signLayout` 時，後端會依 `parties[].uuid`（其次依不重複的 Email）自動重排，對不到人會回錯誤——換順序時請帶上 `contracts.get` 回的 `uuid`。

## 狀態

- 合約：`draft` → `sent` → `completed`；`sent` 可能變 `voided`（作廢）或 `declined`（有人拒簽，`parties[].declineReason` 有原因）。
- 簽署人：`waiting`（依序簽尚未輪到）、`pending`（已寄出待簽）、`signed`、`declined`。
- 全員簽完後最終檔在背景產生，幾秒後 `finalPdfUrl` 才會有值；`timestampStatus: "failed"` 時可 `contracts.retry_finalize`。

## 建議流程

1. 確認文件類型不在不適用範圍。
2. `contracts.create` 建草稿 → 把 `contracts.get` 的內容與簽署人整理給使用者看。
3. 使用者確認後 `contracts.send`（帶 `acknowledgeExclusions: true`）。
4. 追蹤：`contracts.list`／`contracts.get`；有人遲遲未簽就 `contracts.remind`。
5. 完成後給使用者 `finalPdfUrl`（1 小時有效），提醒他另外存檔。
