# HypeLink Claude Skills

用聊天的方式，讓 **Claude** 幫你打理 HypeLink 品牌！🎉

把這裡的 skill 裝進你的 Claude（Claude Code / Claude Desktop 等），就能直接用一句話請 Claude 透過 **HypeLink MCP** 幫你編輯品牌頁、建立活動 —— 不必自己一頁一頁點。

> 📖 **完整設定教學請看官方文件**：<https://hypelink.app/docs/ai/mcp>

## 你可以請 Claude 做什麼

| Skill | 你可以這樣說 |
|---|---|
| **品牌頁**（`hypelink-brand-page-mcp/`） | 「把我的 IG 和官網加到品牌頁」「新增一個『關於我們』分頁，放一段公司簡介」「幫我把 bio 改得更專業」「把品牌頁換成深色主題」「我的品牌頁有什麼要處理？」「這週成效如何？」「有人留言就推到我的 Slack」（Webhook 為 Max 方案） |
| **活動**（`hypelink-event-mcp/`） | 「幫我建一場 6/20 的講座並開放報名」「加早鳥 / 一般兩種票」「報名表加一個公司名稱必填」「匯出報名名單、看報到統計」「對報名者寄一封提醒信」「開一檔徵稿並批次匯入分組」 |
| **變現與成長**（`hypelink-commerce-mcp/`） | 「上架一個新商品 / 補庫存 / 把訂單標成已出貨並填單號」「幫我開一門課，加章節與單元」「看名單神器投廣頁的名單，把成交的標成 won」「做一份 5 題的滿意度問卷，看每題的統計」「新增一位聯盟 KOL 並寄邀請、給專屬折扣碼」「查這個月待出金的夥伴」 |
| **預約**（`hypelink-reservation-mcp/`） | 「今天有哪些預約？誰還在待審核？」「王小姐想改到週五下午，幫她找時段並改好」「剛才那位沒來，標成未到」「電話來的客人幫他訂下週二 10 點」「老師請假，明天的預約全部取消並退款」（類型與時段規則在後台設定） |
| **電子報**（`hypelink-newsletter-mcp/`） | 「幫我寫下週的電子報草稿，放最新三篇文章」「把這份名單匯入訂閱者」「上個月哪一封開信率最高？」「把電子報公開頁打開，只讓付費會員看」（寄出與排程在後台） |
| **LINE 整合**（`hypelink-line-mcp/`） | 「今天 LINE 有哪些還沒回的訊息？」「幫我想三種回法，順便推薦相關商品」「發推播給 VIP 好友，先告訴我會用掉幾則」「圖文選單第 5 格改連商城並發佈」「有人傳『報名』就回活動連結」「打開 AI 自動監控，有客訴就寄信給我」（送訊息與 AI 功能會先問你；channel 密鑰在後台填） |
| **電子合約**（`hypelink-contract-mcp/`，測試中） | 「起草一份合作合約，甲方公司大小章、乙方個人，依序簽」「誰還沒簽？幫我提醒」「這份作廢後改好重寄」「給我簽署完成的 PDF」（簽署由簽署人本人完成） |
| **事業模式**（`hypelink-business-mcp/`） | 「我的事業現在進行到哪？下一步做什麼？」「事業地圖加上活動、拿掉課程」「用範本先把品牌頁和商店內容準備好」（AI 規劃與 AI 設定在後台） |
| **寫作專欄**（`hypelink-content-mcp/`） | 「幫我發一篇專欄並排進『旅行筆記』分類」「建立分類：設計 › UI、UX」「把我 WordPress 的文章全部匯入 HypeLink，圖片也搬過來」「這篇改成草稿」 |
| **CRM**（`hypelink-crm-mcp/`） | 「把丈量表單進來的名單建成客戶並標成已聯絡」「記一筆拜訪互動、階段改成報價中」「列出本週要跟進的客戶」「建一個高意向客戶的分群看有幾人」 |
| **成交系統**（`hypelink-deal-mcp/`） | 「把這份 Excel 的 40 個人都寄團隊邀請」「有誰在等我審核？把王小明核准」「把陳美華設成管理員」「今天先跟進哪幾個人？」「剛跟李先生通完電話，記一筆並改成準備成交」 |
| **Teams 組織**（`hypelink-teams-mcp/`） | 「有誰在等審核？資料齊的都核准」「把這份名單的 30 位都寄加入邀請」「新增一個高雄分會」「頒發優秀講師證書給這 8 個品牌頁」「在公告論壇發一篇年會通知」「把企業公開頁翻成英文」 |
| **3D 空間**（`hypelink-space-mcp/`） | 「在展場中間放一張桌子和一台筆電」「把空間改成黃昏、下點雨」「開啟導覽手冊，第一站是入口看板」「用發光的紅色方塊做招牌」 |
| **品牌官網設計**（`hypelink-brand-site-design/`） | 「幫我做一個 SaaS 官網」「我想要像 https://… 那樣的網站」「哪個範本適合我的餐廳？」「首頁要怎麼排比較專業？」 |
| **內容豐富品牌頁**（`hypelink-rich-brand-page/`） | 「幫我把品牌頁做豐富一點、模組多加一點」「照偶像 / 餐飲 / 個人品牌的場景把整頁填好」「加幾個漸層 / 圖片背景的連結按鈕連到我的 Spotify / IG / 訂位」 |
| **做簡報的方法**（`hypelink-deck-craft/`） | 「幫我做一份募資簡報」「這份簡報吸引人嗎？幫我改」「把我的作品做成提案簡報，先給我看大綱」「我要帶工作坊，幫我排一步一頁的投影片」 |

