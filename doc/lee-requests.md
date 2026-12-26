# 對 Lee 的需求

leecs 開發中遇到、需要 Lee（語言、編譯器、執行時期、工具鏈）提供或修正的事項。leecs 不修改 Lee 的
repository，先以 workaround 處理，Lee 改好後再移除。每項：需求、最小重現（`doc/repro/`）、目前的 workaround、狀態。

| # | 需求 | 目前的 workaround | 狀態 |
|---|---|---|---|
| 1 | core 加上 `DecidableEq Char`（以及 `UInt8`…`UInt64`）。正規表示式、自動機、文法的字母表最自然是 `Char`，`deriv`、子集構造都要比較符號；目前 `'a' = 'b'` 沒有 `Decidable` instance | `src/Leecs/Prelude.lee` 的 `Leecs.Char.decEq'`：比較 `val`（`Nat.decEq`），再用結構外延 `Char.ext'` | 待 Lee |

## 最小重現

### 1. `DecidableEq Char`

`doc/repro/r1_char_deceq.lee`：

```lean
example : Decidable ('a' = 'b') := inferInstance
```

lee 2.12.0：`failed to synthesize instance Decidable (Char.mk 97 = Char.mk 98)`。
