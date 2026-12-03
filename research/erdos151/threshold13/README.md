# Erdős 151 at independence threshold 13

For every natural number \(n\) with \(H(n)=13\), every \(K_4\)-free graph \(G\) on \(n\) vertices satisfies \(\tau(G)\le n-H(n)\), where \(\tau(G)\) counts a smallest vertex set hitting every maximal clique of size at least two.

The proof uses a minimal triangle Ramsey subgraph to select a degree-eight center. The neighborhood and the individually compatible outside vertices give a finite selection problem. Its two remaining certificate cases, with at most eight marked rows and with nine marked rows, are checked by Lean reduction. The input correspondence is independently proved for all 6,344 and 15,634 clauses, respectively. The 51 numeric chunks in the nine-row case are assembled after those input checks.

## Replay

The archive contains 220 local Lean modules, `modules.txt` in dependency order, and `replay.sh`. Use Lean 4.33.1 with Formal Conjectures commit `9097e2f90e66d2f6244209cb1c07f7120d17ec53` and its pinned Mathlib. Build the downstream dependency with `lake build 'FormalConjectures.ErdosProblems.«151»'`, extract the archive, and run `bash replay.sh /path/to/built/formal-conjectures` from the extracted directory.

The all-orders declaration is `Erdos151.Threshold13Certified.threshold_thirteen_all_orders`. The final adapter also checks the published type for the Left to Solve orders 61–64 leaf. Both local axiom audits returned only `propext`, `Classical.choice`, and `Quot.sound`. Running `leanchecker Erdos151Threshold13AllOrders` on the built source tree also exited successfully.

Archive SHA-256 `722689d788bbc7a2bf589f8de6cd6d9850c34b33a86d091147dd06990dc0da07`.

Credit for the degree-eight coloring proof and the Lean replay of the sixty-vertex construction goes to @shawnveltman. The remaining source credits the parent reductions, including neighborhood and rank lemmas. This proof is public research. The modular replay exceeds the current single-file submission limit. The unrestricted \(K_4\)-free conjecture remains open.
