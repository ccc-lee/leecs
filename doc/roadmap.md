# leecs 路線圖

leecs 是用 Lee 寫的計算機科學函式庫：資料結構、演算法、計算理論。原則是**深度與證明優先於廣度**：
每個里程碑都要有可執行的程式（`lee test` 的執行測試）與在 Lee 中證明的定理。
做不到的證明（Lee 尚不支援、或代價太高）記在本檔的「待證」欄，Lee 本身的需求記在 `doc/lee-requests.md`。

圖例：✅ 完成　🚧 進行中　⬜ 未開始

## 參考

計算理論部分以 Ct（`/Users/Shared/ccc/project/muse/lean/leanai/sci/ct/Ct`，純 Lean 4 核心的計算理論教學庫）為藍本移植，
並在 Ct 較淺的地方加深：Ct 已證的（子集構造 `toDFA_accepts_iff`、停機問題對角化、SAT→ILP 化約、STLC 型別安全、
CTL 模型檢查 `sat_iff`）逐一移植；Ct 只有程式沒有證明的（文法、圖靈機、正規表示式、PDA 不存在）在 leecs 補上定理。

| Ct 模組 | leecs 對應 | 版本 |
|---|---|---|
| `Fsm`、`Automata` | `Leecs.Automata.DFA`、`NFA` | v0.2 ✅ |
| `Regex` | `Leecs.Automata.Regex`（加上 derivative 正確性定理） | v0.3 ✅ |
| `Grammar` | `Leecs.Grammar`（加上推導 ↔ 語言定義的定理） | v0.4 |
| （無） | `Leecs.Automata.PDA`、抽取引理 | v0.5–v0.6 |
| `Turing` | `Leecs.Turing` | v0.7 |
| `Halting`、`Mu`、`MuEqTuring`、`Lambda`、`CurryHoward`、`Stlc*`、`SystemF` | `Leecs.Computability`、`Leecs.Lambda` | v0.8 |
| `NPHard` | `Leecs.Complexity` | v0.9 |
| `Temporal`、`ModelChecking` | `Leecs.Verify`（LTL 不變式、CTL 模型檢查） | v0.14（新增） |

## 版本順序

使用者的優先順序（2026-12-26）：計算理論（自動機、圖靈機、喬姆斯基階層、SAT／NP-complete）優先；
資料結構的 M1 已開頭，其餘部分與 M2 演算法排在計算理論之後或穿插進行。

| 版本 | 內容 | 狀態 |
|---|---|---|
| v0.1 | 套件骨架；M1 前半：Stack、Queue、BST | ✅ |
| v0.2 | M3a 有限自動機：DFA、NFA、子集構造、DFA/NFA 等價 | ✅ |
| v0.3 | M3b 正規表示式：derivative 比對器與正確性、正規表示式 → DFA | ✅ |
| v0.4 | M3c 文法與喬姆斯基階層：Type 0–3 文法、推導、範例語言 | ⬜ |
| v0.5 | M3d 堆疊自動機（PDA）：aⁿbⁿ、回文、括號；CFG → PDA | ⬜ |
| v0.6 | M3e 抽取引理：aⁿbⁿ 非正規（pumping lemma 證明） | ⬜ |
| v0.7 | M3f 圖靈機與 LBA：單帶 TM 模擬器、aⁿbⁿcⁿ／ww 判定器、二進位加一、忙碌海狸 | ⬜ |
| v0.8 | M3g 可計算性：停機問題不可判定（對角化證明）、λ 演算小核心 | ⬜ |
| v0.9 | M3h SAT 與 NP-complete：CNF、DPLL（可靠＋完備）、證書驗證器、歸約 3-SAT／團／獨立集／頂點覆蓋／子集和、Cook–Levin 陳述 | ⬜ |
| v0.10 | M1 後半：堆積、雜湊表、Trie、Union-Find、圖 | ⬜ |
| v0.11 | M2 排序：插入／合併／快速排序，已排序＋排列定理；二分搜尋 | ⬜ |
| v0.12 | M2 圖演算法：BFS、DFS、最短路徑、最小生成樹；動態規劃 | ⬜ |
| v0.13 | M3i 剖析：CYK、LL(1)/遞迴下降，與文法語意等價 | ⬜ |
| v0.14 | 形式化驗證（移植 Ct）：Kripke 結構、LTL 歸納不變式、CTL 模型檢查與 `sat_iff` | ⬜ |

