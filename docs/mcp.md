# 平臺管理 MCP（OAuth）

平臺內建遠端 MCP 服務，通過 **Streamable HTTP + OAuth 授權碼 / S256 PKCE** 接入。客戶端只需配置 MCP 地址；連線時開啟瀏覽器登入平臺，再明確同意個人或管理員範圍、只讀或讀寫許可權。無需建立、複製或儲存靜態令牌。

## 部署

MCP 預設關閉。只有顯式配置穩定、可信的公開 MCP 地址後，才會開放 MCP 資源端點、OAuth 發現及客戶端註冊介面，側欄也才會顯示 **MCP 接入**。例如：

```sh
MCP_PUBLIC_URL=https://api.example.com/api/v1/mcp
```

也可以在配置檔案中設定：

```yaml
mcp:
  public_url: https://api.example.com/api/v1/mcp
```

地址必須是站點根路徑下的 `/api/v1/mcp`，不帶尾斜槓、查詢引數或片段；OAuth 發現端點同樣位於站點根路徑，因此不支援掛在子路徑（如 `https://example.com/sub2api/`）下部署。生產環境使用 HTTPS；本機開發允許 localhost 或迴環 IP 的 HTTP 地址。服務不會從前端 URL、請求 Host 或轉發頭推斷該地址；未配置時 MCP 及其 OAuth 介面均返回 503。清空該配置即可關閉 MCP，已簽發的令牌隨之無法使用。

同域部署只需上述 MCP 地址。前後端分域時，另外配置平臺前端 URL（管理設定或 `SERVER_FRONTEND_URL`），用於定位瀏覽器授權頁。反向代理需轉發 `/api/v1/mcp`、`/api/v1/mcp/oauth/*` 及下列 `/.well-known/*` 發現端點，保留 Authorization、Accept 和 MCP 協議請求頭。瀏覽器客戶端訪問 MCP 資源仍需符合平臺的 CORS/Origin 白名單。

## 連線

1. 在支援遠端 MCP OAuth 的客戶端中新增 `https://api.example.com/api/v1/mcp`。
2. 客戶端發現授權伺服器，註冊公共客戶端，並自動生成 PKCE 引數。
3. 瀏覽器開啟平臺登入與授權頁面。檢查應用名稱和返回地址，選擇授權範圍及許可權，再點選同意。
4. 客戶端自動交換授權碼並重新整理訪問令牌。

適用於使用 `mcpServers` 和 `url` 配置的客戶端：

```json
{
  "mcpServers": {
    "sub2api": {
      "url": "https://api.example.com/api/v1/mcp"
    }
  }
}
```

不同客戶端的配置結構可能不同；傳輸使用 Streamable HTTP，認證使用 OAuth。平臺不接受模型呼叫 API Key、瀏覽器 JWT、管理員 API Key 或靜態 MCP 令牌作為 MCP 憑證。

## 授權與撤銷

預設授權為**個人範圍、只讀**。管理員可以在明確同意時選擇管理員範圍；啟用平臺敏感操作二次驗證時，授予管理員範圍同樣需要 step-up。授予**管理員範圍的讀寫**許可權時，無論是否啟用該開關，都必須已開啟 TOTP 並完成一次 step-up 驗證。

- **個人範圍**：只操作當前使用者的資料，即使授權人是管理員也不會開放管理工具。
- **管理員範圍**：僅管理員可授予，可使用目錄內管理工具及自己的個人工具。
- **只讀**：不列出寫工具，直接呼叫寫工具同樣會被拒絕。
- **讀寫**：開放對應範圍內的修改工具，包括刪除 API Key、調整餘額、停用帳戶和撤銷訂閱等操作。

OAuth scope 為 `mcp`，實際工具許可權由瀏覽器中確認的授權範圍與讀寫選項決定。重新整理不會擴大許可權，改變許可權需要重新授權。客戶端應用名來自注冊請求，並不代表平臺驗證了該應用；授權頁面同時顯示其回撥地址。

授權碼有效期 5 分鐘且只能兌換一次。訪問令牌有效期最多 10 分鐘；授權及重新整理令牌最長 30 天，重新整理令牌每次使用都會輪換。重複使用授權碼或已消費的重新整理令牌會撤銷該授權。服務端僅儲存憑證摘要。

登入平臺後，側欄 **MCP 接入**（`/settings/mcp`）可檢視並撤銷已授權應用。每使用者最多 20 個有效授權。撤銷、密碼或登入標識變更、使用者停用都會阻止後續呼叫及重新整理；管理員失去角色後，其管理員授權也失效。“撤銷全部會話”會同時撤銷該使用者的全部 MCP 授權。停用使用者會持久撤銷其全部授權，取消管理員角色會持久撤銷其管理員授權，之後重新啟用或重新授予角色也不會恢復舊授權。頁面不顯示訪問或重新整理令牌，MCP 工具無法自行授予新授權。

