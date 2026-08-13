|| SYNC | ASYNC | ASYMM |
| ----- | ----- | ----- | ----- |
| Exception Happens | 當場精確例外,指得出是哪一條指令 | head只設一個 flag,OS 通常在下次系統呼叫才檢查2 | load 用 SYNC、store 用 ASYNC |
| performance cost | heaviest | cheapest | modest |

PS. AmpereOne 只支援 SYNC —— 沒有 ASYNC、沒有 ASYMM

```
load-tag  →  check-tag  →  load-value
└──────── 這兩步必須先完成 ───────┘
```