## M1 資料結構（`src/Leecs/`）

| 模組 | 內容 | 定理 | 狀態 |
|---|---|---|---|
| `Stack` | 以 list 為模型的堆疊 | `pop_push`、`size_pop`、`pushAll_items`（LIFO） | ✅ |
| `Queue` | Okasaki 雙 list 佇列 | `toList_push`、`pop_some`、`pop_none`、`pop_of_toList`（FIFO） | ✅ |
| `BST` | Nat 鍵的二元搜尋樹（map） | `ordered_insert`、`lookup_insert_self/other`、`ordered_erase`、`lookup_erase_self/other`、`keys_sorted` | ✅ |
| `Heap` | leftist heap | 合併保持堆積性質、`findMin` 最小、元素為排列 | ⬜ |
| `HashMap` | 桶陣列（list of lists）的雜湊表 | `get_insert_self/other`、`get_erase` | ⬜ |
| `Trie` | 以 `List Bool`（位元）為鍵的 trie，字串包裝 | `mem_insert_self/other` | ⬜ |
| `UnionFind` | quick-find 模型 + 路徑壓縮實作 | `union_spec`（等價關係的變化） | ⬜ |
| `Graph` | 鄰接串列、可達性 `Reach` | `addEdge` 規格 | ⬜ |

## M3 計算理論（使用者優先）

### 喬姆斯基階層範例總表

每個範例都給：產生它的文法、一個辨識器（自動機或程式）、以及「文法推導出的 = 辨識器接受的 = 數學定義」的證明（Lee 做得到的部分）。

| 語言 | 階層 | 文法 | 辨識器 | 要證明的 | 版本 |
|---|---|---|---|---|---|
| aⁿbᵐ（`a*b*`） | Type 3 正規 | `S → aS \| T`，`T → bT \| ε` | DFA（2 個狀態＋死狀態） | 文法 ↔ DFA ↔ `w = aⁿbᵐ` | v0.4 |
| 偶數個 a、二進位可被 3 整除 | Type 3 | 右線性文法 | DFA | DFA 接受 ↔ 定義 | v0.2 |
| aⁿbⁿ | Type 2 上下文無關、非正規 | `S → aSb \| ε` | 決定性 PDA | 文法 ↔ PDA ↔ 定義；抽取引理證明非正規 | v0.4–v0.6 |
| 平衡括號 | Type 2 | `S → (S)S \| ε` | 計數器／PDA | 文法 ↔ 辨識器 | v0.4–v0.5 |
| 回文、wwᴿ | Type 2 | `S → aSa \| bSb \| a \| b \| ε` | 非決定性 PDA | 文法 ↔ `w = wᴿ` | v0.4–v0.5 |
| aⁿbⁿcⁿ | Type 1 上下文相關、非上下文無關 | 非收縮文法（`S → aSBC \| aBC`，`CB → BC`，…） | 圖靈機／線性有界自動機（LBA） | 文法推導出的都是 aⁿbⁿcⁿ（健全）；TM 判定正確；「非 CFL」先陳述，CFL 抽取引理列為待證 | v0.4、v0.7 |
| ww | Type 1、非上下文無關 | 上下文相關文法 | 圖靈機 | TM 判定正確 | v0.7 |
| 停機的機器編碼 | Type 0 遞迴可列舉、不可判定 | 模擬 TM 的無限制文法 | 通用 TM（只能半判定） | 停機問題不可判定（對角化） | v0.7–v0.8 |

