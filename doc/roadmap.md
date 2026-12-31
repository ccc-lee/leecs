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
| `Grammar` | `Leecs.Grammar`（加上推導 ↔ 語言定義的定理） | v0.4 ✅ |
| （無） | `Leecs.Automata.PDA`、抽取引理 | v0.5–v0.6 |
| `Turing` | `Leecs.Turing`、`Leecs.Turing.Universal`（UTM） | v0.7 |
| `Halting`、`Mu`、`MuEqTuring`、`Lambda`、`CurryHoward`、`Stlc*`、`SystemF` | `Leecs.Computability`、`Leecs.Lambda` | v0.8 |
| `NPHard` | `Leecs.Complexity` | v0.9 |
| `CurryHoward`、`Stlc*`、`SystemF` | `Leecs.Logic.HOL`、`Leecs.Lambda` | v0.13 |
| `Temporal`、`ModelChecking` | `Leecs.Verify`（LTL 不變式、CTL 模型檢查） | v0.20 |

## 版本順序

使用者的優先順序（2026-12-26）：計算理論（自動機、圖靈機、喬姆斯基階層、SAT／NP-complete）優先，
接著是邏輯與自動定理證明（M4）；資料結構的 M1 已開頭，其餘部分與 M2 演算法排在這兩者之後。

| 版本 | 內容 | 狀態 |
|---|---|---|
| v0.1 | 套件骨架；M1 前半：Stack、Queue、BST | ✅ |
| v0.2 | M3a 有限自動機：DFA、NFA、子集構造、DFA/NFA 等價 | ✅ |
| v0.3 | M3b 正規表示式：derivative 比對器與正確性、正規表示式 → DFA | ✅ |
| v0.4 | M3c 文法與喬姆斯基階層：Type 0–3 文法、推導、範例語言 | ✅ |
| v0.5 | M3d 堆疊自動機（PDA）：aⁿbⁿ、回文、括號；CFG → PDA | ✅ |
| v0.6 | M3e 抽取引理：aⁿbⁿ 非正規（pumping lemma 證明） | ✅ |
| v0.7 | M3f 圖靈機與 LBA：單帶 TM 模擬器、aⁿbⁿcⁿ／ww 判定器、二進位加一、忙碌海狸；**通用圖靈機（UTM）** | ✅ |
| v0.8 | M3g 可計算性：停機問題不可判定（對角化證明）、λ 演算、Church 1936（λ-可定義、正規形問題不可判定、Church 論題）、μ-遞迴 | ✅ |
| v0.9 | M3h 複雜度類別 P、NP、coNP、P vs NP；SAT 與 NP-complete：CNF、DPLL（可靠＋完備）、證書驗證器、歸約 3-SAT／團／獨立集／頂點覆蓋／子集和、Cook–Levin 陳述 | ✅ |
| v0.10 | M4a 命題（布林）邏輯：語法、真值表語意、Hilbert 系統、自然演繹、Gentzen 相繼式（LK），可靠性與完備性 | ✅ |
| v0.11 | M4b 自動證明（命題）：NNF/CNF/Tseitin、resolution＋反證法（可靠＋完備）、DPLL、tableau | ✅ |
| v0.12 | M4c 一階邏輯：項、公式、結構與語意、代換、Hilbert／自然演繹／LK、可靠性；Skolem 化、合一（unification）、一階 resolution、Herbrand | ✅ |
| v0.13 | M4d 高階邏輯與型別論：簡單型別 λ 演算為基礎的 HOL、Curry–Howard、STLC 型別安全（移植 Ct） | ✅ |
| v0.14 | M4e 集合論：ZFC 公理（以一階理論表述）、在 Lee 中的模型（遺傳有限集合 HF）、Russell 悖論、Cantor 定理、序數入門 | ✅ |
| v0.15 | M4f 哥德爾：完備定理（命題完整證明、一階以 Henkin／可數模型）、不完備定理（Gödel 編號、對角化引理、第一／第二不完備定理） | ✅ |
| v0.16 | M2 排序：插入／合併／快速排序，已排序＋排列定理；二分搜尋 | ✅ |
| v0.17 | M1 後半：堆積、雜湊表、Trie、Union-Find、圖 | ✅ |
| v0.18 | M2 圖演算法：BFS、DFS、最短路徑、最小生成樹；動態規劃 | ✅ |
| v0.19 | M3i 剖析：CYK、LL(1)/遞迴下降，與文法語意等價 | ✅ |
| v0.20 | 形式化驗證（移植 Ct）：Kripke 結構、LTL 歸納不變式、CTL 模型檢查與 `sat_iff` | ✅ |
| v0.21 | 可計算性補充：Kleene 第二遞迴定理（可接受編號系統）、quine、Rice 定理及其推論 | ✅ |
| v0.22 | Tseitin 轉換：線性大小 CNF 與可滿足性等價 `equisat` | ✅ |
| v0.23 | 動態規劃：0/1 背包與 LCS，遞迴規格的最優性與可達性，表格版與規格相等 | ✅ |
| v0.24 | System F（移植 Ct）：進展性、型別檢查器健全且完備（型別可判定、唯一）、可執行步進器 | ✅ |
| v0.25 | 前綴碼與 Huffman 編碼：前綴無歧義、解碼∘編碼＝恆等、Huffman 樹恰含所有符號 | ✅ |
| v0.26 | 驗證過的編譯器：運算式（含 let）→ 堆疊機，`compile_correct`；常數折疊保持語意 | ✅ |
| v0.27 | IMP 與 Hoare 邏輯：大步語意、確定性、直譯器健全、Hoare 規則健全、乘法迴圈的推導 | ✅ |
| v0.28 | Hoare 邏輯的相對完備性：最弱前置條件 `wp` 可推導，`der_iff_valid` | ✅ |
| v0.29 | IMP 編譯到含跳躍的機器：條件碼短路、`compile_correct`（含 while）與 `machine_correct` | ✅ |
| v0.30 | 型別推論：λ 項的限制式產生＋一階合一，`gen_sound`、`infer_sound` | ✅ |
| v0.31 | 拓撲排序（Kahn）：輸出無逆向邊、每個頂點恰一次；失敗即有環的證據 | ✅ |
| v0.32 | Kruskal：選出的邊是輸入邊、成森林、連通每條輸入邊的兩端 | ✅ |
| v0.33 | 一階 resolution：以 mgu 合併的二元歸結，演算與證明器都健全 | ✅ |
| v0.34 | Hoare 全正確性：以變量（variant）的 while 規則，健全；mult 必定終止 | ✅ |
| v0.35 | 數論：快速模冪、擴展歐幾里得（Bézout）、模反元素；RSA 範例 | ✅ |
| v0.36 | 字串比對：樸素法證明正確；KMP 與之窮舉對照 | ✅ |
| v0.37 | Dijkstra：回報的距離皆由某條路徑達成；與 Bellman–Ford 對照 | ✅ |
| v0.38 | 費馬小定理、兩質數的中國剩餘、RSA 正確性 | ✅ |
| v0.39 | STLC 正規化（Tait 邏輯關係，環境與閉包的大步語意） | ✅ |
| v0.40 | LTL：在最終週期（lasso）字上可判定，判定程序證明正確 | ✅ |
| v0.41 | 算術電路：NAND 萬用、全加器、漣波進位加法器、移位相加乘法器、二補數減法 | ✅ |
| v0.42 | Minimax 與 alpha-beta 剪枝：alpha-beta 等於夾在視窗內的 minimax 值 | ✅ |
| v0.43 | 組合邏輯 SK：Church–Rosser（平行歸約與完全展開）、正規形唯一 | ✅ |
| v0.44 | 組合完備性：括號抽象 `([x] t) a →* t[a/x]` | ✅ |
| v0.45 | Horn-SAT 多項式時間：最小模型標記法，健全且完備 | ✅ |
| v0.46 | 錯誤更正碼：Hamming 距離是度量、最小距離 2t+1 可唯一解碼、Hamming(7,4) 更正任一位元錯誤 | ✅ |
| v0.47 | SAT ≤ 3-SAT：以新變數切分子句，可滿足性等價 | ✅ |
| v0.48 | 分散式系統：Lamport 邏輯時鐘的時鐘條件 | ✅ |
| v0.49 | 分散式系統：Peterson 互斥演算法，互斥與無死結 | ✅ |
| v0.50 | 改用 Lee 2.14+ 內建 `DecidableEq`（Char、序對、`Std.DecEq` 的 List），移除 Prelude 的 workaround | ✅ |
| v0.51 | 分散式系統：兩階段提交的一致性與有效性 | ✅ |
| v0.52 | 計算機結構：MSI 快取一致性協定，單一寫者與一致性 | ✅ |
| v0.53 | 編譯器最佳化：IMP 的常數折疊與死分支消除，語意等價 | ✅ |
| v0.54 | 近似演算法：極大匹配給出頂點覆蓋的 2-近似 | ✅ |
| v0.55 | 作業系統排程：最短工作優先使總完成時間最小 | ✅ |
| v0.56 | 網路：交替位元協定在會遺失、重複的通道上依序無遺漏無重複地傳遞 | ✅ |
| v0.57 | Dijkstra 的認證最優性：一次掃描檢查可行位勢，通過即保證每個距離最短 | ✅ |
| v0.58 | 自動機：判定 DFA 等價，封閉集合證書或區分字串 | ✅ |
| v0.59 | 密碼學：Diffie–Hellman 金鑰一致、ElGamal 解密正確 | ✅ |
| v0.60 | 資料庫：函數相依的屬性閉包判定蘊含（Armstrong 關係） | ✅ |
| v0.61 | 資訊理論：不可壓縮字串（計數論證），無損壓縮不能縮短所有字串 | ✅ |
| v0.62 | 演算法：攤銷分析（位勢函數）— 二進位計數器與批次佇列 | ✅ |
| v0.63 | 資料庫：衝突可序列化（優先圖的拓撲序給出等價的序列排程） | ✅ |
| v0.64 | 貪婪演算法：區間排程，最早結束優先為最優 | ✅ |
| v0.65 | 圖論：貪婪著色（暫存器配置），正確且至多 Δ+1 色 | ✅ |
| v0.66 | 作業系統：銀行家演算法（死結避免），貪婪安全檢查的健全性與完備性 | ✅ |
| v0.67 | 編譯器：活躍變數分析與死碼消除（IMP），分析與轉換皆證明正確 | ✅ |
| v0.68 | 資訊理論：Kraft 不等式（前綴碼） | ✅ |
| v0.69 | 作業系統：分頁置換，LRU 的堆疊性質（無異常）與 FIFO 的 Belady 異常 | ✅ |
| v0.70 | 演算法：比較排序的下界 n! ≤ 2^h（決策樹） | ✅ |
| v0.71 | 編譯器：抽象解譯（IMP 的奇偶分析），以檢查後不動點保證健全 | ✅ |
| v0.72 | 演算法：穩定配對（Gale–Shapley），完美且無阻擋對 | ✅ |
| v0.73 | 演算法：流與割的弱對偶，值等於割容量即為最大流（Edmonds–Karp 給出證書） | ✅ |
| v0.74 | 作業系統：以鎖的順序預防死結（無等待環、無死結集合） | ✅ |
| v0.75 | 資訊安全：資訊流型別系統（IMP），型別正確保證非干擾 | ✅ |
| v0.76 | 程式語言：IMP 的小步語意，與大步語意等價 | ✅ |
| v0.77 | 資料庫：無損連接分解，屬性閉包測試是精確的 | ✅ |
| v0.78 | 密碼學：一次性密碼本的完美保密，Shannon 金鑰長度定理 | ✅ |
| v0.79 | 分散式系統：拜占庭將軍問題，四人的 OM(1) 正確，三人無單輪規則可行 | ✅ |
| v0.80 | 資料結構：紅黑樹插入保持順序與紅黑不變量，高度 ≤ 2 log₂(n+1) | ✅ |
| v0.81 | 密碼學：Merkle 樹的成員證明，完備、可靠與綁定 | ✅ |
| v0.82 | 資料庫：預寫日誌與當機復原（redo 再 undo），持久性與原子性 | ✅ |
| v0.83 | 分散式系統：Paxos（Lamport 的投票演算法）安全性，選定的值唯一 | ✅ |
| v0.84 | 計算機結構：直接對映的回寫式快取對程式不可見 | ✅ |
| v0.85 | 資料結構：雜湊表（鏈結法）的映射律，Bloom 過濾器無偽陰性，count-min 不低估 | ✅ |
| v0.86 | 資訊理論：LZ77 壓縮無損（含重疊複製） | ✅ |
| v0.87 | 演算法：排序網路的 0-1 原理，與有限檢查的可靠性 | ✅ |
| v0.88 | 演算法：快速乘法，Karatsuba（遞迴版正確）與 Strassen 七乘積公式 | ✅ |
| v0.89 | 可計算性：Ackermann 函數不是原始遞迴（以支配證明） | ✅ |
| v0.90 | 分散式：狀態式 CRDT，強最終一致性與 G/PN-Counter | ✅ |
| v0.91 | 作業系統：標記-清除垃圾回收的安全性與完備性 | ✅ |
| v0.92 | 演算法：二分搜尋，⌈log₂(n+1)⌉ 輪內找到邊界 | ✅ |
| v0.93 | 資料庫：兩階段鎖定使衝突圖無環（可序列化） | ✅ |
| v0.94 | 演算法：Boyer–Moore 多數投票，一次掃描找出過半元素 | ✅ |
| v0.95 | 演算法：快速傅立葉轉換（數論版），正確性與多項式乘法 | ✅ |
| v0.96 | 自動機：DFA 最小化（Moore 演算法），正確且最小 | ✅ |
| v0.97 | 演算法：Floyd–Warshall 全點對最短路徑，最優性已證明 | ✅ |
| v0.98 | 資訊安全：強制存取控制，Bell–LaPadula 與 Biba | ✅ |
| v0.99 | 資料庫：關聯代數與查詢改寫（選擇下推、合併交換） | ✅ |
| v0.100 | 演算法：Rabin–Karp 字串比對，滾動雜湊正確、結果精確 | ✅ |
| v0.101 | 剖析：LL(1)，FIRST/FOLLOW、預測剖析表與剖析器可靠性 | ✅ |
| v0.102 | 演算法：編輯距離，最便宜編輯腳本與表格 DP | ✅ |
| v0.103 | 編譯器：以圖著色做暫存器配置，配置後語意不變 | ✅ |
| v0.104 | 分散式：Raft 的日誌匹配性質 | ✅ |
| v0.105 | 演算法：線段樹的區間查詢與單點更新 | ✅ |
| v0.106 | 演算法：Bloom 過濾器與 Count–Min 草圖 | ✅ |
| v0.107 | 演算法：A* 搜尋，一致啟發函數下的最佳性 | ✅ |
| v0.108 | 編碼：CRC 循環冗餘檢查，線性與單位元錯誤偵測 | ✅ |
| v0.109 | 分散式：向量時鐘與強時鐘條件 | ✅ |
| v0.110 | 演算法：Miller–Rabin 質數測試，質數必定通過 | ✅ |
| v0.111 | 編譯器：基本區塊的共同子運算式消除 | ✅ |
| v0.112 | 作業系統：虛擬記憶體，兩層分頁表與 TLB | ✅ |
| v0.113 | 作業系統：號誌與有界緩衝區 | ✅ |
| v0.114 | 資料庫：多版本並行控制與快照隔離 | ✅ |
| v0.115 | 演算法：KMP 字串比對完整證明 | ✅ |
| v0.116 | 演算法：以不變式證明 Dijkstra 演算法 | ✅ |
| v0.117 | 演算法：Kruskal 的循環性質與最小瓶頸生成森林 | ✅ |
| v0.118 | 機器學習：感知器與 Novikoff 收斂定理 | ✅ |
| v0.119 | 網路：Go-Back-N 滑動視窗（序號 mod M） | ✅ |
| v0.120 | 自動機：Kleene 定理（DFA → 正規表示式，McNaughton–Yamada） | ✅ |
| v0.121 | 演算法：最大流最小割（無增廣路徑即最大流） | ✅ |
| v0.122 | 最佳化：線性規劃對偶（弱對偶與互補鬆弛） | ✅ |
| v0.123 | 分散式：Chandy–Lamport 快照（權杖守恆） | ✅ |
| v0.124 | 硬體：三級管線處理器對指令集的正確性（Burch–Dill） | ✅ |
| v0.125 | 可計算性：λ 演算的 Church–Rosser 定理 | ✅ |
| v0.126 | 數論：歐拉定理 a^φ(n) ≡ 1 (mod n) | ✅ |
| v0.127 | 編譯器/驗證：Hoare 全正確性邏輯的完備性 | ✅ |
| v0.128 | 數論：中國剩餘定理（存在、唯一、環同構） | ✅ |
| v0.129 | 分散式：環上的領袖選舉（LeLann、Chang–Roberts） | ✅ |
| v0.130 | 演算法：Huffman 編碼的最佳性 | ✅ |
| v0.131 | 驗證：分離邏輯與框架規則 | ✅ |
| v0.132 | 密碼學：Shamir 秘密分享與 Lagrange 插值 | ✅ |
| v0.133 | 密碼學：Schnorr 識別協定（零知識證明） | ✅ |
| v0.134 | 剖析：LR 移入—歸約剖析與 SLR(1) 表 | ✅ |
| v0.135 | 編碼：Reed–Solomon 碼與 Singleton 界 | ✅ |
| v0.136 | 演算法：Strassen 矩陣乘法 | ✅ |
| v0.137 | 演算法：Floyd 環偵測（龜兔賽跑） | ✅ |
| v0.138 | 編碼：反射二進位 Gray 碼 | ✅ |
| v0.139 | 邏輯：簡化有序二元決策圖（BDD）的正規性 | ✅ |
## M1 資料結構（`src/Leecs/`）

