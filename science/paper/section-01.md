<a id="section-i"></a>
<a id="main-introduction"></a>

# I. Introduction

[Paper contents](README.md)

Full process tomography reconstructs a channel from tomographically complete data [[1](references.md#reference-1)]. Gate certification can use a smaller set of inputs, but the number of available settings alone does not determine its cost. A menu that identifies the target exactly may respond weakly to small errors and require many repetitions. This paper relates that repetition cost to the geometry of a prescribed finite menu of pure probes.

A verifier tests a memoryless device meant to implement a known unitary gate, using one freshly prepared pure input from the menu per call. The output can be tested by projection onto its ideal ray; the failure probability is the probe’s survival loss. Our accuracy criterion is Haar-average gate infidelity, the loss averaged uniformly over all pure inputs. Certification distinguishes the exact target from any fixed implementation whose average infidelity is at least $`\delta`$, with both decision errors bounded by $`\alpha`$. We count the worst-case number of device calls.

Consider testing a qubit channel on $`\lvert 0\rangle`$ and $`\lvert +\rangle =(\lvert 0\rangle +\lvert 1\rangle )/\sqrt2`$. If both rays survive exactly, the channel is the identity. A weak dissipative error can still cause survival loss to grow quadratically with its strength while average gate infidelity grows linearly. Testing $`\lvert 1\rangle`$ reveals the same error at first order. With ideal output comparisons, a risk of order $`\delta`$ in this family produces a failure signal of order $`\delta^2`$ with two probes and of order $`\delta`$ with three.

<a id="the-exponent-question-and-earlier-verification-bounds"></a>

### The exponent question and earlier verification bounds.

Mayer and Knill proved that pure probes identify a unitary exactly when they span the system and their overlap graph is connected. For such a set, their general bound on process infidelity is $`O(\sqrt{\varepsilon})`$ when every probe has survival loss at most $`\varepsilon`$. They found linear bounds for equiangular tight frames and asked which property of the inputs determines this change of exponent [[2](references.md#reference-2)].

Common right-eigenoperators send each probe vector to a multiple of itself; their eigenvalues may differ between rays. Under a common per-probe tolerance, the Trureturing project establishes that an identifying menu has linear small-error robustness exactly when every such operator is scalar, and provides a Lean formalization [[3](references.md#reference-3)]. A nonscalar operator supplies a dissipative direction with square-root scaling. At fixed positive sampling weights, the weighted mean loss used here has the same exponents. Theorem [1](section-03.md#theorem-1) and Corollary [1](section-03.md#corollary-1) give the sharp weighted form used in our design and certification results.

Zhu and Zhang’s formulation of process verification covers arbitrary weighted input ensembles; their spectral bounds apply to balanced ensembles [[4](references.md#reference-4)]. For a balanced ensemble with a positive preparation gap, ideal output projectors already give a linear loss-to-risk bound; our variance gap in this case equals their preparation gap divided by $`d`$. Their framework also identifies projective $`2`$-designs as optimal verification ensembles. Li et al. characterized minimal identifying sets and studied the minimum number of experimental settings [[5](references.md#reference-5)]. These results separate the choice of input settings from the repetitions needed for reliable verification.

<a id="optimal-probe-design-and-certification-cost"></a>

### Optimal probe design and certification cost.

The operator variance gap measures the weakest response of the probes to an error direction. For $`d\lt N\le d^2`$ distinct rays, Theorem [2](section-04.md#theorem-2) bounds this gap over all sampling weights and mean input states. Equality forces uniform weights and an equiangular tight frame. Uniform ETFs attain the bound whenever they exist, establishing Mayer and Knill’s fixed-size design conjecture for the optimal linear coefficient under mean probe loss.

For a fixed dimension and menu with a positive optimized gap, Theorem [3](section-06.md#theorem-3) identifies the optimal leading call count with ideal target-output projectors as $`\delta`$ and $`\alpha`$ jointly tend to zero. Its converse covers adaptive classical choices of fresh probes and collective measurements on retained outputs by constructing one channel that is hard to distinguish from the target on every available input.

Theorem [4](section-07.md#theorem-4) gives a register-wide consequence. For a product-unitary target and exact products of $`n`$ qubit channels, the two global strings built from $`\lvert 0\rangle`$ and $`\lvert +\rangle`$ require order $`n\delta^{-2}\log(1/\alpha)`$ calls. Adding $`\lvert 1\rangle ^{\otimes n}`$ reduces this to order $`\delta^{-1}\log(1/\alpha)`$. Each call applies all $`n`$ local channels once.

Several earlier constructions provide benchmarks for these bounds. Complementary classical fidelities control process fidelity using two mutually unbiased bases [[6](references.md#reference-6)]. Reich et al. proposed basis-plus-superposition inputs for gate characterization [[7](references.md#reference-7)], and Fiurášek and Sedlák obtained a tight finite-error bound for the two-qubit construction [[8](references.md#reference-8)]. Baldwin et al. studied economical tomography under unitary and near-unitary assumptions [[9](references.md#reference-9)]. Black-box certification of a known unitary has also been studied using trace-norm separation of Choi states [[10](references.md#reference-10)] and diamond-norm separation [[11](references.md#reference-11)].

Cao and Bai obtain copy-complexity transitions for Haar-typical pure-state targets under local product measurements [[12](references.md#reference-12)]. Savadatti and Zhang analyze physical fidelity bounds from uncertain Pauli data and optimize shot allocation for fixed certificates [[13](references.md#reference-13)].

Fidelity objectives are also used in supervised quantum learning [[14](references.md#reference-14)] and variational quantum compiling [[15](references.md#reference-15)]. Caro et al. give bounds on statistical generalization from random training data [[16](references.md#reference-16)]. They also relate locally scrambled input distributions to Haar risk for unitary learning [[17](references.md#reference-17)]. Our loss-transfer bounds apply to arbitrary completely positive, trace-preserving (CPTP) implementations. For a learned gate, certification uses fresh observations once training has fixed the candidate channel.
