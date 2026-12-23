# code-review-pattern Specification

## Purpose

依〈依據規範〉的 coding style 審查 Merge Request：一次審完、逐點列出，以草稿留言掛在 MR 上，由審查者自行送出。

## 依據規範

| 規範 | 審查重點 |
|---|---|
| [app-service-pattern](../app-service-pattern/spec.md) | Service 抽取、方法命名、私有方法粒度、迴圈結構、Collection 寫法、物件變數命名 |
| [controller-refactor-pattern](../controller-refactor-pattern/spec.md) | Controller 分層、FormRequest、`run()` 引數、預設值、Enum |
| [pure-php-pattern](../pure-php-pattern/spec.md) | 不依賴框架的專案與套件：適用範圍與替換寫法 |
| [code-comment-convention](../code-comment-convention/spec.md) | 多餘註解、多行 docblock |
| [tdd-pattern](../tdd-pattern/spec.md) | 測試對應、命名 |
| [commit-convention](../commit-convention/spec.md) | 標題、body、模組標籤 |
| [apidoc-pattern](../apidoc-pattern/spec.md) | API 有異動時 |

留言的建議寫法 SHALL 以上述規範原文為準，不憑印象給建議。先依 pure-php-pattern〈適用範圍〉判斷專案類型。

## Requirements

### Requirement: 開始前確認範圍與存取

- SHALL 先讀完依據規範
- SHALL 在開始時確認 GitLab 可讀留言；需要登入時立即請使用者在瀏覽器登入，等待期間先審程式碼。帳密由使用者輸入
- SHALL 讀取 MR 說明、既有留言與草稿，避免重複
- 預設審查 MR 全部異動檔案。使用者自己已留言的內容 SHALL NOT 回覆或重審，除非被要求

```bash
git fetch <remote> main
git fetch <remote> refs/merge-requests/<iid>/head
git diff --stat $(git merge-base <remote>/main FETCH_HEAD) FETCH_HEAD
```

### Requirement: 在暫存副本驗證

SHALL NOT 更動使用者的工作目錄。以 `git archive` 匯出到暫存目錄、重新安裝依賴後，執行測試與專案既有的靜態分析、風格檢查。測試不得連到正式站或測試站。

重構類 MR（宣稱行為不變）另做：

- 舊測試跑新程式，逐一判斷錯誤是「搬移 private 成員」還是行為改變
- 比對前後的字串、數字常值，找出遺漏或改動
- 比對主要流程的原始碼

### Requirement: 全量掃描，不抽樣

規範違反點 SHALL 以掃描找出全部，再逐一判讀；SHALL NOT 只列代表性位置。

掃描項目：

- `if`／`elseif` 含 3 個以上條件
- 呼叫引數內的 `match`、三元運算
- 寫死的 hash／ID、重複出現的 key
- 被簡化的短變數名稱
- 多行 docblock
- 各類別的公開方法（供 Service 抽取判定）

掃描結果是候選清單，每筆 SHALL 開檔確認後才留言。以下掃不到，需逐檔閱讀：

- 1–2 個條件但語意不明顯的 `if`
- 易誤解的命名
- 重複邏輯（同一組值、同一段檢查出現在多個類別）
- 迴圈內逐筆查詢、手寫 join
- 功能錯誤與安全問題（可另跑 `/code-review`，結果核對後併入）

### Requirement: Service 抽取逐類判定

MR 內每個類別 SHALL 判定並列出結果，不得只挑部分。

| 情況 | 判定 |
|---|---|
| 單一公開動作且含業務邏輯 | 整類改為 Service，`handle()` 只留步驟呼叫 |
| 多個公開動作 | 每個動作各一支 Service，逐一列出方法名 |
| 儲存與傳輸（`*Store`、`*Transport`、API client） | 不抽 |
| 規則與工具、設定、常數、路由與進入點、對外介面 | 不抽 |
| Command、Controller 內含業務邏輯 | 抽 Service |

判定看類別內容，名稱只作參考。MR 沒改到但同樣該抽的類別 SHALL 列在整體留言。

### Requirement: 區分問題性質

每一點 SHALL 標明屬於哪一類，讓作者能決定是否在本次處理：

- **本次引入**：預設在本 MR 修改
- **重構前就有**：註明，建議另開 issue
- **會改變行為**（移除參數別名、改回應 key、合併嚴格度不同的檢查）：註明影響，建議另開 MR
- **超出 MR 目的的大型調整**：建議分批另案

沒把握的寫成提問，不寫成結論。

### Requirement: 草稿留言

審查結果 SHALL 以 GitLab 草稿留言（Pending review）掛上，只有審查者看得到。SHALL NOT 送出 review、Approve、回覆或解決討論串。

| 內容 | 位置 |
|---|---|
| 需要指著某一行說明的問題 | 行留言（`position_type: text`） |
| 同一檔案的多個規範違反點 | 合併成一則檔案留言（`position_type: file`），列出行號 |
| 跨檔案事項、未在 MR 內的檔案 | 一則整體留言（不帶 `position`） |

- 同一問題 SHALL 只出現一次；建立前先與既有草稿、本次清單去重
- 留言簡短直述：問題 → 建議寫法（附方法名、常數名）
- 草稿超過約 50 則時，SHALL 在回報中提醒，並建議在 summary 寫清楚哪些本次改、哪些另案

以已登入的瀏覽器呼叫 API（帶 `X-CSRF-Token`）：

```
GET  /api/v4/projects/:id/merge_requests/:iid              → diff_refs
GET  /api/v4/projects/:id/merge_requests/:iid/draft_notes?per_page=100&page=N
POST /api/v4/projects/:id/merge_requests/:iid/draft_notes
     { note, position: { position_type, base_sha, start_sha, head_sha, old_path, new_path, new_line } }
```

- 大量建立時以背景方式送出（結果存 `window.__res`）再輪詢，避免瀏覽器指令逾時
- 失敗即停；重跑前先讀回現有草稿，避免重複建立
- 完成後讀回數量並確認每則定位成功
- 大型 MR 的檔案會折疊，Changes 頁看不到草稿，SHALL 告知使用者由右上角「Your review」檢視

### Requirement: 回報內容

依序簡短回報：

1. 結論：能否合併、有無行為退化
2. 驗證：實際執行了什麼與結果
3. 送出前建議先看的幾則（敏感資料、行為影響、不確定的判斷）
4. Service 抽取清單
5. 草稿數量與分類
6. 沒審到或沒掛上的部分，如實列出
