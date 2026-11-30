# OpenAI 請求的 JSON 批次編輯

`openAIRequestView.ApplyPatches` 使用 `github.com/MoeForge/moego/ojson` 的
`Doc` 合併同一請求上的多次欄位修改，最後只生成一次完整結果。依賴固定為
`v0.1.0-alpha.1`（`d016502783037edc58e422331be2b6775d578c13`）。

這項最佳化不替換其他 gjson/sjson 呼叫、encoding/json 解碼、協議轉換或用量提取。
未知欄位、順序、重複鍵、數字拼寫和未修改文本由位元組級差分測試保護。

## 適用範圍

批次路徑只接受有效 JSON 物件、2–16 次標量修改、最多四級 ASCII 識別符號路徑。
根物件及被修改路徑經過的原始父物件最多各 64 個成員。大 input、圖片 data URL
或其他未修改內容不因其大小或內部欄位數量而被排除。

下列情況沿用已有的順序 sjson 實現：單次編輯，查詢/索引/非 ASCII 路徑，
異常 JSON，字串父節點，父子路徑交疊，容器或自定義序列化值，以及密集物件。
這些限制是最佳化資格判定，不增加請求拒絕規則。

限制物件成員數量很重要：Doc 會為經過的容器建立臨時成員索引。一個約 40 KB、
4096 個短欄位的物件，在直接使用 Doc 的實驗中會累計分配約 720 KB，原 sjson
約 82 KB。現在這種物件回到原實現，不再增加該索引。預檢只借用原始輸入，
不通過 `Doc.Get` 檢查已經修改的父物件，避免其重新物化大型容器。

## 所有權和預算

- 輸入 body 在呼叫期間不可修改；Doc 和預檢結果不會跨呼叫儲存。
- `ApplyPatches` 的每種策略（批次 Doc、單次編輯、順序 sjson）都產生一份獨立
  輸出，統一計入預算：編輯前先按輸入長度預留，預算不足時在任何編輯工作之前拒絕；
  生成後按實際輸出長度多退少補，失敗則全部退回。批次和非批次請求的拒絕條件相同。
- Forward 為每次 patch 輸出開啟 `WithRequestBodyMemoryScope` 子額度。新輸出取代
  舊輸出時歸還舊額度，Forward 返回時歸還最後一份，因此帳號切換重試不會在 handler
  返回前累積改寫後的 body。ingress 額度仍隨 handler 的既有釋放函式歸還。
- 該額度覆蓋 patch 輸出，不是整個程序堆的上限：順序 sjson 的中間副本、
  decode+marshal 回退以及 Doc 成員索引不單獨計入，後者通過上面的資格限制控制。
- Doc 拒絕某次編輯時改用順序 sjson；sjson 也無法表達時（例如在陣列下設定鍵），
  Forward 把待處理的 patch 重放到解碼後的 map 上，走既有 marshal 回退，不會重複
  執行同一批 patch。
- 預算耗盡立即返回，不通過另一種序列化方式繞過預算，也不切換帳號重試。
  未提交 HTTP 響應時返回 503 和 `Retry-After: 1`；已有 SSE 心跳時發出
  `response.failed`，保留預期 503 的錯誤記錄。
- 呼叫方繼續決定取消和上游用量排空策略；編輯函式沒有新增提前取消語義。

## 相容性邊界

上游 alpha 在 Go 1.27.3 下的差分測試存在非法 UTF-8 路徑鍵的輸出位元組差異：
實際 U+FFFD 和 `\ufffd` 解碼後值相同，但位元組不同。此類路徑不進入本次批次路徑。
所有結構體/自定義值也保留原實現，避免改變自定義序列化的呼叫次數。

## 驗證和基準

從 `backend` 執行：

