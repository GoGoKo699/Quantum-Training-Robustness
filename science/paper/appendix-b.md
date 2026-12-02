<a id="appendix-b"></a>
<a id="app-probe-geometry"></a>

# Appendix B: Probe geometry, exact witnesses, and sampling weights

[Paper contents](README.md)

Let $`d\geq2`$ and let $`N`$ distinct probe rays have positive weights. The variance gap $`\mu_S`$ controls the conversion from probe loss to Haar risk (Appendix [A](appendix-a.md#appendix-a)). The coordinate-support graph tests whether the gap is positive. We then compute two witnesses for zero-gap menus and optimize the weights for a positive-gap menu.

<a id="heading-b-1"></a>
<a id="app-probe-geometry-a-coordinate-support-criterion"></a>

## 1. A coordinate-support criterion

Assume the probes span $`\mathbb C^d`$. Select a basis $`b_1,\ldots,b_d`$ from them, form the invertible matrix $`B=[b_1\ \cdots\ b_d]`$, and expand every remaining probe as

<a id="equation-b-1"></a>
<a id="app-probe-geometry-eq-1"></a>

**(B1)**

```math
\psi_i=\sum_{j=1}^d c_{ij}b_j.
```

The **coordinate-support graph** joins basis indices $`j`$ and $`k`$ whenever an extra probe has both $`c_{ij}\neq0`$ and $`c_{ik}\neq0`$. It has the same components on basis vertices as the vector matroid’s dependence graph, in which each extra probe is joined to the basis vectors in its support [[55](references.md#reference-55)].

**Coordinate-support proposition.** If this graph has $`m`$ connected components, then

<a id="equation-b-2"></a>
<a id="app-probe-geometry-eq-2"></a>

**(B2)**

```math
\mathcal A_S
=\left\{B\mathrm{diag}(\lambda_1,\ldots,\lambda_d)B^{-1}:
\lambda_j\text{ is constant on each component}\right\},
\qquad
\dim_{\mathbb C}\mathcal A_S=m.
```

In particular, $`\mu_S>0`$ if and only if the coordinate-support graph is connected.

**Proof.** Since $`Ab_j=\lambda_j b_j`$, the common right-eigenoperator $`A`$ has the stated diagonal representation even in a nonorthogonal basis. Matching the coefficient of $`b_j`$ in $`A\psi_i=\lambda_i'\psi_i`$ gives

<a id="equation-b-3"></a>
<a id="app-probe-geometry-eq-3"></a>

**(B3)**

```math
(\lambda_j-\lambda_i')c_{ij}=0\qquad\text{for every }j.
```

Every nonzero $`c_{ij}`$ forces $`\lambda_j=\lambda_i'`$, so eigenvalues agree along graph paths. Conversely, a single eigenvalue per component suffices because each extra probe has its entire support within one component. This gives $`m`$ free complex parameters. For $`m=1`$ the kernel is scalar. For $`m>1`$, subtracting $`(\mathrm{Tr} A/d)I`$ from a nonscalar kernel element and normalizing produces a traceless matrix of unit Frobenius norm with zero variance.

The component count is the dimension of $`\mathcal A_S`$ and is therefore independent of the chosen basis. Equivalently, $`\mu_S>0`$ exactly when there is no decomposition

<a id="equation-b-4"></a>
<a id="app-probe-geometry-eq-4"></a>

**(B4)**

```math
\mathbb C^d=V_1\oplus\cdots\oplus V_m,\qquad m\geq2,
```

with every ray contained in one summand. A disconnected graph supplies the summands by grouping basis vectors. Conversely, projection onto one summand along the others gives a nonscalar common right-eigenoperator. The summands may be nonorthogonal and the projections non-Hermitian.

<a id="heading-b-1-a"></a>
<a id="app-probe-geometry-the-two-connectivity-conditions"></a>

### a. The two connectivity conditions

The overlap-graph criterion is the Mayer–Knill identification theorem [[2](references.md#reference-2)], also used in Li et al. [[5](references.md#reference-5)].

<a id="table-b-1"></a>

| Graph | Vertices and edges | Property it detects |
| --- | --- | --- |
| Overlap graph | Two probe rays are joined if their inner product is nonzero | With spanning, exact identification of the unitary target |
| Coordinate-support graph | Two selected basis indices are joined when an extra probe uses both | A scalar common right-eigenoperator space and linear robustness |

A basis of $`d`$ probes has $`d`$ isolated vertices in the coordinate-support graph. A connected overlap graph still gives exact identification, though its zero variance gap puts arbitrary CPTP alternatives in the square-root regime. For example, $`|0\rangle`$ and $`|+\rangle`$ overlap and span, and a non-Hermitian matrix can assign them distinct eigenvalues. Adding $`|1\rangle=\sqrt2|+\rangle-|0\rangle`$ supplies the missing edge and forces those eigenvalues to agree. In any dimension, one extra ray with all basis coordinates nonzero joins every pair and restores a linear bound.

<a id="heading-b-2"></a>
<a id="app-probe-geometry-an-exact-qubit-example"></a>

## 2. An exact qubit example

Take the equally weighted two-ray ensemble

<a id="equation-b-5"></a>
<a id="app-probe-geometry-eq-5"></a>

**(B5)**

```math
S_2=\{|0\rangle,|+\rangle\},\qquad
|+\rangle=\frac{|0\rangle+|1\rangle}{\sqrt2}.
```

Consider the jump matrix $`L`$ and its trace-preserving completion

<a id="equation-b-6"></a>
<a id="app-probe-geometry-eq-6"></a>

**(B6)**

```math
L=\begin{pmatrix}0&1\\0&1\end{pmatrix},
\qquad
K_0=\begin{pmatrix}1&0\\0&r\end{pmatrix},
\qquad
K_1=\sqrt t\,L,
\qquad
r=\sqrt{1-2t},\quad0\leq t\leq\frac12.
```

Here $`K_1^\dagger K_1=2t|1\rangle\langle1|`$, so $`r^2=1-2t`$ ensures trace preservation. Neither Kraus operator moves $`|0\rangle`$ out of its ray. On $`|+\rangle`$, the jump stays in the ray and only $`K_0`$ leaks, with amplitude $`\langle -|K_0|+\rangle=(1-r)/2`$ for $`|-\rangle=(|0\rangle-|1\rangle)/\sqrt2`$. On $`|1\rangle`$, only $`K_1`$ leaks, with amplitude $`\langle 0|K_1|1\rangle=\sqrt{t}`$. Squaring the amplitudes gives

<a id="equation-b-7"></a>
<a id="app-probe-geometry-eq-7"></a>

**(B7)**

```math
e_0=0,
\qquad
e_+=\frac{(1-r)^2}{4},
\qquad
e_1=t.
```

The fidelity identity in Appendix [A 1](appendix-a.md#heading-a-1), with Kraus traces $`1+r`$ and $`\sqrt t`$, gives $`R=[4-(1+r)^2-t]/6`$. Writing $`h=1-r`$ gives $`2t=2h-h^2`$ and $`h=\sqrt{8\epsilon_{S_2}}`$. Hence the exact curve on $`0\leq t\leq1/2`$ is

<a id="equation-b-8"></a>
<a id="app-probe-geometry-eq-8"></a>

**(B8)**

```math
\epsilon_{S_2}=\frac{(1-r)^2}{8},
\qquad
R=\frac{1-r}{3}+\frac t6
=\sqrt{2\epsilon_{S_2}}-\frac23\epsilon_{S_2}.
```

<a id="heading-b-2-a"></a>
<a id="app-probe-geometry-computing-the-gaps"></a>

### a. Computing the gaps

In the orthonormal Pauli basis write $`A=(a_x\sigma_x+a_y\sigma_y+a_z\sigma_z)/\sqrt2`$, with complex coefficients. Each ray has one perpendicular direction, so the leakage amplitudes are

```math
\begin{aligned}
\langle 1|A|0\rangle&=(a_x+\mathrm i a_y)/\sqrt2,\\
\langle -|A|+\rangle&=(-\mathrm i a_y+a_z)/\sqrt2,\\
\langle 0|A|1\rangle&=(a_x-\mathrm i a_y)/\sqrt2.
\end{aligned}
```

Averaging the first two squared moduli gives $`Q_{S_2}`$. The two unit rows have overlap modulus $`1/2`$, so the nonzero spectrum comes from their Gram matrix scaled by $`1/2`$, with diagonal $`1/2`$ and off-diagonal modulus $`1/4`$.

<a id="equation-b-9"></a>
<a id="app-probe-geometry-eq-9"></a>

**(B9)**

```math
\frac14
\begin{pmatrix}
1&i&0\\
-i&2&i\\
0&-i&1
\end{pmatrix},
\qquad
\mathrm{spec}(Q_{S_2})=\left\{0,\frac14,\frac34\right\}.
```

Setting both amplitudes to zero gives $`a_x=-\mathrm i a_y`$ and $`a_z=\mathrm i a_y`$. This complex direction is spanned by the traceless part of $`L`$ in Eq. [(B6)](#equation-b-6).

Give all three rays equal weights. The $`a_x`$ and $`a_y`$ cross terms for $`|0\rangle`$ and $`|1\rangle`$ cancel, leaving an $`x`$ eigenvalue of $`1/3`$ and a $`2\times2`$ block with trace $`4/6`$ and determinant $`2/36`$.

<a id="equation-b-10"></a>
<a id="app-probe-geometry-eq-10"></a>

**(B10)**

```math
\frac16
\begin{pmatrix}
2&0&0\\
0&3&i\\
0&-i&1
\end{pmatrix},
\qquad
\mathrm{spec}(Q_{S_3})
=\left\{\frac{2-\sqrt2}{6},\frac13,
\frac{2+\sqrt2}{6}\right\}.
```

Taking the smallest eigenvalue and applying the sharp coefficient $`1/(3\mu_{S_3})`$ gives

<a id="equation-b-11"></a>
<a id="app-probe-geometry-eq-11"></a>

**(B11)**

```math
\mu_{S_3}=\frac{2-\sqrt2}{6},
\qquad
R\leq(2+\sqrt2)\epsilon_{S_3}.
```

The commutator form (Appendix [D](appendix-d.md#appendix-d)) also includes leakage from the perpendicular ray into each probe. Half the sum of the two squared amplitudes is $`(|a_x|^2+|a_y|^2)/2`$ for $`|0\rangle`$ and $`(|a_y|^2+|a_z|^2)/2`$ for $`|+\rangle`$. Their average $`(|a_x|^2+2|a_y|^2+|a_z|^2)/4`$ has minimum $`\gamma_{S_2}=1/4`$ on traceless matrices of unit Frobenius norm, giving the sharp bound $`R\leq4\epsilon_{S_2}/3`$ for unital alternatives.

<a id="heading-b-3"></a>
<a id="app-probe-geometry-a-minimal-identifying-family-in-arbitrary-dimension"></a>

## 3. A minimal identifying family in arbitrary dimension

Use the connected basis of Eq. (15) in Ref. [[5](references.md#reference-5)],

<a id="equation-b-12"></a>
<a id="app-probe-geometry-eq-12"></a>

**(B12)**

```math
u=\frac1{\sqrt d}\sum_{j=0}^{d-1}|j\rangle,
\qquad
S_-=\{|1\rangle,\ldots,|d-1\rangle,u\}.
```

Only $`u`$ has a nonzero $`|0\rangle`$ coordinate, so it completes the other $`d-1`$ rays to a basis. Its nonzero overlaps with all those mutually orthogonal rays make the overlap graph a connected star. The basis therefore identifies the target exactly with $`\mu_{S_-}=0`$.

Choose

<a id="equation-b-13"></a>
<a id="app-probe-geometry-eq-13"></a>

**(B13)**

```math
L=\sqrt d\,|u\rangle\langle0|,
\qquad
K_1=\sqrt t\,L,
\qquad
K_0=I+\left(\sqrt{1-dt}-1\right)|0\rangle\langle0|,
\qquad
0\leq t\leq\frac1d.
```

Since $`L^\dagger L=d|0\rangle\langle0|`$, the channel is trace preserving. The computational probes in $`S_-`$ are fixed by $`K_0`$ and annihilated by $`L`$, and $`Lu=u`$. Put $`h=1-\sqrt{1-dt}`$ and let $`b`$ be the weight on $`u`$. Only $`K_0u=u-(h/\sqrt d)|0\rangle`$ contributes to the loss. The squared norm of the part of $`|0\rangle`$ perpendicular to $`u`$ is $`1-1/d`$, giving

<a id="equation-b-14"></a>
<a id="app-probe-geometry-eq-14"></a>

**(B14)**

```math
e_u=\frac{d-1}{d^2}h^2,
\qquad
\epsilon_{S_-}=\frac{b(d-1)}{d^2}h^2.
```

The Kraus traces $`d-h`$ and $`\sqrt t`$ give $`R=(2dh-h^2-t)/[d(d+1)]`$. Substituting $`dt=2h-h^2`$ and $`h=d\sqrt{\epsilon_{S_-}}/\sqrt{b(d-1)}`$ yields

<a id="equation-b-15"></a>
<a id="app-probe-geometry-eq-15"></a>

**(B15)**

```math
\begin{aligned}
R
&=\frac{2(d-1)}{d^2}h
 -\frac{d-1}{d^2(d+1)}h^2\\
&=\frac{2\sqrt{d-1}}{d\sqrt b}\sqrt{\epsilon_{S_-}}
 -\frac{\epsilon_{S_-}}{b(d+1)}.
\end{aligned}
```

For uniform weights, $`b=1/d`$, this becomes

<a id="equation-b-16"></a>
<a id="app-probe-geometry-eq-16"></a>

**(B16)**

```math
R=2\sqrt{\frac{d-1}{d}}\sqrt{\epsilon_{S_-}}
-\frac{d}{d+1}\epsilon_{S_-}.
```

Adding $`|0\rangle`$ detects the jump at first order. The output $`K_1|0\rangle=\sqrt{dt}\,u`$ gives loss $`dt(1-1/d)=(d-1)t`$. On the enlarged menu, $`u`$ has full support in the computational basis and makes the variance gap positive.

Both $`R`$ and $`\epsilon_{S_-}`$ increase with $`h\in[0,1]`$. At $`h=1`$ the mean loss with uniform weights is $`(d-1)/d^3`$ and the Haar risk is

<a id="equation-b-17"></a>
<a id="app-probe-geometry-eq-17"></a>

**(B17)**

```math
R_{\max,\mathrm{witness}}
=\frac{(d-1)(2d+1)}{d^2(d+1)}=O(d^{-1}).
```

The curve shows square-root behavior at fixed dimension, with a risk range that shrinks as $`d`$ grows. Appendix [F](appendix-f.md#appendix-f) gives a construction at fixed global accuracy for independent qubit channels.

<a id="heading-b-4"></a>
<a id="app-probe-geometry-the-full-basis-plus-one-uniform-ray"></a>

## 4. The full basis plus one uniform ray

Consider the basis-plus-superposition menu $`S_+=\{|0\rangle,\ldots,|d-1\rangle,u\}`$ studied in gate characterization [[2](references.md#reference-2)]. Give each basis ray weight $`a=(1-b)/d`$ and the uniform ray weight $`b\in(0,1)`$.

Let $`\Pi_{\mathrm{off}}`$ be the Hilbert–Schmidt orthogonal projection onto matrices whose computational-basis diagonal vanishes, and let

<a id="equation-b-18"></a>
<a id="app-probe-geometry-eq-18"></a>

**(B18)**

```math
\mathcal R_u(A)=(I-|u\rangle\langle u|)A|u\rangle\langle u|.
```

The orthogonal projection $`\mathcal R_u`$ retains only the part of $`A`$ that maps $`u`$ into $`u^\perp`$, giving squared leakage $`\|\mathcal R_u(A)\|_F^2`$ on $`u`$. The squared leakage on $`|j\rangle`$ is $`\sum_{i\ne j}|A_{ij}|^2`$, so the sum over basis rays is $`\|\Pi_{\mathrm{off}} A\|_F^2`$. The variance operator is

<a id="equation-b-19"></a>
<a id="app-probe-geometry-eq-19"></a>

**(B19)**

```math
Q_{S_+}=a\Pi_{\mathrm{off}}+b\mathcal R_u.
```

<a id="heading-b-4-a"></a>
<a id="app-probe-geometry-spectrum"></a>

### a. Spectrum

An orthonormal basis $`v_1,\ldots,v_{d-1}`$ of $`u^\perp`$ gives an orthonormal basis $`q_j=|v_j\rangle\langle u|`$ for the range of $`\mathcal R_u`$. The traceless diagonal of $`q_j`$ has entries $`(v_j)_k/\sqrt d`$, so the squared norms of its diagonal and off-diagonal parts are $`1/d`$ and $`(d-1)/d`$. Normalize these two parts to give coordinates $`(1/\sqrt d,\sqrt{(d-1)/d})`$ for $`q_j`$. On the resulting plane, $`\mathcal R_u`$ projects onto $`q_j`$ and $`\Pi_{\mathrm{off}}`$ acts as $`\mathrm{diag}(0,1)`$. This gives

<a id="equation-b-20"></a>
<a id="app-probe-geometry-eq-20"></a>

**(B20)**

```math
\begin{pmatrix}
b/d&b\sqrt{d-1}/d\\
b\sqrt{d-1}/d&a+b(d-1)/d
\end{pmatrix}.
```

The diagonal parts inherit the orthogonality of the $`v_j`$. Since the full $`q_j`$ are also orthogonal, their off-diagonal parts are orthogonal as well. Each plane contributes two eigenvalues, determined by its trace $`a+b`$ and determinant $`ab/d`$.

<a id="equation-b-21"></a>
<a id="app-probe-geometry-eq-21"></a>

**(B21)**

```math
\lambda_\pm
=\frac{a+b\pm\sqrt{(a+b)^2-4ab/d}}{2}.
```

These planes use all $`d-1`$ traceless diagonal directions and $`d-1`$ of the $`d(d-1)`$ off-diagonal directions. The other $`(d-1)^2`$ off-diagonal directions are orthogonal to the $`q_j`$ and fixed by $`\Pi_{\mathrm{off}}`$, giving eigenvalue $`a`$. Both projections annihilate the identity. The spectrum is

<a id="table-b-2"></a>

| Eigenvalue | Multiplicity |
| --- | --- |
| $`0`$ | $`1`$ |
| $`a`$ | $`(d-1)^2`$ |
| $`\lambda_-`$ | $`d-1`$ |
| $`\lambda_+`$ | $`d-1`$ |

The characteristic polynomial at $`a`$ is $`-ab(1-1/d)\lt 0`$, placing $`a`$ between the two roots. Thus $`\mu_{S_+}=\lambda_-`$. Setting $`a=b=1/(d+1)`$ and rationalizing the reciprocal for $`C_{S_+}`$ gives

<a id="equation-b-22"></a>
<a id="app-probe-geometry-eq-22"></a>

**(B22)**

```math
\mu_{S_+}
=\frac{1-\sqrt{1-1/d}}{d+1},
\qquad
C_{S_+}=d+\sqrt{d(d-1)}.
```

<a id="heading-b-4-b"></a>
<a id="app-probe-geometry-optimizing-all-sampling-weights"></a>

### b. Optimizing all sampling weights

The gap is concave in the weights because it is a minimum of linear functions. Permuting the basis fixes $`u`$ and preserves the gap by unitary conjugation. Averaging the permuted weights therefore cannot lower the gap. The average assigns $`(1-b)/d`$ to each basis ray, so optimizing over $`b`$ gives the optimum over all distributions on the menu.

The smaller eigenvalue satisfies

<a id="equation-b-23"></a>
<a id="app-probe-geometry-eq-23"></a>

**(B23)**

```math
\mu^2-\frac{1+(d-1)b}{d}\mu+\frac{b(1-b)}{d^2}=0.
```

The gap vanishes at both endpoints and is positive and differentiable in the interior. At its interior maximum $`\mathrm d\mu/\mathrm db=0`$, so differentiating Eq. [(B23)](#equation-b-23) gives

<a id="equation-b-24"></a>
<a id="app-probe-geometry-eq-24"></a>

**(B24)**

```math
\mu=\frac{1-2b}{d(d-1)}.
```

Set $`m=d-1`$ and substitute $`b=(1-dm\mu)/2`$ into Eq. [(B23)](#equation-b-23) to get

```math
(m^2+4)(d\mu)^2-2(m+2)d\mu+1=0,
```

with roots $`d\mu=1/(m+2\pm2\sqrt m)`$. The smaller block eigenvalue must lie below half the trace, so

```math
\begin{gathered}
2\mu-(a+b)\\
=\frac{(m^2+4)d\mu-(m+2)}{2d}\lt 0.
\end{gathered}
```

This selects the denominator $`m+2+2\sqrt m`$ and yields

<a id="equation-b-25"></a>
<a id="app-probe-geometry-eq-25"></a>

**(B25)**

```math
\boxed{
b_*=\frac{1+\sqrt{d-1}}{d+1+2\sqrt{d-1}},
\qquad
\mu_*=\frac{1}{d[d+1+2\sqrt{d-1}]},
\qquad
C_*=\frac{d[d+1+2\sqrt{d-1}]}{d+1}.
}
```

Concavity gives global optimality for this menu. At $`d=2`$, the optimal weights on $`(|0\rangle,|+\rangle,|1\rangle)`$ are $`(3/10,4/10,3/10)`$, giving $`\mu_*=1/10`$ and $`C_*=10/3`$. The optimized coefficient is $`d+2\sqrt d+O(d^{-1/2})`$ and uniform weighting gives an asymptotic coefficient of $`2d`$. Relative to the $`d+1`$-ray simplex with $`C=d^2/(d+1)`$, the optimized ratio is $`1+(1+2\sqrt{d-1})/d`$. Appendix [C](appendix-c.md#appendix-c) compares the ensembles attaining the universal support bound.

<a id="heading-b-5"></a>
<a id="app-probe-geometry-preparation-and-sampling-resources"></a>

## 5. Preparation and sampling resources

When $`d=2^n`$, $`S_-`$ and $`S_+`$ contain $`2^n`$ and $`2^n+1`$ rays, respectively. To sample $`S_+`$ with weights $`a,b`$, choose $`u`$ with probability $`b`$ and otherwise draw $`n`$ uniform label bits. A basis input takes at most $`n`$ bit flips, and $`u=|+\rangle^{\otimes n}`$ takes $`n`$ Hadamards from $`|0\rangle^{\otimes n}`$. The computational basis and its image under a Hadamard on each qubit give a mutually unbiased pair with squared cross-overlaps $`2^{-n}`$. For the Mayer–Knill simplex [[2](references.md#reference-2)], Appendix [C 7](appendix-c.md#heading-c-7) gives the product factors. Appendix [E](appendix-e.md#appendix-e) gives the number of fresh outputs required for certification.