## 工具目錄

客戶端通過 `tools/list` 獲取當前 OAuth 授權可用的工具及完整引數說明。

| 範圍 | 工具 | 用途 |
| --- | --- | --- |
| 個人 | `user_get_profile`、`user_get_platform_quotas` | 檢視個人資料、餘額、限額和平臺額度 |
| 個人 | `user_list_groups`、`user_list_channels` | 檢視可用分組、渠道及模型 |
| 個人 | `user_list_api_keys`、`user_get_api_key` | 查詢自己的 API Key 後設資料和限額 |
| 個人 | `user_create_api_key`、`user_update_api_key`、`user_delete_api_key` | 建立、修改、停用或刪除自己的 API Key |
| 個人 | `user_list_usage`、`user_get_usage_stats`、`user_get_dashboard` | 查詢請求明細、用量統計和儀表盤 |
| 個人 | `user_list_subscriptions`、`user_get_subscription_summary` | 檢視自己的訂閱和剩餘額度 |
| 管理員 | `admin_get_dashboard`、`admin_get_ops_overview` | 平臺經營統計和運維概覽 |
| 管理員 | `admin_list_users`、`admin_get_user`、`admin_update_user`、`admin_update_user_balance` | 查詢使用者，調整狀態、限額、分組許可權和餘額 |
| 管理員 | `admin_list_groups`、`admin_get_group`、`admin_create_group`、`admin_update_group`、`admin_delete_group` | 管理分組基礎配置、價格倍率、額度和模型白名單 |
| 管理員 | `admin_list_accounts`、`admin_get_account`、`admin_update_account`、`admin_set_account_schedulable`、`admin_clear_account_error` | 管理上游帳戶的狀態、排程、併發、優先順序和有效期 |
| 管理員 | `admin_list_usage`、`admin_get_usage_stats` | 查詢全站請求明細和用量統計 |
| 管理員 | `admin_list_subscriptions`、`admin_get_subscription`、`admin_assign_subscription`、`admin_extend_subscription`、`admin_revoke_subscription` | 查詢、分配、延長和撤銷訂閱 |

工具只開放明確列出的欄位；不提供任意 HTTP 請求、任意 URL、密碼/角色修改、身份繫結、上游憑證管理、備份恢復或支付工具。普通查詢和修改結果會去除 API Key、上游令牌等憑證。`user_create_api_key` 的建立結果包含新 API Key，便於配置應用；不要將該結果公開分享。

現有業務許可權、資源歸屬、平臺模式限制、管理合規確認、限流和操作審計繼續生效。模型返回的建議不會繞過這些規則。MCP 的每次工具呼叫（包括只讀查詢）都會寫入操作審計，認證方式為 `mcp_oauth`，並附帶 `mcp_grant_id` 和 `mcp_tool`。

## 引數示例

工具引數使用 `id`、`query`、`body` 三種欄位。路徑中的資源 ID 放在頂層 `id`，查詢條件放在 `query`，修改欄位放在 `body`。未提供的更新欄位保持原值；未知欄位會被拒絕。分頁從 1 開始，每頁最多 100 條。

建立 API Key、調整使用者餘額和延長訂閱還要求頂層 `idempotency_key`，可使用 UUID。同一次操作重試時保持該值和引數一致；新的操作使用新值。平臺沿用已有冪等機制，避免超時重試造成重複建立或重複扣加款。

查詢自己的用量：

```json
{
  "name": "user_list_usage",
  "arguments": {
    "query": {
      "page": 1,
      "page_size": 20,
      "start_date": "2026-10-01",
      "end_date": "2026-10-28",
      "timezone": "Asia/Shanghai"
    }
  }
}
```

日期格式為 `YYYY-MM-DD`，起止日期均包含在統計範圍內；時區使用 IANA 名稱。管理員自定義統計範圍請同時提供起止日期。

建立一個有額度和有效期的個人 API Key：

```json
{
  "name": "user_create_api_key",
  "arguments": {
    "idempotency_key": "create-development-key-20261028-1",
    "body": {
      "name": "development",
      "group_id": 12,
      "quota": 10,
      "expires_in_days": 7
    }
  }
}
```

先使用 `user_list_groups` 確認可用分組 ID。上述操作要求個人或管理員範圍的讀寫授權。

暫停一個上游帳戶的排程：

```json
{
  "name": "admin_set_account_schedulable",
  "arguments": {
    "id": 42,
    "body": { "schedulable": false }
  }
}
```

