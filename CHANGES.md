# Consolidation and review record

## Scope

The paper joins Unconditional-MM, Square-transfer and Iterated-transfer. Theorem 1 is self-contained, Theorems 2 and 3 are implications, and Corollary 4 uses the attributed rank lower bound. The finite transfer remains equation (1). The two-round coefficient is the strongest coefficient in these drafts. No theorem from another draft and no improved lower-bound constant has been added.

The completed Claude reviews of the three manuscripts and the separate binary-rank statement check were read. The two copies of the unconditional review had identical SHA-256 hashes. The REVIEW.md files in the original archives were referee requests. The record below addresses the completed reviews.

## Square-transfer review

| Point | Location and action |
| --- | --- |
| 1. Exact arithmetic statement and epsilon | Section 6, pp. 14–15, cites OpenAI Theorem 1.1 and Corollary 1.2. It distinguishes geometric border rank over the algebraic closure from exact rank over the base field and states the nonscalar gate count with a ceiling. The rank route gives 7 times n to the power −1/12. The circuit-only route gives 9 times that power, since 729 exceeds 576. |
| 2. Dichotomy | Sections 1 and 6. Block recursion at one fixed side followed by padding proves the implication from a strict formal exponent gap. Both the 9/4 and the stronger two-round dichotomies are given. No converse from slow divergence is assumed. |
| 3. Chronology test | Appendix C and S1/Controls/side3.py. The original 500 cases are Strassen variants at side two. Twelve added side-three circuits use nonlinear cancellation. Dropping the unchanged-support premise fails in 14 instances. |
| Earlier transfer and comparison | Sections 1 and 8 and CITATIONS.md. A bounded search included all nine OpenAI releases of 24 November, Obuchi and related models. There is no priority claim beyond the comparison found. |
| Two imported theorems | Appendix C and S3. The two equalities are proved in the pinned development. The direct binary proof bypasses both, retaining their underlying lower-bound machinery. |

## Iterated-transfer review

| Point | Location and action |
| --- | --- |
| 1. Expand old (7) | Section 5.1, Lemma 6, new (22). Both dimensions lose at most ηN before division by the relevant width. Given excess θn and outer dimensions at least αn, the pairing has a minor of size at least θn/2. The proof specifies both input maps using the inverse minor and counts at most ceil(1/α)² ceil(2/θ) rectangular blocks. |
| 2. Make SymPy optional | S2/constants.py uses fractions and exact pairs in the quadratic field. Polynomial identities are checked by degree and exact evaluation. S1 preserves algebra.py as an optional second check and records its successful output. |
| 3. Strengthen bypass tests | Section 5.3, Appendix C and S1/Controls/side3.py. Original tests used 400 side-two variants. New tests cover 1,296 cut-rectangle combinations. Forcing an independent restricted readout to zero breaks the output in all twelve circuits. |
| 4. Strong dichotomy | Section 1, p. 2, and Section 6. The exact coefficient is retained and the requested 2.3247 consequence is explicit. |
| Preserve the method limits | Sections 7.1–7.2. The 2N ceiling concerns discarded dimensions. Distinct original exposures contribute at most N further charges. Surplus and residual costs are separate. The all-cut certificate establishes only scalar optimality. |

Section 2.2 retains the spanning-promise requirement, its two failure examples, shifts on a basis of projected valid inputs and the chronological treatment of interleaved gates. Sections 5.2–5.4 give the two-subspace span loss, strictly earlier substitutions and the image-plus-kernel argument, including the vanishing outer dimension case.

## Unconditional-MM review

| Point | Location and action |
| --- | --- |
| 1. Nonadaptive sample and basis count | Sections 3.1–3.2, pp. 6–7. The full deletion path, tie breaks and basis choices precede sampling. Images of the 2N basis elements span the image of the operator, so at least its rank many are nonzero. |
| 2. Jensen | Section 3.3, Lemma 5. The inequality 2 raised to the expected codimension is at most the expected exponential, before taking logs. |
| 3. Pair absorption | Section 3.3. Detection forces both pair coordinates to zero. A row supported there then adds no constraint. Inactive pairs can still carry two tests and are counted in the residual space. |
| 4. Thin margin | Section 3.5 leads with the six pieces and their exact area. Appendix A prints both tables. Appendix B gives the exact slack, about 5.45 × 10⁻⁶. The 304 elementary intervals reduce to 20 rows. S2 parses the actual source. |
| 5. Negative test of (6) | The old quotient bound is (10), and the accumulated charge is (12). S1/Controls/sampling.py deliberately violates the local condition, then exceeds both the quotient cap and the cumulative budget on an explicit minimum-cost path. |

Section 3.4 expands both deletion cases and carries a uniform error of at most 4096/n per normalised step into (17). These generous constants merely spell out the draft's vanishing errors.

## Independent binary-rank statement check

Appendix C, S3/scripts/F2.lean and S3/logs/F2.log identify ZMod 2, the coefficient test including all zero entries, the transpose of the cyclic output coordinate, the minimum rank and the exact limit. The manuscript uses the requested sentence in the proof of Corollary 4. The statement reviewer checked the definitions and relied on the earlier audit for the build. During consolidation the binary file was checked again against the pinned compiled dependencies. The 95,220-declaration replay is the recorded earlier run across eight roots. No complete independent verification of the human-language proof or Lean formalisation of the new Boolean results is claimed.

