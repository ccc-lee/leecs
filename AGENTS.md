# leecs — notes for agents

Computer science library in Lee (`lee` ≥ 2.14 on PATH). Read `/Users/Shared/ccc/2027/lee/skills/lee/SKILL.md`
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
- A `Bool` `if b then x else y` is `cond`: `if_pos` does not apply. Prefer a helper def by arms
  (`bit : Bool → Nat`) with lemmas `bit_false`/`bit_true` and `cases b`.
- `rw [f]` with a def that takes an instance argument (`[DecidableEq Q]`) may unfold to `brecOn`; state
  the equations yourself (`theorem dedup_cons … unfolding dedup := rfl`) and rewrite with those.
- Refute `false = true` with `Bool.false_ne_true` (there is no `Bool.noConfusion`); `false || b` is `b` by `show`.
- A theorem about a structure value (`compl d`, `prod d₁ d₂ f`) needs `unfolding compl` so its fields reduce.
- Reference for theory of computation: Ct, `/Users/Shared/ccc/project/muse/lean/leanai/sci/ct/Ct` (Lean 4); port, don't copy blindly.
- Each version: bump `lee.toml`, tests green, commit, `git push origin main` (user's instruction).
- `cases h with | seq hu hv` on an inductive predicate: `@c a b …` naming of implicit fields works with
  `induction`, not with `cases`; pass `_` for the inaccessible words instead.
- `DecidableEq` for `Char`, pairs, `Option` is in Lee's core (≥ 2.14); for `List` it needs `import Std.DecEq`
  (`Leecs.Prelude` imports it).
- `open Leecs Regex` opens the root `Regex`, not `Leecs.Regex`: write `open Leecs Leecs.Regex`.
- A def whose arms use nested patterns (`Sym.t c :: u`) or that sits under `variable [DecidableEq …]`
  may not get usable equations: `rw [f]` unfolds to `brecOn`. State `theorem f_case … unfolding f := rfl`
  and rewrite with it.
- `Option.map` is opaque in proofs; write a small def by arms (`consOpt`) instead.
- A long `main` `do` block once failed with "failed to synthesize instance Monad IO" (no small repro
  found); building a `List String` and printing it in a `for` loop avoided it.
- tests/grammar.lee takes ~45 s on the VM (BFS over sentential forms); keep bounds small.
- Never write `f (g k) ++ h (g k)` in a recursive step: the VM evaluates `g k` twice (2ᵏ blow-up). Put
  one round in a helper (`grow F`) and recurse as `grow (configs k)`.
- `match` is a keyword: it cannot name a constructor.
- `open SAT` inside `namespace Leecs.X` does not find `Leecs.SAT`: write `open Leecs.SAT`.
- `rw [if_neg (fun e => Bool.false_ne_true e)]` may fail to elaborate: use a named `ff_ne : ¬ (false = true)`.
- A `def … : Prop` (e.g. `InP`, `Verifier.Accepts`) must be listed in `unfolding` before `obtain`/`⟨…⟩` can see its shape.
- `and`/`or` as constructor names clash with the Bool functions in patterns and terms: use `conj`/`disj`.
- `(l : List α) → P l ↔ Q l` does not parse as a theorem type: parenthesize `(P l ↔ Q l)`.
- `open Leecs.SAT` brings in `cond`, which clashes with the root `cond`: write `SAT.cond`, and rewrite with
  `cond_nil`/`cond_cons` rather than `rw [SAT.cond]`.
- Small Bool identities: `cases x <;> cases y <;> decide` works where `rw` with arm equations gets stuck.
- `ite` as a constructor name clashes with the root `ite`: use `ifte`.
- Implicit binders in a theorem statement (`∀ {a}, …`) are introduced before `induction`, so the IH is not
  general in them: state `∀ (a : Ty), …` explicitly and wrap it.
- A structure given by an anonymous constructor (`def hf : Str Nat := ⟨…⟩`) needs `unfolding hf` for its fields to reduce.
- Numerals are not `n + 1` for `rw`: state `scons d ρ 2 = ρ 1 := scons_succ ρ d 1` and rewrite with that.
- HF sets: `elems y` scans `List.range y`, so never list the members of a large code (`power (vn 3)` hangs).
- `Sort` is a keyword (the universe): a namespace cannot be called `Sort`.
- `def lo p l := l.filter …` hides the filter from `List.mem_filter`: use `abbrev`. Same for a `def … : Prop`
  used as a function (`Mono p i j …`).
- `open Leecs.Sorting` brings `merge_perm` etc. into scope and shadows same-named lemmas of the current file: pick distinct names (`meld`).
- `omega` does not see through an `abbrev` Prop (`Same u x y`): `show` the unfolded statement first.
- A proof by recursion on a tree that needs the same tree at another level (the parenthesized case) must prove that level inside the arm as a `have` from the IHs of the children, not by recursion.
- A closure `fun s => … g x s …` re-evaluates `g x` on every call: pass the computed table as an argument of a helper (`negS K (sat K a)`) so the VM evaluates it once; state the unfolded equation as a lemma with `unfolding … := rfl`.
- A new namespace must not reuse a module's name (`Leecs.Stack` exists): `push` then resolved to the old one. Check `lee check` on the main file, not only the new file, before committing.
- `Option`/`Nat` patterns in a def by arms (`some 0`, `none, none`): `show` may not reduce the `none` arms; add `unfolding f` to the theorem or state `f_nn … unfolding f := rfl`.
- `rw [lemma] at h` / `show` inside a structurally recursive theorem can fail with metavariable-context errors ("expected `?m … _below …`"); move the case into a separate non-recursive lemma (e.g. `sel_le`) and call it.
- `if decide p = b …`: prove facts with an `↔` and `ite_iff` (rewrites through any `Decidable` instance) instead of `rw [dec_of h]`, whose instance may not match.
- Use `set -o pipefail` when chaining `lee check | tail` with `&& git commit`: otherwise a failing check still commits.
- A closed Bool fact about opaque defs (`inv init = true`, `decode (encode …) = …`): `decide` works where `rfl` fails.
  Over a finite state type, prove `∀ s, P s = true` by `cases` on every field `<;> decide`; BFS over a list
  inside `decide` is too slow for the kernel.
- Wrapper Bool defs used with a lemma about their body (`stepOK s := !inv s || …`) must be `abbrev`.
- A list computed with `++` needs `unfolding … List.append := rfl`.
- Before adding a module, `ls src/Leecs/` including the top level: `Leecs.BST`, `Stack`, `Queue` live there.
- `a && b && c` groups as `a && (b && c)` in Lee: split with `and_tt` on `.2`, not `.1`.
- `List.take` is opaque in proofs (`take 0 [] = []` is not `rfl`): define `top : Nat → List Nat → List Nat` by arms.
- `decide` has no instance for an implication between Bool facts: `generalize f x = b` each atom, `cases`
  them all, then `<;> intro hh <;> first | rfl | exact (Bool.false_ne_true hh).elim`.
- `rw` closes a goal that becomes `rfl`-true: a following `rfl` then fails with "no goals left".
- `if b = true then 0 else 1` with `b` a Bool computation: `rw [if_neg …]` after `cases h : b` may fail to
  infer arguments; use a def by arms (`miss : Bool → Nat`) instead of the `if`.
- A def recursing on its second argument while the first changes (`stackRun S (p :: ps) = stackRun (push S p) ps`):
  `rw [f]` unfolds to `brecOn`; state `f_cons … unfolding f := rfl`.
- `by_cases m : [] ∈ C` on `List (List Bool)` has no `Decidable`: write a Bool test (`hasNil`) with two lemmas.
- A theorem at the `Leecs` level (`Leecs.pigeon` in Pumping) shadows a name brought in by `open … (pigeon)`
  inside `Leecs.X` once both files are imported: write the full name (`Leecs.StableMatching.pigeon`).
- Re-associating appends after unfolding trees: `simp [toList_node, List.append_assoc, List.cons_append]`
  where long `rw` chains fail.
- A def by arms on `Nat` literals (`o1 : Nat → Nat | 1 => 2 | _ => 1`): `o1 1 = 2` is not `rfl`; use `by decide`.
- A theorem parameter before the colon is fixed in its recursive calls: put the changing state (`s : State`)
  after the colon.
- `if_pos ⟨h, rfl⟩` cannot elaborate the anonymous constructor: name it first (`have hp : … := ⟨h, rfl⟩`).
- In a hypothesis introduced from a goal with `(if …).2.1 j`, projections stay unreduced: restate it with
  `have hv' : (setL c i l j).valid = true := hv` before rewriting.
- `Nat.mod_unique`, `Nat.div_unique`, `Nat.div_add_mod` (Std.Arith) handle addresses `L * t + i`.