### M3a 有限狀態機（`Leecs.Automata.DFA`, `NFA`）
已完成（v0.2）：`DFA.run_append`、`accepts_compl`、`accepts_inter`／`union`／`diff`（乘積構造）；
`evenTrues_accepts`（偶數個 1 ↔ `countTrue w % 2 = 0`）、`div3_accepts`（DFA 接受 ↔ 二進位值可被 3 整除）；
`NFA.accepts_iff`（模擬器 ↔ 路徑語意）、`toDFA_accepts_iff`（子集構造）、`ofDFA_lang_iff`（DFA 即 NFA）。
Mealy／Moore 機與以 `aⁿbᵐ` 為例的 DFA 留到 v0.4 與文法一起做。

- `DFA σ Q`：`start`、`step`、`accept : Q → Bool`；`run`、`accepts`；狀態可為任意型別（有限性以 `List Q` 列舉）。
- `NFA`：轉移到 `List Q`（ε 轉移另以 ε-NFA 處理）；`accepts` 以狀態集合（list）模擬。
- 子集構造 `NFA.toDFA`；**定理**：`(n.toDFA).accepts w = n.accepts w`。
- 運算封閉性：DFA 的補、交（乘積構造）、聯集，各附語言等式定理。
- 範例：偶數個 a、以 `ab` 結尾、二進位數可被 3 整除（證明 DFA 接受 ↔ `toNat w % 3 = 0`）。
- Mealy／Moore 機（有輸出的 FSM）：紅綠燈、販賣機範例。

### M3b 正規表示式（`Leecs.Automata.Regex`）
- 語法 `∅ ε a r|s rs r*`，語意 `Matches r w`（歸納定義）。
- Brzozowski derivative 比對器；**定理**：`matches r w = true ↔ Matches r w`。
- Thompson 構造 regex → ε-NFA；**定理**：語言相等（若證明過重，先以窮舉測試，列入待證）。

已完成（v0.3）：`nullable_iff`、`deriv_iff`（`deriv a r` 匹配 `w` ↔ `r` 匹配 `a :: w`）、`matches_iff`（比對器正確）、
`toDFA_accepts_iff`（以正規表示式為狀態的 derivative DFA 接受 `r` 的語言，即「正規表示式 ⊆ DFA 語言」）。
待做：反方向 DFA → 正規表示式（狀態消去法），以及 derivative DFA 的狀態有限性（相似性商）、Thompson 構造。

### M3c 文法與喬姆斯基階層（`Leecs.Grammar`）
- 一般文法 `Grammar`：產生式 `List Sym → List Sym`，一步推導 `Step`，多步 `Derives`（自反遞移閉包）。
- 分類器：`isRegular`（Type 3，右線性）、`isContextFree`（Type 2）、`isContextSensitive`（Type 1，非收縮）、Type 0。
- 範例語言與證明：
  - Type 3：`a*b*`、`aⁿbᵐ`（右線性文法）；**定理**：文法產生的字串恰為 `aⁿbᵐ`，且有 DFA 接受同一語言。
  - Type 2：`aⁿbⁿ`、回文、平衡括號；**定理**：`S → aSb | ε` 推導出 `w` ↔ `w = aⁿbⁿ`。
  - Type 1：`aⁿbⁿcⁿ`（非收縮文法）；**定理**：可推導 → 形如 `aⁿbⁿcⁿ`（健全性）；完備性以具體 n 驗證或證明。
  - Type 0：模擬圖靈機的無限制文法（範例）。
- 有界推導搜尋（BFS 於句型），用來在測試中列舉語言的前幾個字串。

### M3d 堆疊自動機（`Leecs.Automata.PDA`）
- `PDA`：狀態、輸入、堆疊符號，非決定性轉移；以組態（configuration）的步驟關係定義接受。
- 決定性 PDA 範例：`aⁿbⁿ`、平衡括號；**定理**：接受 ↔ 語言定義。
- `wwᴿ`（偶數長回文）的非決定性 PDA。
- CFG → PDA 的標準構造（一狀態 PDA）；**定理**：語言相等（至少健全性）。