| 模組 | 內容 | 定理 | 狀態 |
|---|---|---|---|
| `Stack` | 以 list 為模型的堆疊 | `pop_push`、`size_pop`、`pushAll_items`（LIFO） | ✅ |
| `Queue` | Okasaki 雙 list 佇列 | `toList_push`、`pop_some`、`pop_none`、`pop_of_toList`（FIFO） | ✅ |
| `BST` | Nat 鍵的二元搜尋樹（map） | `ordered_insert`、`lookup_insert_self/other`、`ordered_erase`、`lookup_erase_self/other`、`keys_sorted` | ✅ |
| `Heap` | skew heap（`Algo.Heap`） | 合併保持堆積性質、根最小、元素為排列、heapsort | ✅ v0.17 |
| `HashMap` | 桶陣列（list of lists）的雜湊表 | `get_insert_self/other`、`get_erase` | ⬜ |
| `Trie` | 以 `List Bool`（位元）為鍵的 trie（`Algo.Trie`） | `lookup_insert_same/other`、`lookup_erase_same/other` | ✅ v0.17 |
| `UnionFind` | quick-find（`Algo.UnionFind`） | `union_spec`（等價關係的變化） | ✅ v0.17 |
| `Graph` | 鄰接函數、可達性（`Algo.GraphSearch`） | BFS 層、最短距離、可達集合 | ✅ v0.18 |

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

已完成（v0.4）：
- `Grammar.CFG`：上下文無關文法與推導樹語意 `Yields`；**定理 `anbn_lang`**：`S → aSb | ε` 產生的語言恰為 `{aⁿbⁿ}`（兩個方向）。
- `Grammar.Chomsky`：一般改寫文法（Type 0）、`Step`／`Derives`、`level`（3/2/1/0 分類）、一步改寫的計算
  `successors`（**定理**：每個算出的後繼都是一步推導）、BFS 產生器 `generate`（**定理 `generate_sound`**：產生的字都在語言中）。
- `Grammar.Examples`：aⁿbᵐ（Type 3）、aⁿbⁿ、回文、平衡括號（Type 2）、aⁿbⁿcⁿ（Type 1，單調文法）、a^(2^k)（Type 0），
  各配一個辨識器；測試在所有短字上比對「文法產生 = 辨識器接受」。
- 待證：回文、括號、aⁿbⁿcⁿ 文法的語言定理；ww 的文法；`ofCFG` 與 `Yields` ↔ `Derives` 的對應；產生器的完備性。

- 一般文法 `Grammar`：產生式 `List Sym → List Sym`，一步推導 `Step`，多步 `Derives`（自反遞移閉包）。
- 分類器：`isRegular`（Type 3，右線性）、`isContextFree`（Type 2）、`isContextSensitive`（Type 1，非收縮）、Type 0。
- 範例語言與證明：
  - Type 3：`a*b*`、`aⁿbᵐ`（右線性文法）；**定理**：文法產生的字串恰為 `aⁿbᵐ`，且有 DFA 接受同一語言。
  - Type 2：`aⁿbⁿ`、回文、平衡括號；**定理**：`S → aSb | ε` 推導出 `w` ↔ `w = aⁿbⁿ`。
  - Type 1：`aⁿbⁿcⁿ`（非收縮文法）；**定理**：可推導 → 形如 `aⁿbⁿcⁿ`（健全性）；完備性以具體 n 驗證或證明。
  - Type 0：模擬圖靈機的無限制文法（範例）。
- 有界推導搜尋（BFS 於句型），用來在測試中列舉語言的前幾個字串。

### M3d 堆疊自動機（`Leecs.Automata.PDA`）

已完成（v0.5）：**`yields_iff_reach`（CFG ⇔ PDA）**：文法的單狀態 PDA 從堆疊 `α` 讀完 `w` 並清空堆疊 ↔ `α` 推導出 `w`；
推論 `anbnPDA_lang`（aⁿbⁿ 的 PDA 語言恰為 aⁿbⁿ）。一般非決定性 PDA（final state 接受）、BFS 模擬器與
**`accepts_sound`**；測試：aⁿbⁿ（決定性）、wwᴿ（非決定性猜中點）、括號，與辨識器在所有短字上一致。
待做：PDA → CFG（三元組構造）、決定性 PDA 的語言定理。
- `PDA`：狀態、輸入、堆疊符號，非決定性轉移；以組態（configuration）的步驟關係定義接受。
- 決定性 PDA 範例：`aⁿbⁿ`、平衡括號；**定理**：接受 ↔ 語言定義。
- `wwᴿ`（偶數長回文）的非決定性 PDA。
- CFG → PDA 的標準構造（一狀態 PDA）；**定理**：語言相等（至少健全性）。

### M3e 非正規性

已完成（v0.6，`Leecs.Automata.Pumping`）：鴿籠原理 `pigeon`；**抽取引理 `pumping`**（狀態有限的 DFA，夠長的被接受字
可分成 `x y z`，`y` 非空、`|xy| ≤ 狀態數`、`x yⁱ z` 皆被接受）；**`anbn_not_regular`**：沒有有限狀態 DFA 恰好接受 aⁿbⁿ。
與 `anbn_lang`、`anbnPDA_lang` 合起來：正規語言 ⊊ 上下文無關語言（以 aⁿbⁿ 為證）。
- 抽取引理（pumping lemma）對 DFA 的證明（鴿籠原理於 `run` 的狀態序列）。
- **定理**：沒有 DFA 接受 `aⁿbⁿ`；同樣手法用於 `aⁿbⁿcⁿ` 不是 CFL 留待（CFL 抽取引理較重）。

### M3f 圖靈機（`Leecs.Turing`）

已完成（v0.7）：`Leecs.Turing.Machine`：拉鍊式紙帶、以燃料執行的 `run`（`run_mono`：燃料多不改結果）、
**`incr_correct`**（二進位加一機對任何位元輸入都停在接受態且值加一）。`Leecs.Turing.Universal`：機器描述（5 元組表）、
Gödel 編號 `encode`／`decode`（**`decode_encode`**）、一元位元編碼（**`ofBits_toBits`**）、由機器建表再重建
（`lookup_table`、`toTM_ofTM_decide`），以及 **`universal_correct`**：固定的通用程式 `U` 拿到任何有界機器的編碼，
答案與該機器（同燃料）完全相同。測試：aⁿbⁿcⁿ 標記機與辨識器在所有長度 ≤ 6 的字上一致、2 狀態忙碌海狸（6 步、4 個 1）、
`U` 執行 aⁿbⁿcⁿ 機與忙碌海狸的編碼。
說明：`U` 是 Lee 程式（以 Lee 函式為「計算模型」的通用直譯器），不是以 TM 狀態表寫成的 UTM；後者以表格展示即可，
不另證明。LBA、ww 判定器留作範例待做。
- 單帶 TM：帶子為 `(左 list, 目前符號, 右 list)` 的 zipper；`step`、`run fuel`。
- 範例機器：二進位加一、`aⁿbⁿcⁿ` 判定器、複製字串、忙碌海狸（2、3 狀態）。
- **定理**：加一機對所有輸入正確（`toNat` 規格）；`aⁿbⁿcⁿ` 機在接受的輸入上正確（以 fuel 界）。
- 多帶 TM 到單帶的模擬（可選）。
- **通用圖靈機（UTM）**（使用者要求）：
  - 把任一台 TM 的轉移表與輸入 Gödel 編碼成一條帶子上的字串（`encode`），並證明 `decode (encode M) = M`（往返定理）。
  - 一層：以 Lee 函式寫的通用直譯器 `U (encode M) x`，**定理**：與直接模擬 `M.run x` 的結果相同（每一步對應）。
  - 二層：一台固定的（多帶）圖靈機 `UTM`，讀帶子上的 `⟨M⟩#x` 並逐步模擬 `M`；以測試驗證它和直接模擬一致
    （加一機、aⁿbⁿcⁿ 機、忙碌海狸），並陳述／盡量證明「UTM 的一個模擬週期對應 M 的一步」。
  - UTM 是 v0.8 停機問題對角化的基礎：對角機以 UTM 執行自己的編碼。

### Church 1936（使用者要求）：〈An unsolvable problem of elementary number theory〉

重現論文的主線，盡量證明，否則以可執行的構造展示：
- 無型別 λ 演算（de Bruijn）、β 化簡、正規形（normal form）；Church 數 `λf.λx.fⁿx`、後繼、加、乘、前驅（Kleene 的技巧）。
- **λ-可定義**（λ-definable）函數：項 `F` 使 `F ⌜n⌝ →β* ⌜f n⌝`；證明（或對具體函數驗證）加、乘、前驅、條件、
  不動點組合子 Y 構造的遞迴函數是 λ-可定義的。
- **Gödel 編號 λ 項**（編碼／解碼，證明往返），並以 λ 項自身實作「解碼」所需的運算（展示）。
- **Church 定理**：「一個 λ 項是否有正規形」不可判定——沒有 λ-可定義（或任何可計算）函數判定它。
  以對角化證明抽象版（與停機問題同一骨架，套用到 λ 項的編號與一個可計算的「判定器」），並說明它推出
  一階邏輯的判定問題（Entscheidungsproblem）無解（Church–Turing 1936）。
- **Church 論題**：λ-可定義 ＝ 一般遞迴（Herbrand–Gödel）＝ 圖靈可計算。以 μ-遞迴函數（移植 Ct 的 `Mu`）、
  λ 演算與 v0.7 的圖靈機三者互相模擬的構造展示；可證的方向（例如 μ-遞迴 → λ、λ 的求值器 → 圖靈機）盡量證明。

### M3g 可計算性與 λ 演算（`Leecs.Computability`, `Leecs.Lambda`）

已完成（v0.8）：
- `Computability.Halting`：**`cantor`**；抽象程式系統的 **`halting_undecidable`**（Turing 1936）與
  **`church_undecidable`**（Church 1936：「有正規形」不是 λ-可定義的），共用 `diag_contra`；
  具體圖靈機的 **`halts_semidecidable`**（停機可半判定）與 `haltsWithin_mono`。
  說明：抽象版把「能造出對角反例程式」列為系統的假設（`System.diag`）；對具體 TM 造出這支程式需要把 `U` 寫成
  TM 狀態表，留作展示。
- `Computability.Lambda`：de Bruijn λ 項、代換、最左最外化簡、**`church_normal`**、Gödel 編號往返
  **`parse_enc`**、**`succ_church`**（`SUCC ⌜n⌝ →β* ⌜n+1⌝`，後繼 λ-可定義）、**`omega_diverges`**（Ω 無正規形）；
  範例：加、乘、冪、Kleene 前驅、以 Y 寫階乘。
- `Computability.Mu`：μ-遞迴碼、帶燃料求值、原始遞迴的全函數求值器；**`add_correct`**、**`mul_correct`**、
  **`pred_correct`**；範例：減法、以 μ 求整數平方根。
- Church 論題（範例）：λ、μ 與 Lee 的 `+`、`*` 在小輸入上一致（tests/computability.lee）。
- 以 Lee 函式為「程式」的停機問題對角化論證：不存在 `halts : Prog → Input → Bool` 的抽象版本。
- 無型別 λ 演算（de Bruijn）：代換、β 化簡、正規序求值；Church 數；SKI 組合子。
- 簡單型別 λ 演算：型別保持（subject reduction）、進展（progress）。

### 複雜度類別（v0.9 的前半，使用者要求）

能寫成程式套件或證明的就做，做不到的（例如 P ≠ NP 本身是未解問題）以可執行範例展示觀念。

- **計算成本模型**（定理基礎）：以步數計數的直譯器 `Cost`（每個基本操作記一步），或直接用 v0.7 圖靈機的步數；
  多項式界 `PolyBound f := ∃ c k, ∀ n, f n ≤ c * n^k + c`，證明多項式在加、乘、合成下封閉。
- **P**：判定器加上多項式步數界。範例（附正確性與步數界定理）：可被 3 整除（DFA，線性）、括號平衡、
  2-SAT（蘊含圖＋強連通分量）、圖可達性（BFS）、二分圖判定。
- **NP**：驗證器定義——存在多項式長度的證書 `c` 使多項式時間的 `verify x c = true`。
  SAT、3-SAT、團、獨立集、頂點覆蓋、子集和、哈密頓路徑、3-著色、TSP（判定版）都給驗證器，並證明
  `x 是 yes 實例 ↔ ∃ c, verify x c = true`。暴力求解器 `solve` 枚舉 2ⁿ 個證書（展示指數時間）。
- **P ⊆ NP**（定理）：判定器就是不看證書的驗證器。
- **coNP**：補問題的 NP。範例：TAUT（重言式）是 UNSAT 的補；以 resolution 反證（M4b）或 Lee 的 RUP 證書當「不成立的證據」，
  展示為什麼 coNP 的「短證書」未必存在。定理：P ⊆ NP ∩ coNP；L ∈ NP ↔ 補(L) ∈ coNP（依定義）；
  若某個 NP-complete 問題屬於 coNP 則 NP = coNP（以歸約的封閉性證明抽象版）。
- **NP-complete 與歸約**：Karp 歸約 `≤p`（映射＋多項式界＋保持答案的定理），證明 `≤p` 遞移；
  「若 A ≤p B 且 B ∈ P 則 A ∈ P」（定理）；歸約鏈 SAT → 3-SAT → 獨立集 → 團／頂點覆蓋，3-SAT → 子集和。
- **P vs NP**（展示）：陳述為 Lee 中的命題 `P = NP`；證明它等價於「SAT ∈ P」（由 Cook–Levin＋歸約）；
  展示若有 SAT 的多項式演算法，則能在多項式時間內找出解（自我歸約 search-to-decision，定理）。
  以實測展示暴力 SAT／子集和的指數成長與 DPLL 在實際例子上的表現（不是證明）。
- **更大的類別**（展示為主）：PSPACE（QBF 求值器）、EXP；時間階層定理的對角化觀念（與停機問題同一手法）。

### M3h SAT 與 NP-complete（`Leecs.Complexity`）

已完成（v0.9）：
- `Complexity.SAT`：CNF、`cond`（設定變數）與 **`eval_cond`**（設定即代換）；分裂式求解器（偏好單元子句）
  **`solve_sound`**、**`solve_complete`**、**`solve_iff`**（決定可滿足性）。
- `Complexity.NP`：證書驗證器、`InP`／`InNP`／`InCoNP`、**`P_sub_NP`**、**`P_sub_coNP`**、**`sat_in_NP`**，
  `PvsNP` 只陳述（未解問題）。說明：Lee 尚無成本模型，「多項式時間」以證書長度界表示，時間界列為文件假設。
