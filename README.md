# leecs

Computer science in [Lee](https://github.com/ccc-lee/lee): data structures, algorithms and theory of
computation, with correctness proofs checked by Lee's kernel. 繁體中文：[README.tw.md](README.tw.md).

```sh
lee check        # check every module (src/Leecs.lee)
lee test         # run tests/
```

| Module | What | Proved |
|---|---|---|
| `Leecs.Stack` | list-backed stack | LIFO laws |
| `Leecs.Queue` | two-list (Okasaki) queue | FIFO laws against `front ++ back.reverse` |
| `Leecs.BST` | binary search tree map with `Nat` keys | insert / lookup / erase correct, invariant kept, in-order keys sorted |
| `Leecs.Automata.DFA` | deterministic finite automata | complement / intersection / union / difference; parity and divisible-by-3 machines correct |
| `Leecs.Automata.NFA` | nondeterministic finite automata | simulator ↔ path semantics; subset construction accepts the same language; DFA ⊆ NFA |
| `Leecs.Automata.Regex` | regular expressions, Brzozowski derivatives | matcher ↔ inductive semantics; every regex has a DFA |
| `Leecs.Automata.PDA` | pushdown automata, CFG → PDA | the grammar's PDA empties its stack on `w` ↔ the grammar derives `w`; simulator sound |
| `Leecs.Automata.Pumping` | pigeonhole, pumping lemma | pumping lemma for DFAs; aⁿbⁿ is not regular |
| `Leecs.Turing.Machine` | Turing machines, binary increment | the increment machine is correct |
| `Leecs.Turing.Universal` | Gödel numbering, universal program | encode/decode round trip; `U ⌜M⌝ w` = `M w` |
| `Leecs.Computability.Halting` | Cantor, halting, Church's theorem | diagonal arguments; TM halting is semi-decidable |
| `Leecs.Computability.Lambda` | untyped λ-calculus, Church numerals | numerals are normal; Gödel numbering round trip; `SUCC` λ-definable; Ω diverges |
| `Leecs.Computability.Mu` | μ-recursive functions | `add`, `mul`, `pred` correct |
| `Leecs.Complexity.SAT` | CNF, splitting SAT solver | solver sound and complete |
| `Leecs.Complexity.NP` | verifiers, P, NP, coNP | P ⊆ NP, P ⊆ coNP, SAT ∈ NP; P vs NP stated |
| `Leecs.Complexity.Graph` | independent set, vertex cover, clique, Karp's 3-SAT → IS | IS ↔ VC, Clique ↔ IS of the complement |
| `Leecs.Logic.Prop` | propositional logic, Hilbert system, natural deduction | truth tables decide validity; Hilbert and ND sound; deduction theorem; Hilbert → ND |
| `Leecs.Logic.LK` | Gentzen's sequent calculus, proof search | LK sound and complete; cut admissible |
| `Leecs.Logic.Resolution` | clause form, resolution, refutation prover | resolution sound and refutation-complete; valid ⟺ refutable; prover sound |
| `Leecs.Logic.FOL` | first-order logic, structures, natural deduction | substitution lemma; first-order ND sound in every structure |
| `Leecs.Logic.Unify` | Robinson unification | the returned substitution unifies |
| `Leecs.Logic.STLC` | simply typed λ-calculus | progress, preservation, type safety; Curry–Howard |
| `Leecs.SetTheory.HF` | Russell, Cantor; hereditarily finite sets by Ackermann coding | extensionality, pairing, union, separation, power set, foundation; no infinity |
| `Leecs.SetTheory.ZFC` | ZFC axioms as first-order sentences | HF satisfies extensionality, empty set, pairing, union |
| `Leecs.Logic.Goedel` | Gödel numbering, diagonal lemma, provability logic | first incompleteness (semantic and syntactic), Tarski, Löb, second incompleteness, via halting |
| `Leecs.Algo.Sorting` | insertion, merge and quick sort; binary search | each sort returns a sorted permutation; binary search finds x iff x occurs |
| `Leecs.Algo.Heap` | skew heap, heapsort | meld keeps elements and heap order; root is the minimum; heapsort is correct |
| `Leecs.Algo.UnionFind` | quick-find union–find | exact specification of union |
| `Leecs.Algo.Trie` | binary tries | map laws for insert and erase |
| `Leecs.Algo.GraphSearch` | BFS layers, shortest distance, reachability | layers exact; dist is the shortest walk; explore finds exactly the reachable set |
| `Leecs.Algo.BellmanFord` | Bellman–Ford with tabled rounds | after k rounds: lightest walk with at most k edges |
| `Leecs.Parsing.CYK` | CYK recognizer for CNF grammars | recognizer ⟺ derivation |
| `Leecs.Parsing.Expr` | precedence printer and recursive-descent parser | parse ∘ print = id |
| `Leecs.Verify.CTL` | CTL model checker on finite Kripke structures | checker ⟺ path semantics (EU least, EG greatest fixpoint) |
| `Leecs.Computability.Rice` | acceptable systems, recursion theorem | quine; Rice's theorem; halting on 0, totality, equivalence undecidable |
| `Leecs.Complexity.Tseitin` | Tseitin transformation | linear-size CNF; `equisat`: satisfiable iff its CNF is |
| `Leecs.Algo.DP` | dynamic programming | 0/1 knapsack and LCS: optimal and achieved; tables equal the recursive specs |
| `Leecs.Logic.SystemF` | System F | progress; type checker sound and complete (typing decidable, types unique); stepper sound |
| `Leecs.Algo.Huffman` | prefix codes, Huffman | prefix-free; decode ∘ encode = id; Huffman tree holds exactly the symbols |
| `Leecs.Compiler.StackVM` | verified compiler | expressions with `let` to a stack machine, `compile_correct`; constant folding keeps meaning |
| `Leecs.Compiler.Hoare` | IMP and Hoare logic | big-step semantics deterministic; interpreter sound; Hoare rules sound and relatively complete (`wp`); a verified loop |
| `Leecs.Compiler.Jump` | IMP to a jump machine | short-circuit conditions; `compile_correct` with `while`; `machine_correct` |
| `Leecs.Logic.TypeInfer` | type inference | constraints + unification for λ-terms; `infer_sound` |
| `Leecs.Algo.Topo` | topological sort | Kahn: no backward edge, each vertex once; failure gives a cycle witness |
| `Leecs.Algo.Kruskal` | Kruskal | chosen edges are input edges, form a forest, connect every input edge's ends |
| `Leecs.Logic.FOResolution` | first-order resolution | binary resolution through mgu; calculus and prover are sound |
| `Leecs.Compiler.HoareTotal` | Hoare total correctness | while rule with a variant, sound; mult always terminates |
| `Leecs.Algo.NumTheory` | number theory | fast modular power, extended Euclid with Bézout, modular inverse; RSA example |
| `Leecs.Algo.StringMatch` | string matching | naive matcher proved; KMP checked against it exhaustively |
| `Leecs.Algo.Dijkstra` | Dijkstra, certified | every reported distance is a walk weight; optimal whenever the one-pass `certify` check passes |
| `Leecs.Algo.Fermat` | Fermat's little theorem, CRT for two primes, RSA correctness |
| `Leecs.Logic.Normalize` | STLC normalization | Tait's logical relation over closures: typed closed terms evaluate |
| `Leecs.Verify.LTL` | LTL | decidable on lasso words, checker proved correct |
| `Leecs.Hardware.Adder` | arithmetic circuits | NAND universality, ripple-carry adder, shift-and-add multiplier, two's complement |
| `Leecs.Algo.AlphaBeta` | minimax and alpha-beta | alpha-beta returns the minimax value clamped to the window |
| `Leecs.Computability.CL` | combinatory logic SK | Church–Rosser by parallel reduction and complete development; unique normal forms; bracket abstraction |
| `Leecs.Complexity.HornSAT` | Horn-SAT | least-model marking, sound and complete, polynomial |
| `Leecs.Coding.Hamming` | error-correcting codes | Hamming distance is a metric, unique decoding at distance 2t+1, Hamming(7,4) corrects one error |
| `Leecs.Complexity.ThreeSAT` | SAT ≤ 3-SAT | clause splitting with fresh variables, equisatisfiable |
| `Leecs.Distributed.Lamport` | Lamport clocks | the clock condition: happens-before implies a smaller timestamp |
| `Leecs.Distributed.Peterson` | Peterson's algorithm | mutual exclusion and deadlock freedom by an inductive invariant; a naive protocol fails |
| `Leecs.Distributed.TwoPhase` | two-phase commit | agreement and validity by an inductive invariant |
| `Leecs.Hardware.MSI` | MSI cache coherence | single writer/multiple readers and coherence by an inductive invariant |
| `Leecs.Compiler.Optimize` | verified optimizer | constant folding and dead-branch elimination for IMP preserve every run |
| `Leecs.Complexity.VertexCover` | vertex cover 2-approximation | a maximal matching's endpoints cover at most twice the optimum |
| `Leecs.OS.Schedule` | shortest job first | minimizes total completion time over every order |
| `Leecs.Network.ABP` | alternating bit protocol | in-order delivery without loss or duplication over lossy, duplicating channels |
| `Leecs.Automata.Equiv` | DFA equivalence | product exploration gives a closed-set certificate or a distinguishing word |
| `Leecs.Crypto.PublicKey` | Diffie–Hellman and ElGamal | key agreement and decryption correctness modulo a prime |
| `Leecs.Database.FD` | functional dependencies | attribute closure decides implication (Armstrong relation); keys and BCNF |
| `Leecs.Info.Kolmogorov` | incompressible strings | counting: some word of every length has no shorter description; no lossless compressor shrinks all |
| `Leecs.Algo.Amortized` | amortized analysis | potential functions: binary counter 2k flips, batched queue 2m cost |
| `Leecs.Database.Serial` | conflict serializability | a topological order of the precedence graph gives a conflict-equivalent serial schedule |
| `Leecs.Algo.Interval` | interval scheduling | earliest finish first is optimal (greedy stays ahead) |
| `Leecs.Algo.Coloring` | greedy coloring | proper and at most Δ+1 colors (register allocation) |
| `Leecs.OS.Banker` | Banker's algorithm | the greedy safety check is sound and complete (deadlock avoidance) |
| `Leecs.Compiler.Live` | liveness and dead-code elimination | the backward analysis is sound and removing dead assignments preserves live results |
| `Leecs.Info.Kraft` | Kraft's inequality | Σ 2^-|w| ≤ 1 for prefix-free codes |
| `Leecs.OS.Paging` | page replacement | LRU's stack property (no anomaly) and Belady's anomaly for FIFO |
| `Leecs.Algo.LowerBound` | comparison-sorting lower bound | decision trees: n! ≤ 2^height, Ω(n log n) comparisons |
| `Leecs.Compiler.AbsInt` | abstract interpretation | parity analysis of IMP, sound by checking a post-fixpoint |
| `Leecs.Algo.StableMatching` | stable matching | Gale–Shapley gives a perfect matching with no blocking pair |
| `Leecs.Algo.MaxFlow` | max flow / min cut | weak duality; a flow equal to a cut's capacity is maximum (Edmonds–Karp gives the certificate) |
| `Leecs.OS.Deadlock` | deadlock prevention | lock ordering: no wait-for cycle, no deadlocked set (dining philosophers) |
| `Leecs.Security.NonInterference` | information flow | a security type system for IMP guarantees noninterference |
| `Leecs.Compiler.SmallStep` | small-step semantics | IMP's small-step and big-step semantics agree; progress and determinism |
| `Leecs.Database.Decompose` | lossless-join decomposition | the attribute-closure test is exact (lossless for all relations satisfying F, else a lossy instance) |
| `Leecs.Crypto.OTP` | one-time pad | perfect secrecy; Shannon: perfect secrecy needs as many keys as messages |
| `Leecs.Distributed.Byzantine` | Byzantine generals | OM(1) with four generals is correct; no one-round rule works for three |
| `Leecs.RBTree` | red-black trees | Okasaki insertion keeps order and the red-black invariants; height ≤ 2 log₂(n+1) |
| `Leecs.Crypto.Merkle` | Merkle trees | membership proofs: complete, sound and binding under a collision-free hash |
| `Leecs.Database.WAL` | write-ahead logging | crash recovery (redo then undo) gives exactly the committed state; idempotent |
| `Leecs.Distributed.Paxos` | Paxos | safety of Lamport's voting algorithm: two chosen values are equal |
| `Leecs.Hardware.Cache` | write-back cache | a direct-mapped write-back cache is invisible to programs |
| `Leecs.Algo.Hashing` | hashing | chained hash tables obey the map laws; Bloom filters have no false negatives; count-min never underestimates |
| `Leecs.Info.LZ77` | LZ77 | compression with overlapping copies is lossless: decode (encode s) = s |
| `Leecs.Algo.SortNet` | sorting networks | the 0-1 principle, and a sound finite check (Batcher's network on 8 wires) |
| `Leecs.Algo.FastMul` | fast multiplication | Karatsuba (recursive, proved = x·y) and Strassen's seven products |
| `Leecs.Computability.Ackermann` | Ackermann's function | computable but not primitive recursive (majorization) |
| `Leecs.Distributed.CRDT` | CRDTs | state-based, strong eventual consistency; G-Counter, PN-Counter |
| `Leecs.OS.GC` | garbage collection | mark-sweep: keeps reachable cells, frees all garbage (cycles too) |
| `Leecs.Algo.BinSearch` | binary search | lower bound found in ⌈log₂(n+1)⌉ rounds, membership test |
| `Leecs.Database.TwoPL` | two-phase locking | legal 2PL schedules have acyclic precedence graphs |
| `Leecs.Algo.Majority` | majority vote | Boyer–Moore: a majority element is the final candidate |
| `Leecs.Algo.FFT` | FFT | number-theoretic transform: evaluates at the powers of w; polynomial multiplication |
| `Leecs.Automata.Minimize` | DFA minimization | Moore's algorithm: same language, all states distinguishable |
| `Leecs.Algo.FloydWarshall` | Floyd–Warshall | all-pairs shortest walks, optimality proved |
| `Leecs.Security.BLP` | Bell–LaPadula and Biba | information flows only upward; one theorem, two orders |
| `Leecs.Database.RelAlg` | relational algebra | rewrite rules: selection pushdown, join commutativity |
| `Leecs.Algo.RabinKarp` | Rabin–Karp | rolling hash proved, exact occurrences despite collisions |
| `Leecs.Parsing.LL1` | LL(1) parsing | FIRST/FOLLOW, predictive table, parser soundness |
| `Leecs.Algo.EditDistance` | edit distance | cheapest edit script, row table proved equal to the spec |
| `Leecs.Compiler.RegAlloc` | register allocation | graph coloring; renaming that respects interference preserves results |
| `Leecs.Distributed.Raft` | Raft | Log Matching property as an invariant |
| `Leecs.Algo.SegTree` | segment tree | range sums and point updates, proved |
| `Leecs.Algo.Sketch` | sketches | Bloom filter has no false negatives; Count–Min never undercounts |
| `Leecs.Algo.AStar` | A* search | Dijkstra on reduced weights; optimal under a consistent heuristic |
| `Leecs.Coding.CRC` | CRC | linear shift register; codewords check, single-bit errors caught |
| `Leecs.Distributed.VectorClock` | vector clocks | strong clock condition: happens-before iff vector ≤ |
| `Leecs.Algo.MillerRabin` | Miller–Rabin | primes always pass (square roots of 1 are ±1); Carmichael numbers caught |
| `Leecs.Compiler.CSE` | CSE | available expressions on basic blocks; semantics preserved |
| `Leecs.OS.VM` | virtual memory | two-level page tables, TLB consistency, isolation |
| `Leecs.OS.Semaphore` | semaphores | bounded buffer: no overflow, mutual exclusion, FIFO, no deadlock |
| `Leecs.Database.MVCC` | MVCC | snapshot isolation: stable snapshots, no lost updates; write skew shown |
| `Leecs.Algo.KMP` | KMP | failure links and the failure table proved; exact occurrences |
| `Leecs.Algo.DijkstraInv` | Dijkstra (invariant) | settled vertices optimal; full correctness and termination proved |
| `Leecs.Algo.KruskalOpt` | Kruskal optimality | cycle property; minimum bottleneck spanning forest |
| `Leecs.ML.Perceptron` | Perceptron | Cauchy–Schwarz; Novikoff convergence; training separates the data |
| `Leecs.Network.GoBackN` | Go-Back-N | sliding window mod M; receiver test exact when W < M; safety |
| `Leecs.Automata.Kleene` | Kleene (DFA → regex) | McNaughton–Yamada R k i j; the regex matches exactly the accepted words |
| `Leecs.Algo.MinCut` | Max-flow min-cut | no augmenting path ⇒ maximum flow; closed residual cut saturated |
| `Leecs.Optimization.LP` | LP duality | weak duality; optimality certificate; complementary slackness |
| `Leecs.Distributed.Snapshot` | Chandy–Lamport snapshot | marker algorithm; the recorded global state conserves tokens |
| `Leecs.Hardware.Pipeline` | Pipeline | 3 stages, forwarding, branch squash; Burch–Dill flush commutes with the ISA |
| `Leecs.Computability.ChurchRosser` | Church–Rosser (λ) | substitution lemmas; parallel reduction; Takahashi; unique normal forms |
| `Leecs.Algo.Euler` | Euler's theorem | units permuted by multiplication; a^φ(n) ≡ 1 (mod n) |
| `Leecs.Compiler.TotalComplete` | Total correctness completeness | total wp; iteration count as variant; derivable ⇔ valid |
| `Leecs.Algo.CRT` | Chinese remainder theorem | counting existence, uniqueness, ring isomorphism; RSA-CRT |
| `Leecs.Distributed.LCR` | Ring leader election | Chang–Roberts: max id elected in round n, unique |
| `Leecs.Algo.HuffmanOpt` | Huffman optimality | Kraft parity, exchange argument, merge step; huffman_optimal |
| `Leecs.Verify.SepLogic` | Separation logic | frame property, safety monotonicity, frame rule, small axioms |
| `Leecs.Crypto.Shamir` | Shamir secret sharing | root bound, Lagrange interpolation, reconstruction, secrecy |
| `Leecs.Crypto.Schnorr` | Schnorr identification | completeness, special soundness (extractor), honest-verifier zero knowledge |
| `Leecs.Parsing.LR` | LR parsing | shift-reduce soundness for any tables; SLR(1) construction (items, closure, goto, FOLLOW) |
| `Leecs.Coding.ReedSolomon` | Reed–Solomon codes | Singleton bound; RS distance n−k+1 (MDS), unique decoding of t errors, erasure decoding |
| `Leecs.Algo.Strassen` | Strassen's algorithm | 7 block products; correct for 2^k × 2^k matrices; 7^k multiplications |
| `Leecs.Algo.CycleDetect` | Floyd's cycle detection | tortoise and hare return the tail length μ and period λ of any eventually periodic sequence |
| `Leecs.Coding.Gray` | Gray code | adjacent codewords differ in one bit (cyclically); lists {0,1}^k exactly once |
| `Leecs.Logic.BDD` | Reduced ordered BDDs | canonicity; apply keeps diagrams reduced and ordered; tautology and equivalence checking |
| `Leecs.Grammar.CFG` | context-free grammars, derivation-tree semantics | `S → aSb \| ε` generates exactly aⁿbⁿ |
| `Leecs.Grammar.Chomsky` | unrestricted grammars, Chomsky level, BFS generator | computed rewrites are steps; generated words are in the language |
| `Leecs.Grammar.Examples` | aⁿbᵐ, aⁿbⁿ, palindromes, parentheses, aⁿbⁿcⁿ, a^(2^k) | grammar = recognizer on short words (tests) |

Plan: [doc/roadmap.md](doc/roadmap.md) — next come finite automata, regular expressions, grammars of the
Chomsky hierarchy, pushdown automata, Turing machines, SAT and NP-completeness, then sorting and graph algorithms.
