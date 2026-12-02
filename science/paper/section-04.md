<a id="section-iv"></a>
<a id="main-design"></a>

# IV. Probe design at fixed menu size

[Paper contents](README.md)

When the gap is positive, it gives a survival signal linear in the risk threshold; increasing the gap raises the guaranteed signal at the same threshold. With only $`N`$ distinct probes, how large a gap can we obtain by choosing their geometry and weights? The mean input $`\rho_S=\sum_i p_iP_i`$ is unrestricted.

The equality cases involve two standard probe geometries. An equiangular tight frame (ETF) has a maximally mixed uniform mean and constant squared overlap between distinct rays:

<a id="equation-14"></a>
<a id="main-etf"></a>

**(14)**

```math
\begin{aligned}
 \frac1N\sum_iP_i&=\frac Id,\\
 \mathrm{Tr}(P_iP_j)&=\frac{N-d}{d(N-1)}\quad(i\ne j).
 \end{aligned}
```

A weighted complex projective $`2`$-design reproduces the second moment of a Haar-random pure input,

<a id="equation-15"></a>
<a id="main-two-design"></a>

**(15)**

```math
\sum_i p_iP_i\otimes P_i=\frac{I+\mathbb F}{d(d+1)},
```

where $`\mathbb F`$ swaps the two factors.

<a id="theorem-2"></a>
<a id="thm:design"></a>

**Theorem 2 (Optimal gap at fixed support size).**

Let $`S`$ have $`N`$ distinct pure rays with positive weights in dimension $`d\ge2`$. If $`N\le d`$, then $`\mu_S=0`$. For $`d\lt N\le d^2`$,

<a id="equation-16"></a>
<a id="main-support-bound"></a>

**(16)**

```math
\mu_S\le\frac{N-d}{d(N-1)},\qquad
 C_S\ge\frac{d(N-1)}{(d+1)(N-d)}.
```

Equality holds exactly for an ETF with uniform weights $`1/N`$, and is attainable whenever such a frame exists at the specified $`(d,N)`$. For every support size,

<a id="equation-17"></a>
<a id="main-absolute-bound"></a>

**(17)**

```math
\mu_S\le\frac1{d+1},\qquad C_S\ge1.
```