- `Complexity.Graph`：**`indep_iff_cover`**、**`card_add_compl`**、**`is_iff_vc`**（IS ≤ VC）、
  **`clique_iff_is`**（Clique ≤ IS，補圖）；Karp 的 3-SAT ≤ IS 構造 `ofCNF` 以測試驗證；子集和、最大獨立集、
  最小頂點覆蓋的暴力求解。
- 待做：SAT → 3-SAT 的證明、3-SAT ≤ IS 的證明、Cook–Levin（目前僅陳述於文件）。
- CNF、指派、`eval`；暴力求解器與 DPLL（單元傳播、純文字）；**定理**：DPLL 回傳的模型滿足公式（可靠性），回傳 UNSAT 時無模型（完備性）。
- 驗證器形式的 NP：`Verifier`（多項式大小證書以 list 長度界表示）。
- 多項式時間歸約（以函式＋正確性定理表示，時間界以步數計數或列入待證）：
  - SAT → 3-SAT（子句切分），**定理**：可滿足性保持。
  - 3-SAT → 獨立集、獨立集 ↔ 團（Clique，補圖）、獨立集 ↔ 頂點覆蓋（補集），各附「是實例 ↔ 歸約後是實例」定理。
  - 3-SAT → 子集和（Subset Sum，十進位編碼），3-SAT → 3-著色（可選）、哈密頓路徑：驗證器與暴力求解器。
- 證書與多項式時間驗證器：每個問題都有 `verify : Instance → Certificate → Bool`，並證明 `∃ c, verify x c = true ↔ x 是實例`。
- Cook–Levin 定理：先陳述（SAT 是 NP-complete，以驗證器定義 NP、以歸約函式定義 NP-hard），再以 M3f 的圖靈機表格編碼成 CNF（大型目標；先做小例子的編碼與測試）。
- 與 Lee 的 `Std.Sat`（RUP 證書、`sat_decide`）銜接：以 leecs 的 CNF 轉成 `Sat` 格式。

## M4 邏輯與自動定理證明（使用者要求，2026-12-26）

原則：每個邏輯都分清楚**語法**（公式）、**語意**（模型、真值）、**證明系統**（推導關係），
主要定理是**可靠性**（可推導 → 為真）與**完備性**（為真 → 可推導），證明器另證「找到的證明是對的」。

### M4a 命題邏輯（`Leecs.Logic.Prop`）

已完成（v0.10）：`Logic.Prop`：公式（`conj`／`disj` 因 `and`／`or` 是 Lee 的布林函式名）、語意、真值表
**`taut_iff`**；Hilbert 系統 **`hil_sound`**、**`deduction`**（演繹定理）；自然演繹 NK **`nd_sound`**、
**`nd_weaken`**、**`hil_to_nd`**。`Logic.LK`：G3 式 LK、**`lk_sound`**、證明搜尋 **`srch_sound`**／
**`srch_complete`**（失敗即給反模型）、**`lk_complete`**（無 cut 的 LK 完備）、**`cut_admissible`**（語意版 cut 消去）、
**`valid_iff_lk`**。這也是命題邏輯的**哥德爾完備定理**（v0.15 會再整理）。
- 公式 `var n | ⊥ | ¬ | ∧ | ∨ | →`，指派 `Nat → Bool`，`eval`，真值表判定 tautology（窮舉，證明正確）。
- **Hilbert 系統**：公理 K、S、`(¬B → ¬A) → (A → B)` 與 modus ponens；演繹定理（deduction theorem）證明；可靠性。
- **自然演繹**（Gentzen 的 NJ／NK）：引入／消去規則的歸納定義；可靠性。
- **Gentzen 相繼式演算 LK**：`Γ ⊢ Δ`，結構規則與邏輯規則；可靠性；**完備性**（無 cut 的 LK 證明搜尋對每個 tautology 終止並成功），
  因此得到 **cut 可消去性**（語意版本）。
- 三種系統互相轉換：Hilbert ↔ 自然演繹 ↔ LK（至少一個方向附證明）。

### M4b 命題自動證明（`Leecs.Logic.Resolution` 等）

已完成（v0.11，`Logic.Resolution`）：子句形式 `cnfOf`（兩種極性，**`cnf_correct`**）；含弱化的 resolution
**`res_sound`**、**`refutation_sound`**；Davis–Putnam 提升 **`res_lift`** 與 **`refutation_complete`**；
**`valid_iff_refutable`**（`a` 有效 ⟺ `¬a` 的子句推出空子句）；飽和式證明器 `proveRes` 與 **`proveRes_sound`**。
DPLL 見 v0.9 的 `Complexity.SAT`（可靠＋完備），相繼式證明搜尋見 `Logic.LK`（等同語意 tableau）。
**v0.22 已完成** `Complexity.Tseitin`：為每個子公式命名新變數，`ts_sound`（滿足子句則名字取子公式的值）、`ts_complete`（原指派可延伸為滿足子句的指派）、**`equisat`**（`φ` 可滿足 ⟺ `tseitin φ` 可滿足），子句數為公式大小的線性倍。
- NNF、CNF（分配律展開，證明等價）、Tseitin 轉換（證明可滿足性等價）。
- **Resolution + 反證法**：要證 `A`，把 `¬A` 轉成 CNF，推出空子句；**可靠性**（推出空子句 → 不可滿足）與
  **完備性**（不可滿足 → 可推出空子句，以 Davis–Putnam 變數消去證明）。
- DPLL（與 v0.9 共用）、語意 tableau；與 Lee 的 `Std.Sat`（RUP 證書）銜接。

### M4c 一階邏輯（`Leecs.Logic.FOL`）

已完成（v0.12）：`Logic.FOL`：項、公式（de Bruijn 約束變數）、任意型別上的結構與 `Sat`；**`ren_sat`**（換名引理）、
**`subst_sat`**（代換引理）、**`inst_sat`**、**`shift_sat`**；一階自然演繹（直覺主義版，含等號的 refl 與代入）
**`nd_sound`**（在每個結構中可靠）。`Logic.Unify`：Robinson 合一（分解、消去、occurs check）**`unify_sound`**。
說明：Lee 中 `Sat` 取值於 `Prop`，古典的 RAA 需要排中律公理，故自然演繹取直覺主義版；最一般合一子（mgu）性質、
Skolem 化、一階 resolution 與 Herbrand 定理留作待做（一階完備性見 v0.15 的說明）。
- 項與公式（de Bruijn 或具名變數）、結構（定義域、函數、關係的解釋）、指派、滿足關係 `⊨`。
- 代換與其語意引理（substitution lemma）。
- Hilbert 系統、自然演繹、LK 的一階版；**可靠性**定理。完備性（Gödel）列為長期目標（Henkin 構造很重）。
- 自動證明：prenex 形式、Skolem 化（證明保持可滿足性）、**合一演算法**（Robinson，證明找到的是最一般合一子）、
  一階 resolution 與反證法、Herbrand 定理（有限例子）。範例：三段論、群論小定理、「每個人都有父親」。

### M4d 高階邏輯（`Leecs.Logic.HOL`）

已完成（v0.13，`Logic.STLC`）：簡單型別 λ 演算（bool、`ifte`）、de Bruijn 提升與代換；**`weaken`**、
**`subst_typed`**、**`preservation`**、**`progress`**、**`type_safety`**；**`curry_howard`**（型別可居 ⟺ 蘊涵式自然演繹可證）；
CBV 求值器 `run`。**v0.30** `Logic.TypeInfer`：無型別 λ 項（de Bruijn）的 Curry 式簡單型別，限制式產生 `gen` 加上 v0.12 的合一演算法；**`gen_sound`**（限制式的任一解都給出型別）、**`infer_sound`**；測試推出 I、K、S、S K K、Church 數、合成的型別，並拒絕 `λx. x x`（出現檢查失敗；System F 可定型）。主型別性（principality）未證。**v0.24 已完成** `Logic.SystemF`：型別與項皆為 de Bruijn；`progress`、型別檢查器 `infer` 的 `infer_sound`／`infer_complete`（`typable_iff`、`type_unique`）、`step?_sound`；測試含 Church 數 `∀X.(X→X)→X→X` 與 STLC 無法定型的自我套用。System F 的保持性（需型別層替換引理）與強正規化留作待做；HOL 本身亦同。

- 以簡單型別 λ 演算為基礎的 HOL（Church 的簡單型別論）：型別 `o`（命題）、`ι`、函數型別；β 化簡。
- Curry–Howard：命題即型別、證明即程式（移植 Ct 的 `CurryHoward`）。
- STLC 的 progress、preservation（移植 Ct 的 `Stlc`、`StlcData`、`StlcFix`），System F 的 progress。
- 說明 Lee 本身就是高階邏輯（依值型別論）的證明器：以 Lee 的命題對照 HOL 的語意。

### M4e 集合論（`Leecs.SetTheory.HF`、`Leecs.SetTheory.ZFC`）

已完成（v0.14）：**`russell`**、**`zermelo`**（有分離公理就沒有全集）、**`cantor`**（沒有 `α → (α → Prop)` 的滿射）；
Ackermann 編碼的 HF 模型（`x ∈ y` ⟺ `y` 的第 `x` 位元為 1）：**`ext`**（外延）、**`empty`**、**`mem_adjoin`**、
**`mem_pair`**、**`mem_union`**、**`mem_sep`**、**`mem_power`**、**`mem_lt`**（∈ 良基，即正則公理）、
**`no_inductive_set`**（無窮公理不成立）；ZFC 公理寫成 `Leecs.FOL` 的一階句子，並證明 HF 作為一階結構滿足
外延、空集、配對、聯集（`hf_ext`、`hf_empty`、`hf_pair`、`hf_union`）。馮紐曼序數 `vn` 見 tests/sets.lee。
待做：冪集、分離、正則以句子形式在 HF 中成立；替換公理模式；選擇公理。

- ZFC 公理寫成 M4c 的一階理論（外延、空集、配對、聯集、冪集、分離（公理模式）、替換、無窮、正則、選擇）。
- 在 Lee 中建構遺傳有限集合 HF（以樹或 `Nat` 的 Ackermann 編碼），證明 HF 滿足除無窮公理外的公理。
- 定理：Russell 悖論（不存在所有集合的集合）、Cantor 定理（沒有從 X 到冪集的滿射，在 Lee 的型別上證明）、
  von Neumann 自然數與序數入門。

### M4f 哥德爾定理（`Leecs.Logic.Goedel`，使用者要求）

已完成（v0.15）：
- **具體的自我指涉（定理）**：小語言（`num n`、對角函數 `dg t`、謂詞 `prov t`）、Gödel 編號 `code`/`decode`
  與 **`decode_code`**（編號單射）、**`diagonal`**（對角化引理：`dg ⌜A⌝` 指向 `A(⌜A⌝)` 的編號）、
  Gödel 句 `G = ¬Prov(dg(⌜F0⌝))` 與 **`G_self`**（`G` 的項真的指向 `G` 自己的編號，tests/goedel.lee 印出 `⌜F0⌝ = 153`）。
  **`goedel_first`**（只證真句子的可證性謂詞下，G 為真且不可證）、**`tarski`**（真理不可定義）。
- **抽象可證性邏輯（定理）**：理論具 MP、K、S、雙重否定、D1–D3 與對角化引理：**`loeb`**、**`goedel_second`**
  （一致的理論證不出 `¬□⊥`）、**`goedel_first_syntactic`**。
- **經由停機問題（定理）**：**`incomplete_of_halting`**。
- **完備定理**：命題版 **`completeness`**（= `valid_iff_lk`）；一階版（Henkin 構造）仍是說明，沒有在 Lee 中證明。
- 說明：算術語言（0、S、+、×）裡把 `dg` 與 `Prov` 寫成算術公式（可表示性）的部分沒有實作；
  本模組把 `dg` 當成原始函數符號，這正是對角化引理需要的性質。


能實作（在 Lee 中證明）的就證明，Lee 目前做不到的部分以可執行的構造＋說明展示觀念，並在本表標明哪些是定理、哪些是展示。

**完備定理（Gödel 1929）：一階邏輯中，語意上成立（在所有模型為真）的句子都可證明。**
- 命題邏輯版：完整證明（M4a 的 LK 證明搜尋完備；Hilbert 系統以 Kalmár 引理證明完備）。
- 一階版：Henkin 構造（加入見證常數、極大一致集、項模型）。可數語言下證明「一致 → 有模型」；
  若 Lee 中過重，先證「有限可滿足性／Herbrand 定理（一階 resolution 的完備性）」並展示 Henkin 構造的步驟。
- 推論：緊緻性定理（compactness）、Löwenheim–Skolem（可數模型）。

**不完備定理（Gödel 1931）。**
- 抽象版（定理，Smullyan 風格）：給定可證性謂詞與滿足「對角化」的編號系統，證明
  「若理論可靠（只證真句子），則有一個為真卻不可證的句子」。與 v0.8 停機問題的對角化同一個證明骨架。
- 經由停機問題（定理）：若一個可靠、證明可被機器檢查的理論能證明或否證每個「程式 e 在 x 上停機」的句子，
  則停機問題可判定——與 v0.8 矛盾。因此這種理論必不完備。
- 具體構造（展示）：算術語言（0、S、+、×）的公式、Gödel 編號（編碼與解碼，證明往返）、
  Robinson 算術 Q 或 PA 的公理與證明檢查器（可執行）、對角化引理的構造：計算出「說自己不可證」的句子 G 的實際編號並印出。
- 第二不完備定理：陳述與 Hilbert–Bernays 可證性條件；在抽象可證性邏輯（Löb 條件）下證明 Löb 定理與第二不完備定理的抽象版。

## IMP 與 Hoare 邏輯（v0.27 已完成）

`Compiler.Hoare`：IMP（賦值、循序、`if`、`while`），大步語意 `Exec`、**`exec_det`**（確定性）、燃料直譯器
`run` 與 `run_sound`；Hoare 規則（skip、賦值、循序、條件、帶不變式的 while、推論）推導 `Der`，**`hoare_sound`**
（可推導的三元組皆有效，部分正確性）；範例 **`mult_correct`**／`mult_valid`（重複加法的乘法迴圈）。
**v0.28**：最弱（寬鬆）前置條件 `wp`，`wp_der`（`wp c Q` 可推導）、**`hoare_complete`**（有效即可推導；斷言為任意狀態述詞，故 `wp` 恆可表達）、`der_iff_valid`。待做：全正確性（以良基測度證終止）。

## 驗證過的編譯器（v0.26 已完成）

`Compiler.StackVM`：運算式（數、變數、加減乘、`let`）、求值器 `eval`、堆疊機（`push`/`load`/算術/`bind`/`unbind`）、
編譯器 `compile`。**`compile_correct`**（編譯碼接任意後續碼＝推入值再執行後續碼，儲存不變）、`run_compile`；
常數折疊 `fold`（含 `0+e`、`e*1`、`e-0` 等律）與 **`fold_correct`**、`run_compile_fold`。
**v0.29** `Compiler.Jump`：堆疊機加儲存與絕對跳躍（`jmp`、`jlt`、`jge`），IMP 編譯（`&&` 短路、`!` 翻轉旗標）；`acomp_correct`、**`bcomp_correct`**（條件為給定真值時跳到目標，否則落到下一段）、**`compile_correct`**（大步執行 ⇒ 機器從碼首走到碼尾，碼可放在程式任何位置）、`machine_correct`。測試以直譯器對照。

## 前綴碼與 Huffman（v0.25 已完成）

`Algo.Huffman`：碼樹、`walk`（讀一個符號）、`path`（碼字）。`path_walk`、**`prefix_free`**（無碼字是另一碼字的前綴）、
**`decode_encode`**（根為內部節點的樹，任一訊息解碼編碼後還原）、`encode_total`；Huffman 建樹（反覆合併最輕兩棵）與
**`huffman_leaves`**（樹恰含給定符號）。最優性未證明，測試以 CLRS 範例顯示成本 224（定長碼 300）。

## 動態規劃（v0.23 已完成）

`Algo.DP`：子序列 `Sub`。**0/1 背包**：規格 `ks`，`ks_opt`（容量內任一選擇的價值不超過 `ks`）、`ks_ach`（有選擇恰達到）、
表格 `knap`（`O(n·C)`）與 **`knap_eq`**。**最長公共子序列**：規格 `lcs`（指數時間），`lcs_sub`（是兩者的子序列）、
**`lcs_opt`**（任一公共子序列不更長）；逐列表格 `lcsLen`（`O(|a|·|b|)`）與 **`lcsLen_eq`**。

