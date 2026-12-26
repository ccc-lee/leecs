# leecs — notes for agents

Computer science library in Lee (`lee` ≥ 2.12 on PATH). Read `/Users/Shared/ccc/2027/lee/skills/lee/SKILL.md`
before writing `.lee` files: Lee looks like Lean 4 but is not Lean. Never edit the Lee repo; file needs in
`doc/lee-requests.md`. Plan: `doc/roadmap.md` (Traditional Chinese).

- Check everything: `lee check` (main file `src/Leecs.lee`) and `lee test` (tests/*.lee: `-- expect:` lines).
- One module per file in `src/Leecs/`, namespace `Leecs.X`; add it to `src/Leecs.lee`.
- Commits: `<area>: <what>`, small steps. Don't push without the user's OK.
- Machine has 8 GB RAM: one heavy job at a time.

## Lee proof quirks met here
- Definitions are opaque: `unfolding f` on a theorem does not rewrite the goal by itself; use `show` with
  the unfolded form, or `rw [f]`.
- For a def by pattern arms use `rw [f]` (its equations one at a time), not `unfold f`, which leaves
  `brecOn` terms.
- `List.append` is opaque too: `[] ++ l = l` is not `rfl` unless the theorem says `unfolding List.append`;
  use `List.nil_append`, `List.cons_append`.
- `rw` with an `↔` lemma inside a term needs `propext`; use `.mp`/`.mpr` instead.
- `if x < k` on `Nat`: `by_cases h : x < k` then `rw [if_pos h]` / `rw [if_neg h]`; `omega` needs `import Std.Arith`.
