# HypeLink MCP 技能變更紀錄

每個技能開頭標「版本 YYYY.MM.DD」；版本不同時看這裡，就知道哪些工具改了。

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