```sh
go test -race ./internal/service -run '^(TestOpenAIRequestPatches_|TestOpenAIRequestView_|TestOpenAIGatewayService_OAuthLegacy_UpstreamRequestIgnoresClientCancel)' -count=1
go test -race ./internal/pkg/httputil -run 'Test(ReserveRequestBodyMemory|RequestBodyMemoryBudget)' -count=1
go test -race ./internal/handler -run '^TestOpenAIForwardRequestBodyMemoryOverload' -count=1
go test -race github.com/MoeForge/moego/ojson -run '^TestDoc' -count=1
go test ./internal/service -run '^$' -bench '^BenchmarkOpenAIRequestPatches' -benchmem -benchtime=150ms -count=3 -cpu=1
```

`SequentialSJSON` 保留原順序實現作為基準和位元組級 oracle。`ApplyPatches` 包含
最佳化資格檢查和完整 JSON 驗證成本；兩個基準均不包括 request view 構造。
既有 `BenchmarkOpenAIResponses_LargeInputRawPatch` 則包含 view 構造。

基準報告的 B/op 是每次呼叫累計分配位元組，不能當作駐留堆或 RSS，也不能直接推斷
整站吞吐、首 token 延遲或上游請求耗時。單次修改應保持相同分配；密集物件回退
會有額外預檢成本。ARM64 的當前 ojson 沒有 AMD64 的 AVX2 路徑，應單獨測量。

### 2026-11-03 實測

Go 1.27.3，每組 150ms × 3，單 CPU，中位數。Linux 使用支援 AVX2 的
Xeon Skylake，並固定 CPU；Mac 使用 Apple M2。六次修改包含模型、reasoning、
刪除 previous_response_id、輸出上限及 service_tier，輸入主體是長文本。

| 平臺 / 輸入 / 修改次數 | 原順序實現 | 批次實現 | 原累計分配 | 新累計分配 |
|---|---:|---:|---:|---:|
| Linux AMD64 / 1 MiB / 6 | 3.816 ms | 0.756 ms | 6,341,302 B | 1,058,416 B |
| Linux AMD64 / 8 MiB / 6 | 23.162 ms | 5.353 ms | 50,381,747 B | 8,398,448 B |
| Mac ARM64 / 1 MiB / 6 | 2.446 ms | 1.263 ms | 6,341,291 B | 1,058,416 B |
| Mac ARM64 / 8 MiB / 6 | 12.023 ms | 9.290 ms | 50,381,720 B | 8,398,448 B |

單次修改在兩個平臺保持相同累計分配。4096 欄位的密集根物件回退後，Linux
耗時約 170 μs、累計分配 82,081 B，與原實現相當；密集巢狀物件預檢增加約 6%
耗時，分配相同。三個重複巢狀葉節點修改在 Linux 上約快 2.1 倍；Mac 上約慢 8%，
但兩個平臺累計分配都從 3,171,120 B 降到 1,057,520 B。收益取決於輸入與架構。

相關服務、handler、預算和上游 Doc 定向 race 測試通過；Linux AMD64 構建、
`go vet` 通過。當前本機 golangci-lint 2.13.2 的匯入器最多支援 export data v4，
無法讀取 Go 1.27.3 的 v5，lint 未完成。`go mod tidy -diff` 僅提示清理專案已有的
舊依賴校驗和，本次僅加入 moego 所需校驗和，沒有混入這些無關清理。

## Messages 與 Responses 熱點最佳化（2026-11-04）

這批最佳化減少重複工作，保留現有解析器和相容處理的語義：

- `collectCacheControlPaths` 在同步掃描內借用 system/messages/tools 的原始檢視，
  返回的路徑和日誌字串仍擁有獨立儲存。斷點數量限制和 TTL 順序檢查仍分兩遍，
  保留重複鍵刪除後露出下一個值的既有行為。
- OAuth Responses 的 orphan 清理先檢查是否可能需要修改。沒有工具輸出或存在
  有效 `previous_response_id` 時跳過完整解碼；重複相關鍵、轉義鍵/型別及疑似工具
  輸出繼續走原 decoder/sanitizer。預檢覆用已有位元組範圍掃描，不展開大段轉義文本。
  原先的首個 input 陣列資格判斷、末重複鍵解碼和非法/尾隨 JSON 錯誤保持不變。
