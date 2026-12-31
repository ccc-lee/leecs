# leecs

用 [Lee](https://github.com/ccc-lee/lee) 寫的計算機科學函式庫：資料結構、演算法與計算理論，正確性由 Lee 的核心檢查證明。
English: [README.md](README.md)。

```sh
lee check        # 檢查所有模組（src/Leecs.lee）
lee test         # 執行 tests/
```

| 模組 | 內容 | 已證明 |
|---|---|---|
| `Leecs.Stack` | 以 list 實作的堆疊 | 後進先出（LIFO）性質 |
| `Leecs.Queue` | 雙 list（Okasaki）佇列 | 對模型 `front ++ back.reverse` 的先進先出性質 |
| `Leecs.BST` | `Nat` 鍵的二元搜尋樹 | insert／lookup／erase 正確、保持不變式、中序走訪已排序 |
| `Leecs.Automata.DFA` | 確定有限自動機 | 補集／交集／聯集／差集構造；偶數個 1、可被 3 整除兩台機器的正確性 |
| `Leecs.Automata.NFA` | 非確定有限自動機 | 模擬器 ↔ 路徑語意；子集構造接受相同語言；DFA 都是 NFA |
| `Leecs.Automata.Regex` | 正規表示式、Brzozowski 導數 | 比對器 ↔ 歸納定義的語意；每個正規表示式都有 DFA |
| `Leecs.Automata.PDA` | 堆疊自動機、CFG → PDA | 文法的 PDA 清空堆疊 ↔ 文法推導出該字；模擬器可靠 |
| `Leecs.Automata.Pumping` | 鴿籠原理、抽取引理 | DFA 的抽取引理；aⁿbⁿ 不是正規語言 |
| `Leecs.Turing.Machine` | 圖靈機、二進位加一 | 加一機正確 |
| `Leecs.Turing.Universal` | Gödel 編號、通用程式 | 編碼／解碼往返；`U ⌜M⌝ w` = `M w` |
| `Leecs.Computability.Halting` | Cantor、停機問題、Church 定理 | 對角化論證；TM 停機可半判定 |
| `Leecs.Computability.Lambda` | 無型別 λ 演算、Church 數 | 數是正規形；Gödel 編號往返；`SUCC` λ-可定義；Ω 發散 |
| `Leecs.Computability.Mu` | μ-遞迴函數 | `add`、`mul`、`pred` 正確 |
| `Leecs.Complexity.SAT` | CNF、分裂式 SAT 求解器 | 求解器可靠且完備 |
| `Leecs.Complexity.NP` | 驗證器、P、NP、coNP | P ⊆ NP、P ⊆ coNP、SAT ∈ NP；P vs NP 只陳述 |
| `Leecs.Complexity.Graph` | 獨立集、頂點覆蓋、團、Karp 的 3-SAT → IS | IS ↔ VC、團 ↔ 補圖的獨立集 |
| `Leecs.Logic.Prop` | 命題邏輯、Hilbert 系統、自然演繹 | 真值表判定有效性；Hilbert 與 ND 可靠；演繹定理；Hilbert → ND |
| `Leecs.Logic.LK` | Gentzen 相繼式演算、證明搜尋 | LK 可靠且完備；cut 可消去 |
| `Leecs.Logic.Resolution` | 子句形式、resolution、反證證明器 | resolution 可靠且反證完備；有效 ⟺ 可反駁；證明器可靠 |
| `Leecs.Logic.FOL` | 一階邏輯、結構、自然演繹 | 代換引理；一階自然演繹在每個結構中可靠 |
| `Leecs.Logic.Unify` | Robinson 合一 | 回傳的代換是合一子 |
| `Leecs.Logic.STLC` | 簡單型別 λ 演算 | progress、preservation、型別安全；Curry–Howard |
| `Leecs.SetTheory.HF` | Russell、Cantor；以 Ackermann 編碼的遺傳有限集合 | 外延、配對、聯集、分離、冪集、正則；無窮公理不成立 |
| `Leecs.SetTheory.ZFC` | ZFC 公理寫成一階句子 | HF 滿足外延、空集、配對、聯集 |
| `Leecs.Logic.Goedel` | Gödel 編號、對角化引理、可證性邏輯 | 第一不完備（語意與語法版）、Tarski、Löb、第二不完備、經由停機問題 |
| `Leecs.Algo.Sorting` | 插入、合併、快速排序；二分搜尋 | 每種排序都輸出已排序的排列；二分搜尋找到 x ⟺ x 存在 |
| `Leecs.Algo.Heap` | skew heap、heapsort | meld 保留元素與堆積性質；根是最小值；heapsort 正確 |
| `Leecs.Algo.UnionFind` | quick-find 版 Union-Find | union 的精確規格 |
| `Leecs.Algo.Trie` | 二元 trie | insert 與 erase 的映射定律 |
| `Leecs.Algo.GraphSearch` | BFS 層、最短距離、可達性 | 層是精確的；dist 是最短路徑長；explore 找到恰好可達的集合 |
| `Leecs.Algo.BellmanFord` | 以表格記憶化的 Bellman–Ford | k 輪後：至多 k 條邊的最輕路徑 |
| `Leecs.Parsing.CYK` | CNF 文法的 CYK 識別器 | 識別器 ⟺ 推導 |
| `Leecs.Parsing.Expr` | 有優先順序的印出器與遞迴下降剖析器 | parse ∘ print = id |
| `Leecs.Verify.CTL` | 有限 Kripke 結構上的 CTL 模型檢查 | 檢查器 ⟺ 路徑語意（EU 最小、EG 最大不動點） |
| `Leecs.Computability.Rice` | 可接受編號系統、遞迴定理 | quine；Rice 定理；在 0 停機、全函數性、等價皆不可判定 |
| `Leecs.Complexity.Tseitin` | Tseitin 轉換 | 線性大小 CNF；`equisat`：可滿足 ⟺ 其 CNF 可滿足 |
| `Leecs.Algo.DP` | 動態規劃 | 0/1 背包與 LCS：最優且可達；表格等於遞迴規格 |
| `Leecs.Logic.SystemF` | System F | 進展性；型別檢查器健全且完備（可判定、型別唯一）；步進器健全 |
| `Leecs.Algo.Huffman` | 前綴碼、Huffman | 前綴無歧義；解碼∘編碼＝恆等；Huffman 樹恰含所有符號 |
| `Leecs.Compiler.StackVM` | 驗證過的編譯器 | 含 `let` 的運算式編譯到堆疊機，`compile_correct`；常數折疊保持語意 |
| `Leecs.Compiler.Hoare` | IMP 與 Hoare 邏輯 | 大步語意確定；直譯器健全；Hoare 規則健全且相對完備（`wp`）；驗證過的迴圈 |
| `Leecs.Compiler.Jump` | IMP 編譯到跳躍機器 | 短路條件；含 while 的 `compile_correct`；`machine_correct` |
| `Leecs.Logic.TypeInfer` | 型別推論 | λ 項的限制式＋合一；`infer_sound` |
| `Leecs.Algo.Topo` | 拓撲排序 | Kahn：無逆向邊、每頂點恰一次；失敗給出環的證據 |
| `Leecs.Algo.Kruskal` | Kruskal | 選出的邊是輸入邊、成森林、連通每條輸入邊兩端 |
| `Leecs.Logic.FOResolution` | 一階 resolution | 以 mgu 二元歸結；演算與證明器健全 |
| `Leecs.Compiler.HoareTotal` | Hoare 全正確性 | 帶變量的 while 規則，健全；mult 必終止 |
| `Leecs.Algo.NumTheory` | 數論 | 快速模冪、擴展歐幾里得（Bézout）、模反元素；RSA 範例 |
| `Leecs.Algo.StringMatch` | 字串比對 | 樸素法證明；KMP 窮舉對照 |
| `Leecs.Algo.Dijkstra` | Dijkstra（認證） | 回報距離皆有路徑達成；通過一次掃描的 `certify` 檢查即為最短 |
| `Leecs.Algo.Fermat` | 費馬小定理、中國剩餘、RSA 正確性 |
| `Leecs.Logic.Normalize` | STLC 正規化 | Tait 邏輯關係（閉包）：封閉型別項必求得值 |
| `Leecs.Verify.LTL` | LTL | lasso 字上可判定，判定程序證明正確 |
| `Leecs.Hardware.Adder` | 算術電路 | NAND 萬用、漣波進位加法器、乘法器、二補數 |
| `Leecs.Algo.AlphaBeta` | Minimax 與 alpha-beta | 回傳夾在視窗內的 minimax 值 |
| `Leecs.Computability.CL` | 組合邏輯 SK | Church–Rosser（平行歸約）、正規形唯一、括號抽象 |
| `Leecs.Complexity.HornSAT` | Horn-SAT | 最小模型標記法，健全且完備，多項式時間 |
| `Leecs.Coding.Hamming` | 錯誤更正碼 | Hamming 距離為度量、唯一解碼、Hamming(7,4) 更正單一錯誤 |
| `Leecs.Complexity.ThreeSAT` | SAT ≤ 3-SAT | 以新變數切分子句，可滿足性等價 |
| `Leecs.Distributed.Lamport` | Lamport 邏輯時鐘 | 時鐘條件：happens-before 蘊含時間戳較小 |
| `Leecs.Distributed.Peterson` | Peterson 演算法 | 以歸納不變量證明互斥與無死結；天真協定失敗 |
| `Leecs.Distributed.TwoPhase` | 兩階段提交 | 以歸納不變量證明一致性與有效性 |
| `Leecs.Hardware.MSI` | MSI 快取一致性 | 以歸納不變量證明單一寫者與一致性 |
| `Leecs.Compiler.Optimize` | 驗證過的最佳化器 | IMP 常數折疊與死分支消除保持語意 |
| `Leecs.Complexity.VertexCover` | 頂點覆蓋 2-近似 | 極大匹配的端點至多是最佳解的兩倍 |
| `Leecs.OS.Schedule` | 最短工作優先 | 在所有順序中使總完成時間最小 |
| `Leecs.Network.ABP` | 交替位元協定 | 在會遺失、重複的通道上依序傳遞，無遺漏無重複 |
| `Leecs.Automata.Equiv` | DFA 等價判定 | 乘積探索給出封閉集合證書或區分字串 |
| `Leecs.Crypto.PublicKey` | Diffie–Hellman 與 ElGamal | 模質數的金鑰一致與解密正確 |
| `Leecs.Database.FD` | 函數相依 | 屬性閉包判定蘊含（Armstrong 關係）；候選鍵與 BCNF |
| `Leecs.Info.Kolmogorov` | 不可壓縮字串 | 計數論證：每個長度都有無更短描述的字串；無損壓縮不能縮短全部 |
| `Leecs.Algo.Amortized` | 攤銷分析 | 位勢函數：二進位計數器 2k 次翻轉、批次佇列 2m 成本 |
| `Leecs.Database.Serial` | 衝突可序列化 | 優先圖的拓撲序給出衝突等價的序列排程 |
| `Leecs.Algo.Interval` | 區間排程 | 最早結束優先為最優（貪婪領先） |
| `Leecs.Algo.Coloring` | 貪婪著色 | 正確且至多 Δ+1 色（暫存器配置） |
| `Leecs.OS.Banker` | 銀行家演算法 | 貪婪安全檢查健全且完備（死結避免） |
| `Leecs.Compiler.Live` | 活躍變數與死碼消除 | 反向分析健全，刪除死賦值保持活躍結果 |
| `Leecs.Info.Kraft` | Kraft 不等式 | 前綴碼滿足 Σ 2^-|w| ≤ 1 |
| `Leecs.OS.Paging` | 分頁置換 | LRU 堆疊性質（無異常）與 FIFO 的 Belady 異常 |
| `Leecs.Algo.LowerBound` | 比較排序下界 | 決策樹：n! ≤ 2^height，需 Ω(n log n) 次比較 |
| `Leecs.Compiler.AbsInt` | 抽象解譯 | IMP 的奇偶分析，檢查後不動點保證健全 |
| `Leecs.Algo.StableMatching` | 穩定配對 | Gale–Shapley 給出完美且無阻擋對的配對 |
| `Leecs.Algo.MaxFlow` | 最大流／最小割 | 弱對偶；值等於割容量的流即最大（Edmonds–Karp 給出證書） |
| `Leecs.OS.Deadlock` | 死結預防 | 鎖的順序：無等待環、無死結集合（哲學家用餐） |
| `Leecs.Security.NonInterference` | 資訊流 | IMP 的安全型別系統保證非干擾 |
| `Leecs.Compiler.SmallStep` | 小步語意 | IMP 小步與大步語意等價；progress 與確定性 |
| `Leecs.Database.Decompose` | 無損連接分解 | 屬性閉包測試精確（滿足 F 的關係皆無損，否則有反例） |
| `Leecs.Crypto.OTP` | 一次性密碼本 | 完美保密；Shannon：完美保密需要不少於明文數的金鑰 |
| `Leecs.Distributed.Byzantine` | 拜占庭將軍 | 四人 OM(1) 正確；三人無單輪規則可行 |
| `Leecs.RBTree` | 紅黑樹 | Okasaki 插入保持順序與紅黑不變量；高度 ≤ 2 log₂(n+1) |
| `Leecs.Crypto.Merkle` | Merkle 樹 | 成員證明：完備、可靠、綁定（無碰撞雜湊） |
| `Leecs.Database.WAL` | 預寫日誌 | 當機復原（redo 再 undo）恰得已提交狀態；可重複執行 |
| `Leecs.Distributed.Paxos` | Paxos | Lamport 投票演算法的安全性：選定的值唯一 |
| `Leecs.Hardware.Cache` | 回寫式快取 | 直接對映回寫式快取對程式不可見 |
| `Leecs.Algo.Hashing` | 雜湊 | 鏈結雜湊表滿足映射律；Bloom 過濾器無偽陰性；count-min 不低估 |
| `Leecs.Info.LZ77` | LZ77 | 含重疊複製的壓縮無損：decode (encode s) = s |
| `Leecs.Algo.SortNet` | 排序網路 | 0-1 原理與可靠的有限檢查（8 線 Batcher 網路） |
| `Leecs.Algo.FastMul` | 快速乘法 | Karatsuba（遞迴，證明等於 x·y）與 Strassen 七乘積 |
| `Leecs.Computability.Ackermann` | Ackermann 函數 | 可計算但非原始遞迴（支配論證） |
| `Leecs.Distributed.CRDT` | CRDT | 狀態式、強最終一致性；G-Counter、PN-Counter |
| `Leecs.OS.GC` | 垃圾回收 | 標記-清除：保留可達格、釋放所有垃圾（含循環） |
| `Leecs.Algo.BinSearch` | 二分搜尋 | ⌈log₂(n+1)⌉ 輪找到下界、成員測試 |
| `Leecs.Database.TwoPL` | 兩階段鎖定 | 合法 2PL 排程的衝突圖無環 |
| `Leecs.Algo.Majority` | 多數投票 | Boyer–Moore：過半元素必為最後候選者 |
| `Leecs.Algo.FFT` | 快速傅立葉轉換 | 數論轉換：在 w 的冪次上求值；多項式乘法 |
| `Leecs.Automata.Minimize` | DFA 最小化 | Moore 演算法：語言不變、所有狀態皆可區分 |
| `Leecs.Algo.FloydWarshall` | Floyd–Warshall | 全點對最短路徑，最優性已證 |
| `Leecs.Security.BLP` | Bell–LaPadula 與 Biba | 資訊只往上流；一個定理、兩種序 |
| `Leecs.Database.RelAlg` | 關聯代數 | 改寫規則：選擇下推、合併交換 |
| `Leecs.Algo.RabinKarp` | Rabin–Karp | 滾動雜湊已證，碰撞下結果仍精確 |
| `Leecs.Parsing.LL1` | LL(1) 剖析 | FIRST/FOLLOW、預測表、剖析器可靠性 |
| `Leecs.Algo.EditDistance` | 編輯距離 | 最便宜的編輯腳本，表格證明等於規格 |
| `Leecs.Compiler.RegAlloc` | 暫存器配置 | 圖著色；尊重干擾的改名保持結果 |
| `Leecs.Distributed.Raft` | Raft | 日誌匹配性質（不變式） |
| `Leecs.Algo.SegTree` | 線段樹 | 區間和與單點更新，已證明 |
| `Leecs.Algo.Sketch` | 草圖 | Bloom 過濾器無偽陰性；Count–Min 不低估 |
| `Leecs.Algo.AStar` | A* 搜尋 | 縮減權重上的 Dijkstra；一致啟發函數下最佳 |
| `Leecs.Coding.CRC` | CRC | 線性移位暫存器；碼字通過檢查，單位元錯誤必被偵測 |
| `Leecs.Distributed.VectorClock` | 向量時鐘 | 強時鐘條件：happens-before 等價於向量 ≤ |
| `Leecs.Algo.MillerRabin` | Miller–Rabin | 質數必定通過（1 的平方根只有 ±1）；抓到 Carmichael 數 |
| `Leecs.Compiler.CSE` | 共同子運算式消除 | 基本區塊上的可用運算式；語意不變 |
| `Leecs.OS.VM` | 虛擬記憶體 | 兩層分頁表、TLB 一致性、隔離 |
| `Leecs.OS.Semaphore` | 號誌 | 有界緩衝區：不溢位、互斥、先進先出、無死結 |
| `Leecs.Database.MVCC` | MVCC | 快照隔離：快照穩定、無遺失更新；展示 write skew |
| `Leecs.Algo.KMP` | KMP | 失敗連結與失敗表皆已證明；恰好找出所有出現位置 |
| `Leecs.Algo.DijkstraInv` | Dijkstra（不變式） | 已定點最佳；完整正確性與終止性已證明 |
| `Leecs.Algo.KruskalOpt` | Kruskal 最佳性 | 循環性質；最小瓶頸生成森林 |
| `Leecs.ML.Perceptron` | 感知器 | Cauchy–Schwarz；Novikoff 收斂；訓練後正確分類 |
| `Leecs.Network.GoBackN` | Go-Back-N | mod M 滑動視窗；W < M 時接收檢查正確；安全性 |
| `Leecs.Automata.Kleene` | Kleene（DFA → 正規表示式） | McNaughton–Yamada；正規表示式恰好匹配接受的字 |
| `Leecs.Algo.MinCut` | 最大流最小割 | 無增廣路徑即最大流；封閉的剩餘割飽和 |
| `Leecs.Optimization.LP` | 線性規劃對偶 | 弱對偶；最佳性證書；互補鬆弛 |
| `Leecs.Distributed.Snapshot` | Chandy–Lamport 快照 | 標記演算法；記錄的全域狀態權杖守恆 |
| `Leecs.Hardware.Pipeline` | 管線處理器 | 三級、轉送、分支作廢；Burch–Dill flush 與 ISA 交換 |
| `Leecs.Computability.ChurchRosser` | Church–Rosser（λ） | 代換引理；平行歸約；Takahashi；正規形唯一 |
| `Leecs.Algo.Euler` | 歐拉定理 | 乘法排列單位；a^φ(n) ≡ 1 (mod n) |
| `Leecs.Compiler.TotalComplete` | 全正確性完備性 | 全最弱前置條件；迭代次數為變量；可推導 ⇔ 有效 |
| `Leecs.Algo.CRT` | 中國剩餘定理 | 以計數證存在、唯一性、環同構；RSA-CRT |
| `Leecs.Distributed.LCR` | 環上領袖選舉 | Chang–Roberts：第 n 輪選出最大識別碼，唯一 |
| `Leecs.Algo.HuffmanOpt` | Huffman 最佳性 | Kraft 奇偶、交換論證、合併步驟；huffman_optimal |
| `Leecs.Verify.SepLogic` | 分離邏輯 | 框架性質、安全性單調、框架規則、小公理 |
| `Leecs.Crypto.Shamir` | Shamir 秘密分享 | 根的個數、Lagrange 插值、還原、保密性 |
| `Leecs.Crypto.Schnorr` | Schnorr 識別協定 | 完整性、特殊可靠性（萃取器）、誠實驗證者零知識 |
| `Leecs.Parsing.LR` | LR 剖析 | 任意表格的移入—歸約可靠性；SLR(1) 建構（項目、closure、goto、FOLLOW） |
| `Leecs.Coding.ReedSolomon` | Reed–Solomon 碼 | Singleton 界；RS 距離 n−k+1（MDS）、t 錯唯一解碼、抹除解碼 |
| `Leecs.Algo.Strassen` | Strassen 矩陣乘法 | 七個區塊乘積；對 2^k × 2^k 矩陣正確；7^k 次乘法 |
| `Leecs.Algo.CycleDetect` | Floyd 環偵測 | 龜兔賽跑回傳任何終究週期序列的尾長 μ 與週期 λ |
| `Leecs.Coding.Gray` | Gray 碼 | 相鄰碼字差一位（含循環）；恰好列出 {0,1}^k 一次 |
| `Leecs.Logic.BDD` | 簡化有序 BDD | 正規性；apply 保持簡化與有序；恆真與等價檢查 |
| `Leecs.Grammar.CFG` | 上下文無關文法、推導樹語意 | `S → aSb \| ε` 恰好產生 aⁿbⁿ |
| `Leecs.Grammar.Chomsky` | 無限制文法、喬姆斯基層級、BFS 產生器 | 算出的改寫都是推導步；產生的字都在語言中 |
| `Leecs.Grammar.Examples` | aⁿbᵐ、aⁿbⁿ、回文、括號、aⁿbⁿcⁿ、a^(2^k) | 短字上文法 = 辨識器（測試） |

計畫：[doc/roadmap.md](doc/roadmap.md)——接下來是有限自動機、正規表示式、喬姆斯基階層的文法、堆疊自動機、圖靈機、
SAT 與 NP-complete，之後是排序與圖演算法。
