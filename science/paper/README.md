<a id="paper-title"></a>

# Probe Geometry and the Cost of Quantum Gate Certification

[Ruge Lin](https://orcid.org/0000-0002-9297-7622)<sup>1</sup> and [Guangxi Li](https://orcid.org/0009-0009-5481-2411)<sup>2</sup>

<sup>1</sup> Thrust of Artificial Intelligence, Information Hub, The Hong Kong University of Science and Technology (Guangzhou), Guangzhou 511453, China

<sup>2</sup> Quantum Science Center of Guangdong-Hong Kong-Macao Greater Bay Area, Shenzhen 518045, China

Both authors contributed equally to this work.

Corresponding author: [liguangxi@quantumsc.cn](mailto:liguangxi@quantumsc.cn).

[arXiv:2611.40682v1](https://arxiv.org/abs/2611.40682v1) · [PDF](https://arxiv.org/pdf/2611.40682v1) · [TeX source](https://arxiv.org/src/2611.40682v1)

[Worked example](../worked_example.md) · [Companion science](../README.md) · [Reviewer guide](../../review/README.md) · [30 learning milestones](../../learning/MILESTONES.md) · [Repository home](../../README.md)

<a id="abstract"></a>

## Abstract

We relate the geometry of a finite menu of pure probes to the optimal cost of quantum gate certification. For $`d\lt N\le d^2`$ distinct probes in dimension $`d`$, we bound the operator variance gap $`\mu_S`$ over all sampling weights and mean input states; equality holds exactly for uniform equiangular tight frames. A positive gap gives the sharp global coefficient $`1/[(d+1)\mu_S]`$ relating mean probe loss to Haar-average gate infidelity. Let $`\mu_*`$ denote the gap optimized over sampling weights. For a memoryless device and ideal target-output tests, a positive optimized gap gives an optimal worst-case call count asymptotic to $`\log(1/\alpha)/[(d+1)\mu_*\delta]`$. The infidelity threshold $`\delta`$ and allowable decision error $`\alpha`$ approach zero jointly, with dimension and menu fixed. The converse covers adaptive classical choices of fresh probes and collective measurements on retained outputs. For a product-unitary target and exact products of $`n`$ qubit channels, we exhibit menus of global product probes for which adding a third probe changes the optimal call count from order $`n\delta^{-2}\log(1/\alpha)`$ to order $`\delta^{-1}\log(1/\alpha)`$.

## Main text

- [I. Introduction](section-01.md#section-i)
- [II. The certification task and a two-probe obstruction](section-02.md#section-ii)
- [III. The linear-versus-square-root transition](section-03.md#section-iii)
- [IV. Probe design at fixed menu size](section-04.md#section-iv)
- [V. How a noise promise changes the survival signal](section-05.md#section-v)
- [VI. Optimal call counts for a fixed menu](section-06.md#section-vi)
- [VII. Two versus three global probes for independent qubits](section-07.md#section-vii)
- [VIII. Statistical precision and resources beyond gate calls](section-08.md#section-viii)
- [IX. Conclusion](section-09.md#section-ix)

- [Acknowledgments](section-09.md#acknowledgments)
- [Use of artificial intelligence](section-09.md#use-of-artificial-intelligence)
- [Data availability](section-09.md#data-availability)

## Appendices

- [Appendix A: Operator geometry and sharp robustness](appendix-a.md#appendix-a)
- [Appendix B: Probe geometry, exact witnesses, and sampling weights](appendix-b.md#appendix-b)
- [Appendix C: Optimal support bound for arbitrary weighted ensembles](appendix-c.md#appendix-c)
- [Appendix D: Unitality and the nonunitality frontier](appendix-d.md#appendix-d)
- [Appendix E: Adaptive certification and its exact precision coefficient](appendix-e.md#appendix-e)
- [Appendix F: Uniform bounds for independent qubit channels](appendix-f.md#appendix-f)

[References](references.md#references)
