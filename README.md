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

Plan: [doc/roadmap.md](doc/roadmap.md) — next come finite automata, regular expressions, grammars of the
Chomsky hierarchy, pushdown automata, Turing machines, SAT and NP-completeness, then sorting and graph algorithms.