## 可計算性補充（v0.21 已完成）

`Computability.Rice`：可接受編號系統（行為 `beh e : Nat → Option Nat`、可計算測試與程式變換、常數程式、
**第二遞迴定理**作為系統的性質）；**`quine`**（輸出自己編號的程式）、**`rice`**（行為的非平凡性質不可判定）、
推論 **`halts0_undecidable`**、**`total_undecidable`**、**`equiv_undecidable`**。遞迴定理本身對圖靈機的構造
（s-m-n）沒有在 Lee 中做；它是系統的公理。

## 形式化驗證（v0.20 已完成）

`Verify.Stable`：有限集合上單調遞增的布林謂詞鏈在 n 步內穩定（**`stable_inc`**，以計數證明）。
`Verify.CTL`：有限 Kripke 結構（狀態 0..n-1、全的後繼關係）、CTL（atom、¬、∧、EX、EU、EG 與 AX/AF/AG/EF 縮寫）、
無窮路徑語意 `Holds`、以表格記憶化的檢查器 `sat`（EU 最小不動點、EG 最大不動點），**`sat_iff`**（檢查器 ⟺ 語意）。
`mk` 由任意後繼表建構結構。tests/ctl.lee：兩個行程的互斥（AG ¬both 成立；沒有公平性時 AF 不成立）。
LTL 與公平性留作待做。

## M3i 剖析（v0.19 已完成）

`Parsing.CYK`：CNF 文法、`Gen`（推導關係）、CYK 遞迴式 **`nts_spec`**（A ∈ nts w ⟺ A 推導出 w）、**`cyk_iff`**；
這版不用表格（指數時間），表格只是加速、答案不變。`Parsing.Expr`：有優先順序的 LL(1) 運算式文法、只加必要括號的
印出器 `pr`、遞迴下降剖析器 `parse`，**`parse_pr`** 與 **`parse_print`**（剖析印出的結果還原同一棵樹）。

## M2 演算法

已完成（v0.18）：`Algo.GraphSearch`：BFS 層 **`layer_spec`**（第 k 層 ⟺ 至多 k 條邊可達）、最短距離 **`dist_spec`**、
可達集合 **`explore_spec`**（以「封閉集合」判停，**`closed_complete`**）；`Algo.BellmanFord`：以表格記憶化的鬆弛，
**`bf_sound`**、**`bf_complete`**（k 輪後的值 = 至多 k 條邊的最輕路徑）。動態規劃（LCS、背包）在 v0.23 完成；
DFS、最小生成樹、Dijkstra 留作待做。


已完成（v0.17）：`Algo.Heap`：skew heap，**`meld_perm`**、**`meld_heap`**、**`root_min`**、heapsort
**`hsort_sorted`**、**`hsort_perm`**；`Algo.UnionFind`：quick-find，**`union_spec`**（合併後同類 ⟺ 原本同類或分別與 a、b 同類）、
**`ofEdges_spec`**；`Algo.Trie`：二元 trie，**`lookup_insert_same`／`_other`**、**`lookup_erase_same`／`_other`**。
雜湊表沒有另外實作（Trie 與 leedb 已涵蓋有限映射）；圖演算法在 v0.18。


已完成（v0.16，`Leecs.Algo.Sorting`）：`Sorted`；插入排序 **`isort_sorted`**、**`isort_perm`**；合併排序
**`msort_sorted`**、**`msort_perm`**（`sort`）；快速排序 **`qsort_sorted`**、**`qsort_perm`**；二分搜尋
**`lb_spec`**（單調謂詞的最小真索引）與 **`bsearch_iff`**（在已排序陣列找到 ⟺ 元素存在）。

- 排序：插入、合併、快速排序；**定理**：輸出已排序（`List.Pairwise (· ≤ ·)`）且為輸入的排列（`List.Perm`）。
- 二分搜尋：在已排序陣列上找到 ↔ 元素存在。
- 圖：BFS（最短邊數）、DFS（可達性完備且健全）、Dijkstra、Kruskal/Prim（以 M1 的 Union-Find 與 Heap）。
- 動態規劃：費氏數、LCS、背包；**定理**：記憶化版本等於遞迴定義。

## 拓撲排序（v0.31 已完成）

`Algo.Topo`：Kahn 演算法（反覆輸出在剩餘頂點中沒有前驅的頂點）。**`topo_ordered`**（輸出中沒有邊指向前面）、
**`topo_distinct`**、**`topo_mem`**（每個頂點恰出現一次）、**`topo_none`**（失敗時給出非空集合，其中每個頂點都在集合內有前驅，即有環）。

## Kruskal（v0.32 已完成）

`Algo.Kruskal`：依權重排序後掃描，以 union-find 判斷兩端是否已連通。不變式「union-find 的同類 ⟺ 已選邊連通」（`inv_add`）；
**`kruskal_sub`**、**`kruskal_forest`**（每條邊加入時連接兩個分開的分量）、**`kruskal_span`**（每條輸入邊的兩端由選出的邊連通）。
總權重最小（交換論證）未證，測試以暴力法對照（CLRS 範例權重 37）。

## 一階 resolution（v0.33 已完成）

`Logic.FOResolution`：一階文字的子句（變數全稱），演算有「代換實例」與「同原子的二元歸結」，**`derives_sound`**（在輸入的每個模型中成立）、
`no_model`；證明器以 `FOL.unify` 求最一般合一子，第二個子句先換名分開，`sat_derives`（只產生可推導的子句）、
**`refute_sound`**（得到空子句 ⟹ 任何論域都沒有模型）。完備性（Herbrand 定理與提升引理）未證；測試：蘇格拉底三段論、
`P(a), P(x)→P(f(x)) ⊢ P(f(f(a)))`。

## Hoare 全正確性（v0.34 已完成）

`Compiler.HoareTotal`：`[P] c [Q]`（從滿足 P 的狀態必定終止且結束於 Q）。while 規則要求本體嚴格減少一個變量 `V : St → Nat`；
**`total_sound`**（對變量上界歸納）、`total_partial`（全正確 ⟹ 部分正確，用執行的確定性）、
**`mult_terminates`**（乘法迴圈對任何輸入都終止且算出 n·k，變量 `n - i`）。

## 數論與 RSA（v0.35 已完成）

`Algo.NumTheory`：`mul_mod`、`pow_mod`；平方乘快速模冪 **`powMod_spec`**（`powMod a n m = a ^ n % m`，遞迴深度為 n 的位元數）；
擴展歐幾里得 **`egcd_bezout`**（`a·x + b·y = g`，在 `Int` 上）與 **`egcd_gcd`**（`g = gcd a b`）；`inverse` 由 Bézout 係數得模反元素。
測試以 p = 61、q = 53 跑 RSA（金鑰、加密、解密，0..3232 全部還原）；RSA 正確性在 v0.38 證明。

## 字串比對（v0.36 已完成）

`Algo.StringMatch`：`isPre_iff`、**`naive_spec`**（樸素比對器列出的位置恰為 `t.drop i = p ++ u` 的 i）；KMP（失敗函數、比對自動機），
測試以窮舉對照（{0,1} 上長度 ≤ 9 的文字、長度 1..4 的樣式）；KMP 本身的證明未做。

## Dijkstra（v0.37 已完成）

`Algo.Dijkstra`：表格存距離，每輪取未訪問中距離最小的頂點並鬆弛其出邊。**`dijkstra_sound`**（回報的每個距離都是某條從源點出發的路徑權重）；
最優性（已定案頂點不再改變）未證，測試與已證最優的 Bellman–Ford 對照（CLRS 圖 24.6 與 40 個產生的圖）。

## 費馬小定理與 RSA 正確性（v0.38 已完成）

`Algo.Fermat`：二項式定理 `binomial`、吸收恆等式 `absorb`（`(k+1)·C(n+1,k+1) = (n+1)·C(n,k)`）、質數整除內部二項係數 `prime_dvd_choose`；
**`fermat`**（`a ^ p ≡ a (mod p)`）、`fermat_pow`（`a ^ (1 + k(p-1)) ≡ a`）、`crt_eq`（兩相異質數的中國剩餘）、
**`rsa_correct`**（`n = p·q`、`e·d = 1 + k(p-1)(q-1)` 時，對每個 `m < n`，以 `powMod` 解密加密結果得回 `m`）。

## STLC 正規化（v0.39 已完成）

`Logic.Normalize`：以環境與閉包的大步語意 `Eval ρ t v`（不需代換），Tait 的邏輯關係 `W a v`；**`fundamental`**（在好值環境中，型別正確的項求值為好值）、
**`normalization`**（`Logic.STLC` 中封閉、型別正確的項必定求得值）、`eval_sound`（有燃料的求值器符合 `Eval`）。測試：`twice not tt = tt`，無型別的 ω 耗盡燃料。
小步語意的強正規化（任何歸約順序）未證。

## LTL（v0.40 已完成）

`Verify.LTL`：原子、¬、∧、X、U（F、G 為衍生）；無窮字上的語意 `Sat`。最終週期字（`Per w L p`）上：`per_sat`（公式也週期）、
`small_witness`（until 的見證小於 `max i L + p`）、**`dec_iff`**（有界搜尋的判定程序與語意一致）、`lasso_per`（`u vᵚ` 週期）、`check_iff`。
測試：紅綠燈的 `G F green`、`F G red`，請求／回應的公平性 `G (req → F grant)`。Kripke 結構上的 LTL 模型檢查（Büchi 自動機）未做。

## 算術電路（v0.41 已完成）

`Hardware.Adder`：位元串（低位在前）與 `val`。`nand_universal`、`full_add`、**`add_val`**（漣波進位加法器算出 `val l + val m + c`）、
**`mul_val`**（移位相加乘法器）、**`compl_val`**（`val (~m) + val m + 1 = 2^|m|`）與 `sub_val`（以加補數做減法）。測試含 8 位元加法窮舉。

## Minimax 與 alpha-beta（v0.42 已完成）

`Algo.AlphaBeta`：二元賽局樹。**`ab_spec`**（fail-hard alpha-beta 在視窗 `[α, β]` 中回傳夾住的 minimax 值）、
**`ab_root`**（視窗 `[0, B]` 時恰為 minimax 值）。測試：深度 10 的樹只讀 307／1024 個葉子。

## 組合邏輯與 Church–Rosser（v0.43 已完成）

`Computability.CL`：S、K 與應用，弱歸約。`skk`（`S K K` 是恆等）；平行歸約 `Par`、完全展開 `dev`，**`par_dev`**（Takahashi：`Par t u → Par u (dev t)`）、
菱形性質、strip 引理，**`church_rosser`**（弱歸約匯合）、**`nf_unique`**（正規形唯一）。測試：最外與最內策略得到相同正規形。
**`abs_beta`**（v0.44，組合完備性：括號抽象 `([x] t) a →* t[a/x]`，每個 λ 項都有對應的組合子）。
λ 演算本身的 Church–Rosser（de Bruijn 代換引理）未做。

## Horn-SAT（v0.45 已完成）

`Complexity.HornSAT`：Horn 子句（頭為原子或 ⊥）。標記法求最小模型：`marked_true`（被標記的原子在每個模型中為真）、
`cnt_lt`／`lfp_closed`（每個子句至多觸發一次，燃料為子句數即達到封閉）、**`horn_sound`**（true 附模型）、**`horn_complete`**（false 即無模型）。
對照一般 SAT 的 NP 完全，Horn-SAT 在 P。

## 錯誤更正碼（v0.46 已完成）

`Coding.Hamming`：Hamming 距離 `dist` 是度量（`dist_self`、`dist_comm`、**`dist_triangle`**、`dist_zero`）；**`unique_decoding`**（最小距離 ≥ 2t+1 時，距離 t 內至多一個碼字）；
Hamming(7,4)：**`hamming_corrects`**（任一單一位元翻轉或無錯，症狀解碼都還原 4 個資料位元）、`hamming_dmin`（相異碼字距離 ≥ 3）。

## SAT ≤ 3-SAT（v0.47 已完成）

`Complexity.ThreeSAT`：長子句以新變數 y 切成 `(l₁ ∨ l₂ ∨ y) ∧ (¬y ∨ l₃ ∨ …)`，各子句使用不同區段的新變數。
`to3_small`（每個子句至多 3 個文字）、`to3_back`、`to3_forth`（模型可延伸），**`three_sat_equisat`**（`φ` 可滿足 ⟺ `reduce φ` 可滿足）；
輸出大小為多項式，故 3-SAT 與 SAT 同為 NP 完全。

## Lamport 邏輯時鐘（v0.48 已完成）

`Distributed.Lamport`：事件序列（本地、送出、接收），每個行程的計數器；接收時先跳過訊息所帶的時間戳。happens-before `HB`（同行程次序、送出先於接收、遞移）。
**`clock_condition`**（`a` happens-before `b` ⟹ `ts a < ts b`，訊息編號只送一次），輔助：`st_mono`、`apply_inc`、`M_stays`。測試展示逆命題不成立。

## Peterson 互斥演算法（v0.49 已完成）

`Distributed.Peterson`：兩個行程、共享 `flag[0], flag[1], turn`，任意交錯（`Reach`）。歸納不變量 `inv`（旗標反映程式計數器；臨界區內而對方已過 want 時 turn 指向自己），
`inv_step` 以 128 個狀態逐案檢查；**`mutex`**（兩者不同時在臨界區）、**`no_deadlock`**；`naive_unsafe`（先檢查對方旗標再舉旗的天真協定，給出兩者同入臨界區的執行）。

## 兩階段提交（v0.51 已完成）

`Distributed.TwoPhase`：協調者與兩個參與者，投票 yes/no，任意交錯。歸納不變量 `inv`（75 個狀態逐案檢查）；
**`agreement`**（不會一方提交、另一方中止）、**`validity`**（提交時兩者都投了 yes）、`progress`（可達狀態不是終態就能前進）。測試列出終態只有全提交或全中止。

## MSI 快取一致性（v0.52 已完成）

`Hardware.MSI`：三個快取共享一塊記憶體（原子匯流排），每行 M/S/I 並帶「是否最新」位元。讀失誤時他處的 M 先寫回；寫入時其他行失效；M 行逐出前寫回。
歸納不變量（432 個狀態逐案檢查）；**`swmr`**（單一寫者、多讀者）、**`coherent`**（每個有效行都是最新值）。測試展示寫入時不失效會破壞一致性。

## 驗證過的最佳化器（v0.53 已完成）

`Compiler.Optimize`：IMP 的常數折疊（`aval_afold`、`bval_bfold`）、死分支消除（`if true/false`、`while false` 成 `skip`、`skip; c` 成 `c`）。
`Equiv` 對每個語法構造都保持（`while_congr` 對迴圈的執行做歸納）；**`opt_equiv`**（`c` 與 `opt c` 的執行完全相同）。

## 頂點覆蓋的 2-近似（v0.54 已完成）

`Complexity.VertexCover`：貪婪極大匹配（兩端都未配對才收邊），取所有端點。`greedy_cover`（端點覆蓋每條邊，因匹配極大）、
`matching_le`（任何覆蓋的頂點數不少於匹配的邊數）、**`approx_two`**（貪婪覆蓋 ≤ 2·任一覆蓋）。測試與暴力最佳解比較（路徑上界緊）。

## 最短工作優先（v0.55 已完成）

`OS.Schedule`：單處理器依序執行工作，`finish 0 l` 為完成時間總和（模擬），`finish_cost` 與直接公式 `cost` 相符。
`ins_comm`、`isort_perm_eq`（插入排序只依賴工作的多重集合）、`ins_cost`、`isort_cost`；**`sjf_optimal`**（最短優先對所有排列使總（平均）完成時間最小）。

## 交替位元協定（v0.56 已完成）

`Network.ABP`：傳送者以位元標記訊息 n 並重送到收到同位元的確認；接收者接受期望位元的框架、翻轉位元，並確認所見每個框架的位元；兩條通道各一格，可遺失或重複。
歸納不變量 `Inv`（`inv_step` 涵蓋每種步驟）；**`abp_safe`**（任何可達狀態的輸出恰為 `msg 0 … msg (k-1)`）。測試展示忽略位元的接收者會重複收件。

## Dijkstra 的認證最優性（v0.57 已完成）

