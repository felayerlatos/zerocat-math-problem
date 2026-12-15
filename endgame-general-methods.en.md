# From Queen and Rook Endgames to General Theorems

[简体中文](./endgame-general-methods.zh-CN.md)

The exact formulas for A225551 (king and queen versus king) and A225552 (king and rook versus king) have both been proved in Lean. Our next goal is to prove general theorems: to isolate the methods that worked in these two problems and see whether they can solve unfamiliar games. We'll keep the remaining variants as test cases and adapt the existing proofs when a variant can distinguish between two competing explanations.

## 1. What the two problems have in common

| Feature | A225551: queen | A225552: rook |
| --- | --- | --- |
| Worst-case time to mate | $\frac32 n+O(1)$ | $\frac73 n+O(1)$ |
| White's strategy near the perimeter | Return to the center and pursue | Return to the center and pursue |
| Black's strategy near the perimeter | Wait between two central squares | Switch between central waiting squares |
| Reduction for arbitrary board sizes | Finitely many local states | Finitely many local states |
| Proof tools | Potential functions and finite certificates | Potential functions and finite certificates |
| Move-selection algorithm | No comparable constant-size shortlist yet | At most 42 candidates per turn suffice to meet the worst-case bound |
| Moving White's king inward at the start | Each layer saves exactly one move | On the 25×25 board, each of the last two layers saves two moves |

Both proofs use local configurations and potential functions to control the whole board. Why does one give a leading coefficient of $3/2$ and the other $7/3$? Where do the corrections near the boundary come from?

See the [queen proof in Lean](https://github.com/felayerlatos/kqk-a225551/tree/v1.1.0) and the [original rook statement](https://github.com/lefttosolve2/open-math-agents/blob/main/statements/oeis-a225552.lean). The full rook proof has been checked locally in Lean; that is separate from acceptance by the platform. The 42-candidate strategy meets the worst-case bound across all starting positions, but need not find the fastest mate in every individual position.

## 2. A test case: moving White's king inward

Let $A_P(n,d)$ be the maximum, over legal starting positions on an $n\times n$ board with White's king at least $d$ squares from every edge, of the shortest forced mate. Here $P$ is a queen or a rook, and we count White's moves. The distance restriction applies only to the starting square.

The [queen inset theorem](https://github.com/felayerlatos/kqk-a225551/blob/main/extensions/inset/README.md) has been checked in Lean. For $n\ge 9$, $d\ge 0$, and $2d<n$,

$$
A_Q(n,d)=A_Q(n,0)-d.
$$

For the rook, Lean also verifies an exact curve, but the following result is specifically for the **25×25 board**:

| Inset depth $d$ | Prediction if each layer saves one move | Actual value |
| ---: | ---: | ---: |
| 0 | 56 | 56 |
| 5 | 51 | 51 |
| 10 | 46 | 46 |
| 11 | 45 | 44 |
| 12 | 44 | 42 |

The full curve is $A_R(25,d)=56-d-\max(0,d-10)$ for $0\le d\le 12$. Each of the last two layers saves two moves. The local Lean theorem is in RQRates, with the statement checked in RQCheck.

**A proposed extension, not yet checked in Lean.** For $n\ge 25$, let $s=\lfloor(n-1)/2\rfloor$. The existing lemmas suggest that

$$
A_R(n,d)=A_R(n,0)-d \qquad (0\le d\le s-4).
$$

The upper bound already counts moves in terms of White's king's distance from the center. For the lower bound, try moving White's king in the worst-case starting position from $(0,0)$ to $(d,d)$. If it remains far enough from the center, White may still have to save the rook on the first move, and Black may still be able to use the same defense by switching waiting squares. The existing lower-bound lemma already treats White's king's height as a parameter, so the first thing to check is whether the shifted position satisfies its hypotheses.

If this extension holds, the queen and rook can differ only in the four innermost layers, whether the board is 100 squares across or 100 million.

## 3. Three kinds of general theorem to pursue

| Direction | Question |
| --- | --- |
| **Finite-state reduction** | When can a family of games on arbitrarily large boards be verified by a finite certificate whose size does not grow with board size? |
| **Automatic discovery of potential functions** | Can exact solutions on a few small boards suggest linear coefficients, periods, and boundary corrections that can then be tested by independent proofs? |
| **Constant-size move shortlists** | For which long-range pieces can we retain the optimal worst-case bound by examining only a constant number of moves per turn? |

We'll start with automatic discovery of potential functions. The workbench can already check a potential function we propose. The next step is to have it generate candidates from local states and small-board data. Why does a rational number such as the $11/3$ that came up in the research appear? Which part of the move count does it describe, and does it survive a change in the rules? The leading coefficient for the rook's overall worst-case mate time is $7/3$, not $11/3$.

Fitting known answers is not enough. We'll use one set of small boards to generate candidates, hold out other boards or rule variants to look for counterexamples, and turn the surviving candidates into lemmas we can prove.

## 4. Research plan

- **60%: Prove general theorems.** Start with automatic discovery of potential functions, then establish when those patterns extend beyond the cases that suggested them.
- **25%: Use related problems to look for counterexamples.** Try rectangular boards, change the allowed directions of a long-range piece, or cap its sliding distance. Pick cases that can distinguish competing theories.
- **15%: Formalize in Lean.** Turn successful methods into reusable theorems and certificate checks instead of writing a new proof framework for every variant.

These two problems have given us enough examples. The next test is whether the methods that solved them can help us solve a problem we haven't seen before.
