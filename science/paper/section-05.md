<a id="section-v"></a>
<a id="main-unitality"></a>

# V. How a noise promise changes the survival signal

[Paper contents](README.md)

A unital relative channel leaves the maximally mixed state unchanged, $`\mathcal E(I)=I`$. For the two probes in Sec. [II](section-02.md#section-ii), this promise restores linear robustness. Throughout this section the finite pure ensemble has positive weights, spans the system, and has a connected overlap graph.

Averaging $`Q_S(A)`$ and $`Q_S(A^\dagger)`$ gives the commutator form $`G_S(A)=\frac12\sum_i p_i\left\lVert [A,P_i]\right\rVert_F ^2`$, where $`[A,P_i]=AP_i-P_iA`$. Minimizing it over traceless matrices of unit Frobenius norm defines the gap $`\gamma_S`$. Under the stated hypotheses, every matrix that commutes with all probe projectors is scalar, which makes this gap positive (Appendix [D 1](appendix-d.md#heading-d-1)).

Displacement of the maximally mixed state is an established diagnostic of nonunitality [[29](references.md#reference-29), [30](references.md#reference-30)]. We measure it by the trace distance

<a id="equation-19"></a>
<a id="main-nonunitality"></a>

**(19)**

```math
u(\mathcal E)=\tfrac12\|\mathcal E(I/d)-I/d\|_1.
```

Here $`\|X\|_1=\mathrm{Tr}\sqrt{X^\dagger X}`$. Given a survival-loss tolerance $`\varepsilon`$ and a nonunitality budget $`\eta`$, let $`\Phi_S(\varepsilon,\eta)`$ be the supremum of $`R`$ over CPTP channels with $`\epsilon_S\le\varepsilon`$ and $`u\le\eta`$.

<a id="proposition-1"></a>
<a id="prop:noise"></a>

**Proposition 1 (Sharp robustness under a noise promise).**

For the fixed identifying ensemble above, every unital CPTP channel satisfies

<a id="equation-20"></a>
<a id="main-unital-bound"></a>

**(20)**

```math
R(\mathcal E)\le\frac{\epsilon_S(\mathcal E)}{(d+1)\gamma_S}.
```

The coefficient is optimal even among unitary alternatives. If $`\mu_S=0`$, then

<a id="equation-21"></a>
<a id="main-budget-frontier"></a>

**(21)**

```math
\Phi_S(\varepsilon,\eta)
 =\Theta_S\!\left(\varepsilon+\min\{\eta,\sqrt\varepsilon\}\right).
```

If $`\mu_S>0`$, then $`\Phi_S(\varepsilon,\eta)=\Theta_S(\varepsilon)`$. Both frontier estimates hold uniformly for $`\eta\ge0`$ and sufficiently small $`\varepsilon`$, with constants depending on the fixed ensemble and dimension.

The exact Kraus identity in Eq. [(D5)](appendix-d.md#equation-d-5) expresses $`\sum_aG_S(K_a)`$ as the weighted survival loss plus a correction involving $`\mathcal E(I)-I`$. For a unital channel that correction vanishes, and the commutator gap gives Eq. [(20)](#equation-20). A Hermitian gap minimizer generates unitary channels whose risk-to-loss ratio approaches the coefficient (Appendix [D 2 a](appendix-d.md#heading-d-2-a)).

For a general CPTP channel, $`\mathcal E(I)-I`$ has zero trace. Its trace pairing with $`\rho_S`$ is therefore controlled by the spectral range $`\Delta_\rho=\lambda_{\max}(\rho_S)-\lambda_{\min}(\rho_S)`$, yielding

<a id="equation-22"></a>
<a id="main-budget-bound"></a>

**(22)**

```math
R(\mathcal E)\le
 \frac{\epsilon_S(\mathcal E)+(d/2)\Delta_\rho u(\mathcal E)}
 {(d+1)\gamma_S}.
```

For balanced ensembles, $`\rho_S=I/d`$, the correction vanishes and $`\mu_S=\gamma_S`$. Every identifying ensemble with $`\mu_S=0`$ is therefore unbalanced.

The frontier’s upper bound combines Eq. [(22)](#equation-22) with square-root robustness. A depolarizing channel supplies the linear lower term. The nonscalar kernel witness in Eq. [(11)](section-03.md#equation-11) has quadratic survival loss and nonunitality linear in $`t`$. Choosing $`t`$ proportional to $`\min\{\eta,\sqrt\varepsilon\}`$ gives the second term. For a positive gap, Theorem [1](section-03.md#theorem-1) and the depolarizing example give the two linear bounds (Appendix [D 4](appendix-d.md#heading-d-4)).

For the two-probe example, $`\gamma_{S_2}=1/4`$ gives the sharp unital bound $`R\le4\epsilon_{S_2}/3`$, and the dissipative witness has $`u(\mathcal E_t)=t/\sqrt2`$.

For an identifying menu with zero gap, the frontier is linear under exact unitality or a budget of order $`\varepsilon`$. A budget between $`\varepsilon`$ and $`\sqrt\varepsilon`$ sets the larger term; if the budget is fixed and positive, the behavior is square-root as $`\varepsilon\to0`$. The upper bound in Eq. [(22)](#equation-22) scales with $`1/\gamma_S`$. To check the budget directly, prepare the maximally mixed state $`I/d`$ and bound the trace distance between the output and $`I/d`$.
