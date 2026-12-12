# Adversarial review brief for Three v0.2

Try to disprove the finite implication (1). Treat it as an unverified claim. Read the complete manuscript and sources, and write down your own verdict before consulting previous reviews. Treat the rank inequality in (1) as a hypothesis. The formal arithmetic gate bound does not apply directly to a circuit that only needs to agree on binary inputs.

## Main proof

1. **Find a bad choice.** Distinguish an arbitrary maximum selection from one adapted to a subspace. Prove or refute span containment through shortest-path exchanges with loops, repeated endpoints, zero pairs and unused indices. Try to invalidate (2) by changing the order of the choices.
2. **Attack the rank bound.** Construct circuits where both operands use preceding nonlinear values and the exchange path runs against circuit order. Allow cancellation of high degrees in a vector readout. Check every maximum kernel, including those with an empty exposed set. Seek a case where the directions giving slices of rank at most one fail to span. A count of the dimension of the span of the slices themselves is insufficient.
3. **Track both arguments.** Write out the linear sections on the sum of kernels and its projections, including mixed inputs. Check the annihilator probability, the common multipliers for all masks, the transpose and the tiling bound. Try to make the selected rectangle depend on the very kernel chosen later. Determine exactly which inequalities hold for the larger retained space.
4. **Break the scan.** Force a skipped mark with a nonzero affine correction. Mix bases on successive restrictions. Consider an earlier retained gate that becomes redundant and a final gate that triggers a reset. Recover each original value using only earlier available signals on the whole current rectangle. Track the direct forms before and after each step and rederive (13) and (14) without choosing one universal optimiser.
5. **Check every scale.** Audit the ceiling and floor for real parameters, strict inequalities, zero and thin mask spaces, and tiling in all dimensions. Derive (15) and its contrapositive. Separate any claim requiring an external rank result from the finite implication.

## Extensions

- **Theorems 2–3.** Try a space whose support depends on a very small set of masks. Check both linear sections and all ranks in (18). Do the conditional estimates work for adversarial histories and odd sample sizes? Can one retained space satisfy (19) simultaneously for all the necessary projections? Distinguish uniform error in units of $n^2$ from relative error.
- **Theorem 4.** Use stars with orders much larger than $1/\varepsilon$ on either side, then graphs with overlapping neighbourhoods. Allow the final bases to mix vertex blocks. Check the dimensions actually retained, independence of the chosen blocks and the order of limits for growing families. Distinguish a counterexample to an intermediate instruction from one satisfying the rank premise and contradicting (20).
- **Theorem 5.** Use cancellations that change the direct parts of many unmarked operands. Compare the two scans on the same fixed prefix before and after restriction. Try to violate either side of (22). Test repeated restrictions at the same original index. Determine what would fail if a single indeterminate were shared by all pairs, or if an earlier gate were silently rewritten.

## Reporting

Give a verdict separately for each theorem. For any failure, report the earliest disputed implication, the exact assumptions, a witness if possible and whether the statement can be repaired. Distinguish tests reproduced from the package from genuinely separate checks. Document at least one negative control. Check the external rank input directly against the cited statement. Assess prior work only after fixing the circuit model. Do not infer correctness or priority from agreement between AI reviews.