`Algo.Dijkstra` 加上 `certify`（`D s = 0`、每條邊 `D v ≤ D u + c`，一次掃描）；`certify_lower`（可行位勢是所有路徑的下界），
**`dijkstra_optimal`**（檢查通過時每個距離都是最短路徑長，且可達頂點都有距離）。這是「認證演算法」：每次執行都被檢查，取代一般的不變量證明。

## 判定 DFA 等價（v0.58 已完成）

`Automata.Equiv`：在有限字母表上探索兩台 DFA 一起可達的狀態對（各附一個抵達字串）。`check_sound`（含起始對、對每個符號封閉、接受一致的集合證明語言相等）；
**`equiv_sound`**（`decideEq` 答 `equal` 則接受相同字串，答 `differ w` 則在 `w` 上不同；燃料不足時只會答 `unknown`）。

## Diffie–Hellman 與 ElGamal（v0.59 已完成）

`Crypto.PublicKey`：模質數 p、底數 g 不被 p 整除。**`dh_agree`**（雙方算出同一把金鑰）、`pow_ne_zero_mod`（Euclid 引理）、`cancel` 與 `fermat_one`（`A^(p-1) ≡ 1`）、
**`elgamal_correct`**（公鑰 `h = g^x`，密文 `(g^k, m·h^k)` 以 `c₂·(c₁^x)^(p-2)` 解回 m，對所有 `m < p`）。

## 函數相依與屬性閉包（v0.60 已完成）

`Database.FD`：值組是 `Nat → Nat`，關係是值組串列；`F` 蘊含 `X → a` 指每個滿足 `F` 的關係都滿足 `X → a`。`step_sound`（閉包演算法只加入被蘊含的屬性）、
`not_implied`（恰在封閉集合 C 上一致的兩值組關係滿足 F 卻不滿足 `X → a`）、`closure_closed`（`|F|+1` 輪必達封閉）、**`implied_iff`**（`a ∈ closure F X ⟺ F ⊨ X → a`）。測試算候選鍵與 BCNF 違規。

## 不可壓縮字串（v0.61 已完成）

`Info.Kolmogorov`：解壓器是任意函數 `D : List Bool → List Bool`。`count_cover`（涵蓋所有長度 n 的字串需要 2ⁿ 個條目）、`shorts`（較短字串共 2ⁿ−1 個）；
**`incompressible`**（任何解壓器、任何 n，都有長度 n 的字串沒有更短的描述，`firstOut` 找出它）、**`no_compressor`**（沒有無損壓縮器能縮短所有長度 n 的字串）。

## 攤銷分析（v0.62 已完成）

`Algo.Amortized`：二進位計數器（`val_inc`、`inc_amortized`：成本 + Φ(後) = Φ(前) + 2，Φ = 1 的個數；**`counter_total`**：k 次遞增總共至多 2k 次翻轉）；
批次佇列（`step_state`：成本模型對應 `Queue.pop?`；`step_amortized`：Φ = 後串列長度；**`queue_total`**：從空佇列起 m 個操作總成本至多 2m）。

## 衝突可序列化（v0.63 已完成）

`Database.Serial`：排程是讀寫操作串列；不同交易、同一項目且有一方寫入即衝突；優先圖 `Tᵢ → Tⱼ`。`edges_complete`、`prec_of_ordered`（拓撲序把邊的起點排前面）；
**`serializable`**（Kahn 演算法排出順序時，依序執行各交易的序列排程包含每個操作、保持每對衝突與各交易內部的順序：衝突等價）。測試展示 lost update 形成環。

## 區間排程（v0.64 已完成）

`Algo.Interval`：區間 `[s, f)`，排程是首尾相接的鏈。依結束時間排序後，取每個在上一個結束之後開始的區間。`grd_chain`、`grd_sub`；
**`grd_optimal`**（貪婪領先：輸入中任何排程都不比貪婪結果長）；`sortF_sorted`、`mem_sortF`、**`schedule_optimal`**。測試與暴力最佳解比較（CLRS 16.1）。

## 貪婪著色（v0.65 已完成）

`Algo.Coloring`：依序替每個頂點選鄰居未用的最小顏色（暫存器配置以圖著色的核心：顏色即暫存器、邊即干擾）。`mex_spec`（最小缺數不在串列中且不超過串列長度，靠鴿籠 `cover`）；
**`greedy_proper`**（對稱無自環的圖上相鄰頂點顏色不同）、**`greedy_bound`**（度數 d 的頂點顏色 ≤ d，故至多 Δ+1 色）、`greedy_colored`。測試展示皇冠圖上頂點順序使顏色數從 2 變成 4。

## 銀行家演算法（v0.66 已完成）

`OS.Banker`：k 種資源，向量是 `Nat → Nat`；`Safe`（各行程依序在剩餘需求可滿足時完成並歸還配置）。`safe_mono`、`safe_rm`（交換論證：先完成任何可執行的行程，其餘仍安全）；
**`banker_sound`**（貪婪檢查回傳的順序安全且恰好列出所有行程）、**`banker_complete`**（只要存在安全順序，檢查一定找到）、`banker_none`（回傳 none 即不安全）。測試用教科書的 5 行程 3 資源狀態。

## 活躍變數與死碼消除（v0.67 已完成）

`Compiler.Live`（依 Nipkow–Klein《Concrete Semantics》）：`L c X = gen c ∪ (X − kill c)`，集合是 `Nat → Bool`。`L_seq`、`L_if1`/`L_if2`、`L_while_body`（gen/kill 形式使迴圈本體不需不動點迭代）；
**`L_sound`**（在 `L c X` 上一致的兩個狀態，執行 `c` 後在 `X` 上一致）；`bury` 把賦值給之後不活躍變數的指令換成 skip，**`bury_sound`**（死碼消除正確）。

## Kraft 不等式（v0.68 已完成）

`Info.Kraft`：前綴碼（沒有碼字是另一碼字的前綴）。**`kraft`**（碼字長度至多 L 時 `Σ 2^(L-|w|) ≤ 2^L`，即 `Σ 2^-|w| ≤ 1`；依第一個位元分成兩個短一位的前綴碼：`weight_split`、`pf_tl`）、`pf_nil_mem`、`kraft_count`。測試：Huffman 碼取等號。

## 分頁置換（v0.69 已完成）

`OS.Paging`：LRU 保留最近使用的 k 頁（`lru k c p = take k (p :: rm p c)`）。最近使用堆疊與 k 無關，**`lru_stack`**（LRU 快取永遠是堆疊頂端 k 個，`take_rm`），因此 k 頁框的內容包含於 k+1 頁框（包含性質），**`lru_monotone`**（多一個頁框不會多缺頁）；
**`fifo_anomaly`**（Belady 1969：`1 2 3 4 1 2 5 1 2 3 4 5` 在 FIFO 下 3 頁框缺頁 9 次、4 頁框 10 次）。

## 比較排序下界（v0.70 已完成）

`Algo.LowerBound`：比較排序是決策樹（內節點比較兩個位置的鍵，葉子給出找到的順序）。**`leaves_bound`**（在相異輸入串列上正確的樹，高度 h 滿足 `|inputs| ≤ 2^h`）；`perms`（選第一個元素再遞迴）、**`perms_length`**（共 n! 個）、**`perms_nodup`**；
**`sort_lower_bound`**（能排序 n 個鍵所有順序的比較樹滿足 `n! ≤ 2^height`，最壞情況需 ⌈log₂ n!⌉ = Ω(n log n) 次比較）。測試：3 個鍵的最優樹高度 3。

## 抽象解譯（v0.71 已完成）

`Compiler.AbsInt`：抽象域 `⊥ ≤ even, odd ≤ ⊤`（`gam` 給出所描述的數集）；`aadd_sound`、`amul_sound`、**`aval_sound`**。抽象狀態是變數的奇偶串列；條件式合併兩支，迴圈迭代 `W ← A ⊔ ⟦c⟧W` 數次後**檢查**是否為後不動點（`A ⊑ W`、`⟦c⟧W ⊑ W`），否則全部回答 ⊤，因此不需單調性或終止性論證；
`loop_inv`（本體的後不動點是迴圈不變量）、**`acom_sound`**（從 `A` 描述的狀態執行，結束狀態由 `acom c A` 描述）。

## 穩定配對（v0.72 已完成）

`Algo.StableMatching`：n 位求婚者與 n 位接受者；自由的男士向清單上下一位女士求婚，女士若單身或更喜歡他就接受，原未婚夫恢復自由。不變量 `Inv`（女士一旦被求婚就一直訂婚，對象只會更好；男士的未婚妻是他最近一次求婚對象），`step_inv`；`sum_step`（每步多一次求婚，n·n+1 輪足夠）；`free_done`（鴿籠：自由的男士不可能已向所有女士求婚）；
**`gale_shapley`**（結果是完美配對且沒有阻擋對）。

## 最大流與最小割（v0.73 已完成）

`Algo.MaxFlow`：網路是帶容量 `cap` 與流量 `x` 的邊串列；`out v`、`inn v`。`swap_out`、`swap_in`（對 S 中頂點求和，每條邊依其尾／頭算一次）；**`flow_across`**（`out s + F⁻ = inn s + F⁺`）；**`weak_duality`**（可行流的值不超過任何割的容量）；**`max_flow_cert`**（值等於某割容量的流是最大流）。
`maxFlow`（Edmonds–Karp，以 partial def 計算）與 `minCut`（殘餘網路的可達集）給出證書；測試用 CLRS 網路（最大流 23）。最大流最小割定理的一般證明（增廣路徑終止）未做。

## 死結預防（v0.74 已完成）

`OS.Deadlock`：行程持有 `held p`、等待 `waits p`；`WaitFor`、`Chain`。紀律 `Ordered`：只請求比所有已持有鎖更大的鎖。**`no_cycle`**（等待關係無環：沿鏈請求的鎖遞增）、**`no_deadlock`**（不存在非空的死結集合：請求最大鎖的成員所等的人請求更大的鎖）。測試：哲學家用餐問題，全都先拿左叉會形成環，叉子編號後先拿小的則不會。

## 資訊流與非干擾（v0.75 已完成）

`Security.NonInterference`：變數分為低（公開）與高（機密）；Volpano–Smith–Irvine 型別系統以程式計數器層級 `pc` 檢查命令（賦值需 `a ⊔ pc ⊑ Γ x`，高守衛下的分支與迴圈本體以高 `pc` 檢查），`typed` 是判定程序。`aval_low`、`bval_low`；**`confine`**（高 `pc` 下的命令不改任何低變數）；
**`noninterference`**（型別正確的命令從低等價的兩個狀態執行，結束狀態仍低等價：機密不會直接或經由控制流洩漏到公開變數；終止不敏感）。

## 小步語意（v0.76 已完成）

`Compiler.SmallStep`：一步改寫組態 `(c, s)`（賦值變 skip、`skip; d` 變 `d`、條件式選分支、`while` 展開成 `if`）。`progress`（skip 以外的命令都能走一步）、`step_det`（一步是確定的）、`big_small`（`star_seq`）、`step_big`；
**`big_iff_small`**（`Exec c s t ↔ (c, s) →* (skip, t)`）。測試印出逐步軌跡並與大步解譯器比較。

## 無損連接分解（v0.77 已完成）

`Database.Decompose`：把屬性 `R = X ∪ Y` 上的關係拆成兩個投影；`InJoin`（`π_X r ⋈ π_Y r`）。`join_contains`；**`lossless_of_fd`**（共同屬性決定 X 或 Y 時連接無損）；`lossless_test`（以屬性閉包檢查 `X ⊆ I⁺` 或 `Y ⊆ I⁺`，對所有滿足 F 的關係都無損）；
**`lossy_of_test`**（測試失敗時，有滿足 F 的兩元組關係在連接中出現虛假元組：測試是精確的）。

## 一次性密碼本與 Shannon 定理（v0.78 已完成）

`Crypto.OTP`：長度 n 的位元串，加密為與金鑰 XOR。`otp_correct`（再 XOR 一次即解密）、`allKeys_length`（共 2ⁿ 把金鑰）、**`keys_count`**（對任何明文 m 與密文 c 恰有一把金鑰把 m 加密成 c）、**`perfect_secrecy`**（金鑰均勻隨機時，每個密文的機率都是 1/2ⁿ，與明文無關）。
對任意密碼系統：**`shannon`**（完美保密且可解密的系統，金鑰數至少等於明文數，所以一次性密碼本的金鑰長度無法再縮短）。

## 拜占庭將軍（v0.79 已完成）

`Distributed.Byzantine`：司令（0 號）下令 `v`，至多一名叛徒可送任意訊息；OM(1) 中副官互相轉述，取三值多數。四名將軍時對任何單一叛徒：**`om1_validity`**（司令忠誠時，忠誠副官都服從，IC2）、**`om1_agreement`**（忠誠副官決定一致，IC1）。
三名將軍：**`three_impossible`**（兩名副官無論用什麼規則依「司令訊息、對方轉述」決定，都有單一叛徒能破壞 IC1 或 IC2）。任意協定的一般界 `n > 3m` 未在此證明。測試列舉四人時全部 32 種叛徒策略。

## 紅黑樹（v0.80 已完成）

`RBTree`：Okasaki 插入法（像搜尋樹一樣插入、新節點塗紅、往上以一次旋轉 `balL`/`balR` 修復紅紅相鄰、最後根塗黑）。順序：`toList_insert`（中序串列正是把 x 插入排序串列）、`ordered_insert`、`member_iff`（搜尋正確）。
平衡（`Valid c n t`：根色 c、無紅紅、每條路徑 n 個黑節點）：**`insert_valid`**（插入保持紅黑樹）、`height_valid`、`size_valid`、**`balanced`**（`2^(height/2) ≤ size + 1`，高度至多 `2 log₂(size+1)`）。測試依序插入 1..1000：紅黑樹高 15，一般搜尋樹高 1000。

## Merkle 樹（v0.81 已完成）

`Crypto.Merkle`：葉雜湊 `Hl d`、節點雜湊 `Hn (hash l) (hash r)`；成員證明是路徑上的兄弟雜湊（由根起，附方向），驗證者由宣稱的資料往上算雜湊並與根比較。雜湊理想化為無碰撞（`CR`）。**`proof_complete`**（誠實證明通過驗證並記錄位址）、**`proof_sound`**（通過驗證的證明表示樹在該位址確有此資料）、`verify_sound`、**`binding`**（根雜湊相同則整棵樹相同）。測試示範有碰撞的玩具雜湊會讓偽造證明通過。

## 預寫日誌與當機復原（v0.82 已完成）

`Database.WAL`：每次更新先記入日誌 `upd t k old new`，提交時記 `commit t`；頁面可在任何時刻寫回磁碟（steal），提交時不必寫回（no-force），預寫規則只要求無人記錄過的鍵在磁碟上仍是初值。復原：依序 redo 所有更新，再反向 undo 未提交交易的更新。`exec_agree`（redo 與磁碟上已記錄鍵的內容無關）、`undo_restore`；
**`recovery`**（日誌為已提交部分 C 接未提交交易的更新時，從任何符合預寫規則的磁碟復原都恰得 C 之後的狀態：已提交者留存、未提交者消失）、**`recover_idem`**（復原途中再當機無妨）。

## Paxos 安全性（v0.83 已完成）

`Distributed.Paxos`：接受者 `0 … n-1` 在編號的選票中投票，法定人數為嚴格多數；某選票中法定人數都投給 v 即為選定。`inc`（1b：承諾不在 b 以下投票）、`vote`（2b：在 `b ≥ maxBal` 投票，且該選票所有票同值，並有法定人數 `ShowsSafe`：領導者由 1b 回報檢查）。
`quorum_meet`（兩法定人數必相交，鴿籠）、`safe_mono`（`SafeAt` 在每一步保持）、`shows_safe`（領導者的檢查蘊含 `SafeAt`）、`reach_inv`（可達狀態皆滿足不變量）、**`agreement`**（選定的兩個值必相等）。活性未處理。

## 回寫式快取（v0.84 已完成）