> **變現與成長** skill 涵蓋名單神器（`leads`）、線上商店（`mall`）、線上課程（`courses`）、聯盟行銷（`affiliates`）與 PayConnect 唯讀查詢（`payconnect`：外部系統以 email 查會員資格 / 付款狀態），皆為付費方案功能；結帳 / 退款 / 出金等金錢操作僅開放於後台，MCP 不提供。
>
> **3D 空間** skill 只能佈置已存在的空間（擺放 / 移動 / 材質 / 導覽手冊）；建立空間、上傳自有模型、AI 管家仍在後台。

## 真實使用情境 💡

> 直接把下面的句子貼給 Claude，它會先讓你確認再動手。

**🚀 新品牌一鍵開張**
> 「我剛開了品牌頁還是空的，幫我建『關於我們 / 產品服務 / 聯絡我們』三個分頁，各放一段簡介和一個按鈕，再把我的 IG、官網加上去。」

**🎟️ 活動從零到上架**
> 「幫我建一場 7/5 下午的新品發表會，開放報名；加『早鳥 590（限量 50）』和『一般 790』兩種票；報名表加『公司 / 職稱』兩個必填欄位；都設定好就發布。」

**🎨 換季 / 節慶視覺（快速生圖或找圖）**
> 「幫我把活動封面換成聖誕風格。」→ 用會生圖的 AI 產一張、或上網搜尋圖庫找一張，拿到圖片網址後請 Claude 套上去（見下方「快速取得圖片」）。

**🧹 定期整理品牌頁**
> 「幫我檢查所有連結，把失效的列出來讓我確認後刪除，並把『最新消息』分頁移到第一個。」

**📊 活動結束後**
> 「幫我匯出這場活動的報名名單，看一下到場率和報名來源，然後對所有到場者寄一封感謝信。」

**📨 開跑前提醒**
> 「活動前三天，幫我對已報名的人寄一封提醒信，內容附上時間地點。」

## 🎨 快速取得圖片：用 AI 生圖或搜尋圖庫

不用自己開設計軟體！要頭像、封面、連結圖時，建議你用最快的方式拿到一張圖：

- 🤖 **用會生圖的 AI**：跟有生成圖片能力的 AI（例如能生圖的 Claude 或其他模型）描述你想要的風格，請它幫你生一張。
- 🔎 **上網搜尋圖庫**：到免費 / 付費圖庫（Unsplash、Pexels 等）搜尋合適的圖。

HypeLink 的 skill 可以**直接吃一張公開圖片網址**幫你換上去（系統會自動把圖下載、存到自己的空間，支援一般圖片格式、單張上限 10MB）。流程超簡單：

1. 用上面任一方式取得一張圖。
2. 拿到它的**公開圖片網址**（圖庫的圖片連結，或先把圖上傳到任一圖床 / 雲端取得連結）。
3. 把網址貼給 Claude，例如：
   > 「把這張當我的品牌頭像：<圖片網址>」
   > 「用這張當 7/5 活動的封面：<圖片網址>」
   > 「把『產品型錄』那張連結卡的封面換成：<圖片網址>」

Claude 就會幫你套上去（頭像、品牌 Logo、社群分享圖、活動封面、連結封面都支援），整個品牌頁很快就豐富起來 ✨

> 小撇步：活動封面建議用 **4:3、約 1200×900** 的圖，呈現最漂亮。

## 開始使用（3 步）

1. **拿到你的 Token**
   到 HypeLink 後台 → `品牌設定 → API Tokens`，產生一組 Token（它只會綁定你這一個品牌）。
2. **連上 HypeLink MCP**
   依官方文件把 MCP 設定加進你的 Claude（會用到上一步的 Token）。
   👉 <https://hypelink.app/docs/ai/mcp>