- `RequestBodyRef` 儲存成功解析的只讀快照，包含獨立標量字串、協議和欄位偏移，
  不額外引用舊 body。未變化的 `CloneForBody`/`ReplaceBody` 恢復快照；顯式
  `RequestBodyRef.Replace` 即使傳入同一 slice 也會失效。每次重試仍建立獨立 Ref，
  清空上游接受回撥。手工構造、解析失敗、協議或 body 改變均繼續解析。
- 複用除了要求 slice 起點和長度相同，還要求內容的 `maphash` 指紋與解析時一致。
  指紋每次複用需要一遍雜湊，遠低於完整解析；它讓違反只讀約定的原地修改退回
  重新解析，而不是恢復過期的模型、流式標記或欄位偏移。

body 的輸入與 `Bytes()` 結果均為只讀借用；任何仍被請求或重試持有的底層儲存都不應
原地修改。快照的恢復也會覆蓋臨時改動過的派生標量，與原先重新解析的效果一致。
快照增加少量固定後設資料，不是新的跨請求快取，沒有後臺生命週期或大 body 保留。

專用基準：

```sh
go test ./internal/service -run '^$' -bench '^(BenchmarkCacheControlPathsLargeContent|BenchmarkOpenAIResponsesOrphanPrecheck|BenchmarkGatewayRequestBodyReuse)$' -benchmem -benchtime=150ms -count=3 -cpu=1
```

`GatewayRequestBodyReuse` 從已經完成首次解析的請求開始，對比一次帳號嘗試的 clone
和兩次未變化的重新整理。`Reparse` 強制走完整解析，包含新增快照的固定成本，不能當作
舊提交的精確分配基線；`Reuse` 不代表整個請求已不需要 JSON 解析。
`OpenAIResponsesOrphanPrecheck` 僅比較 orphan 階段；cache_control 的舊版基線可以
通過 Go overlay 使用修改前的 `gateway_claude_oauth_body.go` 測量。

實測環境為 Go 1.27.3、Linux AMD64 Xeon Skylake，固定單核、150ms × 3，中位數：

| 元件 / 合成輸入 | 對照耗時 | 最佳化後耗時 | 對照累計分配 | 最佳化後累計分配 |
|---|---:|---:|---:|---:|
| cache_control 無需修改 / 1 MiB | 5.854 ms | 5.119 ms | 2,114,374 B | 476 B |
| cache_control 無需修改 / 8 MiB | 45.250 ms | 41.575 ms | 16,794,468 B | 476 B |
| Responses orphan / 4 MiB / 無 previous_response_id | 38.238 ms | 14.168 ms | 28,676,176 B | 10 B |
| Responses orphan / 4 MiB / 有 previous_response_id | 38.070 ms | 8.252 ms | 28,676,204 B | 6 B |
| Messages 三次後續解析 / 8 MiB / 強制解析與複用 | 63.068 ms | 0.000234 ms | 840 B | 240 B |

cache_control 輸入含固定三個斷點和變長普通文本，主要收益是消除複製；兩遍掃描仍在。
Responses 輸入含大段轉義文本，無需修改，最佳化後各規模均為 0 allocs/op；少量 B/op
包含執行時攤銷，不能把它解釋為整個閘道器零分配。Messages 一行不包括首次解析，
也不包括實際執行相容處理、網路傳輸或上游推理。這些結果不用於推斷整站吞吐。

Messages 一行測量於加入內容指紋之前。加入指紋後每次複用需要一遍 `maphash`：
Apple M2 上 8 MiB 複用約 2.1 ms（強制解析約 60 ms），1 MiB 約 0.26 ms，
分配不變（240 B/op）。

服務層相關 unit/race 迴歸、handler 的取消/切換/預算迴歸、最終邊界用例 race 複驗、
`go vet` 和 Linux 基準程式編譯均通過。倉庫 fuzz 執行 1,393 次通過；將當前源函式
原樣提取到臨時模組後的 15 秒 isolated fuzz 執行 34,363 次通過。`golangci-lint`
仍受 Go 1.27.3 export data v5 與當前匯入器僅支援 v4 的工具鏈相容問題阻斷。