`Hardware.Cache`：L 行直接對映快取，位址 a 在第 `a % L` 行、標籤 `a / L`；命中時用快取行，未命中則逐出（髒行先寫回）再填入（write-allocate）。不變量 `Inv`：乾淨的有效行與記憶體一致。程式所見 `view`：命中取快取，否則取記憶體。`read_val`、`read_view`、`write_view`（寫入只改變該位址的所見值，且保持不變量）；
**`cache_transparent`**（任何讀寫序列在快取系統上讀到的值都與純記憶體相同：快取對程式不可見；多處理器一致性見 `Hardware.MSI`）。

## 雜湊（v0.85 已完成）

`Algo.Hashing`：鏈結法雜湊表（鍵 k 放在 `h k % m` 號桶，任意雜湊函數皆可）：`lookup_insert_same`、`lookup_insert_other`、`lookup_delete_same`、`lookup_delete_other`（滿足有限映射的定律）。
Bloom 過濾器（m 個位元，每個雜湊函數設一位）：**`bloom_no_false_negative`**（加入過的元素必回報存在；偽陽性可能發生，測試示範一例）。Count-min sketch（每列一個雜湊函數，估計取各列最小值）：**`cms_no_underestimate`**（估計值不小於真實次數）。

## LZ77 壓縮（v0.86 已完成）

`Info.LZ77`：文字編為記號：字面符號，或 `copy d l`（從已解碼文字往回 d 處重複 l 個符號，可與自身重疊，如 `a` 後接 `copy 1 5` 得 `aaaaa`）。編碼器在 W 個位置的視窗中找最長匹配（`ml` 以執行解碼器量測匹配），至少三個符號才用複製。`copy_ok`（長度不超過匹配長度的複製恰解出輸入的下一段）；
**`lz77_correct`**（對任何視窗與文字 `decode (encode W s) = s`：壓縮無損）。

## 排序網路與 0-1 原理（v0.87 已完成）

`Algo.SortNet`：比較器網路（每個比較器把較小值放在 i、較大值放在 j）。`apply_mono`（網路與任何單調函數可交換）；**`zero_one`**（0-1 原理，Knuth：能排序所有 0/1 輸入的網路能排序所有輸入）；`sorts01` 檢查 2ⁿ 個 0/1 輸入，**`sorts01_sound`**（檢查通過且比較器都在範圍內，則網路排序所有輸入）。測試以此驗證 8 線 Batcher 奇偶合併網路（19 個比較器），並找出少一個比較器時的失敗輸入。

## 快速乘法（v0.88 已完成）

`Algo.FastMul`：Karatsuba（1962）把 `x = x₁·b + x₀`、`y = y₁·b + y₀`，以三個半長乘積代替四個。`kara_step`（對任意基底 b 的恆等式）、**`kara_correct`**（遞迴演算法在任何基底選擇與 fuel 下都算出 `x · y`）。Strassen（1969）：**`strassen`**（2×2 矩陣以七個乘積算出乘積，於 `Int` 上證明）。測試：兩個 40 位數相乘，Karatsuba 用 343 次基本乘法，四乘積分治用 1054 次。

## Ackermann 函數不是原始遞迴（v0.89 已完成）

`Computability.Ackermann`：原始遞迴碼（零、後繼、投影、配對、合成、原始遞迴）與其求值器；以迭代定義的 Ackermann 函數 `A`（可計算）。`ack_gt`、`ack_lt_succ`、`ack_succ_le`、`ack_lt_ack`（對兩個參數遞增，對第一個更快）；`ack_comp`、`ack_add`（巢狀與加法只多用兩、四層）；**`majorize`**（每個原始遞迴函數 f 都有 k 使 `Σ f(x) < A k (Σ x)`）；**`ack_not_pr`**（沒有原始遞迴碼計算 `n ↦ A n n`）。

## CRDT：無衝突複製資料型別（v0.90 已完成）

`Distributed.CRDT`：狀態式 CRDT，以交換、結合、冪等的 join（半格）合併整個狀態。`merges_ge`、`merges_mem`、`merges_least`（合併結果是最小上界）；**`convergence`**（強最終一致性：合併過相同狀態集合的副本，不論順序與重複，狀態相同）；G-Counter（每副本一格、逐點取最大）：`inc_total`（遞增使值加一）、`total_mono`（合併不會降低值）；`prod` 給出 PN-Counter。測試：三個副本以不同順序 gossip 收斂，並示範「最後到達者勝」不是 join，順序會改變結果。

## 垃圾回收：標記-清除（v0.91 已完成）

`OS.GC`：堆積每格有配置位元、值與指標串列。標記以 BFS 輪次從根擴張到對指標封閉為止，清除則釋放未標記的已配置格（McCarthy 1960）。`mark_spec`（標記停止時，標記集合恰為從根可達的格子）；**`gc_keeps`**（可達格仍配置著，值與指標不變，程式察覺不到回收）；**`gc_frees`**（所有不可達格都被釋放，包括循環）；`gc_wf`（沒有懸空指標的堆積在回收後仍沒有）。測試示範參考計數無法回收垃圾循環。

## 二分搜尋（v0.92 已完成）

`Algo.BinSearch`：`lb a x f lo hi` 對已排序陣列每輪把區間 [lo, hi) 減半，回傳第一個 ≥ x 的位置（C++ 的 lower_bound）。**`lb_spec`**（只要 n < 2^f，答案之前的元素都 < x、之後都 ≥ x，也就是 ⌈log₂(n+1)⌉ 輪就夠）；**`search_iff`**（x 在陣列中 ⟺ 答案位置上的元素是 x）。測試：1000 個元素 10 輪找到，5 輪則給出錯誤的邊界。

## 兩階段鎖定（v0.93 已完成）

`Database.TwoPL`：排程是事件序列（交易 t 對項目 x 上鎖、解鎖、存取），鎖為互斥。`Legal`（存取時持有鎖；只有在沒有別人持有時才給鎖）、`TwoPhase`（第一次解鎖後不再上鎖，Eswaran 等 1976）。`edge_lock`（沿著衝突圖的邊，後者的某個鎖晚於前者所有的鎖：鎖點遞增）；**`acyclic`**（合法的兩階段排程，其衝突圖無環，因此依 `Database.Serial` 可衝突序列化）。測試：一個 2PL 排程與一個非 2PL 的合法排程（後者產生循環）。

## Boyer–Moore 多數投票（v0.94 已完成）

`Algo.Majority`：一次掃描、兩個數字的記憶體：候選者與計數器，相同元素加一、不同者互相抵銷，計數為零時換候選者（Boyer、Moore 1981）。`step_inv`、`run_inv`（任何前綴後，非候選者 x 滿足 `2·cnt x + k ≤ len`，候選者滿足 `2·cnt c ≤ len + k`）；**`majority_found`**（出現超過一半的元素就是最後的候選者；第二次掃描確認是否存在）。

## 快速傅立葉轉換（v0.95 已完成）

`Algo.FFT`：多項式以係數串列表示，`ev p x` 求值。Cooley–Tukey（1965）把係數分成偶、奇位置，`p(x) = E(x²) + x·O(x²)`，在 w² 的冪次上遞迴求值再合併，O(n log n)。運算取模 P（測試用質數 998244353）。`split`（偶奇分解）；**`fft_spec`**（若 `w^n ≡ 1 (mod P)`，fft 傳回所有 `p(w^i) mod P`，不需 w 為原根）；**`ev_mul`**（教科書乘法的值等於值的乘積，所以轉換把乘法變成逐點相乘）。測試：以轉換、逐點相乘、逆轉換做多項式乘法，與教科書乘法比對。

## DFA 最小化（v0.96 已完成）

`Automata.Minimize`：狀態為小於 n 的數，字母表為 alpha。`eqk k p q`：長度不超過 k 的字都分不開 p、q；某輪不再改變（`Stable`，以 `stableB` 檢查）後，把每個狀態換成第一個與它等價的狀態。`eqk_refl/symm/trans`（等價關係）；`distinguish`（不等價的狀態有字分開）；**`min_correct`**（合併後的自動機接受相同的字）；**`min_distinct`**（合併後任兩個不同狀態都可被某個字分開，所以不可能更小，Myhill–Nerode）。測試：把 6 狀態的「二進位數被 3 整除」DFA 化成 3 狀態。

## Floyd–Warshall 全點對最短路徑（v0.97 已完成）

`Algo.FloydWarshall`：每個有序點對都有權重 `w i j : Nat`（缺邊用大權重）。路徑以中間點串列表示，權重為 `pw i l j`。規格 `fw k i j`：中間點都小於 k 的最輕路徑，遞迴式 `fw (k+1) i j = min (fw k i j) (fw k i k + fw k k j)`。`fw_sound`（有路徑達到此值）；**`fw_optimal`**（沒有更輕的路徑：在 k 的第一次與最後一次出現處切開，中間的迴圈權重 ≥ 0）；`fwT` 以矩陣做 n 輪（O(n³) 個元素），**`fwT_spec`**、**`all_pairs`**（n 輪後每個元素就是任何路徑的最小權重）。測試與窮舉比對。

## 強制存取控制：Bell–LaPadula 與 Biba（v0.98 已完成）

`Security.BLP`：主體與物件帶有以 `le` 排序、有最小上界 `join` 的標籤，並記錄目前所持資訊的標籤（讀取時物件的併入主體，寫入時主體的併入物件）。規則：不往上讀、不往下寫（⋆ 性質）。**`flow_up`**（在規則下，任何允許的操作序列之後，每個東西只持有不高於自身標籤的資訊）。以 ≤ 與 max 為機密等級就是 **Bell–LaPadula**（1973，`blp_secure`）；以反向序與 min 為完整性等級就是 **Biba**（1977，`biba_secure`）。測試：拿掉 ⋆ 性質時，將軍把作戰計畫寫進公開備忘錄而外洩。

## 關聯代數與查詢改寫（v0.99 已完成）

`Database.RelAlg`：值組把屬性名對應到值，關聯是值組串列（以集合解讀，`Same`）。選擇、投影、聯集與自然合併（Codd 1970）。查詢最佳化器用的改寫規則：`sel_and`、`sel_comm`、`sel_union`（合取拆成串接、選擇可交換、分配到聯集）；**`sel_push`**（只讀左關聯屬性的選擇可先做再合併）；`proj_proj`（窄投影吸收寬投影）；**`join_comm`**（值組在綱要外為零且共同屬性都列出時，R ⋈ S 與 S ⋈ R 的值組相同）。測試：下推前後答案相同，中間結果由 60 筆降到 2 筆。

## Rabin–Karp 字串比對（v0.100 已完成）

`Algo.RabinKarp`：視窗讀成 B 進位數 `W t i k`，比對器保存它對 Q 的餘數並以常數時間滑動：`h' = ((h + Q - t i · B^m mod Q) · B + t (i+m+1)) mod Q`，只有雜湊等於樣式時才逐一比較符號（Karp、Rabin 1987）。`W_left`（去掉視窗第一個符號）；**`roll_ok`**（滾動後的雜湊就是下一個視窗的值模 Q）；**`rk_spec`**（比對器恰好回報樣式出現的位置；雜湊碰撞只花時間、不影響正確性）。測試：模數 2 時有 9 次雜湊命中，結果仍與大模數相同。

## LL(1) 剖析（v0.101 已完成）

`Parsing.LL1`：由文法以不動點迭代計算可空非終端、FIRST 與 FOLLOW 集合，建出預測剖析表（規則 A → α 放在 FIRST(α) 的每個終端下，α 可空時也放在 FOLLOW(A) 下；同格兩條不同規則即衝突，文法非 LL(1)）。剖析器以符號堆疊運作。`table_rules`（表中每一項都是文法規則）；**`ll_sound`**（不論表內容，剖析器接受即代表堆疊推導出輸入），因此 **`parse_sound`**（接受的字屬於語言）。完備性需要 LL(1) 性質，以測試檢查：運算式文法無衝突、正確接受與拒絕；左遞迴文法出現衝突。

## 編輯距離（v0.102 已完成）

`Algo.EditDistance`：編輯腳本以刪除、插入、替換（相同符號不計成本）把 a 變成 b，即歸納關係 `Edits a b k`；`ed a b` 是遞迴規格（Levenshtein 1965）。**`ed_sound`**（存在成本恰為 `ed a b` 的腳本）；**`ed_optimal`**（每個腳本成本至少 `ed a b`）；`table` 每個 a 的符號算一列（O(|a|·|b|)，Wagner–Fischer 1974），**`table_spec`**（答案等於 `ed a b`）。測試：kitten → sitting 為 3，兩個 300 符號字串只用表格。

## 暫存器配置（v0.103 已完成）

`Compiler.RegAlloc`：基本區塊（`x := y ⊕ z`、`x := n`）。活躍性由結尾所需變數往回算；一個變數被指派時另一個在其後活躍，兩者即互相干擾，配置 f 須讓互相干擾的變數用不同暫存器（Chaitin 1981）。**`alloc_correct`**（f 尊重干擾時，改名後的程式在暫存器上算出每個輸出變數的值）；`color` 以貪婪法取最小可用暫存器（入口活躍的輸入變數也互相分開），`check` 在有限變數集上判定條件，**`check_sound`**（檢查通過即保證正確）。測試：8 個變數用 4 個暫存器，結果相同；全放一個暫存器則檢查失敗。

## Raft：日誌匹配性質（v0.104 已完成）

`Distributed.Raft`：每台伺服器的日誌是各項的任期串列。兩種步驟（Ongaro、Ousterhout 2014）：領導者附加自己任期的項（每個索引與任期最多建立一次，歷史 H 記錄建立的前綴）；AppendEntries 從 L 到 F、`prevLogIndex = i`：若 i = 0 或兩者在 i-1 的任期相同（一致性檢查），F 保留前 i 項並接上 L 的第 i…j-1 項。`reach_inv`（每個日誌結束於某項的前綴都是建立過的前綴，且由長度與最後任期決定）；**`log_matching`**（兩個日誌在同一索引有相同任期，則到該索引為止完全相同）；`pre_app_slice`（成功的 AppendEntries 讓追隨者恰好得到領導者的前 j 項）。測試：新領導者以遞減 nextIndex 修復落後的追隨者。

## 線段樹（v0.105 已完成）

`Algo.SegTree`：線段樹在 2^k 個位置上，每個節點存放其區間的和。區間查詢 [l, r) 只下探部分重疊的節點；單點更新重建到一個葉子的路徑。`S_split`（相鄰區間的和相加）；**`query_spec`**（樹結構正確時，`query l r` 是索引在 [l, r) 內各項之和）；**`update_good`**（更新位置 p 為 v 後，樹對更新後的陣列仍然正確，之後的查詢看到新值）。測試：16 個位置的查詢與更新和直接加總相同。

## 草圖資料結構（v0.106 已完成）

`Algo.Sketch`：一族雜湊函數把項目對到格子。Bloom 過濾器（Bloom 1970）：位元陣列，加入時設定項目的各格，查詢時要求各格皆已設定；**`bloom_no_false_neg`**（加入過的項目必定回報存在，可能有偽陽性但沒有偽陰性）。Count–Min（Cormode、Muthukrishnan 2005）：每個雜湊函數一列計數器，估計值取各列最小值；**`cm_upper`**（估計值至少是真實次數）；**`cm_exact`**（某列中沒有其他項目與 x 碰撞時估計恰好正確）。測試：8 個成員全部回報存在，200 個非成員中有 39 個偽陽性；Count–Min 估計皆不低於真實次數。

## A* 搜尋（v0.107 已完成）

`Algo.AStar`：啟發函數 h 估計到目標的剩餘距離；每條邊 (u, v, c) 都有 h u ≤ c + h v 時稱為一致。一致啟發函數下的 A* 就是在縮減權重 c + h v − h u 上跑 Dijkstra（Hart、Nilsson、Raphael 1968）。`admissible`（一致且 h t = 0 的啟發函數不會高估到 t 的路徑長）；`to_red`/`of_red`（路徑一一對應，縮減權重 w' = w + h v − h s，相加後消去）；**`astar_optimal`**（執行結果通過縮減圖上的 `certify` 時，每個鍵值給出原圖中一條路徑，其權重是到該點所有路徑中最小的）；`astar_complete`。測試：5×5 有牆格子，曼哈頓距離，與 Dijkstra 全部一致；3 倍曼哈頓距離不一致。

## 循環冗餘檢查（v0.108 已完成）

