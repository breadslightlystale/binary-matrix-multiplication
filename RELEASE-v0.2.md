# A coefficient of three for unrestricted binary matrix multiplication

**v0.2 · AI-generated research draft for independent review · 12 December 2026**

This follow-up to [v0.1](https://github.com/breadslightlystale/binary-matrix-multiplication/releases/tag/v0.1) raises the proposed leading lower-bound coefficient for unrestricted binary matrix multiplication from approximately 2.32476 to **3**, under the same assumption that exact bilinear rank divided by the number of output bits tends to infinity.

The circuit may reuse any earlier AND result, including in both operands of a later gate. XOR, constants and copying are free. The new argument counts almost all input dimensions separately from the gates that first supply independent answers. It gives a quadratic lower bound and leaves the growth rate above that open.

The main proof ends on page 9. Further results cover projected answers, several products with shared inputs and a structural bound on unmarked gates. The review record explains the correction for unbalanced graphs. The earlier paper and its evidence remain available.

The release includes Three.pdf, a one-page summary, LaTeX and BibTeX sources, and a supplement with five reproducible checks. The earlier Lean evidence concerns the external rank estimate only. Independent review of Lemmas 2 and 4 and the count in Section 6 would be particularly useful. Please send questions and corrections through [GitHub Issues](https://github.com/breadslightlystale/binary-matrix-multiplication/issues).

ChatGPT 6.3 Astra was the lead AI research system. This independent experiment is not an OpenAI publication.
