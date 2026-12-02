<a id="section-iii"></a>
<a id="main-gap"></a>

# III. The linear-versus-square-root transition

[Paper contents](README.md)

The Kraus identities and channel completion of Ref. [[3](references.md#reference-3)] yield the sharp weighted coefficient.

To quantify the cancellation, apply a matrix $`A`$ to each probe vector and measure the squared length of the component perpendicular to that ray. The weighted mean of these squared lengths is $`Q_S(A)`$. Its kernel $`\mathcal A_S`$ is the space of common right-eigenoperators. The operator variance gap $`\mu_S`$ is the smallest response over traceless matrices of unit Frobenius norm:

<a id="equation-8"></a>
<a id="main-gap-definition"></a>

**(8)**

```math
\begin{aligned}
 Q_S(A)&=\sum_i p_i\|(I-P_i)A\lvert \psi_i\rangle \|_2^2,\\
 \mathcal A_S&=\{A:A\lvert \psi_i\rangle \in\mathbb C\lvert \psi_i\rangle \ \forall i\},\\
 \mu_S&=\min_{\substack{\mathrm{Tr} A=0\\\left\lVert A\right\rVert_F =1}}Q_S(A).
 \end{aligned}
```

Here $`\|\cdot\|_2`$ denotes the Euclidean vector norm, and $`\left\lVert A\right\rVert_F ^2=\mathrm{Tr}(A^\dagger A)`$. A scalar multiple of $`I`$ can be added without changing $`Q_S(A)`$. With positive weights, $`\mathcal A_S`$ is exactly the kernel of this quadratic form. The minimization allows non-Hermitian matrices, such as the normalized traceless part of the qubit jump $`L`$. The rays determine which matrices lie in the kernel; reweighting the rays can change the size of a positive gap.

The survival loss sums the squared perpendicular components of the Kraus actions. The Haar risk sums the squared norms of their traceless parts. Explicitly,

<a id="equation-9"></a>
<a id="main-kraus-identities"></a>

**(9)**

```math
\begin{aligned}
 \epsilon_S(\mathcal E)&=\sum_aQ_S(K_a),\\
 R(\mathcal E)&=\frac1{d+1}\sum_a
  \left\lVert K_a-\frac{\mathrm{Tr} K_a}{d}I\right\rVert_F ^2.
 \end{aligned}
```

Trace preservation gives the survival-loss identity. The Haar second moment gives the risk identity (Appendix [A 1](appendix-a.md#heading-a-1)). Applying the gap to the traceless part of each Kraus operator gives the global bound.

<a id="theorem-1"></a>
<a id="thm:robustness"></a>

**Theorem 1 (Sharp linear robustness).**

For the fixed pure ensemble with positive weights in Eq. [(1)](section-02.md#equation-1), a finite coefficient satisfying $`R(\mathcal E)\le C\epsilon_S(\mathcal E)`$ for every CPTP channel exists if and only if $`\mathcal A_S=\mathbb CI`$, equivalently $`\mu_S>0`$. In that case its optimal value is

<a id="equation-10"></a>
<a id="main-optimal-coefficient"></a>

**(10)**

```math
C_S=\frac1{(d+1)\mu_S}.
```

The inequality holds at every error level, and the optimal ratio is approached by channels tending to the identity.

We set $`C_S=+\infty`$ when $`\mu_S=0`$. Compactness of the traceless unit sphere gives the equivalence between a positive gap and a scalar kernel.

For necessity and sharpness, embed an arbitrary nonscalar direction in an exact channel:

<a id="equation-11"></a>
<a id="main-general-witness"></a>

**(11)**

```math
K_1(t)=\sqrt t\,L,\qquad
 K_0(t)=\sqrt{I-tL^\dagger L},
```

valid for $`0\le t\le\|L\|_{\mathrm{op}}^{-2}`$, where $`\|L\|_{\mathrm{op}}`$ is the largest singular value. For fixed $`L`$, Eq. [(9)](#equation-9) yields

<a id="equation-12"></a>
<a id="main-witness-expansion"></a>

**(12)**

```math
\begin{aligned}
 \epsilon_S(\mathcal E_t)
  &=tQ_S(L)+\frac{t^2}{4}Q_S(L^\dagger L)+O(t^3),\\
 R(\mathcal E_t)
  &=\frac{t}{d+1}\left\lVert L-\frac{\mathrm{Tr} L}{d}I\right\rVert_F ^2+O(t^2).
 \end{aligned}
```

Choosing a normalized traceless gap minimizer gives channels whose risk-to-loss ratio approaches the coefficient in Eq. [(10)](#equation-10). For a nonscalar kernel direction, the linear term in mean survival loss vanishes while the linear term in risk stays positive. The Kraus form ensures complete positivity, and the square-root completion in $`K_0`$ ensures trace preservation. The full construction is given in Appendix [A 2 b](appendix-a.md#heading-a-2-b).

To see why exact identification can coexist with a vanishing gap, join any two rays with nonzero overlap. Zero loss identifies the identity exactly when this graph is connected and the rays span the system [[2](references.md#reference-2)]. At zero loss each Kraus matrix has every probe as an eigenvector, and trace preservation forces the vectors of Kraus eigenvalues to agree across overlap edges. Connectivity and spanning then make all Kraus matrices scalar. A connected basis can therefore identify the exact channel even though a single jump matrix can have different eigenvalues on the basis rays.

Let $`W_S(\varepsilon)=\sup_{\epsilon_S(\mathcal E)\le\varepsilon}R(\mathcal E)`$, where the supremum runs over CPTP channels.

<a id="corollary-1"></a>
<a id="cor:classification"></a>

**Corollary 1 (Robustness classification).**

For a fixed finite pure ensemble with positive weights, failure to span the system or a disconnected overlap graph gives $`W_S(0)>0`$. Otherwise, as $`\varepsilon\downarrow0`$,

<a id="equation-13"></a>
<a id="main-trichotomy"></a>

**(13)**

```math
W_S(\varepsilon)=
 \begin{cases}
 \Theta_S(\sqrt\varepsilon),&\mu_S=0,\\
 C_S\varepsilon+O_S(\varepsilon^2),&\mu_S>0.
 \end{cases}
```

The constants in $`\Theta_S`$ and $`O_S`$ may depend on the fixed ensemble and its dimension.

The square-root upper bound is the established connected-spanning bound of Ref. [[2](references.md#reference-2)], converted to positive weighted losses using $`\max_i e_i\le\epsilon_S/\min_i p_i`$. For the matching lower bound in the identifying case, a nonscalar kernel element obeys $`Q_S(L^\dagger L)>0`$. If this quantity vanished, overlap connectivity would make the Hermitian matrix $`L^\dagger L`$ scalar, so $`L`$ would be proportional to a unitary that must also be scalar. Eliminating $`t`$ in Eq. [(12)](#equation-12) gives the square-root order. For $`\mu_S>0`$, solving the linear loss expansion for $`t`$ gives the leading slope and the quadratic remainder (Appendix [A 5](appendix-a.md#heading-a-5)).

To decide whether the gap is positive for a spanning menu, choose a basis from the probes and expand the remaining probes in those coordinates. Connect two basis indices whenever an additional probe has nonzero coordinates at both. Such a probe forces the two eigenvalues of a common right-eigenoperator to agree. The gap is positive exactly when this coordinate graph is connected. In particular, a single extra ray with all basis coordinates nonzero restores the linear exponent. Appendix [B 1](appendix-b.md#heading-b-1) proves the criterion, including the case of nonorthogonal basis rays. Appendix [B 3](appendix-b.md#heading-b-3) gives a square-root witness for the connected basis of Li et al. [[5](references.md#reference-5)] at every fixed dimension.

Direct evaluation of $`\mu_S`$ from its definition is an eigenvalue problem on the $`d^2-1`$ dimensional traceless space. The coordinate criterion decides positivity but does not give that value. Optimizing the sampling weights in Eq. [(23)](section-06.md#equation-23) is a semidefinite program whose generic matrix constraint acts on the same operator space. Symmetry can reduce this calculation, as in the basis-plus-uniform example below (Appendix [B 4 b](appendix-b.md#heading-b-4-b)).