`Coding.CRC`：位元由高位起送入 k 位元移位暫存器；生成多項式 x^k + g 以低次係數 g 表示（|g| = k）。移出的位元為 1 時，暫存器與 g 做 XOR（GF(2) 上的除法，Peterson、Brown 1961）。**`run_lin`**（暫存器映射對 XOR 是線性的）；`crc g m` 是 m·x^k 的餘式，**`crc_check`**（碼字 m ++ crc g m 的 syndrome 為零）；**`detect`**（碼字受錯誤 e 干擾後的 syndrome 等於 e 自己的，所以 e 被抓到若且唯若其 syndrome 非零）；**`single_bit`**（g 的常數項為 1 時，所有單一位元錯誤都會被抓到）。測試：CRC-8 抓到全部 32 個單位元錯誤，等於生成多項式的錯誤則無法察覺。

## 向量時鐘（v0.109 已完成）

`Distributed.VectorClock`：沿用 `Distributed.Lamport` 的執行、事件與 happens-before。每個行程保存一個向量，每個行程一格（Fidge 1988、Mattern 1989）：行程 p 的事件先與收到訊息所帶的向量逐項取最大值，再把第 p 格加一；送出時附上新向量。`invC`/`invM`（行程的向量是其最新事件的向量或零，訊息的向量是其送出事件的向量或零）；**`vc_order`**（i 先於 j 則 V i ≤ V j，且在 j 的行程那格嚴格小於）；**`vc_complete`**（只看一格就能判定：i 的行程 p 上 V i p ≤ V j p 推得 i = j 或 i 先於 j）；**`strong_clock`**（i ≠ j 時，i 先於 j 恰好等價於 V i ≤ V j；Lamport 純量時鐘只有單一方向）。測試：三個行程的執行中有 11 對並行事件。

## Miller–Rabin 質數測試（v0.110 已完成）

`Algo.MillerRabin`：奇數 n 寫成 n − 1 = d·2^s；除非 a^d ≡ 1 或某個 r < s 有 a^(d·2^r) ≡ −1 (mod n)，否則底數 a 證明 n 是合數（Miller 1976、Rabin 1980）。**`sqrt_one`**（模質數時 1 的平方根只有 ±1）；`seqX_spec`（反覆平方得到 a^(d·2^r) mod n）；**`mr_prime`**（質數對任何不被它整除的底數都通過測試，不會誤判為合數）；`twos_spec`（`twos` 正確分出 2 的次方）。測試：2..1999 與試除法一致；Carmichael 數 561、1105 騙過 Fermat 測試，但 Miller–Rabin 找到見證。

## 共同子運算式消除（v0.111 已完成）

`Compiler.CSE`：基本區塊含 `x := y ⊕ z`、`x := n` 與複製 `x := y`。可用運算式表的項目 (op, y, z, w) 表示變數 w 存有 y ⊕ z；運算式已可用的指令改成複製，指派 x 則刪除所有提到 x 的項目（Cocke 1970，區域值編號）。`Valid T s`（表中每個項目在狀態 s 中成立）；`kill_valid`、`rw1_ok`（更新後的表仍然成立）；**`cse_correct`**（從表成立的狀態出發，最佳化後的區塊算出與原區塊相同的最終狀態）；**`cse_sound`**（從空表開始，`exec s (cse p) = exec s p`）。測試：運算由 6 個減為 3 個，最終狀態相同。

## 虛擬記憶體（v0.112 已完成）

`OS.VM`：每頁 P 個字組；虛擬位址 va 位於頁 va / P、位移 va % P，對到 frame·P + 位移。兩層分頁表：目錄以 vpn / E 索引，表以 vpn % E 索引；**`set2_spec`**（更新一個項目只改變該頁的查詢結果；`split_eq`：兩個索引決定頁號）。**`isolation`**（分頁表使用互斥 frame 的行程不會共用實體位址；`phys_inj`：由實體位址可取回 frame 與位移）。TLB 快取 (頁, frame)；**`tlb_correct`**（TLB 與分頁表一致時，經 TLB 翻譯結果等於查分頁表，補填後仍一致）；**`remap_ok`**（改變映射並使該頁的 TLB 項目失效，TLB 仍一致）。測試：缺少失效時 TLB 給出過期的翻譯。

## 號誌：有界緩衝區（v0.113 已完成）

`OS.Semaphore`：生產者與消費者共用 N 格緩衝區，以三個號誌保護（Dijkstra 1965）：empty（空格，初值 N）、full（已填格，初值 0）、mutex（初值 1）。生產者 P(empty) P(mutex) put V(mutex) V(full)；消費者 P(full) P(mutex) take V(mutex) V(empty)。兩者任意交錯皆為一步。`inv_step`（四條計數不變式在每個可達狀態成立）；**`safe`**（緩衝區不超過 N 項、take 時緩衝區不為空、兩個臨界區不重疊、`out ++ buf` 恰為 0, 1, …, next−1：不遺失、不重複、不錯序）；**`no_deadlock`**（N ≥ 1 時總有行程可以前進）。測試：N = 3 跑 2000 步，緩衝區最大 3，從未卡住。

## 快照隔離（v0.114 已完成）

`Database.MVCC`：儲存區保留每個已提交版本 (項目, 值, 提交時間)。在時間 s 開始的交易讀取 s 以前提交的最新版本（快照），寫入先暫存；只有在它寫的項目都沒有 s 之後提交的版本時，才能在 c > s 提交（先提交者勝，Berenson 等 1995）。**`snapshot_stable`**（c > s 的提交不改變時間 s 的讀取結果，讀取可重複）；`History`（依規則逐一提交、提交時間遞增）；**`no_lost_update`**（時間上重疊的兩個已提交交易寫入的項目互不相交）。快照隔離不等於可序列化：測試展示 write skew。

## KMP 的證明（v0.115 已完成）

`Algo.KMP`：`Suf T k n` 表示 p 的前 k 個符號結束在文字 T 的位置 n；取 T = nth p 時就是邊界（p 的前綴同時是較長前綴的後綴）。`FailOK f B`（1 ≤ q ≤ B 時 f q 是 p[0..q) 的最長真邊界）；**`loop_spec`**（沿失敗連結走到符號相符或 j = 0，找到最長的可延伸候選；`suf_border`：結束在同一處的兩個前綴互為邊界，`suf_trans`）；`step_max`（每一步掃描後狀態等於結束在目前位置的 p 的最長前綴）；**`fail_ok`**（以同一個迴圈在樣式本身上算出的失敗表滿足 `FailOK`）；**`kmp_spec`**（`kmp p t` 恰好列出 p 出現的位置）。攤銷線性時間未證明。測試：{0,1} 上 30 個樣式、1023 個文字與天真比對完全一致。

## Dijkstra 的不變式證明（v0.116 已完成）

`Algo.DijkstraInv`：狀態是暫定距離 D v（none = ∞）與已定標記 S v；每輪定下最小有限距離的未定點並鬆弛其出邊。不變式 `Inv`（Dijkstra 1959 的教科書證明）：有限的 D v 都是某條路徑的權重；已定點的距離是到它所有路徑的最小權重；已定點 u 的每條出邊 (u, x, c) 都已鬆弛（D x ≤ D u + c）。**`frontier`**（到未定點的路徑經過某個未定點 y，D y 不超過該路徑權重：路徑上第一個未定點）；`round_inv`（定下最小者保持不變式；權重為 Nat 即非負，負邊會在此處失效）；`loop_done`（每輪多定一個點，n + 1 輪後無可挑選）；**`dijkstra_correct`**（每個回報的距離都是最小路徑權重，每個可達點都有距離；`Algo.Dijkstra` 則是每次執行再檢查）。測試：CLRS 範例與 20 個生成圖與 Bellman–Ford 一致。

## Kruskal 的最佳性（v0.117 已完成）

`Algo.KruskalOpt`：`ConnW T W x y` 表示 x、y 以 T 中權重不超過 W 的邊相連。`sortW_asc`（插入排序依權重排好邊）；**`kruskal_cycle`**（循環性質：每條輸入邊的兩端在 Kruskal 森林中以不比它重的邊相連；一條邊被拒絕時，已選的邊都排在它前面）；**`kruskal_bottleneck`**（對每個門檻 W，輸入圖以權重 ≤ W 的邊連通的點，森林也以權重 ≤ W 的邊連通；所以任兩點間森林路徑上最重的邊，與輸入圖中任何路徑一樣輕）。總權重最小需要交換論證，未證明，測試與暴力法比較。測試：10 個隨機圖、每個門檻、每對點，森林與原圖的連通性完全一致。

## 感知器收斂定理（v0.118 已完成）

`ML.Perceptron`：樣本是整數向量 x 與標籤 y = ±1；權重 w 從零開始，誤判（y·(w·x) ≤ 0）時更新 w := w + y·x（Rosenblatt 1958）。**`cauchy_schwarz`**（(a·b)² ≤ (a·a)(b·b)，經 Lagrange 恆等式 `sqsum_eq`：差是平方和）；`upd_inv`（若 u 以邊界 γ > 0 分開樣本且 x·x ≤ R²，k 次更新後 u·w ≥ kγ、w·w ≤ kR²）；**`convergence`**（Novikoff 1962：k·γ² ≤ R²·(u·u)，不論誤判順序）；**`train_separates`**（遍數超過 R²(u·u)/γ² 時，訓練結果正確分類每個樣本）。測試：49 點、上界 399，實際 20 次更新即全部分對。

## Go-Back-N（v0.119 已完成）

`Network.GoBackN`：傳送端最多有 W 個未確認的訊框在途中，訊框與確認都帶 mod M 的序號；兩條通道皆 FIFO 且可能遺失任一訊框。逾時時傳送端退回 base 重送；接收端只收它期待序號的訊框，並累積確認。證明中通道存放絕對索引（ghost），協定只讀線上內容（i % M 與 msg i、r % M）。`mod_inj`/`near_eq`（相差小於 M 且同餘者相等）；歸納不變式 `Inv`（在途訊框索引在 [r − W, base + W)，前面的訊框都比後面的小於 W；確認有序且落在 [base, r]；base ≤ r ≤ base + W）；**`accept_iff`**（W < M 時接收端的檢查 i % M = r % M 恰好等價於 i = r：舊的重送永遠不會被誤收）；**`ack_decode`**（傳送端由餘數還原絕對確認號）；**`gbn_safe`**（輸出永遠是 msg 0, …, msg (r−1)）。測試：M = 8、W = 7 的 20 個隨機排程都正確；M = W = 4 時確認全遺失再退回，會把 msg 0 誤收兩次。

## Kleene 定理的另一方向（v0.120 已完成）

`Automata.Kleene`：`Automata.Regex` 已把正規表示式轉成 DFA（導數），這裡是另一方向（McNaughton–Yamada 1960）。自動機狀態為 0, …, n−1，轉移函數 step，字母表 alpha。`R k i j` 描述從 i 到 j、中間狀態都 < k 的字：`R 0 i j` 是空字或單一字母；`R (k+1) i j = R k i j | R k i k (R k k k)* R k k j`。`Ok k i w j` 以路徑陳述同一件事。`ok_append`（路徑在 < k 的狀態接起來）、`split`（經過 k 的路徑在第一次到 k 處切開）、`star_ok`（星號迴圈是路徑）；**`R_spec`**（Matches (R k i j) w ↔ Ok k i w j）；**`toRegex_spec`**（step 保持狀態 < n 時，`toRegex` 恰好匹配自動機接受的、字母都在 alpha 中的字）。測試：二進位 3 的倍數（大小 250 的正規表示式）與「偶數個 a 且以 b 結尾」（大小 842），在長度 ≤ 6 的所有字上與 DFA 一致。

## 最大流最小割（v0.121 已完成）

`Algo.MinCut`：建立在 `Algo.MaxFlow`（流、割、弱對偶）上。剩餘弧沿有餘量的邊向前（x < cap）或沿有流量的邊向後（0 < x）；`RR E s v` 表示有從 s 到 v 的增廣路徑。**`closed_cut`**（對剩餘弧封閉的割，離開的邊都飽和、進入的邊都為零，所以流量等於割容量）；**`max_flow_min_cut`**（Ford–Fulkerson 1956：沒有到 t 的增廣路徑時，從 s 可達的點構成容量等於流量的割，所以同一網路上沒有更大的可行流，且此割最小）。測試：30 個隨機網路經 Edmonds–Karp 後，剩餘可達集合封閉、t 在外、流量等於容量。

## 線性規劃對偶（v0.122 已完成）

`Optimization.LP`：原問題 max c·x，A x ≤ b，x ≥ 0；對偶問題 min b·y，Aᵀ y ≥ c，y ≥ 0（整數向量，A 為列的串列）。`dot_mulV`（y·(A x) = (Aᵀ y)·x）；**`weak_duality`**（可行的 x、y 滿足 c·x ≤ b·y）；**`optimal_cert`**（c·x = b·y 時兩者皆最佳）；**`slackness`**（c·x = b·y 恰好等價於互補鬆弛：yᵢ > 0 ⇒ (A x)ᵢ = bᵢ，xⱼ > 0 ⇒ (Aᵀ y)ⱼ = cⱼ）。強對偶需要 Farkas 引理，未證明；測試以暴力法檢查。測試：生產問題原/對偶最佳值皆為 36，所有可行對都滿足弱對偶。

## Chandy–Lamport 快照（v0.123 已完成）

`Distributed.Snapshot`：程序 0, …, n−1 持有權杖並經由 FIFO 通道 q → p（每個有序對，包括自己到自己）傳遞。程序記錄自己的餘額後，在每條出通道送出標記；在 q → p 上收到標記時，若尚未記錄則先記錄（q → p 記為空），否則該通道的記錄狀態是 p 記錄後到標記前抵達的權杖。不變式 `I1`–`I4`（未記錄的程序沒送過標記；關閉的通道其收發雙方皆已記錄；已記錄發送者的通道已關閉或仍帶著標記）；守恆量 `total`（每個程序計記錄的餘額或目前餘額，每條通道計記錄的權杖加上開啟時標記之前的權杖）恆等於初始權杖數（`total_reach`）；**`snapshot_conserves`**（Chandy–Lamport 1985：所有程序都記錄、所有通道都關閉後，記錄的餘額與通道狀態恰好加總為系統中的權杖數：快照是一致的全域狀態，而沒有任何程序停下來）。測試：4 個程序隨機傳權杖，20 次執行快照都完整且總和為 100。

## 管線處理器（v0.124 已完成）

`Hardware.Pipeline`：指令 add/sub（暫存器）、li、bz a t（暫存器 a 為零時跳到 t）。ISA 每步執行一條指令；管線三級同時運作：擷取（閂鎖 F：擷取的位址）、解碼/執行（讀運算元，結果放入閂鎖 D，決定分支）、寫回（把 D 寫入暫存器）。資料危障：解碼讀到前一條指令還沒寫回的暫存器，以 D 的**轉送**解決（`fwd_wb`）；控制危障：分支成立時已擷取的指令錯誤，予以作廢並從目標重新擷取。證明用 Burch 與 Dill（1994）的方法：`flush` 完成在途指令，**`commute`**（一個管線週期後 flush，等於 flush 後零或一步 ISA）；所以 **`pipeline_correct`**（任意週期後 flush 都得到從起點可達的 ISA 狀態）與 **`pipeline_final`**（管線清空且停機時暫存器即 ISA 的暫存器）。測試：倒數迴圈 ISA 24 條指令、管線 30 週期，結果皆為 10；去掉轉送會算成 15。

## λ 演算的 Church–Rosser（v0.125 已完成）

`Computability.ChurchRosser`：在 `Computability.Lambda` 的 de Bruijn 項（`lift`、`inst`）上。代換引理 `lift_lift`、`lift_inst_hi`、`lift_inst_lo`、`inst_lift` 與 `inst_inst`（對代換再代換）；平行歸約 `Par`（Tait、Martin-Löf）及其對 lift、inst 的封閉性（`par_lift`、`par_inst`）；完全展開 `cd` 與 **`takahashi`**（Par t u → Par u (cd t)，所以 Par 有菱形性質）；任意位置的一步 β 歸約 `Beta` 介於 Par 與其閉包之間，所以 **`church_rosser`**（同一項的兩條歸約序列總能會合）與 **`nf_unique`**（一個項至多有一個正規形）。測試：ADD、MUL、POW、PRED、ISZERO 以正規序、最內序與反覆完全展開得到相同正規形。

## 歐拉定理（v0.126 已完成）

