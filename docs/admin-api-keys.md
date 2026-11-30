# 管理員 API 金鑰

受限管理員金鑰用於自動化管理指定資源。它與呼叫模型使用的使用者 API Key 不同，也不等同於管理員登入會話。通過請求頭 `x-api-key` 使用。預設採用受限模式：只有許可權目錄明確登記的介面和操作才會開放，新增介面不會自動繼承許可權。確需舊版完整管理能力時，可顯式開啟下述全權相容模式。

## 建立與配置

管理員登入後，在「系統設定 → 安全」的管理員訪問金鑰區域建立金鑰。許可權目錄和分組載入成功後才能建立。

1. 填寫名稱、備註、到期時間及允許的 IP/CIDR。到期時間使用本地時間，留空表示永不過期；IP 列表留空表示不限制來源 IP。
2. 新增資源規則，分別選擇操作、分組、帳戶型別和平臺。新建規則不勾選任何操作或帳戶型別，全站許可權也全部關閉。
3. 按需獨立勾選全站許可權，儲存後立即複製完整金鑰。完整金鑰僅在建立或輪換的當前響應中出現，關閉展示後不能從列表重新讀取。

建立、更新、停用/啟用、輪換、撤銷和刪除記錄均沿用系統二次驗證流程；是否彈出驗證由系統的 step-up 配置和當前授權狀態決定。金鑰生命週期介面只接受管理員 JWT 會話，受限金鑰不能管理自身或建立其他管理員金鑰。

已有舊版全權金鑰時，頁面顯示相容摺疊區，可輪換或刪除。頁面不再提供新建舊版單一金鑰的入口；新金鑰可選擇受限模式或需確認的全權相容模式。

## 全權相容模式

每枚金鑰可單獨開啟「全權訪問（相容舊版管理員 Key）」，預設關閉。開啟前彈窗說明影響，必須輸入確認文字；取消不會改變授權。關閉後恢復原資源規則，啟用全權期間這些規則只保留配置、不參與限制。

- 全權模式使用原管理處理器及完整響應，可訪問全部管理資源和未來新增的管理介面，包括敏感資料、帳戶及財務配置。它不是普通許可權目錄的「全選」。
- `policy.full_access` 控制模式。建立全權金鑰或從受限切換到全權時，請求必須顯式攜帶 `confirm_full_access: true`；服務端檢查確認，確認值不儲存為授權。
- 金鑰管理介面始終只接受管理員 JWT 會話。系統啟用 step-up 時，要求二次驗證的介面繼續拒絕機器金鑰；全權模式不會繞過這些要求，也不替代模型呼叫使用的使用者 API Key。
- 有效期、來源 IP、啟停、輪換、永久撤銷、按 Key 限流及審計繼續生效。審計包含全權狀態，模式修改記錄變更前後狀態。
- 併發編輯可能返回 `ADMIN_KEY_CONFLICT`，應重新讀取當前配置後編輯，不要盲目覆蓋。相同冪等鍵跨金鑰或授權策略重用會衝突，不能重放其他許可權下的結果或重複執行財務操作。

## 自動化查詢與操作許可權

以下帳戶許可權均放在資源規則中，按同一規則的分組、帳戶型別和平臺校驗；分組許可權只按分組和平臺校驗。升級不會給已有金鑰自動增加這些許可權。

| 許可權 | 用途 |
| --- | --- |
| `accounts.identity.read` | 帳戶郵箱、套餐、訂閱到期及建立時間；列表/詳情仍需 `accounts.read` |
| `accounts.usage.read` | 單個及批次帳戶額度查詢、主動重新整理，以及列表/詳情中的周額度快照 |
| `accounts.stats.read` | 單個/批次今日統計與歷史統計，包含請求數、Token 和費用 |
| `accounts.options.write` | 建立 OpenAI OAuth 帳戶時寫入已列明的身份和連線選項 |
| `accounts.rate.write` | 建立/修改帳戶計費倍率 |
| `groups.list.read` | 所選分組的 ID、名稱、平臺與狀態，不含費率或模型配置 |
| `groups.capacity.read` | 所選啟用分組的容量；統計整個分組，不按帳戶型別裁剪 |
| `openai.quota.read` | OpenAI 額度、點數及重置次數查詢和展示快照重新整理 |
| `openai.quota.reset` | 執行 OpenAI 上游額度重置，可能消耗可用次數 |
| `openai.referrals.read` | 查詢邀請資格與名額並重新整理展示快照 |
| `openai.referrals.invite` | 實際傳送邀請；不由邀請查詢許可權附帶授予 |

