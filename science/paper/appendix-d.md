<a id="appendix-d"></a>
<a id="app-nonunitality"></a>

# Appendix D: Unitality and the nonunitality frontier

[Paper contents](README.md)

This appendix proves Proposition [1](section-05.md#proposition-1). The commutator form isolates the correction to survival loss when a channel moves the maximally mixed state. We use it to derive the sharp unital bound and determine how the risk changes when that displacement is bounded.

The relative channel $`\mathcal E=\mathcal U^\dagger\circ\mathcal V`$ is unital exactly when $`\mathcal V`$ is unital, since the target $`\mathcal U`$ is unitary and fixes $`I`$. We assume that the pure probes span $`\mathbb C^d`$, their overlap graph is connected, and all weights are positive.

<a id="heading-d-1"></a>
<a id="app-nonunitality-the-commutator-form"></a>

## 1. The commutator form

Let $`\overline\rho=\rho_S=\sum_i p_iP_i`$ be the ensemble’s mean input state and let $`[A,P]=AP-PA`$. Define

<a id="equation-d-1"></a>
<a id="app-nonunitality-eq-1"></a>

**(D1)**

```math
G_S(A)=\frac12\sum_i p_i\|[A,P_i]\|_F^2,
\qquad
\gamma_S=
\min_{\substack{\mathrm{Tr}\,A=0\\\|A\|_F=1}}G_S(A).
```

The minimization runs over the full complex traceless matrix space. Decomposing the space into the probe ray and its orthogonal complement exposes the two blocks of $`A`$ measured by the commutator,

```math
[A,P_i]=(I-P_i)AP_i-P_iA(I-P_i).
```

The blocks map between the two subspaces in opposite directions and are Hilbert–Schmidt orthogonal. Taking the adjoint of $`P_iA(I-P_i)`$ shows that their squared norms are $`\|(I-P_i)A\psi_i\|^2`$ and $`\|(I-P_i)A^\dagger\psi_i\|^2`$. Expanding gives

<a id="equation-d-2"></a>
<a id="app-nonunitality-eq-2"></a>

**(D2)**

```math
\|[A,P_i]\|_F^2
=\langle\psi_i|A^\dagger A|\psi_i\rangle
+\langle\psi_i|AA^\dagger|\psi_i\rangle
-2|\langle\psi_i|A|\psi_i\rangle|^2.
```

Averaging the two probe variances over the ensemble gives

<a id="equation-d-3"></a>
<a id="app-nonunitality-eq-3"></a>

**(D3)**

```math
G_S(A)=\frac12[Q_S(A)+Q_S(A^\dagger)].
```

With positive weights, $`G_S(A)=0`$ requires $`AP_i=P_iA`$ for every probe. Taking the column and row along $`\psi_i`$ gives $`A\psi_i=\lambda_i\psi_i`$ and $`\langle\psi_i|A=\lambda_i\langle\psi_i|`$, with $`\lambda_i=\langle\psi_i|A|\psi_i\rangle`$. Across a nonzero overlap,

<a id="equation-d-4"></a>
<a id="app-nonunitality-eq-4"></a>

**(D4)**

```math
\lambda_i\langle\psi_i|\psi_j\rangle
=\langle\psi_i|A|\psi_j\rangle
=\lambda_j\langle\psi_i|\psi_j\rangle,
```

so the two eigenvalues coincide. Connectivity propagates this equality along paths, and spanning gives $`A=\lambda I`$ on the full space. The traceless Frobenius-unit sphere is compact and contains no scalar matrix, so the minimum $`\gamma_S`$ is positive.

If the probes do not span, project onto their span. If the overlap graph is disconnected, project onto one component span, which is orthogonal to the other component spans. Either projector is nonscalar and commutes with all $`P_i`$. Its normalized traceless part gives $`\gamma_S=0`$.

<a id="heading-d-2"></a>
<a id="app-nonunitality-the-exact-channel-identity"></a>

## 2. The exact channel identity

Commutator squares also enter the characterization of fixed points of trace-preserving unital maps by the commutant of their Kraus operators [[58](references.md#reference-58)].

Trace preservation and unitality enter separately when Eq. [(D2)](#equation-d-2) is summed over the Kraus operators. Since $`\sum_a K_a^\dagger K_a=I`$, the first term sums to one. The second sums to $`\langle\psi_i|\mathcal E(I)|\psi_i\rangle`$, using $`\mathcal E(I)=\sum_a K_aK_a^\dagger`$. The squared matrix elements sum to the survival probability $`1-e_i(\mathcal E)`$. Hence

```math
\frac12\sum_a\|[K_a,P_i]\|_F^2
=e_i(\mathcal E)+\frac12\langle\psi_i|\mathcal E(I)-I|\psi_i\rangle .
```

Taking the weighted mean gives the channel identity

<a id="equation-d-5"></a>
<a id="app-nonunitality-eq-5"></a>

**(D5)**

```math
\boxed{
\sum_aG_S(K_a)
=\epsilon_S(\mathcal E)
+\frac12\mathrm{Tr}
\left[\overline\rho\bigl(\mathcal E(I)-I\bigr)\right].
}
```

The scalar part of a Kraus operator commutes with each projector. Set $`\widetilde K_a=K_a-(\mathrm{Tr} K_a/d)I`$. Homogeneity and the gap bound give $`G_S(K_a)=G_S(\widetilde K_a)\geq\gamma_S\|\widetilde K_a\|_F^2`$. Summing and using the Haar-risk identity in Eq. [(A7)](appendix-a.md#equation-a-7) gives

```math
\sum_a G_S(K_a)\geq\gamma_S\sum_a\|\widetilde K_a\|_F^2
=(d+1)\gamma_S R(\mathcal E).
```

For a unital channel, Eq. [(D5)](#equation-d-5) makes the left-hand side exactly the measured loss, giving

<a id="equation-d-6"></a>
<a id="app-nonunitality-eq-6"></a>

**(D6)**

```math
\boxed{
R(\mathcal E)\leq
\frac{\epsilon_S(\mathcal E)}{(d+1)\gamma_S}
\qquad\text{if }\mathcal E(I)=I.
}
```

The bound applies even when $`\mu_S=0`$. General process-verification bounds and their ensemble assumptions are compared in Zhu–Zhang [[4](references.md#reference-4)].

<a id="heading-d-2-a"></a>
<a id="app-nonunitality-sharpness-within-the-unital-class"></a>

### a. Sharpness within the unital class

To find a direction that attains the coefficient in the small-error limit, write a traceless matrix as $`A=X+iY`$ with $`X=(A+A^\dagger)/2`$ and $`Y=(A-A^\dagger)/(2i)`$. Both parts are traceless and Hermitian. The Hilbert–Schmidt inner product is real for two Hermitian matrices or two anti-Hermitian matrices, such as $`[X,P_i]`$ and $`[Y,P_i]`$. The cross terms involving $`i`$ therefore vanish in both quadratic forms, giving

<a id="equation-d-7"></a>
<a id="app-nonunitality-eq-7"></a>

**(D7)**

```math
\|A\|_F^2=\|X\|_F^2+\|Y\|_F^2,
\qquad
G_S(A)=G_S(X)+G_S(Y).
```

The quotient $`G_S(A)/\|A\|_F^2`$ is a weighted mean of the quotients of the nonzero Hermitian parts, with weights proportional to their squared norms. A nonzero part of a minimizer must therefore attain the same minimum. Normalizing it gives a traceless Hermitian minimizer $`H`$ with $`\|H\|_F=1`$.

Use the unitary channel $`\mathcal V_s(X)=V_sXV_s^\dagger`$ with $`V_s=e^{isH}`$. The variance for the loss uses $`V_s-I`$, and the Haar-risk identity uses $`V_s-(\mathrm{Tr} V_s/d)I`$. Since $`H`$ is traceless, both matrix arguments equal $`isH+O(s^2)`$. The forms are quadratic in these arguments, and $`Q_S(H)=G_S(H)`$, giving

<a id="equation-d-8"></a>
<a id="app-nonunitality-eq-8"></a>

**(D8)**

```math
\epsilon_S(\mathcal V_s)=s^2Q_S(H)+O(s^3)
=s^2\gamma_S+O(s^3),
\qquad
R(\mathcal V_s)=\frac{s^2}{d+1}+O(s^3).
```

The ratio of risk to survival infidelity as $`s\to0`$ proves sharpness.

<a id="heading-d-3"></a>
<a id="app-nonunitality-quantitative-deviation-from-unitality"></a>

## 3. Quantitative deviation from unitality

Measure the change in the maximally mixed state by trace distance, with $`\|X\|_1=\mathrm{Tr}\sqrt{X^\dagger X}`$ denoting the trace norm.

<a id="equation-d-9"></a>
<a id="app-nonunitality-eq-9"></a>

**(D9)**

```math
u(\mathcal E)
=\frac12\left\|\mathcal E(I/d)-I/d\right\|_1.
```

Set $`\Delta=\mathcal E(I)-I`$, so $`\|\Delta\|_1=2d\,u(\mathcal E)`$. Trace preservation gives $`\mathrm{Tr}\,\Delta=0`$, so centering $`\overline\rho`$ at the midpoint $`m=[\lambda_{\max}(\overline\rho)+\lambda_{\min}(\overline\rho)]/2`$ leaves $`\mathrm{Tr}(\overline\rho\Delta)`$ unchanged. The norm $`\|\overline\rho-mI\|_{\mathrm{op}}`$ is then half the spectral range. The trace inequality

```math
|\mathrm{Tr}(\overline\rho\Delta)|
=|\mathrm{Tr}[(\overline\rho-m I)\Delta]|
\leq\|\overline\rho-m I\|_{\mathrm{op}}\|\Delta\|_1
```

then gives

<a id="equation-d-10"></a>
<a id="app-nonunitality-eq-10"></a>

**(D10)**

```math
\begin{aligned}
\mathrm{Tr}(\overline\rho\Delta)
&\leq\frac{\lambda_{\max}(\overline\rho)
-\lambda_{\min}(\overline\rho)}{2}\|\Delta\|_1\\
&=d\left[\lambda_{\max}(\overline\rho)
-\lambda_{\min}(\overline\rho)\right]u(\mathcal E).
\end{aligned}
```

Combining this with the exact channel identity and the commutator gap proves

<a id="equation-d-11"></a>
<a id="app-nonunitality-eq-11"></a>

**(D11)**

```math
\boxed{
R(\mathcal E)\leq
\frac{\epsilon_S(\mathcal E)
+\dfrac d2\left[\lambda_{\max}(\overline\rho)
-\lambda_{\min}(\overline\rho)\right]u(\mathcal E)}
{(d+1)\gamma_S}.
}
```

The inequality holds for every CPTP alternative. For a balanced ensemble, $`\overline\rho=I/d`$, the correction vanishes for every channel. The difference $`Q_S(A)-Q_S(A^\dagger)=\mathrm{Tr}[\overline\rho(A^\dagger A-AA^\dagger)]`$ also vanishes by cyclicity of the trace. Equation [(D3)](#equation-d-3) then gives $`Q_S=G_S`$, so $`\mu_S=\gamma_S`$. An identifying ensemble with $`\mu_S=0`$ must therefore be unbalanced.

<a id="heading-d-4"></a>
<a id="app-nonunitality-the-sharp-joint-error-frontier"></a>

## 4. The sharp joint error frontier

For a permitted training loss $`\varepsilon`$ and a physical nonunitality budget $`\eta`$, define

<a id="equation-d-12"></a>
<a id="app-nonunitality-eq-12"></a>

**(D12)**

```math
\Phi_S(\varepsilon,\eta)
=\sup\left\{R(\mathcal E):
\mathcal E\ \text{CPTP},\quad
\epsilon_S(\mathcal E)\leq\varepsilon,\quad
u(\mathcal E)\leq\eta\right\}.
```

For a connected, spanning ensemble with $`\mu_S=0`$, the frontier in Proposition [1](section-05.md#proposition-1) is

<a id="equation-d-13"></a>
<a id="app-nonunitality-eq-13"></a>

**(D13)**

```math
\boxed{
\Phi_S(\varepsilon,\eta)
=\Theta_S\!\left(\varepsilon+
\min\{\eta,\sqrt\varepsilon\}\right).
}
```

The lower and upper comparison constants $`c_S,C_S'>0`$ are valid for $`0\leq\varepsilon\leq\varepsilon_0`$ and all $`\eta\geq0`$. These constants and $`\varepsilon_0>0`$ depend only on the ensemble and dimension.

**Upper bound.** Substituting both budgets in Eq. [(D11)](#equation-d-11) and taking the larger coefficient gives $`R\leq A_S(\varepsilon+\eta)`$ for a finite $`A_S`$. The Mayer–Knill bound gives $`R\leq B_S\sqrt\varepsilon`$ independently of $`\eta`$ (Appendix [A 4](appendix-a.md#heading-a-4)). Taking the better bound gives $`\max\{A_S,B_S\}`$ times

<a id="equation-d-14"></a>
<a id="app-nonunitality-eq-14"></a>

**(D14)**

```math
\min\{\varepsilon+\eta,\sqrt\varepsilon\}
\leq\varepsilon+\min\{\eta,\sqrt\varepsilon\}.
```

**Lower bound.** A depolarizing channel uses the loss allowance while leaving the maximally mixed state unchanged. Take

<a id="equation-d-15"></a>
<a id="app-nonunitality-eq-15"></a>

**(D15)**

```math
\mathcal D_q(X)=(1-q)X+q\mathrm{Tr}(X)I/d
```

For $`0\leq q\leq1`$ the channel is CPTP, has $`u(\mathcal D_q)=0`$, and gives survival probability $`(1-q)+q/d`$ on every pure input. Thus $`R(\mathcal D_q)=\epsilon_S(\mathcal D_q)=q(d-1)/d`$. Taking $`q=d\varepsilon/(d-1)`$ gives $`\Phi_S\geq\varepsilon`$ for sufficiently small $`\varepsilon`$ at any $`\eta\geq0`$.

For the budget-dependent term, take a nonscalar $`L\in\mathcal A_S`$ and the two-Kraus family of Appendix [A 2 b](appendix-a.md#heading-a-2-b). Its image of $`I`$ is the sum of $`K_0K_0^\dagger=I-tL^\dagger L`$ and $`K_1K_1^\dagger=tLL^\dagger`$, giving

<a id="equation-d-16"></a>
<a id="app-nonunitality-eq-16"></a>

**(D16)**

```math
\mathcal E_t(I)-I=t(LL^\dagger-L^\dagger L),
\qquad
u(\mathcal E_t)=\nu_Lt,
\qquad
\nu_L=\frac{\|LL^\dagger-L^\dagger L\|_1}{2d}.
```

A normal matrix has orthogonal eigenspaces for distinct eigenvalues. If $`L`$ were normal, overlapping probes would have equal eigenvalues, and connectivity and spanning would force $`L`$ to be scalar. Thus $`L`$ is nonnormal and $`\nu_L>0`$.

Since $`Q_S(L)=0`$, the expansions in Eq. [(A15)](appendix-a.md#equation-a-15) give $`\epsilon_S(\mathcal E_t)\leq B_Lt^2`$ and $`R(\mathcal E_t)\geq a_Lt`$ for small $`t`$, with fixed positive constants. To satisfy both budgets, keep $`t`$ within the scales $`\sqrt\varepsilon`$ and $`\eta`$. Choose

<a id="equation-d-17"></a>
<a id="app-nonunitality-eq-17"></a>

**(D17)**

```math
t=c_L\min\{\sqrt\varepsilon,\eta\},
```

where $`B_Lc_L^2\leq1`$ and $`\nu_Lc_L\leq1`$. Since $`t\leq c_L\sqrt\varepsilon`$, choosing $`\varepsilon_0`$ small enough ensures the channel is physical and the estimates apply for all $`\eta`$. Both budgets are satisfied:

```math
\epsilon_S(\mathcal E_t)\leq B_Lc_L^2\varepsilon\leq\varepsilon,
\qquad
u(\mathcal E_t)\leq\nu_Lc_L\eta\leq\eta.
```

The risk bound gives $`\Phi_S\geq a_Lc_L\min\{\sqrt\varepsilon,\eta\}`$. Taking the larger of this and the depolarizing bound gives at least half their sum, hence

```math
\Phi_S(\varepsilon,\eta)\geq
\tfrac12\min\{1,a_Lc_L\}\bigl(\varepsilon+\min\{\eta,\sqrt\varepsilon\}\bigr).
```

If instead $`\mu_S>0`$, the unrestricted linear robustness theorem and the same depolarizing lower bound give $`\Phi_S(\varepsilon,\eta)=\Theta_S(\varepsilon)`$, uniformly in $`\eta\geq0`$ for small $`\varepsilon`$.

<a id="heading-d-5"></a>
<a id="app-nonunitality-a-local-realization-of-the-qubit-witness"></a>

## 5. A local realization of the qubit witness

For the equally weighted probes $`|0\rangle`$ and $`|+\rangle`$, the commutator gap is $`\gamma_{S_2}=1/4`$ (Appendix [B 2 a](appendix-b.md#heading-b-2-a)). The sharp unital bound is therefore $`R\leq4\epsilon_{S_2}/3`$.

The nonunital qubit witness from Appendix [B 2](appendix-b.md#heading-b-2) has Kraus operators

<a id="equation-d-18"></a>
<a id="app-nonunitality-eq-18"></a>

**(D18)**

```math
K_0=|0\rangle\langle0|+\sqrt{1-2t}|1\rangle\langle1|,
\qquad
K_1=\sqrt{2t}|+\rangle\langle1|,
\qquad0\leq t\leq\frac12.
```

Prepare the environment qubit in $`|0_e\rangle`$ and, when the system is in $`|1\rangle`$, rotate the environment to $`\sqrt{1-2t}|0_e\rangle+\sqrt{2t}|1_e\rangle`$. Conditioned on $`|1_e\rangle`$, a system flip completes amplitude damping with probability $`2t`$. A Hadamard on the system, conditioned on the same environment state, then sends the jump branch from $`|0\rangle`$ to $`|+\rangle`$. This gives the isometry

<a id="equation-d-19"></a>
<a id="app-nonunitality-eq-19"></a>

**(D19)**

```math
\begin{aligned}
|0\rangle&\longmapsto |0\rangle|0_e\rangle,\\
|1\rangle&\longmapsto
\sqrt{1-2t}|1\rangle|0_e\rangle
+\sqrt{2t}|+\rangle|1_e\rangle.
\end{aligned}
```

Projecting the environment onto $`|0_e\rangle`$ and $`|1_e\rangle`$ gives $`K_0`$ and $`K_1`$, respectively. Tracing it out gives the channel. The implementation uses a constant number of local gates and one initialized environment qubit per use.

To compute its nonunitality, write $`P_1=|1\rangle\langle1|`$ and $`P_+=|+\rangle\langle+|`$. The two terms in $`\mathcal E_t(I)`$ are $`I-2tP_1`$ and $`2tP_+`$. Subtracting $`I`$ gives $`2t(P_+-P_1)`$. Its two eigenvalues are $`\pm\sqrt2\,t`$, so its trace norm is $`2\sqrt2\,t`$. Substituting $`d=2`$ into Eq. [(D9)](#equation-d-9) gives

<a id="equation-d-20"></a>
<a id="app-nonunitality-eq-20"></a>

**(D20)**

```math
\mathcal E_t(I)-I
=t\begin{pmatrix}1&1\\1&-1\end{pmatrix},
\qquad
u(\mathcal E_t)=\frac{t}{\sqrt2}.
```

On $`|+\rangle`$, the jump flag has probability $`t`$, so observing it would reveal a first-order signal. The verifier in Appendices [E](appendix-e.md#appendix-e) and [F](appendix-f.md#appendix-f) receives the reduced system output, whose survival error on $`|+\rangle`$ is quadratic by Eq. [(B7)](appendix-b.md#equation-b-7), with the cancellation explained in Appendix [A 6](appendix-a.md#heading-a-6). Checking the additional promise $`u(\mathcal E)\leq\eta`$ can require inputs beyond the menu because $`I/d`$ may lie outside the convex hull of the probe states.
