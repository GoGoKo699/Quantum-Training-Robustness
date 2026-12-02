<a id="appendix-a"></a>
<a id="app-robustness"></a>

# Appendix A: Operator geometry and sharp robustness

[Paper contents](README.md)

Fix the dimension $`d\geq 2`$ and the finite ensemble $`S=\{(p_i,P_i)\}_{i=1}^N`$. The weights satisfy $`p_i>0`$ and $`\sum_i p_i=1`$. For a unitary target $`U`$, the relative CPTP channel $`\mathcal E(X)=U^\dagger\mathcal V(X)U`$ expresses the system output in target coordinates.

We compare probe loss and Haar risk through two Kraus identities, then construct exact channels that show when the resulting bound is sharp. Appendix [B](appendix-b.md#appendix-b) turns the kernel condition into a test on the probe rays.

<a id="heading-a-1"></a>
<a id="app-robustness-two-exact-kraus-identities"></a>

## 1. Two exact Kraus identities

Write $`P_i=|\psi_i\rangle\langle\psi_i|`$, with normalized $`\psi_i`$, and define

<a id="equation-a-1"></a>
<a id="app-robustness-eq-1"></a>

**(A1)**

```math
e_i(\mathcal E)=1-\mathrm{Tr}[P_i\mathcal E(P_i)],
\qquad
\epsilon_S(\mathcal E)=\sum_{i=1}^N p_i e_i(\mathcal E),
\qquad
R(\mathcal E)=1-F_{\mathrm{avg}}(\mathcal E,\mathrm{id}).
```

The probe variance measures how much of $`A\psi_i`$ lies outside each probe ray. The decomposition $`A\psi_i=P_iA\psi_i+(I-P_i)A\psi_i`$ is orthogonal, giving

<a id="equation-a-2"></a>
<a id="app-robustness-eq-2"></a>

**(A2)**

```math
\begin{aligned}
Q_S(A)
&=\sum_i p_i\left(\|A\psi_i\|^2-
      |\langle\psi_i|A|\psi_i\rangle|^2\right)\\
&=\sum_i p_i\|(I-P_i)A\psi_i\|^2.
\end{aligned}
```

This is a positive semidefinite quadratic form on the full complex matrix space, with the Hilbert–Schmidt inner product. Since $`(I-P_i)I\psi_i=0`$,

<a id="equation-a-3"></a>
<a id="app-robustness-eq-3"></a>

**(A3)**

```math
Q_S(A+zI)=Q_S(A),\qquad z\in\mathbb C.
```

For any Kraus representation $`\{K_a\}`$ [[51](references.md#reference-51)], projecting the output onto $`P_i`$ gives pass probability $`\sum_a|\langle\psi_i|K_a|\psi_i\rangle|^2`$. Trace preservation, $`\sum_aK_a^\dagger K_a=I`$, makes $`\sum_a\|K_a\psi_i\|^2`$ equal to one. Subtracting the pass probability gives the loss,

<a id="equation-a-4"></a>
<a id="app-robustness-eq-4"></a>

**(A4)**

```math
e_i(\mathcal E)
=\sum_a\left(\|K_a\psi_i\|^2-
 |\langle\psi_i|K_a|\psi_i\rangle|^2\right).
```

Taking the weighted mean gives

<a id="equation-a-5"></a>
<a id="app-robustness-eq-5"></a>

**(A5)**

```math
\boxed{\epsilon_S(\mathcal E)=\sum_a Q_S(K_a).}
```

For a Haar-random ray $`P=\lvert \psi\rangle \langle \psi\rvert`$, write $`|\langle \psi\rvert  A\lvert \psi\rangle |^2=\mathrm{Tr}[(A\otimes A^\dagger)(P\otimes P)]`$. Each $`P\otimes P`$ projects onto the symmetric vector $`\psi\otimes\psi`$, and the Haar average is invariant under every $`V\otimes V`$ with $`V`$ unitary. This action is irreducible on the symmetric subspace, so the average is the projector $`(I+\mathbb F)/2`$ divided by the dimension $`d(d+1)/2`$. The identity contributes $`|\mathrm{Tr} A|^2`$ to the trace and the swap $`\mathbb F`$ contributes $`\mathrm{Tr}(AA^\dagger)=\|A\|_F^2`$. Thus

<a id="equation-a-6"></a>
<a id="app-robustness-eq-6"></a>

**(A6)**

```math
\int |\langle\psi|A|\psi\rangle|^2\,d\psi
=\frac{\|A\|_F^2+|\mathrm{Tr}\,A|^2}{d(d+1)}.
```

Here $`\|\cdot\|_F`$ is the Frobenius norm. Subtract the sum of the averaged pass probabilities from one and use $`\sum_a\|K_a\|_F^2=d`$ from trace preservation. This gives $`(d-d^{-1}\sum_a|\mathrm{Tr} K_a|^2)/(d+1)`$. Removing the scalar projection $`(\mathrm{Tr} K_a)I/d`$ subtracts $`|\mathrm{Tr} K_a|^2/d`$ from each squared norm, so

<a id="equation-a-7"></a>
<a id="app-robustness-eq-7"></a>

**(A7)**

```math
\boxed{
R(\mathcal E)
=\frac{1}{d+1}\sum_a
\left\|K_a-\frac{\mathrm{Tr}\,K_a}{d}I\right\|_F^2.
}
```

Equivalently, if $`F_e`$ is entanglement fidelity with respect to the identity,

<a id="equation-a-8"></a>
<a id="app-robustness-eq-8"></a>

**(A8)**

```math
F_e(\mathcal E)=\frac{1}{d^2}\sum_a|\mathrm{Tr}\,K_a|^2,
\qquad
R(\mathcal E)=\frac{d}{d+1}[1-F_e(\mathcal E)].
```

<a id="heading-a-2"></a>
<a id="app-robustness-the-linear-robustness-theorem"></a>

## 2. Proof of Theorem [1](section-03.md#theorem-1)

Define the common right-eigenoperator space and its gap by

<a id="equation-a-9"></a>
<a id="app-robustness-eq-9"></a>

**(A9)**

```math
\mathcal A_S
=\{A:A\psi_i\in\mathbb C\psi_i\ \text{for every }i\},
\qquad
\mu_S
=\min_{\substack{\mathrm{Tr}\,A=0\\\|A\|_F=1}}Q_S(A).
```

Every squared term has positive weight, so $`Q_S(A)=0`$ exactly when all perpendicular components vanish, giving $`\ker Q_S=\mathcal A_S`$. Subtracting the scalar part and normalizing a nonscalar matrix in this kernel gives a traceless matrix of unit Frobenius norm and zero variance. Conversely, a zero gap supplies such a matrix by compactness of the unit sphere. Hence

<a id="equation-a-10"></a>
<a id="app-robustness-eq-10"></a>

**(A10)**

```math
\mu_S>0\quad\Longleftrightarrow\quad\mathcal A_S=\mathbb CI.
```

We prove Theorem [1](section-03.md#theorem-1) by deriving the global bound and then constructing physical channels that test necessity and sharpness. When $`\mu_S>0`$, the candidate coefficient is

<a id="equation-a-11"></a>
<a id="app-robustness-eq-11"></a>

**(A11)**

```math
C_S=\frac{1}{(d+1)\mu_S}.
```

<a id="heading-a-2-a"></a>
<a id="app-robustness-proof-of-the-upper-bound"></a>

### a. Proof of the upper bound

Set $`K_a^0=K_a-\mathrm{Tr}(K_a)I/d`$. The loss is invariant under this shift. Applying the gap to each normalized traceless part and scaling back gives $`Q_S(K_a^0)\geq\mu_S\|K_a^0\|_F^2`$, also valid when $`K_a^0=0`$. Summing gives the global bound,

<a id="equation-a-12"></a>
<a id="app-robustness-eq-12"></a>

**(A12)**

```math
\epsilon_S(\mathcal E)
=\sum_a Q_S(K_a^0)
\geq\mu_S\sum_a\|K_a^0\|_F^2
=(d+1)\mu_S R(\mathcal E).
```

<a id="heading-a-2-b"></a>
<a id="app-robustness-a-physical-family-that-tests-necessity-and-sharpness"></a>

### b. A physical family that tests necessity and sharpness

To realize a prescribed nonscalar direction $`L`$ with weight of order $`t`$, give it Kraus amplitude $`\sqrt t`$ and complete the remaining probability through $`K_0`$. With $`B=L^\dagger L`$, set

<a id="equation-a-13"></a>
<a id="app-robustness-eq-13"></a>

**(A13)**

```math
K_1(t)=\sqrt t\,L,
\qquad
K_0(t)=\sqrt{I-tB},
\qquad
0\leq t\leq\|L\|_{\mathrm{op}}^{-2}.
```

The bound on $`t`$ makes every eigenvalue of $`I-tB`$ nonnegative. The two terms $`K_1^\dagger K_1=tB`$ and $`K_0^\dagger K_0=I-tB`$ sum to $`I`$, so the channel $`\mathcal E_t`$ is exactly CPTP. To expand $`K_0`$, diagonalize the positive matrix $`B`$ and apply the Taylor expansion of $`\sqrt{1-tb}`$ to each eigenvalue $`b`$. This gives

<a id="equation-a-14"></a>
<a id="app-robustness-eq-14"></a>

**(A14)**

```math
K_0(t)=I-\frac t2B-\frac{t^2}{8}B^2+O(t^3).
```

For the loss, $`K_1`$ contributes $`tQ_S(L)`$. Projecting perpendicular to a probe removes the identity term of $`K_0`$, leaving $`-t(I-P_i)B\psi_i/2+O(t^2)`$. For the risk, the traceless part of $`K_0`$ is of order $`t`$ and its squared norm is of order $`t^2`$. At fixed $`L`$ and dimension this gives

<a id="equation-a-15"></a>
<a id="app-robustness-eq-15"></a>

**(A15)**

```math
\begin{aligned}
\epsilon_S(\mathcal E_t)
&=tQ_S(L)+\frac{t^2}{4}Q_S(B)+O(t^3),\\
R(\mathcal E_t)
&=\frac{t}{d+1}
 \left\|L-\frac{\mathrm{Tr}\,L}{d}I\right\|_F^2+O(t^2).
\end{aligned}
```

If $`\mu_S>0`$, choose a traceless minimizer $`L`$ of unit Frobenius norm. The leading terms are $`\mu_St`$ in the loss and $`t/(d+1)`$ in the risk, so

<a id="equation-a-16"></a>
<a id="app-robustness-eq-16"></a>

**(A16)**

```math
\lim_{t\downarrow0}
\frac{R(\mathcal E_t)}{\epsilon_S(\mathcal E_t)}
=\frac{1}{(d+1)\mu_S}.
```

The limit rules out a smaller coefficient. If $`\mathcal A_S`$ contains a nonscalar $`L`$, then $`Q_S(L)=0`$ and the loss is $`O(t^2)`$, while the risk has a positive linear term. This rules out any finite coefficient in the zero-gap case.

<a id="heading-a-2-c"></a>
<a id="app-robustness-what-the-optimal-coefficient-does-and-does-not-determine"></a>

### c. Leading slope of the worst-case loss curve

Define the worst-case curve

<a id="equation-a-17"></a>
<a id="app-robustness-eq-17"></a>

**(A17)**

```math
W_S(\varepsilon)
=\sup\{R(\mathcal E):\mathcal E\ \text{CPTP},
\epsilon_S(\mathcal E)\leq\varepsilon\}.
```

If $`\mu_S>0`$, the upper bound and the same minimizing family imply

<a id="equation-a-18"></a>
<a id="app-robustness-eq-18"></a>

**(A18)**

```math
W_S(\varepsilon)=C_S\varepsilon+O(\varepsilon^2)
\qquad(\varepsilon\downarrow0),
\qquad
W_S(\varepsilon)\leq C_S\varepsilon\quad\text{for every }\varepsilon.
```

The loss is analytic near zero with derivative $`\mu_S>0`$, so $`\epsilon_S(\mathcal E_t)=\varepsilon`$ has a small solution $`t=\varepsilon/\mu_S+O(\varepsilon^2)`$. Substituting into the risk gives a feasible channel of risk $`C_S\varepsilon+O(\varepsilon^2)`$. Equation [(A12)](#equation-a-12) gives the upper bound.

<a id="heading-a-3"></a>
<a id="app-robustness-exact-identification"></a>

## 3. Exact identification

Let the **overlap graph** have one vertex for each probe and an edge between distinct $`i,j`$ whenever $`\langle\psi_i|\psi_j\rangle\neq0`$.

**Known identification theorem.** The only CPTP channel with $`\epsilon_S=0`$ is the identity if and only if the probes span $`\mathbb C^d`$ and their overlap graph is connected. This is Theorem 1 of Mayer–Knill [[2](references.md#reference-2)]. The minimum-setting consequences also appear in Li et al. [[5](references.md#reference-5)].

At zero loss, Eq. [(A5)](#equation-a-5) gives $`K_a\psi_i=\lambda_{ai}\psi_i`$ for every $`a,i`$. Taking diagonal and off-diagonal matrix elements of $`\sum_aK_a^\dagger K_a=I`$ between probes gives

<a id="equation-a-19"></a>
<a id="app-robustness-eq-19"></a>

**(A19)**

```math
\sum_a|\lambda_{ai}|^2=1,
\qquad
\langle\psi_i|\psi_j\rangle
=\langle\psi_i|\psi_j\rangle
\sum_a\overline{\lambda_{ai}}\lambda_{aj}.
```

The coefficient vectors $`(\lambda_{ai})_a`$ have unit norm and inner product one across each overlap edge, so they coincide there. Connectivity propagates this equality to every probe, and spanning makes each $`K_a`$ scalar on the whole space. The scalars have squared magnitudes summing to one, giving the identity channel.

If the probes occupy a proper subspace $`V`$, the unitary $`I_V\oplus iI_{V^\perp}`$ fixes every probe projector but changes the relative phase of a superposition across the two subspaces. If the overlap graph is disconnected, the spans of distinct components are orthogonal, so assigning distinct phases to two component spans has the same effect. In either case the nonscalar unitary has positive risk by Eq. [(A7)](#equation-a-7).

Exact identification constrains all Kraus operators jointly through trace preservation. The linear bound asks for a stronger condition on individual matrices in $`\mathcal A_S`$.

<a id="heading-a-4"></a>
<a id="app-robustness-imported-square-root-upper-bound"></a>

## 4. Square-root upper bound for identifying ensembles

Mayer–Knill’s square-root bound requires spanning probes and a connected overlap graph. Choose $`d`$ independent probes with Gram matrix $`G_B`$ and label them $`1,\ldots,d`$. Give each overlap edge $`(i,j)`$ length $`|\langle\psi_i|\psi_j\rangle|^{-1/2}`$. Let $`W_{kl}`$ be the shortest-path distance between basis vertices $`k,l`$, allowing paths through all probes. The coefficient is

<a id="equation-a-20"></a>
<a id="app-robustness-eq-20"></a>

**(A20)**

```math
C_{\mathrm{MK}}
=\frac{2}{d}\left[
\frac{2}{d}\sum_{1\leq l\lt  k\leq d}W_{kl}^2
+\sum_{k=1}^d\sqrt{(G_B^{-1})_{kk}}
\right].
```

Mayer–Knill, Theorem 2 and Appendix B [[2](references.md#reference-2)], establish, with $`s=\max_i e_i(\mathcal E)`$,

<a id="equation-a-21"></a>
<a id="app-robustness-eq-21"></a>

**(A21)**

```math
1-F_e(\mathcal E)
\leq C_{\mathrm{MK}}\sqrt s+O_S(s)
\qquad(s\downarrow0).
```

The invertible Gram matrix and finite path lengths make $`C_{\mathrm{MK}}`$ finite. Absorbing the remainder into the square-root term gives $`1-F_e\leq A_S\sqrt{s}`$ for $`s\leq s_0`$, with $`A_S,s_0>0`$ fixed by the ensemble.

Set $`p_{\min}=\min_i p_i>0`$. The probe attaining $`s`$ contributes at least $`p_{\min}s`$ to the mean, so $`s\leq\epsilon_S/p_{\min}`$. Multiplying the bound on $`1-F_e`$ by $`d/(d+1)`$ gives the Haar risk bound

<a id="equation-a-22"></a>
<a id="app-robustness-eq-22"></a>

**(A22)**

```math
R(\mathcal E)
\leq\frac{d A_S}{(d+1)\sqrt{p_{\min}}}
\sqrt{\epsilon_S(\mathcal E)}
```

whenever $`\epsilon_S\leq p_{\min}s_0`$. Above that threshold, $`R\leq1`$ gives the bound with coefficient $`(p_{\min}s_0)^{-1/2}`$. Taking $`B_S`$ at least as large as both coefficients yields

<a id="equation-a-23"></a>
<a id="app-robustness-eq-23"></a>

**(A23)**

```math
\boxed{
R(\mathcal E)\leq B_S\sqrt{\epsilon_S(\mathcal E)}
\quad\text{for every CPTP }\mathcal E.
}
```

<a id="heading-a-5"></a>
<a id="app-robustness-the-sharp-robustness-trichotomy"></a>

## 5. Proof of Corollary [1](section-03.md#corollary-1)

The nonidentifying case follows from the positive-risk channels constructed in Appendix [A 3](#heading-a-3). For a positive gap, Appendix [A 2 c](#heading-a-2-c) gives the leading slope and quadratic remainder. For an identifying ensemble with zero gap, Appendix [A 4](#heading-a-4) supplies the square-root upper bound.

To prove the matching square-root lower bound, choose a nonscalar $`L\in\mathcal A_S`$. If $`Q_S(L^\dagger L)=0`$, every probe would be an eigenvector of $`L^\dagger L`$. Distinct eigenvalues of a Hermitian matrix have orthogonal eigenspaces, so connectivity and spanning force $`L^\dagger L=cI`$. Here $`c>0`$ since $`L\ne0`$. Then $`L/\sqrt c`$ is a unitary that fixes all probes, and exact identification makes it scalar, a contradiction. Thus

<a id="equation-a-24"></a>
<a id="app-robustness-eq-24"></a>

**(A24)**

```math
\beta_L=\frac14Q_S(L^\dagger L)>0,
\qquad
a_L=\frac{1}{d+1}
\left\|L-\frac{\mathrm{Tr}\,L}{d}I\right\|_F^2>0.
```

For the exact family above,

<a id="equation-a-25"></a>
<a id="app-robustness-eq-25"></a>

**(A25)**

```math
\epsilon_S(\mathcal E_t)=\beta_Lt^2+O(t^3),
\qquad
R(\mathcal E_t)=a_Lt+O(t^2).
```

The analytic loss has positive derivative $`2\beta_Lt+O(t^2)`$ for small positive $`t`$, so it attains every sufficiently small $`\varepsilon>0`$. Taking a square root gives $`\sqrt\varepsilon=\sqrt{\beta_L}\,t+O(t^2)`$, or $`t=\sqrt{\varepsilon/\beta_L}+O(\varepsilon)`$. Substituting into the risk gives

<a id="equation-a-26"></a>
<a id="app-robustness-eq-26"></a>

**(A26)**

```math
W_S(\varepsilon)
\geq\frac{a_L}{\sqrt{\beta_L}}\sqrt\varepsilon+O(\varepsilon).
```

<a id="heading-a-6"></a>
<a id="app-robustness-first-order-invisibility-is-a-statement-about-the-loss"></a>

## 6. First-order cancellation of survival loss

The jump Kraus term contributes $`tLXL^\dagger`$. Expanding $`K_0XK_0^\dagger`$ gives the two compensation terms $`-tBX/2`$ and $`-tXB/2`$. Together they yield

<a id="equation-a-27"></a>
<a id="app-robustness-eq-27"></a>

**(A27)**

```math
\mathcal E_t(X)
=X+t\left(LXL^\dagger-\frac12\{L^\dagger L,X\}\right)+O(t^2).
```

The derivative at $`t=0`$ has the standard single-jump form of a Gorini–Kossakowski–Sudarshan–Lindblad generator [[52](references.md#reference-52), [53](references.md#reference-53)]. When $`L\psi_i=\lambda_i\psi_i`$, the jump term on $`P_i`$ is $`LP_iL^\dagger=|\lambda_i|^2P_i`$. Also $`P_iBP_i=\|L\psi_i\|^2P_i=|\lambda_i|^2P_i`$. Splitting $`BP_i`$ and $`P_iB`$ at the projector shows how the portion along $`P_i`$ cancels, leaving

<a id="equation-a-28"></a>
<a id="app-robustness-eq-28"></a>

**(A28)**

```math
\left.\frac{d}{dt}\mathcal E_t(P_i)\right|_{t=0}
=-\frac12\left[(I-P_i)BP_i+P_iB(I-P_i)\right].
```

The expectation of this derivative in $`P_i`$ is zero. The off-diagonal terms can be nonzero, so the output can change at first order with survival loss beginning at second order. Kraus et al. show that pure stationary states require both the common jump-eigenvector condition and an additional effective-Hamiltonian condition (Theorem 1) [[54](references.md#reference-54)].

Appendix [D 4](appendix-d.md#heading-d-4) computes the witness’s nonunitality and shows how a bound on it limits the square-root regime.