## Additional editorial decisions

- The earlier description of Obuchi's best result was incomplete. His Theorem 2 gives 2n² + floor(n/100) + 1 at n ≥ 400. His Theorem 1 gives the stronger leading coefficient 257/128 at n ≥ 10⁶. The paper distinguishes their verification methods. The latter is the relevant comparison. The limit on one of his certificate families is not a bound on Boolean circuits.
- The explicit three-by-three polar block display and the direct-sum argument for surviving active pairs incorporate the additional editorial feedback. The six-piece calculation is in the main proof. The long table is in Appendix A.
- The alternative outline involving Entropy-transfer would omit the strongest two-round coefficient. Its additional transcript and quadratic-conversion results are a separate research question. They and their specialised references, the restricted-reuse result and unrelated finite and direct-sum results are excluded here.
- The number 2.32476 is rounded. The lower bound is stated with the exact radical and the weaker decimal 2.3247. The exact rank lower bound, the nonscalar circuit estimate and the unrestricted Boolean cost remain distinct.
- The title names the field and basis to avoid confusion with OR–AND matrix product. The title page credits ChatGPT 6.3 Astra as the lead AI research system. The coordinator is described by role throughout.

## Notation map

| Earlier notation | Consolidated usage |
| --- | --- |
| G, R, N, sometimes R for a removal | G(n), R(n), N = n². A deletion costs Δ, with ρ = Δ/n. |
| Cut and direct ranks | g total gates, t prefix length, v direct rank, S available mask space, d its dimension. |
| J, j, p, k in the deficiency split | I₀, j₀, p₀, κ. J and K are basis matrices for outer spaces. |
| u, s, z, c in the zero-set coordinates | Paired u, singles ξ, deficiency coordinates ζ, c₀ singles and f free bits. h counts pairs and h₁ active pairs. |
| D and D′ for valid inputs | Ω and Ω′. D is a compressed matrix in the space 𝒟. |
| s₀, s′, s*, s | σ = codim W, σ′ current codimension, s* = σ/N, s = σ′/N. T = W annihilator. |
| a,b for deletion shape, r for cost | r,c for the outer dimensions and ρ for normalised cost. k counts masks. ν is the envelope truncation index, 3 or 10. |
| k or K for an enlargement count | k with subscript η equals ceil(3/η). The one-round setting uses η = ε. |
| m,l,z,a,b,τ,γ | m ≥ ℓ are outer dimensions divided by n or their limits. In the scalar argument z = m/ℓ, a = 1−m, b = 1−ℓ, τ is the limit of σ/N and γ is the gate coefficient above 2. |
| x in the three cut arguments | x is a fraction of available masks. Section 3.5 uses 131/1200 for the final bound, Section 4 uses the rounded cut in (1), and Section 5.5 uses x* = (23−9√3)/32. |

## Research provenance

The coordinator asked ChatGPT Astra 6.2 to identify open mathematical problems with independently verifiable solutions. AI systems proposed problems. The coordinator later chose to continue the most promising line of work, arranged exchanges between systems and requested verification. The statement following Appendix C distinguishes these activities from mathematical contributions and personal verification.

### From rectangular to square products

- **30 November 2026.** The early work with Astra 6.2 examined which linear combinations of outputs a circuit makes available after its first few gates. The dated note on the 3 × 2 by 2 × 4 product still gave two possibilities, 17 or 18 AND gates.
- **12 December 2026.** The first five-page draft on that product explicitly resumed the November work. It proposed a final step towards 18, conditional on earlier results. Other drafts examined the first available outputs at arbitrary width, then studied square products. The initial square-product note described a restriction test and a failed entropy argument.
- **Later on 12 December.** The three source drafts for this paper developed the single restriction, its iteration and the self-contained bound. The paper credits ChatGPT 6.3 Astra as lead research system for this phase, with the other contributions described in the provenance statement.

The dates and research questions come from the project drafts. The attribution to model versions and the reason for resuming the project come from the coordinator's account. These notes describe the course of the investigation. No proof here assumes the proposed 18-gate result. All formal statements, proofs, cited sources and test evidence in the consolidated paper remain unchanged.

## Distribution copy

The draft and summary flag AI generation and review status on their first pages. The mathematical statements and arguments are unchanged. The initial PDF metadata and summary label identifying a private copy were removed for this edition.

## Attribution and feedback

- The title page identifies the lead AI system and states explicitly that this independent experiment is not an OpenAI publication. The specialist summary and repository README give the same notice.
- The correspondence line after the provenance statement and the one-page summary direct questions and corrections to the planned [GitHub Issues page](https://github.com/breadslightlystale/binary-matrix-multiplication/issues). The README explains how to report an error, how the coordinator may use AI to investigate it and where a pull request is useful. No personal address is listed.
- This edit leaves the mathematical text, references and verification evidence unchanged.

## Limitations

1. The evidence does not include human peer review, an exhaustive priority determination or a second implementation of the Lean kernel. The three Boolean proofs remain analytic.
2. The scoped Lean build succeeded. The initial Lake invocation did not finish. The complete human-language proof of the external rank result was not independently verified. Publisher access limits are recorded in CITATIONS.md.

No unresolved mathematical gap was identified in consolidating the three supplied arguments.
