# Probe Geometry and the Cost of Quantum Gate Certification

Ruge Lin and Guangxi Li · [arXiv:2611.40682v1](https://arxiv.org/abs/2611.40682v1) · 30 November 2026

## When does a small probe loss certify a quantum gate?

A suitable pair of pure-state probes identifies a qubit gate exactly if both survive with certainty. In the [worked qubit example](science/worked_example.md), their mean loss grows quadratically with the strength of a weak dissipative error. A third probe detects the same error at first order. The example connects those survival losses to the cost of certifying a register of independent qubit channels.

[Read the paper](science/paper/README.md) · [Learn the project](#learn-the-project) · [Review the argument](review/README.md) · [Verify and reproduce](#verify-and-reproduce)

## Main results

Mayer and Knill asked when a menu that identifies the gate also gives a linear guarantee at small nonzero loss. The answer depends on which operators have every probe ray as a right eigenvector. A positive operator variance gap gives the sharp global linear coefficient. Optimizing the gap over probe weights gives the leading certification cost for a fixed menu.

| Paper result | What it establishes |
|---|---|
| [Theorem 1](science/paper/section-03.md#theorem-1) and [Corollary 1](science/paper/section-03.md#corollary-1) · Sharp robustness | The common right-eigenoperator criterion separates the linear and square-root regimes for identifying menus. When the variance gap $`\mu_S`$ on traceless complex operators is positive, the sharp global coefficient is $`C_S=1/[(d+1)\mu_S]`$. |
| [Theorem 2](science/paper/section-04.md#theorem-2) · Probe design | For arbitrary positive weights on $`d\lt N\le d^2`$ distinct rays, $`C_S\ge d(N-1)/[(d+1)(N-d)]`$. Uniform equiangular tight frames attain equality whenever they exist. |
| [Proposition 1](science/paper/section-05.md#proposition-1) · Noise promises | Every connected spanning menu has a sharp linear bound for unital channels. A quantitative nonunitality budget controls the crossover to square-root robustness. |
| [Theorem 3](science/paper/section-06.md#theorem-3) · Optimal call count | At fixed dimension and menu with ideal target-output projectors, a positive optimized gap $`\mu_*`$ gives the optimal asymptotic call count $`\log(1/\alpha)/[(d+1)\mu_*\delta]`$ as $`\delta`$ and $`\alpha`$ jointly vanish. The converse allows adaptive classical choices of fresh probes and collective output measurements. |
| [Theorem 4](science/paper/section-07.md#theorem-4) and [Table I](science/paper/section-07.md#table-1) · Two versus three global probes | With a product-unitary target and an exact product of $`n`$ qubit channels, the third specified probe changes the optimal whole-register call order from $`n\delta^{-2}\log(1/\alpha)`$ to $`\delta^{-1}\log(1/\alpha)`$, uniformly in $`n`$. |

## Read the science

Read the [full arXiv v1 article](science/paper/README.md) or open the [arXiv PDF](https://arxiv.org/pdf/2611.40682v1). To find a specific equation, statement, table, or reference, use the [paper map](review/PAPER_MAP.md). The [companion science pages](science/README.md) give a topic-based route through the proofs and [related work](references/RELATED_WORK.md).

The target is unitary. The alternative can be any fixed completely positive, trace-preserving (CPTP) channel whose Haar-average infidelity on the full system is at least $`\delta`$. For each call, the verifier chooses a classical label and prepares the corresponding fresh probe independently of retained memory given that label. The same memoryless channel acts on the probe once. The verifier can keep the outputs for a collective measurement.

The call count is a worst-case cap. A SWAP comparison uses one fresh trusted pure copy of the target output per call and preserves the precision exponents. Its sufficient leading call bound is twice the bound for ideal target-output projectors.

One whole-register call in the product application invokes all $`n`$ local channels once. A budget of $`T`$ whole-register calls therefore uses $`nT`$ local invocations. The [interpretation notes](science/interpretation.md) track preparation costs, noisy baselines, and the implications for training.

## Learn the project

The reading guide follows **John Watrous, *The Theory of Quantum Information* (2018)**. The [Watrous bridge](learning/WATROUS_BRIDGE.md) points to sections of the author's standard-layout pre-publication version and translates the notation. It connects that material to the operator gap, the physical noise witness, the certification converse, and the product-channel result. It also distinguishes root from squared fidelity and spells out which inputs the verifier can prepare.

The [30-milestone map](learning/MILESTONES.md) starts with **13 milestones** on states, channels, and the certification experiment. The next **17** connect the operator mechanism to optimal resource bounds. Each milestone states the question to answer and what to understand, identifies the preceding milestones it uses, and explains how it fits with the argument and its sources.

The same map serves every reader and is independent of personal assessment records. Use it with the bridge to study at your own pace, or go to the [scientific map](science/README.md) for the proofs.

## Verify and reproduce

The [NumPy script](verification/check_math.py) checks explicit Kraus channels, spectra, sharp-coefficient limits, and product formulas. The recorded run passed **234 finite checks in 26 groups**. The [verification guide](verification/README.md) gives the environment, seed, tolerances, and coverage.

From the repository root:

```bash
python3 -m pip install -r verification/requirements.txt
python3 verification/check_math.py
```

Finite checks corroborate explicit constructions. Universal and adaptive optimality statements rely on the written proofs.

The [reviewer guide](review/README.md) pairs each result with its proof and finite evidence. [Reproduce Table I](verification/Graph/README.md#reproduce-the-manuscript-table) or inspect the supplementary plots of the [qubit error mechanism](verification/Graph/output/mechanism.pdf) and the [finite register call bounds](verification/Graph/output/certification.pdf).

## Citation

Ruge Lin and Guangxi Li, *Probe Geometry and the Cost of Quantum Gate Certification* (2026), [arXiv:2611.40682v1](https://arxiv.org/abs/2611.40682v1) [quant-ph]. See [CITATION.cff](CITATION.cff) for machine-readable citation metadata.

```bibtex
@misc{lin2026probegeometry,
  title = {Probe Geometry and the Cost of Quantum Gate Certification},
  author = {Lin, Ruge and Li, Guangxi},
  year = {2026},
  eprint = {2611.40682v1},
  archivePrefix = {arXiv},
  primaryClass = {quant-ph},
  url = {https://arxiv.org/abs/2611.40682v1}
}
```

For questions about the article, feel free to contact Ruge Lin at [gogoko699@gmail.com](mailto:gogoko699@gmail.com).

## License

Repository code is available under the [MIT License](LICENSE). The article retains its authors’ copyright. The [arXiv distribution license](https://arxiv.org/licenses/nonexclusive-distrib/1.0/) applies to the preprint on arXiv.
