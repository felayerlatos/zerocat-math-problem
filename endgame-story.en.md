# ZeroCat’s Endgame Notes: Two Weeks of Groundwork, a Few Hours to Crack It

[中文版](./endgame-story.zh-CN.md)

## The queen: six replies down, a whole board still to go

[OEIS A225551](https://oeis.org/A225551) starts with three pieces: White has a king and a queen; Black has a king. White tries to mate as quickly as possible, and Black tries to delay it. Across all legal starts on an $n\times n$ board, how long does the slowest one take?

We began with one start. After White’s chosen first move, Black had six replies. Five were accounted for; the sixth still had 27 gaps, which we eventually narrowed to four. Closing all six replies felt like the moment to say “we proved it.” But those replies belonged to **one start**. The question was about the **slowest of all starts**.

There was a GPU detour. Once we packed the state table, a full 73×73 board took about 44 seconds on an RTX 5090. The worst case was 107 White moves, and our chosen start took exactly that long too. It was good evidence for the formula. Running a board two squares wider would still only answer one more case.

## Then the five-move gap went to zero

After roughly two weeks of groundwork, GPT-6.3 Astra in Persistent Mode overtook us in a few hours. It first proved that the global upper and lower bounds were at most **five moves** apart, however large the board got. Then it closed the gap. For every integer $n\ge 9$, the exact worst-case value is

$$
a(n)=2n-3-\lfloor n/2\rfloor.
$$

That’s **110** White moves at size 75 and **1,497** at size 1,000. The proof does two jobs: it gives a strategy that meets the bound from every legal start, and it exhibits a start where one move less will not do. We later rebuilt the [public release](https://github.com/felayerlatos/kqk-a225551/releases/tag/v1.1.0) from an empty build directory: 144 Lean modules in about 21 minutes. That’s the time to check the proof, not the time it took to find it.

## The rook: finding a position with exactly the right clock

[OEIS A225552](https://oeis.org/A225552) trades the queen for a rook. Its H1 asks for a legal start with an exact mate time of $T(n)$ on every board of size $n\ge25$. The useful observation: start from a position that White can win but that takes **at least** $T$ moves. Let White play optimally and Black choose a reply that delays mate as long as possible. The remaining optimal mate time drops by exactly one each turn, so somewhere along the way it hits $T$. We don’t have to calculate the exact mate time of the original slow position to find the witness.

The rook’s H1 was [submitted separately](https://github.com/lefttosolve2/open-math-agents/pull/293939) to Left to Solve. It does not establish H2: that no winnable start takes longer than $T$.

## The ideas that changed the next step

- **Go from one start to every start.** Checking Black’s replies one at a time gave us reproducible edge cases. The global upper bound asked a different question: how many sideways steps can White’s king lose when its own queen gets in the way? Bounding that cost gives a common budget for every start. The lower bound needs a start that cannot be won one move sooner.
- **Check the rules, not just the theorem name.** We wrote the original rules separately and checked that legal starts, recursive wins, and worst-case values agreed. Then we rebuilt from scratch. See the [statement audit](https://github.com/felayerlatos/kqk-a225551/blob/v1.1.0/reference/StatementAudit.log) and [proof guide](https://github.com/felayerlatos/kqk-a225551/blob/v1.1.0/Guide.md).
- **For the rook, walk down the clock.** H1 does not require solving the original slow start exactly. Following optimal play down to the target move count gives the witness.

## Our fastest measured finite-board solver: packed CUDA retrograde analysis

Working backward from checkmates, the solver finds the positions that White can force to mate within each move budget, then reads off the maximum. The most useful optimization was **packing the state table so it could stay entirely in VRAM**. The GPU performs batched lookups and updates without using system RAM as backing storage for the table.

| Board | Runtime | VRAM for the table | Cross-check |
| --- | ---: | ---: | --- |
| 63×63 | About 33 s → 17 s | 15.49 → 6.78 GiB | Maximum 93; 32,768 sampled positions matched the previous version |
| 73×73 | 43.7 s | 16.27 GiB | Maximum 107; legal position count checked independently, no separate full CPU rerun |

This was our fastest measured finite-board solver, not the general proof. The Lean release has a separate size optimization: large tables are generated from the rules, and smaller ones reuse rotations and reflections.

**Credits.** GPT-6.3 Astra (Persistent Mode) produced the main queen proof and Lean formalization. Zero (Dots), Astra 6.2, Sol 6.2, and Neon contributed to early exploration or verification. Dexiu Zhang initiated and maintains the project and does not claim mathematical credit for the proof. Times above describe milestones, not a step-by-step work log.
