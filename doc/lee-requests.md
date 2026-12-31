# 對 Lee 的需求

leecs 開發中遇到、需要 Lee（語言、編譯器、執行時期、工具鏈）提供或修正的事項。leecs 不修改 Lee 的
repository，先以 workaround 處理，Lee 改好後再移除。每項：需求、最小重現（`doc/repro/`）、目前的 workaround、狀態。

| # | 需求 | 目前的 workaround | 狀態 |
|---|---|---|---|
| 1 | core 加上 `DecidableEq Char`（以及 `UInt8`…`UInt64`）。正規表示式、自動機、文法的字母表最自然是 `Char`，`deriv`、子集構造都要比較符號；目前 `'a' = 'b'` 沒有 `Decidable` instance | `src/Leecs/Prelude.lee` 的 `Leecs.Char.decEq'`：比較 `val`（`Nat.decEq`），再用結構外延 `Char.ext'` | ✅ Lee 2.14 core 已有；leecs v0.50 移除 workaround |
| 2 | core 加上 `DecidableEq (List α)`（給 `[DecidableEq α]`），以及 `deriving DecidableEq` 對含 `List` 欄位的型別可用。文法的句型是 `List Sym`，BFS 去重、比較都需要 | `src/Leecs/Prelude.lee` 的 `Leecs.listDecEq` 與 instance `List.decEq'` | ✅ Lee 2.14 `import Std.DecEq`（opt-in）；leecs v0.50 移除 workaround，Prelude 匯入 `Std.DecEq` |
| 3 | core 加上 `DecidableEq (α × β)`（以及 `Option α`、`Sum`）。PDA 的組態是 `Q × List σ × List Γ`，BFS 去重需要 | `src/Leecs/Prelude.lee` 的 `prodDecEq` 與 instance `Prod.decEq'` | ✅ Lee 2.14 core 已有（含 `Option`、`Sum`）；leecs v0.50 移除 workaround |

## 最小重現

### 1. `DecidableEq Char`

`doc/repro/r1_char_deceq.lee`：

```lean
example : Decidable ('a' = 'b') := inferInstance
```

lee 2.12.0：`failed to synthesize instance Decidable (Char.mk 97 = Char.mk 98)`。

### 2. `DecidableEq (List α)`

`doc/repro/r2_list_deceq.lee`：

```lean
example : Decidable ([1, 2] = [1, 2]) := inferInstance
```

lee 2.12.0：沒有 instance。

### 3. `DecidableEq (α × β)`

`doc/repro/r3_prod_deceq.lee`：`example : Decidable ((1, 2) = (1, 2)) := inferInstance` 失敗。

### 4. `rw … at *` 在 `cases` 之後 panic

`doc/repro/r4_rw_at_star_panic.lee`：

```lean
inductive Step : Nat → Nat → Prop where
  | inc {s : Nat} : s = 0 → Step s (s + 1)

theorem t (a b : Nat) (h : Step a b) (i : a + 1 = 1) : b = 1 := by
  cases h with
  | inc hp =>
    rw [hp] at *
```

lee 2.49.0：`thread '<unnamed>' panicked at crates/lee-elab/src/meta.rs:203:18: not a local`。
（leecs 的 `OS.Semaphore` 改成逐一列出假設 `simp only [...] at i1 i2 i3` 避開。）

✅ Lee 2.53.0 已修：不再 panic；如同 Lean，`rw [hp] at *` 不改寫 `hp` 本身，目標也一併改寫並以 `rfl` 關閉，所以重現檔拿掉了原本的 `exact i`。
