# Adversarial review and changes for Three v0.2

**12 December 2026 · AI review for an independent research experiment**

## Verdict

I found one invalid step in the initial proof of Theorem 4 and no counterexample to the five statements. The revised paper corrects the step. The main transfer ends on page 9 and is independent of this correction. I recommend circulating the revised draft for specialist review. The new Boolean proofs have not been formally verified.

The review treated the rank inequality as a hypothesis before examining its external justification. The original PDF and the PDF inside the review archive have identical extracted page text. The twelve original checksums passed and the three original test programs reproduced their logs exactly. The new edition retains their sources and outputs.

| Result | Verdict | Decisive check in the revised paper |
| --- | --- | --- |
| Theorem 1 and (15) | No gap found | All maximum kernels are controlled before the adapted selection is chosen. The kept prefix changes only by appending or restricting gates. |
| Theorem 2 | No gap found | The error is uniform in absolute units of $n^2$. It can dominate when the output dimension is small. |
| Theorem 3 | No gap found | The draw bound is conditional on every history. The successful subspace works for all projections of the stated rank for the fixed mask space. |
| Theorem 4 | Proof corrected, statement unchanged | The two retained dimensions may differ. The final bound uses the per-vertex dimension, even after arbitrary mixing of the vertex blocks. |
| Theorem 5 | No gap found | The discrepancy of direct forms lies in one space of dimension at most $b_0$. The fixed prefix drop is monotone under appending pairs. |

## 1. The invalid step in the graph proof

The original Section 11 asked both sides to extend their retained spaces to dimension $\ell=\lfloor\varepsilon ks/3\rfloor$. The earlier scan also assumed $a,b\ge\ell$. These requirements can fail on an unbalanced graph. Neon and the ChatGPT review for this edition independently identified this issue.

For the star $K_{1,20}$ with $\varepsilon=1/4$ and $s=48$, Neon's example gives $a=48$, $b=960$, $t=4$ and $\ell=80$. A four-dimensional subspace of a 48-dimensional space cannot be extended to dimension 80. This illustrates the impossible instruction. The small example itself cannot meet the rank premise, since $R(48)\le48^3$.

To check that size alone does not rescue the step, take $K_{1,13}$ with $\varepsilon=1/4$ and $s=3\cdot2^{192}$. Then $\ell=13s/12>s$. Under the cited estimate $R(s)\ge s^{9/4}$, the rank premise is met since $s^{1/4}>2^{36}\cdot13^2$. This is a counterexample to the instruction even in the range of the implication. Neither example contradicts the claimed lower bound.

**Repair in Sections 6.1 and 8.** Retain the direct sums themselves, of dimensions $ut$ and $vt$ where $t=\lfloor\varepsilon s/3\rfloor$. Each fits its own space and each is at most $\ell$. Equation (10) only uses the upper bound $ut+vt\le2\ell$. The terminal argument chooses a neighbour for each vertex, sums matching columns and obtains $pt,qt<2\theta N$ on the two sides. Hence $(p+q)s\le2\varepsilon N$. The full-product argument in Section 6.4 still uses exactly $\ell$ directions on each side.

There is a separate safeguard. If $\ell>\min(u,v)s$, then $\varepsilon k>3$ and the error in (20) already exceeds the input dimension. Independent outputs alone imply (20) there. Thus the proof correction changes no numerical claim.

## 2. Attempts to break the main transfer

**Wrong optimiser, equations (2) and (8).** A single pair $(x,y)$ already breaks the rule of choosing an arbitrary optimum and restricting it to $x=0$. A shortest augmenting path replaces the lost forms by a triangular basis of their span modulo the retained forms, plus one form outside it. Lifting an optimum on the smaller space therefore gives an adapted optimum. Lemma 4 first constructs one $Z_0$ controlling every maximum kernel, then allows any $Z$ containing it. The adapted optimum can be chosen last. If the proof only controlled one kernel, this deduction would fail.

**Nonlinear reuse, equations (3)–(4).** When the earlier gates outside $J$ are prescribed zero, gates in $J$ become functions of $z$ alone. One can therefore choose all the cancelling $s_i$ without knowing $u$. For the other directions, the equations are tested at the simultaneous zero assignment. Path order need not agree with circuit order. The endpoint imposes at most one feasible affine equation. The mixed slice consequently vanishes on a subspace of codimension at most one. Expansion along a basis of the second argument gives the tensor decomposition.

**A weak test can pass for a false reason.** Once $B_Q(U,U)=0$, the map taking $v$ to its slice factors through $V/U$. Its image automatically has dimension at most $\nu$. This necessary test in the Fable review cannot establish the rank-one spanning assertion. Appendix A gives an explicit control whose slice space has dimension two but whose nonzero slices all have rank two. Only four of sixteen directions lie in the span of the low-rank directions. The stronger test rejects it. This concerns the strength of the additional check, and leaves the written proof intact.