`openai.tokens.refresh` 是獨立的**全站許可權**：僅重新整理呼叫方提交的 OpenAI 令牌並返回新令牌，不讀取伺服器已有帳戶憑證。指定代理必須存在、啟用且未過期；無效代理不會靜默回退為直連。它與 `accounts.refresh`（重新整理已儲存的授權帳戶憑證）不同。

帳戶列表接受 `group` 篩選，省略或 `group=` 表示不指定分組，`-1` 表示未分組；篩選不會擴大授權範圍。分頁返回 `items/total/page/page_size/pages`。周額度是當前快照（`codex_usage_updated_at`、`codex_7d_used_percent`、`codex_7d_reset_at`），不是歷史事件記錄；缺失不偽裝為零用量。

批次查詢一次接受 1 至 100 個帳戶 ID，先驗證所有帳戶範圍，再讀取統計、快取或訪問上游。混入未授權帳戶時整批拒絕。受限 OpenAI 額度重新整理只調用額度查詢介面，不傳送模型探測請求。只讀額度許可權不授權消耗重置次數、傳送邀請或恢復帳戶狀態及排程。影子帳戶借用母帳戶憑證時，母帳戶也必須有對應操作許可權。重置或傳送邀請後的響應仍分別檢查額度或邀請讀取許可權，身份資訊另行驗權；響應不會返回完整憑證、任意 `extra` 或原始上游錯誤。

`accounts.options.write` 僅開放建立 OpenAI OAuth 帳戶時的 `extra.email`、`openai_oauth_responses_websockets_v2_mode`、`openai_oauth_responses_websockets_v2_enabled` 和 `openai_long_context_billing_enabled`，不能任意寫入 `extra`、額度快照、影子關係或宣告隱私設定成功。為相容已有客戶端，字串 `privacy_mode` 入參會被移除，隱私狀態仍由服務端原流程確認。建立倍率獨立需要 `accounts.rate.write`，寫入憑證及身份後設資料仍遵循對應憑證許可權。

## 帳戶規則如何匹配

對於同一項帳戶操作，一條規則內部必須同時滿足以下條件（AND）：

- 該操作出現在 `permissions` 中。
- 帳戶型別出現在 `account_types` 中。空列表表示沒有帳戶操作許可權，而非所有型別。
- `platforms` 為空，或者帳戶平臺命中其中一項。
- 已分組帳戶至少命中一個所選分組，或規則啟用了 `all_groups`；未分組帳戶必須顯式啟用 `include_ungrouped`。

多條規則之間是 OR：任一完整規則允許該項操作即可。不能將一條規則中的帳戶型別、另一條規則中的分組或平臺拼起來授權。不同操作會分別檢查其所需許可權；寫入憑證、修改網路、狀態、排程、模型和分組關聯不是「編輯名稱與備註」的附帶能力。

`all_groups` 包含未來新增的分組，但不自動包含未分組帳戶。新建帳戶的每個目標分組、以及調整關聯時新增或移除的目標分組，還必須通過對應操作的分組檢查。

**共享帳戶仍是一個帳戶資源。** 帳戶關聯多個分組時，命中其中一個授權分組可能允許對該帳戶執行已授權操作。改憑證、改狀態、重新整理或刪除會影響所有使用該帳戶的分組。介面會明確提示這一點；請按共享影響授予操作。受限帳戶響應只返回允許讀取的分組關聯，不代表該帳戶沒有其他關聯。

## 分組模型是實際准入限制

`groups.models.read` 和 `groups.models.write` 是資源規則中的獨立許可權。它們按同一規則的分組與平臺檢查，帳戶型別不限制整個分組的配置，也不要求同時授予帳戶操作或全站許可權。