### M3e 非正規性
- 抽取引理（pumping lemma）對 DFA 的證明（鴿籠原理於 `run` 的狀態序列）。
- **定理**：沒有 DFA 接受 `aⁿbⁿ`；同樣手法用於 `aⁿbⁿcⁿ` 不是 CFL 留待（CFL 抽取引理較重）。

### M3f 圖靈機（`Leecs.Turing`）
- 單帶 TM：帶子為 `(左 list, 目前符號, 右 list)` 的 zipper；`step`、`run fuel`。
- 範例機器：二進位加一、`aⁿbⁿcⁿ` 判定器、複製字串、忙碌海狸（2、3 狀態）。
- **定理**：加一機對所有輸入正確（`toNat` 規格）；`aⁿbⁿcⁿ` 機在接受的輸入上正確（以 fuel 界）。
- 多帶 TM 到單帶的模擬（可選）。

### M3g 可計算性與 λ 演算（`Leecs.Computability`, `Leecs.Lambda`）
- 以 Lee 函式為「程式」的停機問題對角化論證：不存在 `halts : Prog → Input → Bool` 的抽象版本。
- 無型別 λ 演算（de Bruijn）：代換、β 化簡、正規序求值；Church 數；SKI 組合子。
- 簡單型別 λ 演算：型別保持（subject reduction）、進展（progress）。

### M3h SAT 與 NP-complete（`Leecs.Complexity`）
- CNF、指派、`eval`；暴力求解器與 DPLL（單元傳播、純文字）；**定理**：DPLL 回傳的模型滿足公式（可靠性），回傳 UNSAT 時無模型（完備性）。
- 驗證器形式的 NP：`Verifier`（多項式大小證書以 list 長度界表示）。
- 多項式時間歸約（以函式＋正確性定理表示，時間界以步數計數或列入待證）：
  - SAT → 3-SAT（子句切分），**定理**：可滿足性保持。
  - 3-SAT → 獨立集、獨立集 ↔ 團（Clique，補圖）、獨立集 ↔ 頂點覆蓋（補集），各附「是實例 ↔ 歸約後是實例」定理。
  - 3-SAT → 子集和（Subset Sum，十進位編碼），3-SAT → 3-著色（可選）、哈密頓路徑：驗證器與暴力求解器。
- 證書與多項式時間驗證器：每個問題都有 `verify : Instance → Certificate → Bool`，並證明 `∃ c, verify x c = true ↔ x 是實例`。
- Cook–Levin 定理：先陳述（SAT 是 NP-complete，以驗證器定義 NP、以歸約函式定義 NP-hard），再以 M3f 的圖靈機表格編碼成 CNF（大型目標；先做小例子的編碼與測試）。
- 與 Lee 的 `Std.Sat`（RUP 證書、`sat_decide`）銜接：以 leecs 的 CNF 轉成 `Sat` 格式。

## M2 演算法
- 排序：插入、合併、快速排序；**定理**：輸出已排序（`List.Pairwise (· ≤ ·)`）且為輸入的排列（`List.Perm`）。
- 二分搜尋：在已排序陣列上找到 ↔ 元素存在。
- 圖：BFS（最短邊數）、DFS（可達性完備且健全）、Dijkstra、Kruskal/Prim（以 M1 的 Union-Find 與 Heap）。
- 動態規劃：費氏數、LCS、背包；**定理**：記憶化版本等於遞迴定義。

## 慣例
- 模組在 `src/Leecs/`，命名空間 `Leecs.X`；`src/Leecs.lee` 匯入全部。
- 測試在 `tests/`（`lee test`），範例在 `examples/`。
- 鍵值先用 `Nat`（讓 `omega` 可用）；泛型版本在需要時再加。
