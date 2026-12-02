# Probe Geometry and the Cost of Quantum Gate Certification

Ruge Lin and Guangxi Li · [arXiv:2611.40682v1](https://arxiv.org/abs/2611.40682v1) · 30 November 2026

This project is an ongoing collaboration.

## When does a small probe loss certify a quantum gate?

A set of pure probes can identify a target unitary exactly and give a square-root guarantee at small nonzero loss. Mayer and Knill asked which identifying menus give a linear guarantee. The criterion is that every operator having all probe rays as right eigenvectors must be scalar. The operator variance gap gives the **sharp global linear coefficient** when the criterion holds. A dissipative channel family attains the square-root order in the other identifying menus.

[Read the paper](science/paper/README.md) · [Learn the project](#learn-the-project) · [Verify and reproduce](#verify-and-reproduce) · [Review the results](review/README.md)

## Main results

The paper presents four theorems, one corollary, and one proposition. The [reviewer route](review/README.md) connects each numbered result to its supporting arguments and checks.

| Question | Result |
|---|---|
| What does exact identification guarantee at small nonzero loss? | A sharp classification: nonidentifiability, square-root robustness, or linear robustness. The distinction is proved through the common right-eigenoperator algebra. |
| What is the best linear coefficient for a fixed weighted ensemble? | $`C_S=1/[(d+1)\mu_S]`$, where $`\mu_S`$ is the variance gap on traceless complex operators. The bound is attained asymptotically by physical CPTP perturbations. |
| How many pure probes are needed for a good coefficient? | For arbitrary weights and imbalance, $`C_S\ge d(N-1)/[(d+1)(N-d)]`$ when $`d\lt N\le d^2`$. Equality requires a uniform equiangular tight frame and is attained when one exists. |
| What determines the optimal call count? | For fixed dimension and menu, a positive optimized variance gap $`\mu_*`$ gives the exact leading coefficient $`1/[(d+1)\mu_*]`$ as the infidelity threshold and decision error jointly vanish. The upper bound uses ideal target-output projectors. The converse covers adaptive classical selection of fresh probes and collective measurement of retained outputs. |
| What changes for unital hypotheses? | Every connected spanning menu has a sharp linear bound. A quantitative nonunitality budget gives the crossover to square-root robustness. |
| What does a third global probe buy? | For a product-unitary target and an exact product of $`n`$ qubit channels, the two specified global product probes need order $`n\delta^{-2}\log(1/\alpha)`$ whole-register calls. Adding the third specified probe reduces the order to $`\delta^{-1}\log(1/\alpha)`$, uniformly in $`n`$. Each call applies all $`n`$ local channels once. |

## Read the science

Read [the full arXiv v1 article](science/paper/README.md), including its appendices and references, or open the [arXiv PDF](https://arxiv.org/pdf/2611.40682v1). The [paper map](review/PAPER_MAP.md) links numbered sections, statements, equations, and references to their Markdown locations. The [companion science pages](science/README.md) expand the arguments, and the [related-work notes](references/RELATED_WORK.md) trace the scope of the sharp global linear coefficient and the finite-error frontier.

The target is unitary, and the implementation may be any completely positive, trace-preserving (CPTP) channel. Certification compares the exact target with a fixed alternative whose Haar-average infidelity on the full system is at least $`\delta`$. Each call uses the same memoryless channel once on a fresh probe selected by a classical label. Conditional on that label, the preparation is independent of retained memory. Outputs may be stored and measured collectively. The call count is a worst-case cap. With one fresh trusted pure target copy per call, SWAP comparison preserves the precision exponents with a sufficient leading call bound twice that of the ideal-projector protocol.

The [interpretation notes](science/interpretation.md) explain the relationship to training, preparation costs, noisy baselines, and the stronger assumptions of the product-channel application.

## Learn the project

The single educational anchor is **John Watrous, *The Theory of Quantum Information* (2018)**. The [Watrous bridge](learning/WATROUS_BRIDGE.md) identifies relevant sections of the author's standard-layout pre-publication version, translates the notation, and connects the textbook foundations to the operator gap, physical noise witness, certification converse, and product-channel application. Root versus squared fidelity and the restricted input-access model are kept explicit.

The [30-milestone map](learning/MILESTONES.md) contains **13 background/preliminaries milestones** and **17 narrative/innovation milestones**. It moves from individual states and channels to the complete experiment, then from the operator mechanism to optimal resource laws. Each milestone includes a central question, an understanding target, earlier dependencies, a conceptual connection, and scientific source pointers.

The map is common to all readers and independent of personal assessment records. Use it with the bridge for self-directed study, or follow the [scientific map](science/README.md) directly for the proofs.

## Verify and reproduce

The analytical proofs are accompanied by a [NumPy verification script](verification/check_math.py). It checks the explicit Kraus channels, spectra, sharp-coefficient limits, and product formulas. The recorded run passed **234 finite checks in 26 groups**; its environment, seed, tolerances, and coverage are documented in [Verification](verification/README.md).

From the repository root:

```bash
python3 -m pip install -r verification/requirements.txt
python3 verification/check_math.py
```

Finite checks corroborate explicit constructions. Universal and adaptive optimality statements rely on the written proofs.

The [table reproduction recipe](verification/Graph/README.md#reproduce-the-manuscript-table) evaluates all five rows of the manuscript's call-count table with the same generator used for the [companion plots](verification/Graph/README.md).

## Citation

Ruge Lin and Guangxi Li, *Probe Geometry and the Cost of Quantum Gate Certification* (2026), [arXiv:2611.40682v1](https://arxiv.org/abs/2611.40682v1) [quant-ph]. See [CITATION.cff](CITATION.cff) for machine-readable citation metadata.

For questions about the article, feel free to contact Ruge Lin at [gogoko699@gmail.com](mailto:gogoko699@gmail.com).

## License

Repository code is available under the [MIT License](LICENSE). The article retains its authors’ copyright. The [arXiv distribution license](https://arxiv.org/licenses/nonexclusive-distrib/1.0/) applies to the preprint on arXiv.