3. **裝上這些 Skill**
   把 `hypelink-brand-page-mcp/`、`hypelink-event-mcp/`、`hypelink-commerce-mcp/`、`hypelink-reservation-mcp/`、`hypelink-rich-brand-page/`、`hypelink-deck-craft/`、`hypelink-brand-site-design/`、`hypelink-space-mcp/`、`hypelink-crm-mcp/`、`hypelink-deal-mcp/`、`hypelink-teams-mcp/`、`hypelink-content-mcp/` 這些資料夾放到 Claude 會讀取 skill 的位置：
   - 個人全域：`~/.claude/skills/`
   - 或你專案的：`.claude/skills/`

   例如（在本資料夾內執行）：
   ```bash
   ln -s "$(pwd)/hypelink-brand-page-mcp"  ~/.claude/skills/hypelink-brand-page-mcp
   ln -s "$(pwd)/hypelink-event-mcp"       ~/.claude/skills/hypelink-event-mcp
   ln -s "$(pwd)/hypelink-commerce-mcp"    ~/.claude/skills/hypelink-commerce-mcp
   ln -s "$(pwd)/hypelink-reservation-mcp" ~/.claude/skills/hypelink-reservation-mcp
   ln -s "$(pwd)/hypelink-rich-brand-page" ~/.claude/skills/hypelink-rich-brand-page
   ln -s "$(pwd)/hypelink-brand-site-design" ~/.claude/skills/hypelink-brand-site-design
   ln -s "$(pwd)/hypelink-space-mcp"       ~/.claude/skills/hypelink-space-mcp
   ln -s "$(pwd)/hypelink-crm-mcp"         ~/.claude/skills/hypelink-crm-mcp
   ln -s "$(pwd)/hypelink-deal-mcp"        ~/.claude/skills/hypelink-deal-mcp
   ln -s "$(pwd)/hypelink-teams-mcp"       ~/.claude/skills/hypelink-teams-mcp
   ln -s "$(pwd)/hypelink-content-mcp"     ~/.claude/skills/hypelink-content-mcp
   ln -s "$(pwd)/hypelink-deck-craft"      ~/.claude/skills/hypelink-deck-craft
   ```
   （複製整個資料夾過去也可以；只需要用到的 skill 也可只裝其中一兩個。）

裝好後，直接跟 Claude 說你想做什麼就行了 ✨

## 小提醒

- Claude 在動手改之前，通常會先**預覽要做的變更**讓你確認，刪除類操作還會**再確認一次**才執行 —— 可以放心嘗試。
- 你透過 Claude 做的修改，和在後台手動修改是**同步的**，隨時可在後台看到結果。
- 一組 Token 對應一個品牌；想操作另一個品牌，換上該品牌的 Token 即可。

有任何設定問題，都可以參考官方文件：<https://hypelink.app/docs/ai/mcp> 🙌

## 品牌自訂網域（網域綁定）流程速查

MCP 目前未暴露網域綁定工具，請引導使用者到 dashboard：品牌設定 → 網域（`/dashboard/brands/@id/settings/domain`；側欄「網域綁定」會轉到同一頁）。

1. 需 **Pro 以上**；每品牌預設 1 個網域額度，要綁更多請按「增加網域數」以 **1000 SP／個** 加購（每品牌上限 10 個）。輸入網域本身（不含 https:// 與路徑，不可為 hypelink.app 子網域）。
2. 到 DNS 服務商加兩筆：`TXT _hypelink.<網域>` = `hl-verify=<token>`；`CNAME <網域>` → `pages.hypelink.app`（Cloudflare 託管請用灰雲 DNS only）。根網域不能設 CNAME 時改綁 www。
3. 按「重新驗證」→ 通過後平台自動向 Cloudflare 簽發憑證（幾分鐘）→ 狀態「已開通」。
4. 可選：「以品牌官網作為此網域首頁」開關（需官網已開放）：`/` 變官網、`/link` 為公開頁；關閉時 `/` 為公開頁、`/site` 為官網。
5. SEO：canonical／og:url／sitemap 自動改指主網域；提醒使用者到 Google Search Console 驗證該網域並提交 `https://<網域>/sitemap.xml`。
6. 訪客在自訂網域登入：Email 原地登入；Google 會先到 hypelink.app 登入再自動帶回。
7. 方案降到 Pro 以下 → 網域暫停（訪客看到說明頁），升級後自動恢復。

詳細規劃與故障排除：`document/HL-26-custom-domain-plan.md`、`infra/cloudflare/README.md`。


## 維護：官網區塊／範本目錄

`hypelink-brand-site-design/references/blocks.md` 與 `templates.md` 是自動產生的。主程式新增區塊或範本（並跑過 `hypelink/e2e/export-site-templates.mjs`）後，在 MainRepo 根目錄執行：

```bash
node hypelink_claude_skill/tools/gen-site-reference.mjs
```
