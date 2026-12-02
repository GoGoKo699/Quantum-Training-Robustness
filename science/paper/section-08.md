<a id="section-viii"></a>
<a id="main-discussion"></a>

# VIII. Statistical precision and resources beyond gate calls

[Paper contents](README.md)

Threshold-based gate verification can allow failures under the good hypothesis and has been demonstrated with local operations [[42](references.md#reference-42)]. Let $`q=\epsilon_S`$ be the rejection probability of a randomized survival test. Suppose $`q\le\theta m`$ for a good channel and $`q\ge m`$ for a bad channel, with fixed $`0\le\theta\lt 1`$ and $`0\lt m\le1`$. Reject when the observed failure frequency exceeds $`(1+\theta)m/2`$. Both errors are at most $`\alpha`$ after

<a id="equation-40"></a>
<a id="main-shrinking-tolerance"></a>

**(40)**

```math
\left\lceil\frac{8\log(1/\alpha)}{(1-\theta)^2m}\right\rceil
```

independent trials (Appendix [E 10](appendix-e.md#heading-e-10)). The loss bounds give $`m`$ of order $`\delta`$ in the linear regime and $`\delta^2`$ in the singular identifying regime. Allowing the good channel’s survival loss to shrink on this scale preserves the respective precision exponents.

The situation changes around a fixed noisy baseline. Take depolarizing channels whose Haar infidelities are $`r_0`$ and $`r_0+\delta`$, keeping $`0\lt r_0\lt (d-1)/d`$ fixed and taking $`\delta>0`$ sufficiently small. At infidelity $`r`$, a pure input $`P`$ is mapped to $`(1-r)P+r(I-P)/(d-1)`$. The two outputs commute; their squared fidelity has a quadratic deficit whose coefficient, $`1/[4r_0(1-r_0)]`$, is one quarter of the classical Fisher information at $`r_0`$ [[43](references.md#reference-43)]. On any menu, the adaptive converse gives

<a id="equation-41"></a>
<a id="main-noisy-baseline"></a>

**(41)**

```math
T=\Omega\!\left(r_0(1-r_0)\delta^{-2}\log(1/\alpha)\right)
```

for distinguishing this pair, uniformly for $`0\lt \alpha\le\alpha_*\lt 1/2`$ at fixed $`\alpha_*`$ (Appendix [E 11](appendix-e.md#heading-e-11)).

With one fresh trusted pure target copy per call, a SWAP comparison of $`\sigma_i=\mathcal V(P_i)`$ with $`\tau_i=UP_iU^\dagger`$ gives the antisymmetric outcome with probability $`(1-\mathrm{Tr}\sigma_i\tau_i)/2=e_i/2`$ [[44](references.md#reference-44)]. Rejecting whenever this outcome occurs preserves both precision exponents. Twice the leading call bound of the ideal-projector protocol suffices (Appendix [E 9](appendix-e.md#heading-e-9)).

Direct fidelity estimation samples observables [[45](references.md#reference-45), [46](references.md#reference-46)], and randomized benchmarking infers error from sequence decay [[47](references.md#reference-47)]. With a dimension assumption, repeated gate sequences can certify a qubit phase gate with inverse-infidelity sample complexity [[48](references.md#reference-48)]. Miklin et al. use repeated sequences to certify a qubit $`\sqrt{X}`$ gate up to a unitary change of basis, with uncharacterized preparation and readout in a time-independent qubit model [[49](references.md#reference-49)]. The present call bounds concern one pass through the fixed device per fresh probe.

With ideal input preparations and target-output projectors, Theorem [3](section-06.md#theorem-3) gives the general leading-coefficient limit at fixed dimension and fixed finite menu with a positive optimized gap. Each probe is prepared independently of the verifier’s retained memory conditional on its classical label, then passes once through the same memoryless channel. Theorem [4](section-07.md#theorem-4) additionally assumes a product-unitary target and exact tensor factorization of the relative channel across qubits. That promise makes both product-probe survival probabilities and entanglement fidelities factor across sites, yielding call orders uniform in the register size. The exact leading coefficient in this product model is stated at fixed $`n`$.

Further questions concern the exact finite-error envelope $`W_S(\varepsilon)`$ for general menus and the optimal certification costs away from the small-error limit. The global linear inequality and finite call bounds constrain these quantities. Their full shapes can depend on the ensemble. Other directions include taking joint limits in dimension and precision, comparing with imperfect reference states, and deriving bounds on the effects of departures from exact product structure or independence between calls.
