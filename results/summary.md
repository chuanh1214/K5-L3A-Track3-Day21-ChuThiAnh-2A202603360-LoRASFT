# Kết quả bước 3

| run | contract | mode | pass^1 | pass^k | format | prompt tok/call | tok/solved | label |
|---|---|---|---|---|---|---|---|---|
| base-tool-zero | tool | zero | 0.20 | 0.15 | 1.00 | 946 | 8775 | live |
| base-tool-few | tool | few | 0.40 | 0.35 | 1.00 | 1916 | 9880 | live |
| base-sql-few | sql | few | 0.32 | 0.20 | 0.65 | 471 | 1593 | live |
| adapted-tool-zero | tool | zero | 0.95 | 0.95 | 1.00 | 1026 | 3010 | live |
| adapted-sql-few | sql | few | 0.42 | 0.35 | 0.97 | 471 | 1222 | live |

```json
{
 "trained_contract": "tool",
 "best_base_prompt": "few",
 "k": 3,
 "pass_k": {
  "base_best": 0.35,
  "adapted": 0.95
 },
 "tokens_per_solved": {
  "base_best": 9880,
  "adapted": 3010
 },
 "regression": {
  "contract": "sql",
  "base": 0.2,
  "adapted": 0.35,
  "delta": 0.15
 }
}
```
