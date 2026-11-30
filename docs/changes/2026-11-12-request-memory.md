# 減少長會話請求的複製與持有

- 模型候選同步讀取請求位元組，返回獨立持有的模型名。繼續收集 JSON 和 multipart 兩種解析路徑的候選。
- 壓縮標記沿用上游提前返回檢查。需要重排時保留其他欄位的順序和轉義，只重建一次請求。存在重複欄位或特殊輸入時沿用完整解碼的取值規則。
- OpenCode 協議轉換儲存經過校驗的會話標識，沿用會話來源優先順序。

上游已實現 OAuth 後設資料一次合成、請求檢視短欄位獨立持有，以及審計佇列按需分配。本次以最新 `main` 的實現為基礎。

## 壓縮標記重排的記憶體分配

以 `81ce8356d` 為基線。在 Apple M1 Pro 和 Go 1.27.4 上用相同的合成請求各執行 3 次，每次處理 1 個請求。表中為單次呼叫的累計分配中位數。

| 圖片欄位大小 | 上游基線 | 本次調整 |
| --- | ---: | ---: |
| 16 MiB | 117,475,888 B | 16,787,224 B |
| 112 MiB | 620,792,368 B | 117,450,520 B |

## 驗證

使用合成圖片和工具輸出構造長會話，分別驗證標記移動、已在末尾的快速返回，以及巢狀重複欄位。模型候選與 OpenCode 迴歸分別覆蓋大請求釋放和會話標識優先順序。

```sh
cd backend
GOMAXPROCS=2 go test -p 2 -tags=unit ./internal/pkg/requestmodel ./internal/service ./internal/handler -run 'Test.*(Compaction|OAuthInput|OpenCode|OpenAIRequestView)|^TestFromBody|^TestConflictingField' -count=1
GOMAXPROCS=2 go test -p 1 ./internal/service -run '^$' -bench '^BenchmarkCompactionTriggerLargeRequest' -benchtime=1x -benchmem
```
