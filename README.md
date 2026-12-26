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

Plan: [doc/roadmap.md](doc/roadmap.md) — next come finite automata, regular expressions, grammars of the
Chomsky hierarchy, pushdown automata, Turing machines, SAT and NP-completeness, then sorting and graph algorithms.