餘額調整和訂閱分配會改變實際計費權益。傳送前確認目標和金額/天數；客戶端超時後先查詢結果，避免盲目重複呼叫。

## 協議與發現

| 端點 | 用途 |
| --- | --- |
| `GET /.well-known/oauth-protected-resource/api/v1/mcp` | RFC 9728 資源後設資料；根路徑 `/.well-known/oauth-protected-resource` 也可發現 |
| `GET /.well-known/oauth-authorization-server` | RFC 8414 授權伺服器後設資料 |
| `POST /api/v1/mcp/oauth/register` | RFC 7591 公共客戶端動態註冊，返回 HTTP 201 |
| `/oauth/mcp/authorize` | 前端登入與明確同意頁面 |
| `POST /api/v1/mcp/oauth/token` | 授權碼兌換與重新整理，表單編碼 |
| `POST /api/v1/mcp/oauth/revoke` | RFC 7009 撤銷，表單編碼 |

未認證 MCP 請求返回 401，`WWW-Authenticate` 提供 `resource_metadata` 和 `scope="mcp"`。客戶端只支援 `token_endpoint_auth_method=none`、`response_type=code`、S256 PKCE，以及授權碼/重新整理兩種 grant type。回撥 URI 必須與註冊值精確匹配，使用 HTTPS 或本機 HTTP；不支援萬用字元。當前不提供遠端 client metadata URL 自動抓取。註冊請求體不超過 4 KiB；`client_name` 最多 100 個字元，且不得包含控制字元、雙向文本控制符或零寬字元等不可見字元。

授權請求和授權碼兌換必須攜帶精確匹配 MCP 地址的 `resource`。重新整理可省略 `resource`，此時沿用原授權；傳入不同資源會被拒絕。`state` 會原樣返回客戶端。授權碼與客戶端、回撥、資源和 PKCE 繫結；客戶端應安全保管 verifier 和重新整理令牌。

檢視發現資訊：

```sh
curl 'https://api.example.com/.well-known/oauth-protected-resource/api/v1/mcp'
curl 'https://api.example.com/.well-known/oauth-authorization-server'
```

服務使用官方 Go MCP SDK 的無狀態 Streamable HTTP 模式，POST 返回 JSON；GET 事件流和 DELETE 會話操作返回 405。每個 HTTP 請求只能包含一個 JSON-RPC 物件，JSON-RPC 批次請求（包括未宣告 `MCP-Protocol-Version` 的舊版本請求）一律返回 400。每次 HTTP 請求重新校驗授權，響應禁止快取。工具結果以單個文本塊返回 JSON `{"http_status": …, "result": …}`，不再重複寫入 `structuredContent`；編碼後超過 2 MiB 的結果會被拒絕，請縮小查詢範圍或分頁大小。業務 API 失敗以工具結果 `isError: true` 返回，原 HTTP 狀態位於 `http_status`。工具執行限制 30 秒並傳遞客戶端斷開取消；寫操作超時後應查詢狀態再決定是否重試。

`/api/v1/mcp` 在認證前先按客戶端 IP 限流（每分鐘 600 次），認證後再使用獨立的按使用者入口限流桶；每個實際工具呼叫只消耗一次管理面全域性額度，聚合統計仍受 Heavy 限流。授權的最近使用時間每分鐘最多寫入一次。動態註冊、兌換和撤銷介面有獨立 IP 限流。上述 IP 限流把同一 IPv6 /64 網段視為一個客戶端，Redis 不可用時拒絕請求。

## 開發

工具目錄位於 `backend/internal/managementmcp/catalog.go`。新增工具應繫結已有管理路由，使用封閉引數 schema，並覆蓋許可權、資源歸屬、引數邊界及憑證脫敏測試。

OAuth 儲存由 `249_mcp_oauth.sql` 建立。動態註冊不寫資料庫：`client_id` 是服務端簽名的無狀態標識，自帶客戶端名稱、回撥 URI 摘要和 grant type，簽名金鑰首次使用時生成並儲存在 `security_secrets`，多例項共享。只有使用者同意授權後才寫入授權記錄，因此匿名註冊不會佔用儲存，也沒有可被佔滿的全站名額。每次新授權時有界清理過期 7 天以上的授權。瀏覽器使用 JWT 保護的 `/api/v1/user/mcp/config` 獲取服務端配置的連線地址、`/api/v1/user/mcp/authorize` 預覽/決定授權，以及 `/api/v1/user/mcp/grants` 列表、撤銷介面。客戶端協議端點返回標準 OAuth JSON，瀏覽器介面沿用平臺響應格式。