`Algo.Euler`：`units n` 列出與 n 互質的剩餘 x < n，`phi n` 為其個數（歐拉函數）。`cancel`（與 n 互質的因數可在模 n 下消去）；`coprime_mulmod`（a、x 都是單位時 a·x mod n 也是）；`perm_of_sub`（無重複的串列包含於另一個等長無重複串列時，是它的排列）；所以乘以單位 a 會排列所有單位（`mulMap_perm`），比較兩邊乘積得 **`euler`**（gcd a n = 1 時 a^φ(n) ≡ 1 (mod n)，Euler 1763）。費馬小定理（`Algo.Fermat`）是 n 為質數、φ(n) = n − 1 的特例。測試：2 ≤ n ≤ 60 的每個單位都成立；非單位 2 在模 12 下不成立。

## Hoare 全正確性的完備性（v0.127 已完成）

`Compiler.TotalComplete`：`Compiler.HoareTotal` 已證全正確性規則的健全性，這裡證明完備性（相對於任意斷言，如同 `Compiler.Hoare`）。`twp c Q`（全最弱前置條件：c 會終止於滿足 Q 的狀態）；`Count b c s n`（從 s 起迴圈主體恰好再執行 n 次；由 Exec 的確定性唯一，`count_det`；迴圈終止時存在，`count_of_exec`）；while 規則的變量就是這個次數 `V s`（以古典選擇定義）；**`twp_der`**（[twp c Q] c [Q] 可推導，對 c 歸納）；**`total_complete`**（每個有效的全正確性三元組都可推導），所以 `tder_iff_tvalid`（可推導與有效等價）。測試：以直譯器計算減法版歐幾里得迴圈的迭代次數，每次迭代恰好減一。

## 中國剩餘定理（v0.128 已完成）

`Algo.CRT`：模數 m、n ≥ 1 互質時，每一對剩餘 (a mod m, b mod n) 恰好對應一個 x < m·n。`lin_inj`（t ↦ (a + m·t) mod n 在 t < n 上是單射）；因此它的 n 個值就是所有小於 n 的剩餘（用 `Algo.Euler` 的 `perm_of_sub`），得到 `exists_t`；`crt a b m n` = a mod m + m·t 滿足 **`crt_mod_m`**、**`crt_mod_n`**、`crt_lt`；**`crt_unique`**（兩個小於 m·n 的數模 m、模 n 都同餘就相等），所以 **`crt_iff`**；`crt_add`、`crt_mul`（對應保持加法與乘法，ℤ/mn ≅ ℤ/m × ℤ/n）。測試：多組模數的雙射、非互質的反例、以 CRT 做 RSA 解密與直接解密一致。

## 環上的領袖選舉（v0.129 已完成）

`Distributed.LCR`：處理程序 0 … n−1 在單向環上，各有互不相同的識別碼。第 1 輪每個處理程序送出自己的識別碼；之後只轉送比自己大的識別碼，否則丟棄；收到自己識別碼的處理程序當選。`walk_eq`（走 t 步的位置是 (j + t) mod n）；**`msg_iff`**（r 輪後處理程序 i 持有 v，恰好當 v 是往回 r 步處的識別碼，且它勝過途經的每個處理程序）；**`elected_iff`**（i 當選恰好當它的識別碼最大，且在第 n 輪）；**`leader_unique`**、**`leader_exists`**（恰好一位領袖）。測試：訊息數最壞 n(n+1)/2、最好 2n − 1；30 個隨機環都在第 n 輪選出最大者。

## Huffman 編碼的最佳性（v0.130 已完成）

`Algo.HuffmanOpt`：編碼樹的成本是 Σ wᵢ·dᵢ（權重乘深度）。證明在 (權重, 深度) 串列上進行，以 Kraft 等式 Σ 2^(D − dᵢ) = 2^D 代替滿二元樹：`two_deepest`（至少兩個項目時，至少兩個在最大深度：縮放到最大深度的 Kraft 和是偶數）；`swap_down`（把最輕的權重換到最深處不增加成本，交換論證）；`reduce`（兩個最輕的權重 a ≤ b 可放在最大深度 M，合併成 (a + b, M − 1) 保持 Kraft 等式，成本恰好少 a + b）；**`lower`**（歸納：Huffman 成本 H 不超過任何滿足 Kraft 等式的串列的成本）。對樹：`icost`（內部節點權重和）就是成本（`cost_ents`），每棵樹滿足 Kraft 等式（`kraft_ents`），`huff` 建出成本恰為 H 的樹（`build_spec`），所以 **`huffman_optimal`**：葉權重相同的樹沒有更便宜的（Huffman 1952）。測試：CLRS 範例成本 224，40 組隨機權重與窮舉最佳值相同。

## 分離邏輯與框架規則（v0.131 已完成）

`Verify.SepLogic`：有堆積的語言（變數、部分映射的堆積、賦值、載入 x := [a]、儲存 [a] := b、配置、釋放、循序、條件、while），存取未配置的格子會出錯（err）。**`frame_prop`**（框架性質，Yang–O'Hearn：從 h₀ 不出錯時，從較大的 h₀ ⊎ h₁ 的每次執行都是從 h₀ 的執行，h₁ 原封不動）；`safety_mono`（安全性單調）；三元組是避免錯誤的部分正確性，P ∗ Q 把堆積分成不相交的兩部分；**`frame_rule`**（{P} c {Q} 推出 {P ∗ R} c {Q ∗ R}，只要 c 不賦值 R 讀的變數；O'Hearn、Reynolds、Yang 2001）；儲存、釋放、配置的小公理（`store_rule`、`free_rule`、`alloc_rule`）、`seq_rule`、`conseq`，以及 `store_framed`。測試：原地反轉串列，在加上框架的堆積上框架不變；缺格子或重複釋放會出錯。

## Shamir 秘密分享與 Lagrange 插值（v0.132 已完成）

`Crypto.Shamir`：多項式是整數係數串列（低次在前），在質數 q 下讀取。`prime_mul`（整數上的歐幾里得引理）；`inv_spec`（不被 q 整除的數有模 q 反元素，由擴展歐幾里得算法求得）；`quot_spec`（綜合除法 p(x) = (x − r)·s(x) + p(r)）；**`roots`**（至多 k 個係數、在 k 個模 q 相異的點為零的多項式處處模 q 為零）；`interp`（Lagrange 插值：通過各點 `interp_at`，至多 k 個係數）；**`interp_agree`**（通過這些點的多項式處處與它模 q 相同）；Shamir（1979）：秘密 s 藏在 f(0)，第 i 份是 (xᵢ, f(xᵢ))。**`shamir_reconstruct`**（任 k 份可還原 s）；**`shamir_secrecy`**（k − 1 份與每個候選秘密都相容，且各由唯一的模 q 多項式對應）。測試：模 257，5 份中任 3 份都還原出 123；2 份與全部 257 個候選秘密相容。

## Schnorr 識別協定（v0.133 已完成）

`Crypto.Schnorr`：質數 p、質數 q、模 p 下階為 q 的 g。證明者知道 x，公鑰 y = g^x mod p；先承諾 t = g^r，驗證者送挑戰 c < q，證明者回 s = r + c·x，驗證者檢查 g^s ≡ t·y^c (mod p)（Schnorr 1989）。`pow_red`、`order`、`pow_inj`（g 的指數在模 q 下運算）；**`completeness`**（誠實證明者必被接受）；**`special_soundness`**（同一承諾對兩個不同挑戰的兩個接受回應可取回 x，`extract`）；**`hvzk`**（誠實驗證者零知識：模擬器先選 s 再令 t = g^s·y^(q−c)，不需知道 x 就產生被接受的紀錄 `sim_accepts`；對每個挑戰，所有 r < q 的真實紀錄是所有 s < q 模擬紀錄的排列，兩個分布相同）。測試：p = 467、q = 233、g = 4，完整性、萃取、模擬紀錄與真實紀錄多重集相同。

## LR 剖析（v0.134 已完成）

`Parsing.LR`：移入—歸約剖析器的堆疊放 (狀態, 符號) 對，每格另帶（幽靈）它推導出的那段輸入。依動作表（shift / reduce A → α / accept）與 goto 表：移入下一個終端符號，或彈出右手邊 α（檢查彈出的符號正是 α）再推入 A 與 goto 狀態，直到接受。`popK_spec`（彈出保持各段順序）；**`lr_sound`**（不論表格為何，只要每個 reduce 項是文法規則，堆疊每格都推導出它那段、各段連起來就是已讀的輸入，所以接受的字串屬於語言，**`slr_sound`**）。SLR(1) 建構（Knuth 1965、DeRemer 1971）：LR(0) 項目 A → α•β、`closure` 與 `gotoI`、以搜尋建出項目集正規族，終端符號上 shift、FOLLOW(A)（取自 `Parsing.LL1`）上 reduce A → α、含擴增項目 S' → S• 的狀態在輸入結束時 accept。完備性要看文法是否為 SLR(1)；測試：左遞迴的運算式文法（不是 LL(1)）12 個狀態、無衝突，長度 ≤ 5 的全部 3906 個字串與遞迴下降辨識器結果相同；歧義文法 E → E + E | i 有移入—歸約衝突。

## Reed–Solomon 碼與 Singleton 界（v0.135 已完成）

`Coding.ReedSolomon`。**Singleton 界**（Singleton 1964）：長度 n、數字 0…q−1、任兩字距離 ≥ d ≥ 1 的碼，兩個碼字不能有相同的前 n−d+1 位，所以把前綴當成小於 q^(n−d+1) 的數是單射，**`singleton`**：碼字至多 q^(n−d+1) 個。**Reed–Solomon 碼**（Reed & Solomon 1960）：模質數 q，至多 k 個係數的訊息是多項式，碼字是它在 n 個模 q 兩兩相異的點上的值（`enc`）。`rootsL`（係數至多 |L| 個、在 L 上都為 0 的多項式處處為 0，用 `Crypto.Shamir` 的綜合除法）；**`rs_distance`**（不同訊息的碼字至少有 n−k+1 處不同，達到 Singleton 界，是 MDS 碼）；`hd_triangle`（模 q 的 Hamming 距離滿足三角不等式）；**`rs_unique_decoding`**（2t + k ≤ n 時，與兩個碼字都差不超過 t 的收到字來自同一訊息，可更正 t 個錯）；**`rs_erasures`**（任 k 個正確符號以 Lagrange 插值還原訊息）。測試：Z/5 上 n=4、k=2 的 25 個碼字最小距離 3、恰達 Singleton 界；Z/7 上 n=6、k=2 隨機 60 次兩錯更正成功；Z/13 上的抹除還原與距離。

## Strassen 矩陣乘法（v0.136 已完成）

`Algo.Strassen`：矩陣是函數 `Nat → Nat → Int`，`mm n A B` 是 n × n 左上角的教科書乘積。Strassen（1969）把 2h × 2h 矩陣切成 h × h 區塊，用七個區塊乘積 M₁…M₇ 代替八個，再以 C₁₁ = M₁+M₄−M₅+M₇、C₁₂ = M₃+M₅、C₂₁ = M₂+M₄、C₂₂ = M₁−M₂+M₃+M₆ 組回。`sum_split`（2h 項的和是前後兩半的和）；**`step_correct`**（區塊乘法若是 h × h 的教科書乘積，一步 Strassen 就是 2h × 2h 的教科書乘積；恆等式只用到加法交換，乘積本身從未交換順序，所以對區塊也成立）；**`strassen_correct`**（遞迴到 1 × 1，Strassen 演算法算出 2^k × 2^k 矩陣的乘積）；`mults_eq`（純量乘法 7^k 次，教科書方法 8^k 次，即 O(n^log₂7) ≈ O(n^2.81)）。測試：4×4、8×8、16×16 隨機矩陣與教科書乘積相同。

## Floyd 環偵測（v0.137 已完成）

`Algo.CycleDetect`：有限集合上函數的序列 x₀, f x₀, f (f x₀), …（`it f n x₀`）必然重複。Floyd 演算法用兩個指標、常數記憶體找出重複：(1) 烏龜走一步、兔子走兩步直到相遇，得第一個 i ≥ 1 使 xᵢ = x₂ᵢ；(2) 烏龜回到 x₀，兩者各走一步直到相遇，得第一個 μ 使 x_μ = x_{μ+i}（環的起點）；(3) 兔子繞環一圈，得第一個 λ ≥ 1 使 x_{μ+λ} = x_μ（環長）。`srch_spec`、`srch_some`（線性搜尋回傳第一個通過測試的位置）；`loop1_eq` 等（指標迴圈算的是同樣的搜尋）；**`floyd_correct`**（只要序列有重複 x_a = x_{a+p}、p ≥ 1，Floyd 演算法回傳 (μ, λ)，滿足 x_{μ+λ} = x_μ、λ ≥ 1，且任何重複 xᵢ = xⱼ（i < j）都有 μ ≤ i 與 λ ∣ j − i：μ 與 λ 就是尾長與週期）。測試：200 個序列與暴力法相同；以 Pollard rho 分解 8051、10403、455459。

## Gray 碼（v0.138 已完成）

`Coding.Gray`：`gray (k+1)` 是 0·gray k 接著 1·(gray k 反轉)（Gray 1953）；`rgray k` 是反轉的串列，以鏡像規則同時建出，證明中不需串列反轉。**`gray_adj`**（相鄰碼字恰差一位，Hamming 距離 1）、**`gray_cyclic`**（最後一個與第一個也差一位，k ≥ 1，所以是超立方體上的 Hamilton 迴路）；**`gray_perm`**（2^k 個碼字是長度 k 的相異字，且每個長度 k 的字都出現：恰好列出 {0,1}^k 一次）。測試：k ≤ 10 與公式 n xor (n >> 1) 相同。

## 簡化有序 BDD（v0.139 已完成）

`Logic.BDD`：BDD 是葉 true/false 或測試變數 x 的節點，lo（x = false）與 hi（x = true）兩支（Bryant 1986）。沿每條路徑變數遞增為**有序**，沒有兩支相同的節點為**簡化**。`agree`（變數都 ≥ k 的圖只讀這些變數）；**`canon`**（正規性：真值表相同的兩個簡化有序 BDD 相等；簡化的節點 x 真的依賴 x，`dep`，而變數較大的圖不依賴）；`mk`（簡化規則）與 **`app_eval`**、`app_ord`、`app_red`（Bryant 的 apply 逐點計算 op，並保持簡化與有序）；`ofForm` 把命題公式（`Logic.Prop`）轉成意義相同的簡化有序 BDD（`ofForm_eval`），由正規性得 **`valid_iff`**（公式是恆真式恰當其 BDD 是葉 true）與 **`equiv_iff`**（兩公式等價恰當其 BDD 相等）。測試：Peirce 定律、De Morgan、分配律，以及變數順序對大小的影響。

## 尚未做的主題（截至 v0.30）

以下主題有價值，但證明量大或已由其他函式庫涵蓋，暫不實作：
- 演算法：DFS 與強連通分量、Kruskal 總權重最小（交換論證；v0.117 已證循環性質與最小瓶頸）、Prim。（KMP 已於 v0.115、Dijkstra 不變式已於 v0.116、Huffman 的最佳性已於 v0.130 完成。）
- 邏輯：一階 resolution 的完備性（Herbrand 定理、提升引理）、Skolem 化；HOL 本身；STLC 小步語意的強正規化（v0.39 已證環境語意的正規化）、System F 的正規化與保持性。
- 可計算性：（λ 演算的 Church–Rosser 已於 v0.125 完成）；μ-遞迴 ＝ 圖靈機（Ct `MuEqTuring`）；s-m-n 與遞迴定理對圖靈機的構造（v0.21 以公理化系統代替）。
- 驗證：Kripke 結構上的 LTL 模型檢查（Büchi 自動機）。（Hoare 全正確性的完備性已於 v0.127 完成。）
- 數論：（一般的歐拉定理已於 v0.126 完成）。
- ZFC：冪集、分離、正則、替換、選擇在 HF 中以句子形式成立。

## 慣例
- 模組在 `src/Leecs/`，命名空間 `Leecs.X`；`src/Leecs.lee` 匯入全部。
- 測試在 `tests/`（`lee test`），範例在 `examples/`。
- 鍵值先用 `Nat`（讓 `omega` 可用）；泛型版本在需要時再加。
