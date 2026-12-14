# Matrix multiplication over F₂ in unrestricted XOR–AND circuits

**AI-generated research drafts for independent review · v0.2 · 12 December 2026**

**How many AND gates does binary matrix multiplication require with unrestricted reuse?**

For n by n matrices over GF(2), the first paper proposes an unconditional lower bound of 2.0575 on the limit inferior of the minimum AND count divided by n squared. Theorem 1 of Three raises that bound to 3 assuming the exact bilinear rank divided by n squared tends to infinity. The circuits may use free XOR and arbitrary intermediate Boolean values. The Lean evidence concerns the external rank premise.

**Full proof text** · [Three.tex](Three.tex) ([plain text](https://raw.githubusercontent.com/breadslightlystale/binary-matrix-multiplication/main/Three.tex)) · [Binary-MM.tex](Binary-MM.tex) ([plain text](https://raw.githubusercontent.com/breadslightlystale/binary-matrix-multiplication/main/Binary-MM.tex))

[Versioned release](https://github.com/breadslightlystale/binary-matrix-multiplication/releases/tag/v0.2) · [Citation](CITATION.cff) · [Research index](https://github.com/breadslightlystale)

[Release notes](RELEASE-v0.2.md) · [Adversarial review](Three-review.md) · [Questions and corrections](https://github.com/breadslightlystale/binary-matrix-multiplication/issues)

ChatGPT 6.3 Astra was the lead AI research system. This independent research experiment is not an OpenAI publication.

How many two-input AND gates are needed to multiply two binary matrices when XOR, constants and copying are free? The circuit may reuse any earlier result, and it need only be correct on bit inputs. In particular it may use the identity $x^2=x$ at any wire.

| Paper | Read | Reproduce |
| --- | --- | --- |
| **v0.2** · A coefficient of three for unrestricted binary matrix multiplication | [Paper](Three.pdf) · [One-page summary](Three-summary.pdf) | [Evidence](Three-supplement.zip) · [LaTeX and BibTeX](Three-source.zip) |
| **v0.1** · Matrix multiplication over F₂ in unrestricted XOR–AND circuits | [Paper](Binary-MM.pdf) · [One-page summary](Specialist-summary.pdf) | [Evidence](Binary-MM-supplement.zip) · [LaTeX and BibTeX](Binary-MM-source.zip) |

## What changes in v0.2

Write $G(n)$ for the minimum AND count for two $n$ by $n$ matrices and $R(n)$ for exact bilinear rank over $\mathbb F_2$. Theorem 1 of [the new paper](Three.pdf) gives the following implication for $0<\varepsilon\le 1/4$ and $\varepsilon n\ge12$.

$$
R(n)>2^{20}\varepsilon^{-8}n^2
\quad\Longrightarrow\quad
G(n)\ge (3-10\varepsilon)n^2.
$$

Under the same rank-growth assumption as the earlier two-restriction argument, this raises the lower bound on the limit inferior of $G(n)/n^2$ from approximately **2.32476** to **3**. The separate argument without a rank premise remains in the first paper.

| Result | Lower bound on the limit inferior | Premise |
| --- | --- | --- |
| v0.1, Theorem 1 | 2.0575 | Self-contained |
| v0.1, Theorem 2 | 9/4 | $R(n)/n^2\to\infty$ |
| v0.1, Theorem 3 | $2+3\sqrt{3}/16\approx2.32476$ | Same rank growth |
| **v0.2, Theorem 1** | **3** | Same rank growth |

The [external rank estimate](https://github.com/openai/math/blob/231fff3d84657fd4e36282e32c099d048bbe6b68/preprints/The-matrix-multiplication-exponent-is-nine-fourths-November-24-2026/paper.pdf) gives $R(n)\ge n^{9/4}$. Choosing $\varepsilon=8n^{-1/32}$ gives $G(n)\ge3n^2-80n^{63/32}$ for $n\ge2^{160}$. This threshold describes this particular substitution. The result is a quadratic lower bound. It leaves both a matching upper bound and superquadratic growth unresolved.

## How the new proof works

Mark a gate each time a new independent answer becomes available. Select independent input forms from distinct gates of the prefix. One restriction of the matrix inputs controls every maximum selection. That lets the proof choose a selection adapted to the restriction after the restriction is known. Repeating the process bypasses almost all the marked gates. The remaining gates must account for nearly the full input dimension.

The main proof ends on page 9. The extensions cover arbitrary linear projections of the answers, products sharing input matrices, and a second count using a fixed list of forms.

## Where a reviewer can help

For a fresh adversarial review, start with the [referee brief](Three-referee.md) before reading the previous verdicts.

- **Pages 3–5, Lemmas 1–2** — Do the directions giving slices of rank at most one span the input space for every maximum selection?
- **Pages 6–7, Lemma 4** — Does the same pair of outer spaces control every maximum kernel before the selection is adapted?
- **Pages 8–9, equations (11)–(15)** — Does the count use the direct forms of each gate as actually appended? Does the final estimate cover a restriction after the last gate?
- **Pages 10–14** — Check the simultaneous projection in (19), unequal retained spaces in (20) and fixed-list comparison in (22).

The [review and change record](Three-review.md) describes the correction for unbalanced graphs and the limits of the checks. The [reference notes](Three-citations.md) document the sources. The original [v0.1 release](https://github.com/breadslightlystale/binary-matrix-multiplication/releases/tag/v0.1), [change record](CHANGES.md) and [reference checks](CITATIONS.md) remain available.

## Reproducing the checks

Extract [Three-supplement.zip](Three-supplement.zip), enter the extracted directory and run the following commands.

```sh
sha256sum -c SHA256SUMS
sh verify.sh
```

On macOS use `shasum -a 256 -c SHA256SUMS`. The script uses Python 3.10 or newer and a C++17 compiler. It rebuilds the exhaustive test and compares five outputs with the recorded logs. Build instructions for the paper and summary are in [Three-source.zip](Three-source.zip). The root [checksums](SHA256SUMS) cover the distributed files.

The finite checks test individual steps. The Lean work in the [v0.1 supplement](Binary-MM-supplement.zip), section S3, concerns only the external rank premise. The Boolean proofs have received AI review and remain open to independent specialist scrutiny.

## Questions and corrections

Use [GitHub Issues](https://github.com/breadslightlystale/binary-matrix-multiplication/issues) for objections, counterexamples, questions and prior work. Include the version and the first disputed lemma or equation. For a failed check, include the command and relevant output. Remove personal information before posting. Typographical and code fixes are welcome as pull requests. Please open an issue first for a proposed mathematical change.

## Research history

A human coordinator with no background in mathematics asked ChatGPT Astra 6.2 to identify open problems with independently checkable solutions. The project began with small rectangular products. On 12 December 2026 the coordinator resumed that work with ChatGPT 6.3 Astra, which led the square-matrix investigation. Gemini helped formulate problems, Sol contributed to earlier research and drafting, and Claude reviewed the earlier work.

Claude (Fable) reviewed the main implication of the initial Three draft. Neon and ChatGPT separately reviewed all five results and identified the same gap for unbalanced graphs. The present edition corrects that proof and adds two verification programs. The coordinator organised exchanges and requested checks without independently verifying the mathematics. The full disclosures appear on page 16 of the new paper and page 19 of the first paper. Model names identify the systems used and imply no endorsement by their providers.

The linked TeX files are exact copies of the paper sources in the published archives. For a local build, use the complete source ZIP for the relevant paper. The checksums on this branch include the added files. For the original release, use the manifest at its tag.