**Mixed inputs and cost of enlargement, equations (5)–(9).** The greedy space $W$ uses at most $2/\theta$ kernels. A linear section gives tensor rank at most $4N/\theta$ on $W\times V$. Lifting $X$ to $(X,Y_0)$ and testing against $(0,Y)$ kills the unwanted cross term. Each enlargement costs at most $4/\theta$ copies. The multipliers are fixed across all requested answers. The final tiling costs at most $4/\theta$ further copies. Their product is at most $256\theta^{-4}N$. Both projections use the same $W$. The two codimension losses and the greedy stopping allowance sum to $3\theta N$.

**Chronology, equations (10)–(15).** Earlier retained operands are frozen. At a skipped mark all needed readouts precede the gate on the current domain. A reset clears only the list used to test mask independence. The final argument uses the entire projected target even after a reset at the last gate. Section 6.3 gives a case where deleting the input correction makes the bypass false on two of four inputs. The charge in units of $\varepsilon N$ is bounded by $311/32<10$. At $\theta=\varepsilon^2/8$ the rank constant becomes $2^{20}\varepsilon^{-8}$.

## 3. Remaining extensions

For (18), a kernel that loses $p$ support directions at a cost below $\kappa np$ would improve the minimiser. For (19), fixing one mask space and all the candidate projections gives a failure probability bounded by $2^{\ell-\kappa n\ell/16}$. No single random sample must serve every possible mask space. The retained directions survive the final inclusions. Replacing $d'$ by $d$ costs at most $(2\kappa+2\sqrt{2\kappa})N$. The limits are taken first in $n$ at fixed parameters, then in the errors.

For (22), choosing different combinations to represent earlier answers cannot move the direct parts outside the span of the retained input corrections. On the same fixed rectangle and its subspace the two discrepancies cost at most $3b_0$ in the drop. Each unmarked pair needs its own indeterminate. Two equal pairs $(x,y),(x,y)$ have selection maximum two, whereas using $x+ty$ twice would give rank one. With separate indeterminates the determinant monomials are distinct. A prefix span only grows, hence so does its intersection with the annihilator of the smaller domain. The total loss in (24) and the terminal estimate is at most $711/32<23$ in the same units.

## 4. Additional checks and scope

| Test | Observed result |
| --- | --- |
| Independent six-input truth tables | 5,000 circuits, 23,730 distinct maximum kernels counted per circuit, 1,518,720 directions. Every kernel passed. Some slices had rank above one for 2,772 kernels. |
| Relax maximality by one dimension | Gate vanishing failed for 50,859 of 80,034 larger kernels. |
| Neon circuit sample | The supplied code checks at most 15 selections per circuit. The original 3,325 tests reproduced. Removing the cap gave 5,577 selections. All passed. There were 293 circuits with degree above two and 168 selections with a slice of rank above one. |
| Exhaustive four-pair lists on three bits | 82,251 multisets, 895,427 distinct partial kernels summed across lists, and 16,450,200 drop comparisons over 50 strict nested subspace pairs and four choices of last pair. No failure. At least one maximiser failed in 6,384 list/subspace cases. |
| Asymmetric graphs | 408 small star projections with mixed bases passed. In 3,952 of 9,600 parameter cases equal retention was impossible. These dimension tests do not assume superquadratic rank at small sizes. |

The different counts refer to selections, distinct kernels within a circuit, or tests on directions. They should not be added together. The supplement provides code and logs, plus a fresh referee brief for anyone seeking a counterexample.

## 5. Scope of the external claim and publication value

The proof of the cited rank corollary explicitly treats exact rank over every field. The earlier binary Lean declarations and archived dependency logs agree with that premise. This review checked the recorded build and dependency data without rerunning the Lean kernel or certifying the whole external proof. With $\varepsilon=8n^{-1/32}$ the finite rank threshold is $n^{9/4}/16$, and the upper limit on $\varepsilon$ requires $n\ge2^{160}$. The application is asymptotic.

Even if the external result is set aside, the finite transfer remains a standalone implication. A fixed saving below three at arbitrarily large sizes would force bilinear exponent two. The result improves the earlier leading coefficient under the same rank-growth premise. The old finite estimates can still be more useful at particular sizes. The self-contained 2.0575 argument remains separate.

The main reason to circulate this draft is the transfer to unrestricted Boolean circuits. The argument allows nonlinear intermediates that the older quadratic model excludes. The bounded comparison found no earlier identical unrestricted result. It does not establish priority, exact asymptotics, or a superquadratic Boolean lower bound.
