# References and scope of the checks

**Three v0.2 · 12 December 2026**

The paper numbers references by first appearance. The BibTeX file in the source archive retains the pinned revisions used for the earlier project references. Live repository pages can change.

| Paper reference | Source | What was checked |
| --- | --- | --- |
| 1 | [Binary-MM v0.1](https://github.com/breadslightlystale/binary-matrix-multiplication/releases/tag/v0.1) · [commit a6a8216](https://github.com/breadslightlystale/binary-matrix-multiplication/commit/a6a8216f1fef66702ab82a668ecd57ff556fade4) | The first paper's Theorems 1 and 3, Lemma 3 in Section 2.3, Appendix C, research provenance, repository file list and seven published checksums. |
| 2 | OpenAI, [The matrix multiplication exponent is nine fourths](https://github.com/openai/math/blob/231fff3d84657fd4e36282e32c099d048bbe6b68/preprints/The-matrix-multiplication-exponent-is-nine-fourths-November-24-2026/paper.pdf), 24 November 2026 | The authors' [statement](https://github.com/openai/math/blob/main/preprints/The-matrix-multiplication-exponent-is-nine-fourths-November-24-2026/build/intro.tex) and [proof of the rank corollary](https://github.com/openai/math/blob/main/preprints/The-matrix-multiplication-exponent-is-nine-fourths-November-24-2026/build/consequences.tex) give the required lower bound for exact rank. The Boolean transfer uses none of the formal gate lower bounds directly. |
| 3 | Amir Shpilka, [Lower bounds for matrix product](https://doi.org/10.1137/S0097539702405954), SIAM J. Comput. 32 (2003), 1185–1200 | The [author's preprint](https://arxiv.org/abs/cs/0201001) defines quadratic circuits with product gates taking two linear functions. The binary coefficient three applies to this restricted class and the bilinear subclass. |
| 4 | Yuki Obuchi, [Multiplicative complexity of matrix multiplication over F₂ exceeds 2n²](https://doi.org/10.5281/zenodo.24809595), 4 December 2026 | The [repository](https://github.com/ObuchiYuki/f2-matmul-and-complexity) states the unrestricted model. Theorem 1 gives a strict coefficient 257/128 for $n\ge10^6$. The separate Lean result there is Theorem 2. |
| 5 | Yuki Obuchi, [Bilinear maps in fewer AND gates than rank](https://doi.org/10.5281/zenodo.24560511), November 2026 | The [repository](https://github.com/ObuchiYuki/bilinear-mc-gap) distinguishes unrestricted AND cost from quadratic complexity and bilinear rank. The comparison concerns other bilinear maps. The source archive uses the project’s earlier pinned citation. |
| 6 | R. Rado, [A theorem on independence relations](https://doi.org/10.1093/qmath/os-13.1.83), 1942 | The [publisher](https://academic.oup.com/qjmath/article-abstract/os-13/1/83/1520949) gives volume os-13(1), pages 83–89. Background for independent representatives. |
| 7 | Jack Edmonds and D. R. Fulkerson, [Transversals and matroid partition](https://doi.org/10.6028/jres.069B.016), 1965 | [NIST paper](https://nvlpubs.nist.gov/nistpubs/jres/69B/jresv69Bn3p147_A1b.pdf), volume 69B(3), pages 147–153. Background for transversal theory. Lemma 1 includes its own span-preserving exchange proof. |

## What the earlier Lean audit covers

In the v0.1 supplement, `S3/scripts/F2.lean` defines the field as `ZMod 2`. The coordinate and minimality declarations use a swap in the output indices to match ordinary matrix multiplication. The finite declaration covers every rank witness for side at least two. The divergence declaration gives the precise limiting hypothesis of Theorem 1.

The v0.2 review compared the two archived binary-rank logs and reran `scripts/checkbuild.py` and `scripts/trust.py` on the original S3 evidence. The records list 592 compiled modules and a kernel replay across eight roots covering 95,220 declarations. These are checks of the archived records. This edition did not repeat that kernel replay. Neither the archived replay nor the new finite checks certify the new Boolean proofs.

## Prior work

The comparison covered the two Obuchi notes, the restricted circuit models in Shpilka, the earlier project release, and targeted searches on unrestricted Boolean multiplicative complexity, XOR–AND circuits, matrix multiplication and bilinear rank. The search did not identify an earlier result with the same unrestricted coefficient and hypotheses. An exhaustive priority check is outside this review.
