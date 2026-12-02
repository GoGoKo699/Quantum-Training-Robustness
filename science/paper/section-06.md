<a id="section-vi"></a>
<a id="main-certification"></a>

# VI. Optimal call counts for a fixed menu

[Paper contents](README.md)

Fix the allowed rays $`P_1,\ldots,P_N`$. Define $`T_{\mathrm{opt}}(\delta,\alpha)`$ to be the smallest worst-case call cap for the certification task of Sec. [II](section-02.md#section-ii), with both decision errors bounded by $`\alpha`$. A fresh probe is selected classically for each call and sent once through the same memoryless channel. Under the model of Sec. [II](section-02.md#section-ii), the verifier may select labels adaptively, retain arbitrary quantum memory, and measure outputs collectively.

The mean survival loss depends on how often each ray is sampled. Write $`Q_i(A)=\|(I-P_i)A\lvert \psi_i\rangle \|_2^2`$ and let $`\mathsf Q_i`$ represent this form on the traceless Hilbert–Schmidt operator space. The sampling distribution $`p`$ belongs to the simplex $`\Delta_N=\{p\in\mathbb R^N:p_i\ge0,\sum_i p_i=1\}`$, which permits some rays to receive zero weight. The optimized gap and its loss coefficient are

<a id="equation-23"></a>
<a id="main-optimized-gap"></a>

**(23)**

```math
\mu_* =\max_{p\in\Delta_N}\lambda_{\min}
 \left(\left.\sum_i p_i\mathsf Q_i\right|_{\mathrm{Tr} A=0}\right),
 \qquad c=(d+1)\mu_*.
```

<a id="theorem-3"></a>
<a id="thm:certification"></a>

**Theorem 3 (Optimal leading certification cost).**

Suppose $`\mu_*>0`$ and ideal target-output projectors are available. For the permitted verifiers, at fixed dimension $`d`$ and fixed finite menu,

<a id="equation-24"></a>
<a id="main-certification-coefficient"></a>

**(24)**

```math
\lim_{\substack{\delta\to0\\\alpha\to0}}
 \frac{\delta T_{\mathrm{opt}}(\delta,\alpha)}{\log(1/\alpha)}
 =\frac1{(d+1)\mu_*}.
```

The infidelity threshold $`\delta`$ and allowable decision error $`\alpha`$ may tend to zero independently.

The upper bound follows from independent sampling with immediate survival tests. For the converse, we construct one alternative channel that is hard to distinguish on every available input. Appendix [E](appendix-e.md#appendix-e) contains the full argument and the finite-sample bounds.

<a id="heading-vi-a"></a>

## A. Sampling weights and a common hard channel

Strictly positive weights can approach the same optimum by mixing with a positive distribution. If $`\mu_*>0`$, then $`0\lt c\le1`$ and an optimizing distribution gives $`\epsilon_S\ge cR`$.

Draw labels from the optimizing distribution and use the independent all-pass rule of state and process verification [[31](references.md#reference-31), [4](references.md#reference-4)]. Test each device output against its target ray, accepting only if every test passes. The ideal channel always passes; for a bad channel, the false-acceptance probability is at most $`(1-c\delta)^T`$. Thus a sufficient call cap for the all-pass protocol is

<a id="equation-25"></a>
<a id="main-cert-upper"></a>

**(25)**

```math
T_{\mathrm{pass}}=\left\lceil\frac{\log(1/\alpha)}{-\log(1-c\delta)}\right\rceil.
```

Let $`Z`$ be a density operator on the complex traceless matrix space and take both traces below over that space. The smallest eigenvalue of the weighted operator is the minimum of its expectation over such $`Z`$. Finite-dimensional convex minimax [[32](references.md#reference-32)] then gives

<a id="equation-26"></a>
<a id="main-minimax"></a>

**(26)**

```math
\mu_* =\min_{\substack{Z\succeq0\\\mathrm{Tr} Z=1}}
          \max_i\mathrm{Tr}(\mathsf Q_iZ),
```

Factor an optimizer as $`Z=\sum_a|L_a\rangle\!\rangle\langle\!\langle L_a|`$, where the vectors represent matrices with $`\mathrm{Tr} L_a=0`$ and $`\sum_a\left\lVert L_a\right\rVert_F ^2=1`$. This mixture of error directions satisfies $`\sum_aQ_i(L_a)\le\mu_*`$ on every input (Appendix [E 4](appendix-e.md#heading-e-4)).

This minimizing mixture defines the adversarial channel through

<a id="equation-27"></a>
<a id="main-multi-kraus"></a>

**(27)**

```math
\begin{aligned}
 B&=\sum_aL_a^\dagger L_a,\qquad
 K_a(t)=\sqrt t\,L_a,\\
 K_0(t)&=\sqrt{I-tB},\qquad 0\le t\le1.
 \end{aligned}
```

Since $`B\succeq0`$ and $`\mathrm{Tr} B=1`$, the square root is defined throughout the interval and the Kraus operators give an exact CPTP channel $`\mathcal E_t`$. The identities for Haar risk and probe loss give the simultaneous bounds

<a id="equation-28"></a>
<a id="main-adversary-bound"></a>

**(28)**

```math
R(\mathcal E_t)\ge\frac{t}{d+1},\qquad
 \max_i e_i(\mathcal E_t)\le t\mu_*+t^2.
```

The traceless Kraus terms give the risk lower bound and the linear term in the probe losses. The remaining loss satisfies $`Q_i(K_0)\le\|K_0-I\|_F^2\le t^2`$ (Appendix [E 5](appendix-e.md#heading-e-5)).

<a id="heading-vi-b"></a>

## B. The fidelity bound for adaptive protocols

Use squared fidelity $`F(\rho,\sigma)=\|\sqrt\rho\sqrt\sigma\|_1^2`$ [[33](references.md#reference-33), [34](references.md#reference-34)]. The corresponding root fidelity is $`f=\sqrt F`$, with $`f(X,Y)=\|\sqrt X\sqrt Y\|_1`$ also defined for subnormalized positive blocks [[35](references.md#reference-35)]. Let $`\rho_i,\sigma_i`$ be the outputs under the two channel hypotheses for input $`i`$, with $`F(\rho_i,\sigma_i)\ge1-b`$ and $`0\le b\lt 1`$. Denote the unconditional final verifier states by $`\Omega_0,\Omega_1`$. Under the fresh-input model, any protocol with at most $`T`$ calls satisfies

<a id="equation-29"></a>
<a id="main-adaptive-fidelity"></a>

**(29)**

```math
F(\Omega_0,\Omega_1)\ge(1-b)^T.
```

This bound specializes the classical–quantum amortization identity of Wilde et al. (Lemma 26) to sandwiched Rényi order $`1/2`$ [[36](references.md#reference-36)]. At each round, a common instrument selects a classical label and produces subnormalized memory blocks $`X_i,Y_i`$ that include the possibly different label probabilities under the two hypotheses. The input is fresh conditional on the label, so the corresponding output appends as a tensor factor. Block additivity and tensor multiplicativity then give the new root fidelity $`f_{\mathrm{new}}`$

<a id="equation-30"></a>
<a id="main-block-fidelity"></a>

**(30)**

```math
\begin{aligned}
 f_{\mathrm{new}}&=\sum_i f(X_i,Y_i)f(\rho_i,\sigma_i)\\
 &\ge\sqrt{1-b}\sum_i f(X_i,Y_i).
 \end{aligned}
```

Common quantum processing cannot decrease fidelity. We therefore iterate the bound from identical initial states, padding any branch that has stopped with further calls and discarding their outputs. Squaring the resulting bound gives Eq. [(29)](#equation-29); Appendix [E 3](appendix-e.md#heading-e-3) gives the proof with arbitrary retained memory.

The outcome distributions of a binary test with both errors at most $`\alpha`$ have fidelity at most $`4\alpha(1-\alpha)`$. For $`b>0`$, measurement monotonicity therefore gives

<a id="equation-31"></a>
<a id="main-fidelity-call-bound"></a>

**(31)**

```math
T\ge\frac{\log[1/(4\alpha(1-\alpha))]}{-\log(1-b)}.
```

If the verifier must always accept the target, the numerator improves to $`\log(1/\alpha)`$. For $`b=0`$ the two devices are indistinguishable under the allowed inputs.

Set $`t=(d+1)\delta`$ in Eq. [(28)](#equation-28). The resulting channel has risk at least $`\delta`$ and squared fidelity with the pure ideal output of at least $`1-b_\delta`$ on every input, where $`b_\delta=c\delta+(d+1)^2\delta^2`$. For small $`\delta`$, Eq. [(31)](#equation-31) with $`b=b_\delta`$ and the all-pass cap bracket the optimal count (Appendix [E 6](appendix-e.md#heading-e-6)). Salek et al. established asymptotic error exponents for fixed pairs of classical–quantum channels [[37](references.md#reference-37)]. Adaptivity can improve the Stein exponent for composite classical channel hypotheses [[38](references.md#reference-38)]. Here the minimax step chooses one alternative from the composite risk class whose per-input bound holds across the menu.

Both logarithmic denominators in these finite bounds are $`c\delta+O_{d,S}(\delta^2)`$, and the ratio of their logarithmic numerators tends to one. This proves Theorem [3](#theorem-3). Appendix [E 7](appendix-e.md#heading-e-7) gives the fixed-confidence bounds and the exact coefficient when the verifier must always accept the target.

The support theorem also makes Eq. [(24)](#equation-24) a menu-size lower bound for adaptive verifiers. For a fixed identifying menu the optimal orders are $`\Theta(\delta^{-1}\log(1/\alpha))`$ when the kernel is scalar and $`\Theta(\delta^{-2}\log(1/\alpha))`$ otherwise, uniformly for $`0\lt \alpha\le\alpha_*\lt 1/2`$ at fixed $`\alpha_*`$. In the zero-gap case, Eq. [(11)](section-03.md#equation-11) gives the quadratic upper bound on every probe loss needed for the converse. Square-root robustness gives the matching all-pass upper bound. For a nonidentifying menu a positive-risk unitary can give exactly the same outputs as the target, making certification below that risk impossible (Appendix [E 8](appendix-e.md#heading-e-8)).