此處修改的是上游 `model_allowlist`，會影響整個分組可呼叫的模型，不能當作只改變前端展示的列表。寫介面只允許單獨提交 `model_allowlist`，不能借此修改費率等其他分組設定。只授予分組模型讀取時，響應僅提供分組 ID、名稱、平臺和模型白名單；授予全站 `groups.read` 後才可讀取完整分組配置。

讀取指定分組的候選模型須有該分組的讀取授權，或者全站 `groups.read`。讀取預設模型候選（分組 ID 為 `0`）須獨立授予 `models.defaults.read`。

## 全站許可權和響應邊界

`global_permissions` 與資源規則獨立，不受所選分組或帳戶型別約束。例如 `users.read`、`dashboard.read`、`payment.read` 可讀取全站相應資料。選擇某個分組不會將這些許可權限制為該分組；反過來，選擇分組也不會隱式獲得這些許可權。

許可權目錄按介面與 HTTP 方法精確登記。當前不提供 `payment.mark_paid` 或退款預覽許可權；不要把退款、取消訂單、重新履約等其他許可權當作這些動作的替代。

受限響應按用途收窄：

- 帳戶讀取返回基本管理資訊和模型對映，不返回 OAuth token、API 金鑰、任意 `extra` 或完整憑證。`accounts.credentials` 是寫入許可權，不提供讀取憑證的能力。
- 代理候選包含 ID、名稱、協議、主機、埠、狀態與到期時間，不包含代理認證使用者名稱或密碼。
- 使用者資料採用欄位白名單；聯絡方式需要 `users.read`，餘額欄位需要 `users.balance.read`，分組配置欄位需要 `groups.read`。使用者響應不嵌入訂閱和用量關聯資料，這些能力由各自介面及許可權控制。
- 訂閱響應不嵌入使用者、分配管理員或完整分組；僅有訂閱或平臺額度寫許可權時，成功響應只確認資源 ID，不附帶獨立讀取許可權的資料。
- 用量記錄僅返回請求自身的用量、計費快照及關聯 ID，不嵌入使用者 API Key、帳戶憑證或使用者財務資料。優惠碼使用記錄及公告閱讀記錄也只返回記錄欄位與使用者 ID。
- 請求錯誤詳情等敏感運維資料有單獨許可權。全站讀取許可權仍可能包含業務敏感資料，應只授予任務確實需要的項。

## 金鑰儲存、輪換與撤銷

完整金鑰由隨機位元組生成，資料庫儲存 SHA-256 摘要及用於展示和定位的字首，不儲存可供重顯的完整金鑰。客戶端應把金鑰放入金鑰管理器或執行環境的秘密變數中。

停用可再次啟用；到期或不符合允許 IP 的金鑰不能認證。輪換立即使舊金鑰失效並返回一次性新金鑰。永久撤銷不可恢復。只有已撤銷金鑰才可以刪除列表記錄；刪除只移除管理列表展示，歷史操作記錄繼續保留。

編輯時若沒有修改到期時間，前端會保留服務端原始值，避免將秒數、微秒或時區資訊截斷。

## 代理查詢與自動選擇

`proxies.read` 是全站許可權，與帳戶的 `accounts.network` 分開。前者用於獲取安全候選資訊，後者控制為授權帳戶設定接入地址、代理與連線選項。

- `GET /api/v1/admin/proxies` 使用 `page`、`page_size` 和 `search`，預設每頁 50，最多 100。
- `GET /api/v1/admin/proxies/all` 為相容客戶端返回陣列；顯式傳入分頁引數時按分頁查詢，分頁資訊在 `X-Total-Count`、`X-Page`、`X-Page-Size` 和 `X-Total-Pages` 響應頭中。
- `/proxies/all` 未傳分頁引數時，從全池重新隨機抽樣最多 50 個候選，不排除已被帳戶使用的代理；響應設定 `Cache-Control: no-store`。
- `ids` 可回顯已選代理，一次最多 100 個不同 ID，按請求順序返回實際存在的記錄。

