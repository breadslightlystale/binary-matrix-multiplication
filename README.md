# Matrix multiplication over F₂ in unrestricted XOR–AND circuits

**AI-generated research draft for independent review · v0.1 · 12 December 2026**

This independent research experiment is not an OpenAI publication. ChatGPT 6.3 Astra was the lead AI research system.

[Read the paper](Binary-MM.pdf) · [One-page summary](Specialist-summary.pdf) · [Download the evidence](Binary-MM-supplement.zip) · [LaTeX and BibTeX](Binary-MM-source.zip)

How many two-input AND gates are necessary to compute every entry of a binary matrix product if XOR, constants and copying are free? The circuit may reuse any earlier AND result. Correctness is required only on Boolean inputs.

The arguments are offered for scrutiny. They have received AI review and computational checks. No human specialist has independently verified the Boolean proofs. The coordinator has no background in mathematics and cannot certify the results.

## Claims to check

Write G(n) for the minimum number of AND gates for a pair of n × n matrices, and R(n) for the exact bilinear rank over F₂. The coefficients below are proposed lower bounds on the limit inferior of G(n)/n².

| Argument | Coefficient | Assumption |
| --- | --- | --- |
| Theorem 1 | 2.0575 | Self-contained |
| Theorem 2 | 9/4 | R(n)/n² tends to infinity |
| Theorem 3 | 2 + 3√3/16 ≈ 2.32476 | Same rank assumption |

Corollary 4 applies the third result using the rank bound from the [OpenAI preprint of 24 November 2026](https://github.com/openai/math/blob/231fff3d84657fd4e36282e32c099d048bbe6b68/preprints/The-matrix-multiplication-exponent-is-nine-fourths-November-24-2026/paper.pdf). The Lean replay covers the external binary rank premise only. The Boolean proofs are written arguments. The draft makes no claim of a superquadratic lower bound for unrestricted circuits.

## Where a reviewer can help

- **Section 3.2** — Does the same sample work for every subspace needed later in the argument?
- **Sections 5.2–5.4** — Do the restrictions and dimension estimates remain valid when linear constraints mix both matrix inputs?
- **Appendix C** — Does the formal rank statement match the premise used by the Boolean proof?

## Questions and corrections

Use [GitHub Issues](https://github.com/breadslightlystale/binary-matrix-multiplication/issues) for questions, objections, counterexamples and prior work. A short report is enough. You do not need to edit LaTeX.

- For a proof objection, include the draft version, page, lemma or equation and the first step you dispute.
- For a prior result, give a reference and the closest theorem or section.
- For a failed test, include the command and relevant output. Remove personal information before posting.

The maintainer coordinates the experiment and has no background in mathematics. The maintainer may ask the AI systems to investigate a report and will distinguish their assessments from independently checked corrections. Only include information you are comfortable making public.

Pull requests are welcome for typographical errors and script fixes. Please open an issue first for a proposed change to the mathematical argument.

## Reproducing the checks

Download the supplement, extract it and open its README. S1 contains finite tests and negative controls. S2 checks the constants and printed tables. S3 contains the Lean statement, dependency information, recorded output and replay instructions. The finite tests alone cannot establish an asymptotic lower bound.

The source archive contains build instructions for pdfLaTeX and BibTeX. The [change record](CHANGES.md) traces the development of the arguments. The [reference checks](CITATIONS.md) document the bibliography. The root [checksums](SHA256SUMS) cover the distributed files. The two archives also include internal checksums.

## Research history

A human coordinator asked ChatGPT Astra 6.2 to identify open problems with independently verifiable solutions. An earlier investigation studied small rectangular matrix products. On 12 December 2026 the coordinator resumed that line with ChatGPT 6.3 Astra, the lead research system for the square-matrix work. Sol contributed to the research and drafting, Gemini to problem formulation and Claude to review. The coordinator organised exchanges and requested checks. Page 19 gives the full disclosure.

Model names identify the tools used. Their inclusion implies no endorsement by the providers.
