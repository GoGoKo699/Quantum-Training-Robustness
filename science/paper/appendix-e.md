<a id="appendix-e"></a>
<a id="app-certification"></a>

# Appendix E: Adaptive certification and its exact precision coefficient

[Paper contents](README.md)

This appendix proves Theorem [3](section-06.md#theorem-3). The variance gap gives an upper call bound for a chosen sampling distribution. For the converse, minimax selects error directions for one channel that is hard to detect on every ray. The classical–quantum specialization of the order-$`1/2`$ amortized channel-divergence method [[36](references.md#reference-36)] turns those per-input losses into a lower bound for adaptive verifiers. The final subsections treat trusted reference copies and changes to the acceptance condition.

<a id="heading-e-1"></a>
<a id="app-certification-certification-task-and-access-contract"></a>

## 1. Certification task and allowed inputs

Fix a finite menu of normalized pure rays $`S=\{P_1,\ldots,P_N\}`$ in dimension $`d\geq2`$. The target is a unitary $`U`$, and the device implements a fixed memoryless channel $`\mathcal V`$. Test

<a id="equation-e-1"></a>
<a id="app-certification-eq-1"></a>

**(E1)**

```math
H_0:\mathcal V=\mathcal U,
\qquad
H_1:R(\mathcal U^\dagger\circ\mathcal V)\geq\delta,
```

where $`\mathcal U(X)=UXU^\dagger`$ and $`R`$ is Haar average infidelity. The verifier must keep both the type-I error and the worst-case type-II error at most $`\alpha`$. We use $`0\lt  \alpha\leq\alpha_*\lt  1/2`$ and sufficiently small $`\delta>0`$. The nonempty alternative range is $`0\lt \delta\leq d/(d+1)`$. The upper endpoint follows from Eq. [(A8)](appendix-a.md#equation-a-8) and is attained by a traceless unitary such as a cyclic basis shift.

The sample budget $`T`$ caps device calls on every branch, including protocols that stop early.

- Before each device call, a common quantum instrument may act on all retained outputs, classical records, and ancillary memory to choose a classical label $`i`$.

- The input to that call is a fresh copy of $`P_i`$, conditionally independent of the retained memory given that classical label.

- The verifier may keep every output coherently, process outputs and memory jointly, and choose subsequent labels adaptively.

- A final collective measurement may act on the entire retained state.

A prescribed input may be entangled within the register. Each fresh preparation passes through the device once, and the verifier receives the system output. Postselection may use accessible records within the call cap. Error probabilities average over all branches.

For some channel pairs, a sequential strategy that recycles an output as a later input achieves perfect discrimination, and every finite parallel strategy has nonzero error [[59](references.md#reference-59)]. Entangling the input with a retained ancilla can improve one-use discrimination for some channel pairs [[60](references.md#reference-60)].

The sharp coefficient applies to the model with ideal target-output projectors $`UP_iU^\dagger`$. The call cap $`T`$ counts device uses, while projector implementation contributes to the measurement cost. Appendix [E 9](#heading-e-9) gives the call bound with paid pure reference copies. The relative channel $`\mathcal E=\mathcal U^\dagger\circ\mathcal V`$ expresses the output in target coordinates. A learned device is fixed before collecting fresh data. For a memoryless device, the verifier’s stored state carries the dependence on earlier observations.

<a id="heading-e-2"></a>
<a id="app-certification-geometry-and-risk-identities"></a>

## 2. Geometry and risk identities

For $`P_i=|\psi_i\rangle\langle\psi_i|`$, let

<a id="equation-e-2"></a>
<a id="app-certification-eq-2"></a>

**(E2)**

```math
e_i(\mathcal E)=1-\mathrm{Tr}\,\bigl[P_i\mathcal E(P_i)\bigr],
\qquad
\epsilon_S(\mathcal E)=\sum_i p_i e_i(\mathcal E),
```

and define

<a id="equation-e-3"></a>
<a id="app-certification-eq-3"></a>

**(E3)**

```math
Q_i(A)=\bigl\|(I-P_i)A|\psi_i\rangle\bigr\|^2,
\qquad
Q_p(A)=\sum_i p_iQ_i(A).
```

For a fixed positive distribution $`p`$, denote its gap by $`\mu_S`$. The menu holds the rays fixed, and $`\Delta_N=\{p\in\mathbb R^N:p_i\geq0,\ \sum_i p_i=1\}`$ is the set of all sampling distributions on those rays. Optimizing the gap gives

<a id="equation-e-4"></a>
<a id="app-certification-eq-4"></a>

**(E4)**

```math
\mu_*=
\max_{p\in\Delta_N}
\min_{\substack{\mathrm{Tr}\,A=0\\\|A\|_F=1}}Q_p(A).
```

The independent sampler draws from the positive support of its distribution. The adaptive verifier can select from the full menu. Sample uniformly with probability $`\eta>0`$ and from an optimizing distribution otherwise. The resulting distribution is strictly positive and has gap at least $`(1-\eta)\mu_*`$ by nonnegativity of $`Q_i`$. This recovers the same supremum as $`\eta\to0`$.

For Kraus operators $`K_a`$ of any CPTP channel, the identities from Appendix [A 1](appendix-a.md#heading-a-1) give

<a id="equation-e-5"></a>
<a id="app-certification-eq-5"></a>

**(E5)**

```math
e_i(\mathcal E)=\sum_aQ_i(K_a),
\qquad
R(\mathcal E)
=\frac1{d+1}\sum_a
\left\|K_a-\frac{\mathrm{Tr}\,K_a}{d}I\right\|_F^2.
```

Use scalar-shift invariance to apply the gap to the traceless part of each Kraus operator, as in Appendix [A 2 a](appendix-a.md#heading-a-2-a). With optimizing weights and $`\mu_*>0`$, summing the resulting inequalities gives

<a id="equation-e-6"></a>
<a id="app-certification-eq-6"></a>

**(E6)**

```math
\epsilon_S(\mathcal E)\geq c\,R(\mathcal E),
\qquad
c=(d+1)\mu_*\in(0,1].
```

The absolute gap bound in Appendix [C 5](appendix-c.md#heading-c-5) gives $`c\leq1`$ on the optimizer’s positive support.

<a id="heading-e-3"></a>
<a id="app-certification-adaptive-cq-fidelity-lemma"></a>

## 3. Adaptive cq fidelity lemma

Use squared Uhlmann fidelity and its square root:

<a id="equation-e-7"></a>
<a id="app-certification-eq-7"></a>

**(E7)**

```math
F(\rho,\sigma)=\|\sqrt\rho\sqrt\sigma\|_1^2,
\qquad
f(\rho,\sigma)=\sqrt{F(\rho,\sigma)}.
```

Here $`\|X\|_1=\mathrm{Tr}\sqrt{X^\dagger X}`$ is the trace norm. The same root-fidelity formula is used for positive subnormalized blocks.

**Adaptive fidelity lemma.** Let $`\rho_i`$ and $`\sigma_i`$ be the two device outputs on input $`P_i`$, and let $`\Omega_0,\Omega_1`$ be the two final verifier states before its decision measurement, with all random branches included. Suppose the output states obey

<a id="equation-e-8"></a>
<a id="app-certification-eq-8"></a>

**(E8)**

```math
F(\rho_i,\sigma_i)\geq1-b
\qquad\text{for every }i,
\qquad 0\leq b\lt  1.
```

Every allowed protocol with at most $`T`$ device calls has final states satisfying

<a id="equation-e-9"></a>
<a id="app-certification-eq-9"></a>

**(E9)**

```math
F(\Omega_0,\Omega_1)\geq(1-b)^T.
```

**Proof.** Let $`M_0`$ and $`M_1`$ be the verifier’s memory states just before a label choice. The common instrument $`\{\mathcal I_i\}`$ gives blocks $`X_i=\mathcal I_i(M_0)`$ and $`Y_i=\mathcal I_i(M_1)`$. Their traces are the probabilities of choosing label $`i`$ under the respective hypotheses. Both the branch probabilities and the conditional states can differ.

Retaining the label gives states $`\bigoplus_i X_i`$ and $`\bigoplus_i Y_i`$. The square root acts blockwise and the trace norm sums over the blocks, giving root fidelity $`\sum_i f(X_i,Y_i)`$. The recorded instrument is trace preserving, so monotonicity gives $`\sum_i f(X_i,Y_i)\geq f(M_0,M_1)`$.

Within branch $`i`$, the fresh input $`P_i`$ is a tensor factor independent of the memory. Applying the system channel to the input factor gives blocks $`X_i\otimes\rho_i`$ and $`Y_i\otimes\sigma_i`$. The trace norm multiplies across the tensor factors, so

<a id="equation-e-10"></a>
<a id="app-certification-eq-10"></a>

**(E10)**

```math
\begin{aligned}
f\left(\bigoplus_iX_i\otimes\rho_i,
       \bigoplus_iY_i\otimes\sigma_i\right)
&=\sum_i f(X_i,Y_i)f(\rho_i,\sigma_i)\\
&\geq\sqrt{1-b}\sum_i f(X_i,Y_i).
\end{aligned}
```

Each round leaves root fidelity at least $`\sqrt{1-b}\,f(M_0,M_1)`$, and subsequent common processing preserves this lower bound. Starting with identical memories, multiply the per-round factors and square to obtain Eq. [(E9)](#equation-e-9). To pad a stopped branch to $`T`$ calls, retain its record, send an allowed input on each padding call, and discard those outputs. The verifier decides from the retained state. $`\square`$

**Binary-testing converse.** If both errors of a final binary test are at most $`\alpha\lt  1/2`$, then

<a id="equation-e-11"></a>
<a id="app-certification-eq-11"></a>

**(E11)**

```math
T\geq
\frac{\log\!\left[1/(4\alpha(1-\alpha))\right]}
     {-\log(1-b)}.
```

Write $`u`$ for the null rejection probability and $`v`$ for the alternative acceptance probability. In acceptance–rejection order the distributions are $`(1-u,u)`$ and $`(v,1-v)`$, with $`u,v\leq\alpha`$. Their root fidelity is

```math
\sqrt{(1-u)v}+\sqrt{u(1-v)}.
```

For $`u=\sin^2 a`$ and $`v=\sin^2 a'`$ with $`a,a'\in[0,\arcsin\sqrt{\alpha}]`$, this expression is $`\sin(a+a')`$. The upper bound $`\alpha\lt 1/2`$ keeps $`a+a'`$ below $`\pi/2`$, so the maximum occurs at $`u=v=\alpha`$. Squaring gives $`4\alpha(1-\alpha)`$. By monotonicity, the decision distributions have squared fidelity at least as large as that of the final verifier states. Thus $`(1-b)^T\leq 4\alpha(1-\alpha)`$, and taking logarithms gives Eq. [(E11)](#equation-e-11). Under perfect completeness $`u=0`$, the squared binary fidelity is $`v\leq\alpha`$. This changes the numerator to $`\log(1/\alpha)`$.

When $`b=0`$, the two devices give identical outputs on every allowed input. No finite test can then have both errors below $`1/2`$. The displayed lower bound is interpreted as $`+\infty`$.

This lemma and converse specialize the cq fidelity framework of Wilde et al. [[36](references.md#reference-36)] to the present input model.

<a id="heading-e-4"></a>
<a id="app-certification-fixed-menu-minimax-duality"></a>

## 4. Fixed-menu minimax duality

Let $`\mathcal H_0`$ be the complex Hilbert space of traceless $`d\times d`$ operators with the Hilbert–Schmidt inner product. Write $`\mathsf Q_i`$ for the positive operator representing $`Q_i`$ on $`\mathcal H_0`$. The inner minimization in Eq. [(E4)](#equation-e-4) gives the smallest eigenvalue of $`\sum_i p_i\mathsf Q_i`$. Minimizing its expectation over density operators $`Z`$ gives the same value: every such expectation is a convex combination of eigenvalues, and a lowest-eigenvector projector attains the minimum. Consequently

<a id="equation-e-12"></a>
<a id="app-certification-eq-12"></a>

**(E12)**

```math
\begin{aligned}
\mu_*
&=\max_{p\in\Delta_N}
   \min_{\substack{Z\succeq0\\\mathrm{Tr}_{\mathcal H_0}Z=1}}
   \sum_i p_i\mathrm{Tr}_{\mathcal H_0}(\mathsf Q_iZ)\\
&=\min_{\substack{Z\succeq0\\\mathrm{Tr}_{\mathcal H_0}Z=1}}
   \max_i\mathrm{Tr}_{\mathcal H_0}(\mathsf Q_iZ).
\end{aligned}
```

The payoff is bilinear on compact convex domains, so convex minimax exchanges the optimizations and both optima are attained. The inner maximization then puts all weight on a largest term, giving the maximum over $`i`$.

Choose a minimizing $`Z`$ and factor it as

<a id="equation-e-13"></a>
<a id="app-certification-eq-13"></a>

**(E13)**

```math
Z=\sum_a|L_a\rangle\!\rangle\langle\!\langle L_a|,
\qquad
\mathrm{Tr}\,L_a=0,
\qquad
\sum_a\|L_a\|_F^2=1.
```

For each nonzero eigenvalue $`z_a`$ of $`Z`$ with normalized eigenvector $`|A_a\rangle\!\rangle`$, take $`L_a=\sqrt{z_a}\,A_a`$. This gives at most $`d^2-1`$ traceless terms with squared Frobenius norms summing to $`\mathrm{Tr} Z=1`$. The expectation of $`\mathsf Q_i`$ in that mixture gives the simultaneous constraint

<a id="equation-e-14"></a>
<a id="app-certification-eq-14"></a>

**(E14)**

```math
\sum_aQ_i(L_a)
=\mathrm{Tr}_{\mathcal H_0}(\mathsf Q_iZ)
\leq\mu_*.
```

One minimizing $`Z`$ gives this bound on every ray, including rays chosen adaptively.

<a id="heading-e-5"></a>
<a id="app-certification-exact-multi-kraus-adversary"></a>

## 5. Exact multi-Kraus adversary

Set

<a id="equation-e-15"></a>
<a id="app-certification-eq-15"></a>

**(E15)**

```math
B=\sum_aL_a^\dagger L_a,
\qquad
K_a(t)=\sqrt t\,L_a,
\qquad
K_0(t)=\sqrt{I-tB},
\qquad 0\leq t\leq1.
```

The operator $`B`$ is positive and has trace $`\sum_a\|L_a\|_F^2=1`$, so each eigenvalue is at most one and $`B\preceq I`$. These Kraus operators define an exact CPTP channel because

<a id="equation-e-16"></a>
<a id="app-certification-eq-16"></a>

**(E16)**

```math
K_0(t)^\dagger K_0(t)+\sum_aK_a(t)^\dagger K_a(t)
=I-tB+tB=I.
```

With an orthonormal environment flag $`|a\rangle_{\mathrm{env}}`$ for each Kraus operator, the dilation maps the input to

```math
V_t|\psi\rangle=\sum_{a\geq0}K_a(t)|\psi\rangle\otimes|a\rangle_{\mathrm{env}}.
```

Equation [(E16)](#equation-e-16) makes $`V_t`$ an isometry. Discarding the flag realizes the mixture of error directions as one fixed system channel $`\mathcal E_t`$ on every call.

The traceless $`a\geq1`$ terms contribute $`t\sum_{a\geq1}\|L_a\|_F^2=t`$ to the squared norms in Eq. [(E5)](#equation-e-5). The remaining term gives

<a id="equation-e-17"></a>
<a id="app-certification-eq-17"></a>

**(E17)**

```math
R(\mathcal E_t)
=\frac{t}{d+1}
 +\frac1{d+1}
  \left\|K_0(t)-\frac{\mathrm{Tr}\,K_0(t)}{d}I\right\|_F^2
\geq\frac{t}{d+1}.
```

Each training error obeys

<a id="equation-e-18"></a>
<a id="app-certification-eq-18"></a>

**(E18)**

```math
e_i(\mathcal E_t)
=t\sum_aQ_i(L_a)+Q_i(K_0(t))
\leq t\mu_*+Q_i(K_0(t)).
```

Scalar-shift invariance of $`Q_i`$ and spectral calculus give a uniform quadratic bound on the residual

<a id="equation-e-19"></a>
<a id="app-certification-eq-19"></a>

**(E19)**

```math
\begin{aligned}
Q_i(K_0(t))
&=Q_i(K_0(t)-I)\\
&\leq\|K_0(t)-I\|_F^2\\
&\leq\frac{t^2\mathrm{Tr}\,B^2}
             {(1+\sqrt{1-t})^2}\\
&\leq t^2.
\end{aligned}
```

Since $`I-P_i`$ is a projection and $`\psi_i`$ is normalized, $`Q_i(M)\leq\|M\|_F^2`$. To bound $`\|K_0(t)-I\|_F^2`$, sum the squared eigenvalue differences of $`K_0(t)`$ from $`I`$. Each eigenvalue $`0\leq\lambda\leq1`$ of $`B`$ contributes

```math
\bigl(1-\sqrt{1-t\lambda}\bigr)^2
=\frac{t^2\lambda^2}{(1+\sqrt{1-t\lambda})^2}
\leq \frac{t^2\lambda^2}{(1+\sqrt{1-t})^2}.
```

The sum is bounded using $`\sum_\lambda\lambda^2=\mathrm{Tr}\,B^2\leq(\mathrm{Tr}\,B)^2=1`$.

Thus one physical channel simultaneously satisfies

<a id="equation-e-20"></a>
<a id="app-certification-eq-20"></a>

**(E20)**

```math
R(\mathcal E_t)\geq\frac{t}{d+1},
\qquad
\max_i e_i(\mathcal E_t)\leq t\mu_*+t^2.
```

For the device $`\mathcal V_t=\mathcal U\circ\mathcal E_t`$, unitary invariance reduces the output fidelity to $`F(P_i,\mathcal E_t(P_i))`$. For a rank-one projector $`P`$, the squared trace norm of $`P\sqrt\rho`$ is the sole possible nonzero eigenvalue of $`P\rho P`$, namely $`\mathrm{Tr}(P\rho)`$. Thus the squared fidelity on label $`i`$ is $`1-e_i(\mathcal E_t)`$.

<a id="heading-e-6"></a>
<a id="app-certification-finite-sample-sandwich"></a>

## 6. Finite-sample sandwich

Assume $`\mu_*>0`$ and define

<a id="equation-e-21"></a>
<a id="app-certification-eq-21"></a>

**(E21)**

```math
c=(d+1)\mu_*,
\qquad
b_\delta=c\delta+(d+1)^2\delta^2.
```

Let $`T_{\mathrm{opt}}(\delta,\alpha)`$ be the smallest worst-case call cap among all allowed verifiers. Whenever $`0\lt  \delta\leq1/(d+1)`$ and $`b_\delta\lt  1`$,

<a id="equation-e-22"></a>
<a id="app-certification-eq-22"></a>

**(E22)**

```math
\boxed{
\frac{\log\!\left[1/(4\alpha(1-\alpha))\right]}
     {-\log(1-b_\delta)}
\ \leq\ T_{\mathrm{opt}}(\delta,\alpha)
\ \leq\
\left\lceil
\frac{\log(1/\alpha)}{-\log(1-c\delta)}
\right\rceil.
}
```

For the lower bound, choose $`t=(d+1)\delta\leq1`$ in Eq. [(E20)](#equation-e-20). The alternative has risk at least $`\delta`$ and squared fidelity at least $`1-b_\delta`$ with the target on every ray. Equation [(E11)](#equation-e-11) applies to this alternative for every adaptive verifier.

For the upper bound, draw labels independently from the optimizing distribution and test each output immediately. The trials are independent because the inputs are fresh and the device is memoryless. Each rejects with probability $`\epsilon_S(\mathcal E)`$, at least $`c\delta`$ under every alternative by Eq. [(E6)](#equation-e-6). Accepting only if all trials pass gives false-acceptance probability at most $`(1-c\delta)^T`$ and perfect completeness. Solving for error at most $`\alpha`$ gives the ceiling in Eq. [(E22)](#equation-e-22).

Retaining the spectral denominator in Eq. [(E19)](#equation-e-19) sharpens the finite lower bound without changing the limit.

<a id="heading-e-7"></a>
<a id="app-certification-exact-optimized-sampling-coefficient"></a>

## 7. Completion of the proof of Theorem [3](section-06.md#theorem-3)

The finite-sample bounds give the joint limit in Eq. [(24)](section-06.md#equation-24) by separating the risk and confidence terms. The logarithmic denominators have the expansions

<a id="equation-e-23"></a>
<a id="app-certification-eq-24"></a>

**(E23)**

```math
-\log(1-b_\delta)=c\delta+O_{d,S}(\delta^2),
\qquad
-\log(1-c\delta)=c\delta+O_{d,S}(\delta^2),
```

and the confidence factors satisfy

<a id="equation-e-24"></a>
<a id="app-certification-eq-25"></a>

**(E24)**

```math
\frac{\log[1/(4\alpha(1-\alpha))]}{\log(1/\alpha)}\longrightarrow1.
```

With $`L_\alpha=\log[1/(4\alpha(1-\alpha))]`$, the normalized lower bound is

```math
\frac{\delta}{-\log(1-b_\delta)}
\frac{L_\alpha}{\log(1/\alpha)}.
```

The first factor tends to $`1/c`$ as $`\delta\to0`$. Since $`L_\alpha=\log(1/\alpha)-\log[4(1-\alpha)]`$, the second tends to one as $`\alpha\to0`$. The upper bound consists of the risk factor, with $`c\delta`$ in place of $`b_\delta`$, and a ceiling contribution at most $`\delta/\log(1/\alpha)`$. The risk and confidence parameters can therefore tend to zero independently.

At fixed confidence $`\alpha\lt 1/2`$, the two logarithmic numerators retain their distinct values, giving

<a id="equation-e-25"></a>
<a id="app-certification-eq-26"></a>

**(E25)**

```math
\frac{\log[1/(4\alpha(1-\alpha))]}{c}
\leq\liminf_{\delta\to0}\delta T_{\mathrm{opt}}(\delta,\alpha)
\leq\limsup_{\delta\to0}\delta T_{\mathrm{opt}}(\delta,\alpha)
\leq\frac{\log(1/\alpha)}{c}.
```

Let $`T_{\mathrm{pc}}(\delta,\alpha)`$ be the optimal call cap with zero type-I error and worst-case type-II error at most $`\alpha`$. Perfect completeness makes the converse numerator $`\log(1/\alpha)`$, and the all-pass protocol has perfect completeness. The common confidence factor cancels, giving

<a id="equation-e-26"></a>
<a id="app-certification-eq-27"></a>

**(E26)**

```math
\lim_{\delta\to0}
\frac{\delta\,T_{\mathrm{pc}}(\delta,\alpha)}{\log(1/\alpha)}
=\frac1c.
```

All these coefficient statements keep $`d`$ and $`S`$ fixed. In $`b_\delta`$, the ratio of the quadratic term to the linear term is $`(d+1)\delta/\mu_*`$. Thus $`\delta\ll\mu_* /(d+1)`$ makes that contribution negligible. Appendix [F](appendix-f.md#appendix-f) gives repetition bounds uniform in register size for product channels.

The ratio $`L_\alpha/\log(1/\alpha)`$ extends continuously to one at $`\alpha=0`$ and is positive for $`\alpha\lt 1/2`$. Its minimum on $`[0,\alpha_*]`$ is positive for a fixed $`\alpha_*\lt 1/2`$. The lower bounds can therefore use $`\log(1/\alpha)`$ uniformly over $`0\lt \alpha\leq\alpha_*`$.

Combining Theorems [3](section-06.md#theorem-3) and [2](section-04.md#theorem-2) (Appendix [C](appendix-c.md#appendix-c)) gives a lower bound for every allowed strategy. For a menu with $`\mu_*>0`$ and $`d\lt  N\leq d^2`$,

<a id="equation-e-27"></a>
<a id="app-certification-eq-28"></a>

**(E27)**

```math
\lim_{\substack{\delta\to0\\\alpha\to0}}
\frac{\delta\,T_{\mathrm{opt}}(\delta,\alpha)}{\log(1/\alpha)}
\geq\frac{d(N-1)}{(d+1)(N-d)}.
```

An equiangular-tight-frame menu attains this bound when it exists. Weighted projective $`2`$-designs attain the absolute lower coefficient $`1`$.

<a id="heading-e-8"></a>
<a id="app-certification-complete-precision-trichotomy"></a>

## 8. Complete precision trichotomy

Appendix [A 3](appendix-a.md#heading-a-3) characterizes exact identification by spanning and overlap connectivity. The gap criterion in Appendix [A 2](appendix-a.md#heading-a-2) uses the common right-eigenoperator space

<a id="equation-e-28"></a>
<a id="app-certification-eq-29"></a>

**(E28)**

```math
\mathcal A_S=
\{L:L|\psi_i\rangle\in\mathbb C|\psi_i\rangle
\text{ for every }i\}.
```

Fix $`d,S`$ and a confidence ceiling $`0\lt \alpha_*\lt 1/2`$. Uniformly for $`0\lt \alpha\leq\alpha_*`$, the optimal precision orders are

<a id="table-e-1"></a>

| Geometry of the available rays | Optimal sample order as $`\delta\to0`$ |
| --- | --- |
| Rays span, overlap graph is connected, and $`\mathcal A_S=\mathbb CI`$ | $`\Theta_{d,S}(\delta^{-1}\log(1/\alpha))`$ |
| Rays span, overlap graph is connected, and $`\mathcal A_S\neq\mathbb CI`$ | $`\Theta_{d,S}(\delta^{-2}\log(1/\alpha))`$ |
| Rays do not span, or the overlap graph is disconnected | Impossible below a positive fixed risk threshold |

For the first row the scalar kernel gives a positive gap. The finite-sample denominators scale as $`\delta`$, and the confidence comparison above makes the order uniform up to $`\alpha_*`$.

For the second row, take a traceless $`L\in\mathcal A_S`$ with $`\|L\|_F=1`$ and use the witness from Appendix [A 2 b](appendix-a.md#heading-a-2-b). Its two Kraus operators for $`0\leq t\leq1`$ are

<a id="equation-e-29"></a>
<a id="app-certification-eq-30"></a>

**(E29)**

```math
K_1=\sqrt t\,L,
\qquad K_0=\sqrt{I-tL^\dagger L}
```

The channel has $`R\geq t/(d+1)`$ by Eq. [(E5)](#equation-e-5). Since $`Q_i(L)=0`$ on every ray, Eq. [(E19)](#equation-e-19) bounds each $`e_i=Q_i(K_0)`$ by $`O_{d,S}(t^2)`$. The connected-spanning argument for the positive weighted quadratic coefficient $`Q_p(L^\dagger L)/4`$ is in Appendix [A 5](appendix-a.md#heading-a-5). For certification the bound needs to hold on each ray: set $`t=(d+1)\delta`$ and use the simultaneous $`O_{d,S}(\delta^2)`$ losses in Eq. [(E11)](#equation-e-11). This proves the $`\Omega(\delta^{-2}\log(1/\alpha))`$ lower bound for adaptive collective protocols.

For the matching upper bound, fix any positive weights and define

<a id="equation-e-30"></a>
<a id="app-certification-eq-31"></a>

**(E30)**

```math
m_S(\delta)
=\min_{\substack{\mathcal E\ \text{CPTP}\\R(\mathcal E)\geq\delta}}
  \epsilon_S(\mathcal E).
```

The continuous loss attains its minimum because the admissible Choi matrices form a nonempty closed subset of the positive semidefinite set of fixed trace. The square-root bound from Mayer–Knill [[2](references.md#reference-2)], converted in Appendix [A 4](appendix-a.md#heading-a-4), gives a finite $`B_S`$ such that

<a id="equation-e-31"></a>
<a id="app-certification-eq-32"></a>

**(E31)**

```math
R(\mathcal E)\leq B_S\sqrt{\epsilon_S(\mathcal E)}.
```

Since $`-\log(1-m_S(\delta))\geq m_S(\delta)\geq\delta^2/B_S^2`$, the all-pass argument gives

<a id="equation-e-32"></a>
<a id="app-certification-eq-33"></a>

**(E32)**

```math
T\leq
\left\lceil
\frac{\log(1/\alpha)}{-\log(1-m_S(\delta))}
\right\rceil
=O_{d,S}\bigl(\delta^{-2}\log(1/\alpha)\bigr).
```

For the third row, use a phase unitary $`W`$ from Appendix [A 3](appendix-a.md#heading-a-3). It has positive risk $`r_W`$ and identical outputs to the identity on all allowed inputs. Every adaptive protocol then has the same decision distribution under the two hypotheses. For $`0\lt \delta\leq r_W`$, the two errors sum to one.

The constants in the first two rows can depend on the menu’s conditioning, its fixed positive weights, dimension, and the fixed confidence ceiling $`\alpha_*`$. The classification describes precision dependence at fixed dimension and menu.

<a id="heading-e-9"></a>
<a id="app-certification-trusted-pure-target-references"></a>

## 9. Trusted pure target references

For each label $`i`$, compare the output $`\sigma_i=\mathcal V(P_i)`$ with a fresh trusted pure reference $`\tau_i=UP_iU^\dagger`$. Let $`\mathbb F`$ exchange the two registers. The antisymmetric projector is $`(I-\mathbb F)/2`$, and expanding the trace in a product basis gives

```math
\mathrm{Tr}[\mathbb F(A\otimes B)]
=\sum_{j,k}\langle k|A|j\rangle\,\langle j|B|k\rangle
=\mathrm{Tr}(AB).
```

The probability of the antisymmetric outcome is

<a id="equation-e-33"></a>
<a id="app-certification-eq-34"></a>

**(E33)**

```math
\mathrm{Tr}\,\left[
\frac{I-\mathbb F}{2}(\sigma_i\otimes\tau_i)
\right]
=\frac{1-\mathrm{Tr}(\sigma_i\tau_i)}2
=\frac{e_i}{2}.
```

This is the standard state-comparison identity of Barnett, Chefles, and Jex [[44](references.md#reference-44)], extended to the mixed device output by linearity. Exact equality of the two pure outputs under the null gives perfect completeness.

In the positive-gap regime, independent sampling of the optimal labels gives each alternative average rejection probability $`\epsilon_S(\mathcal E)/2\geq c\delta/2`$. The all-pass cap therefore changes to

<a id="equation-e-34"></a>
<a id="app-certification-eq-35"></a>

**(E34)**

```math
T_{\mathrm{SWAP}}\leq
\left\lceil
\frac{\log(1/\alpha)}{-\log(1-c\delta/2)}
\right\rceil.
```

Here $`T_{\mathrm{SWAP}}`$ is a sufficient device-call cap. Each trial also uses one target-output copy and incurs its preparation cost. For $`n`$ output qubits, a controlled-SWAP test [[61](references.md#reference-61)] uses order $`n`$ local controlled swaps and one control qubit. In the singular regime, replacing $`c\delta`$ by $`m_S(\delta)`$ gives the order-$`\delta^{-2}`$ bound.

In label block $`i`$, the common reference contributes the factor $`f(\tau_i,\tau_i)=1`$, preserving the adaptive lower bound. The SWAP protocol therefore attains the same precision orders. The denominator in Eq. [(E34)](#equation-e-34) is asymptotic to $`c\delta/2`$, so doubling the leading ideal-projector call bound suffices in the positive-gap regime.

<a id="heading-e-10"></a>
<a id="app-certification-shrinking-acceptance-tolerance"></a>

## 10. Shrinking acceptance tolerance

Suppose a randomized survival test has rejection probability $`q=\epsilon_S`$ and the hypotheses guarantee

<a id="equation-e-35"></a>
<a id="app-certification-eq-36"></a>

**(E35)**

```math
H_{\mathrm{good}}:q\leq\theta m,
\qquad
H_{\mathrm{bad}}:q\geq m,
\qquad 0\leq\theta\lt  1,
\qquad 0\lt  m\leq1.
```

Reject if the frequency in independent trials exceeds $`(1+\theta)m/2`$. Coupling Bernoulli trials by common uniform draws shows that the frequency increases stochastically with $`q`$. The largest errors occur at the endpoints $`\theta m`$ and $`m`$, both at distance $`h=(1-\theta)m/2`$ from the threshold. A multiplicative Chernoff bound [[62](references.md#reference-62), [63](references.md#reference-63)] for a relative downward deviation $`h/m`$ at $`q=m`$ gives error at most

<a id="equation-e-36"></a>
<a id="app-certification-eq-37"></a>

**(E36)**

```math
\exp\left[-\frac{T(1-\theta)^2m}{8}\right]
```

for the bad class. At the good endpoint $`q=\theta m`$, rejection requires an upward deviation by $`h`$. A Bernstein upper-tail bound [[63](references.md#reference-63)] has exponent at least $`Th^2/[2(\theta m+h/3)]`$, using variance at most $`\theta m`$ and range bounded by one. Since $`\theta m+h/3\leq m`$, this gives the same sufficient exponent. Therefore the choice

<a id="equation-e-37"></a>
<a id="app-certification-eq-38"></a>

**(E37)**

```math
T=
\left\lceil
\frac{8}{(1-\theta)^2m}\log\frac1\alpha
\right\rceil
```

controls both errors.

For fixed $`\theta`$, use $`m=c\delta`$ in the linear regime or the bound of order $`\delta^2`$ from Eq. [(E31)](#equation-e-31) in the singular regime. The precision orders match the original task because the good class includes the exact target and the bad class includes every channel of risk at least $`\delta`$.

<a id="heading-e-11"></a>
<a id="app-certification-fixed-noisy-baselines-have-a-different-exponent"></a>

## 11. Fixed noisy baselines have a different exponent

Consider the depolarizing channel whose survival infidelity on every pure input is $`r`$:

<a id="equation-e-38"></a>
<a id="app-certification-eq-39"></a>

**(E38)**

```math
\mathcal D_r(X)
=\left(1-\frac{dr}{d-1}\right)X
 +\frac{r}{d-1}\mathrm{Tr}(X)I,
\qquad 0\leq r\leq\frac{d-1}{d}.
```

The map mixes the identity and complete depolarization with depolarizing weight $`dr/(d-1)\in[0,1]`$, so it is CPTP. Its output on a pure input is

<a id="equation-e-39"></a>
<a id="app-certification-eq-40"></a>

**(E39)**

```math
\mathcal D_r(P)
=(1-r)P+\frac{r}{d-1}(I-P).
```

Fix $`0\lt r_0\lt (d-1)/d`$ and take $`\delta>0`$ small enough to keep $`\mathcal D_{r_0+\delta}`$ physical. The Haar risks are $`r_0`$ and $`r_0+\delta`$ because the loss is constant over pure inputs. The two outputs commute, with one eigenvalue on the input ray and the remaining weight spread uniformly over $`d-1`$ eigenvectors. In the root fidelity, the sum over the complement cancels this multiplicity, giving

<a id="equation-e-40"></a>
<a id="app-certification-eq-41"></a>

**(E40)**

```math
\begin{aligned}
F
&=\left[
\sqrt{(1-r_0)(1-r_0-\delta)}
+\sqrt{r_0(r_0+\delta)}
\right]^2\\
&=1-\frac{\delta^2}{4r_0(1-r_0)}+O_{r_0}(\delta^3).
\end{aligned}
```

To expand the root fidelity, use $`(1-r_0)\sqrt{1-\delta/(1-r_0)}`$ and $`r_0\sqrt{1+\delta/r_0}`$. The linear terms $`\mp\delta/2`$ cancel. The second-order sum before squaring is $`-\delta^2/[8r_0(1-r_0)]`$.

Here $`b=1-F`$ has the same value on every ray. For small $`\delta`$, the denominator in Eq. [(E11)](#equation-e-11) is $`-\log F=b+O(b^2)`$ and is of order $`\delta^2/[r_0(1-r_0)]`$. With the fixed confidence ceiling, the classical–quantum converse therefore imposes

<a id="equation-e-41"></a>
<a id="app-certification-eq-42"></a>

**(E41)**

```math
T=\Omega\left(
r_0(1-r_0)\,\delta^{-2}\log\frac1\alpha
\right)
```

for any menu under the same fresh-input access contract. An estimator accurate to less than $`\delta/2`$ with probability at least $`1-\alpha`$ under each channel would yield this test by thresholding at $`r_0+\delta/2`$. The bound applies to risk estimation at that precision, even with an optimal projective design.
