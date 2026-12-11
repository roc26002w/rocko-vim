<!-- postman-cli:installation:start -->
Postman CLI is installed on this device, and can be used for API Engineering work.
<!-- postman-cli:installation:end -->

# Commit 送審開關

預設為開啟：apply 時每個 task group 一 Green（測試與 pint 通過），立即送審 commit（檔案清單＋完整訊息草稿），取得明確同意後才執行 `git commit`，不先往下做下一組；產生 tasks.md 時，每組最後加一個「送審並提交本組 commit」任務。

關閉方式：在該專案的 `CLAUDE.md` 或 `CLAUDE.local.md` 寫一行 `commit-review: off`。關閉後 task group Green 即直接 commit，不送審，但仍須遵守該專案的 commit 訊息格式與 `git add`、`git commit` 分開執行。

沒有找到 `commit-review: off` 時一律視為開啟。

衝突處理：
- 專案 `CLAUDE.md` 與 `CLAUDE.local.md` 的設定不同時，以 `CLAUDE.local.md` 為準，並在第一次送審或提交時提一句「兩處設定不同，採用 CLAUDE.local.md」。
- 同一個檔案內寫了互相矛盾的值時，視為開啟，並提醒使用者。
- 專案自己的 commit-convention 等 spec 若明文要求送審，即使設為 `off` 也先與使用者確認，不直接略過 spec。