受限帳戶寫入與 Codex 匯入支援 `proxy_mode`：`direct`（直連）、`specified`（正數 `proxy_id`）、`random`（隨機）、`least_used`（最少使用）。自動選擇由服務端在帳戶寫事務內從啟用且未過期的代理中完成，無可用代理則失敗。自動模式不能同時指定正數 `proxy_id`；舊欄位 `random_proxy: true` 相容隨機模式，不能與其他模式衝突。隨機候選查詢與寫入時自動選擇是兩個獨立行為。

## Codex 會話匯入

受限金鑰可使用 `POST /api/v1/admin/accounts/import/codex-session`，但不會回退到全權管理員匯入流程。

- 必須明確提供 `group_ids`；新帳戶固定為 `openai` 平臺、`oauth` 型別，目標分組逐一檢查。
- 新建需要 `accounts.create`、`accounts.credentials` 和 `accounts.schedule`。更新匹配帳戶會重新檢查當前資源和對應寫許可權；調整關聯還需要 `accounts.groups`。
- `base_url`、代理、指紋或 WebSocket 連線配置需要 `accounts.network`；`model_mapping` 需要 `accounts.models.write`。
- `credential_extras` 只接受獨立授權的 `base_url`、`model_mapping`；`extra` 只開放已登記的 Codex 指紋及 WebSocket 選項，不支援任意欄位透傳或跳過混合渠道風險檢查。
- 匯入只按當前條目的身份查詢受限候選，響應不返回候選憑證。更新已有帳戶時仍會在寫入階段重驗身份與許可權。

## API 示例

以下域名、金鑰、JWT、ID 和會話內容均為佔位符。通用成功響應使用系統現有響應封裝。

管理員會話建立受限金鑰（如系統要求 step-up，應先完成當前二次驗證流程）：

```bash
curl 'https://example.invalid/api/v1/admin/settings/admin-api-keys' \
  -H 'Authorization: Bearer <ADMIN_JWT>' \
  -H 'Content-Type: application/json' \
  --data '{
    "name": "只讀 OAuth 工具",
    "description": "讀取指定分組的 OpenAI OAuth 帳戶",
    "enabled": true,
    "expires_at": null,
    "allowed_ips": ["192.0.2.10/32"],
    "policy": {
      "rules": [{
        "permissions": ["accounts.read"],
        "group_ids": [123],
        "all_groups": false,
        "include_ungrouped": false,
        "account_types": ["oauth"],
        "platforms": ["openai"]
      }],
      "global_permissions": []
    }
  }'
```

使用受限金鑰讀取帳戶：

```bash
curl 'https://example.invalid/api/v1/admin/accounts?page=1&page_size=20' \
  -H 'x-api-key: <SCOPED_ADMIN_KEY>'
```

已授予所選分組的 `groups.models.write` 後，單獨更新其模型白名單：

```bash
curl -X PUT 'https://example.invalid/api/v1/admin/groups/123' \
  -H 'x-api-key: <SCOPED_ADMIN_KEY>' \
  -H 'Content-Type: application/json' \
  --data '{"model_allowlist":{"enabled":true,"models":["<MODEL_ID>"]}}'
```

具備上述匯入所需許可權後，新建 Codex OAuth 帳戶並由服務端隨機選擇代理：

```bash
curl 'https://example.invalid/api/v1/admin/accounts/import/codex-session' \
  -H 'x-api-key: <SCOPED_ADMIN_KEY>' \
  -H 'Content-Type: application/json' \
  --data '{
    "content": "<CODEX_SESSION_CONTENT>",
    "name": "匯入帳戶",
    "group_ids": [123],
    "update_existing": false,
    "proxy_mode": "random"
  }'
```

生命週期介面位於 `/api/v1/admin/settings/admin-api-keys`：`GET` 列表及目錄、`POST` 建立、`PUT /<KEY_ID>` 更新、`POST /<KEY_ID>/rotate` 輪換、`DELETE /<KEY_ID>` 永久撤銷、`DELETE /<KEY_ID>/record` 刪除已撤銷記錄。更新請求包含完整配置與策略；不要將未提交欄位當作保持原值的 PATCH 語義。