Equality in Eq. [(17)](#equation-17) holds exactly for a weighted complex projective $`2`$-design and requires $`N\ge d^2`$.

The common squared overlap in Eq. [(14)](#equation-14) saturates the Welch bound [[24](references.md#reference-24), [25](references.md#reference-25)]. These frames attain the coefficient of Mayer and Knill’s Theorem 3 [[2](references.md#reference-2)] after converting from process infidelity to Haar-average gate infidelity. Theorem [2](#theorem-2) establishes their optimality for the global linear coefficient over arbitrary weights and mean states.

Each probe contributes a rank-one term to the moment matrix $`M=\sum_i p_i|P_i\rangle\!\rangle\langle\!\langle P_i|`$, where $`|P_i\rangle\!\rangle`$ is the vectorized projector. Thus $`M`$ has rank at most $`N`$. The variance operator $`\mathsf Q=\rho_S^{\mathsf T}\otimes I-M`$ satisfies $`\mathsf Q\succeq\mu_S(I-\Pi_0)`$, where $`\Pi_0`$ projects onto the identity direction. Appendix [C 2](appendix-c.md#heading-c-2) derives this representation and the estimate $`\mu_S\le\lambda_{\min}(\rho_S)`$.

For $`0\lt \mu\lt \mu_S`$, let $`H=(\rho_S-\mu I)^{\mathsf T}\otimes I+\mu\Pi_0`$. The gap inequality gives $`M\preceq H`$. The rescaled moment $`H^{-1/2}MH^{-1/2}`$ has at most $`N`$ nonzero eigenvalues, all at most one, so its trace is at most $`N`$. Using the Sherman–Morrison formula [[26](references.md#reference-26)], Appendix [C 3](appendix-c.md#heading-c-3) bounds this trace from below:

<a id="equation-18"></a>
<a id="main-design-rank-bound"></a>

**(18)**

```math
N\ge \mathrm{Tr}(H^{-1}M)\ge\frac{d(1-\mu)}{1-d\mu}.
```

The last expression exceeds $`d`$ for $`\mu>0`$ and gives Eq. [(16)](#equation-16) as $`\mu\uparrow\mu_S`$. The lower-bound calculation also quantifies how much unequal eigenvalues of $`\rho_S`$ increase the trace. Retaining that term in the limit forces $`\rho_S=I/d`$ at equality. The balanced moment then has $`N-1`$ equal nonzero eigenvalues on the traceless subspace. The corresponding Gram matrix gives the uniform weights and overlaps in Eq. [(14)](#equation-14). Appendix [C 4](appendix-c.md#heading-c-4) treats the singular endpoint and proves the equality characterization.

The absolute bound follows directly from the trace of $`\mathsf Q`$. This operator has trace $`d-1`$ and vanishes on the identity, so its smallest traceless eigenvalue is at most the average of the $`d^2-1`$ eigenvalues there. Equality makes $`\mathsf Q`$ scalar on the traceless operator space. Taking its output partial trace first forces balance, and partial transposition then gives Eq. [(15)](#equation-15). The associated $`M`$ has rank $`d^2`$, recovering the design requirement on the number of rays [[27](references.md#reference-27)]. Zhu and Zhang showed that weighted projective $`2`$-designs attain the optimum in their process-verification model [[4](references.md#reference-4)]. For balanced ensembles and ideal output projectors, our gap is their preparation gap divided by $`d`$, since $`\mathsf Q=I/d-M`$ and their preparation operator is $`dM`$. Appendix [C 5](appendix-c.md#heading-c-5) derives balance and the design condition from equality in the unrestricted bound.

For $`N=d+k\le d^2`$, the best coefficient is at least $`d(d+k-1)/[(d+1)k]`$, which is of order $`d/k`$ when $`k\ll d`$. A coefficient bounded independently of dimension requires order $`d`$ extra rays. Two mutually unbiased bases [[28](references.md#reference-28)] give $`C=2d/(d+1)`$ using $`2d`$ rays, matching the complementary-fidelity benchmark [[6](references.md#reference-6), [4](references.md#reference-4)]. Attaining the absolute optimum $`C=1`$ requires at least $`d^2`$ rays.

The uniform $`d+1`$-ray simplex attains the minimum coefficient $`C_S=d^2/(d+1)`$ at the smallest support with a positive gap [[2](references.md#reference-2)]. This construction therefore restores linear robustness with one additional input and a coefficient proportional to dimension. For $`d=2^n`$, its menu consists of $`2^n+1`$ product states. Appendix [C 7](appendix-c.md#heading-c-7) gives the construction and the costs of sampling labels and preparing inputs.

Sampling weights can also improve the coefficient on a prescribed menu. Consider the orthonormal basis plus the uniform ray $`u=d^{-1/2}\sum_j\lvert j\rangle`$. Averaging over permutations makes the basis weights equal without reducing the gap. This leaves the weight on $`u`$ as the only variable. Let $`\mu_*=\max_p\mu_S`$ and $`C_*=[(d+1)\mu_*]^{-1}`$ for this menu. Weight optimization improves on the uniform coefficient $`d+\sqrt{d(d-1)}`$, and the optimized coefficient still grows linearly in $`d`$.

Reich et al. introduced the basis-plus-uniform input construction [[7](references.md#reference-7)], and Fiurášek and Sedlák derived a tight finite-error bound for its two-qubit instance [[8](references.md#reference-8)]. Appendix [B 4 a](appendix-b.md#heading-b-4-a) gives the gap and spectrum, and Appendix [B 4 b](appendix-b.md#heading-b-4-b) derives the optimum in arbitrary dimension. For the qubit menu $`(\lvert 0\rangle ,\lvert +\rangle ,\lvert 1\rangle )`$, the optimal weights are $`(3/10,2/5,3/10)`$, giving $`\mu_*=1/10`$ and $`C_*=10/3`$.
