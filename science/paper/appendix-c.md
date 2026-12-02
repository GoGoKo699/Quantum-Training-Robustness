<a id="appendix-c"></a>
<a id="app-optimal-design"></a>

# Appendix C: Optimal support bound for arbitrary weighted ensembles

[Paper contents](README.md)

This appendix proves Theorem [2](section-04.md#theorem-2). The proof starts from the rank of the projector moment. The slack in the rank bound forces balance at equality, and the moment spectrum then determines the weights and pairwise overlaps.

<a id="heading-c-1"></a>
<a id="app-optimal-design-notation-and-statement"></a>

## 1. Notation for the proof

Let $`S=\{(p_i,P_i)\}_{i=1}^N`$ be a weighted ensemble of distinct normalized pure rays $`P_i=|\psi_i\rangle\langle\psi_i|`$ in dimension $`d\geq2`$, with $`p_i>0`$ and $`\sum_i p_i=1`$. Define

<a id="equation-c-1"></a>
<a id="app-optimal-design-eq-1"></a>

**(C1)**

```math
\rho_S=\sum_i p_iP_i,
\qquad
Q_S(A)=\sum_i p_i\bigl\|(I-P_i)A|\psi_i\rangle\bigr\|^2,
```

and the gap on the complex traceless operator space by

<a id="equation-c-2"></a>
<a id="app-optimal-design-eq-2"></a>

**(C2)**

```math
\mu_S=
\min_{\substack{\mathrm{Tr}\,A=0\\\|A\|_F=1}}Q_S(A).
```

When $`\mu_S>0`$, the global channel inequality holds with optimal coefficient

<a id="equation-c-3"></a>
<a id="app-optimal-design-eq-3"></a>

**(C3)**

```math
R(\mathcal E)\leq C_S\epsilon_S(\mathcal E),
\qquad
C_S=\frac{1}{(d+1)\mu_S}.
```

We use the weighted survival loss, Haar risk, and relative channel of Sec. [II](section-02.md#section-ii). Set $`C_S=+\infty`$ when no finite linear coefficient exists.

The equiangular-tight-frame condition used below is

<a id="equation-c-4"></a>
<a id="app-optimal-design-eq-6"></a>

**(C4)**

```math
\frac1N\sum_iP_i=\frac{I}{d},
\qquad
\mathrm{Tr}(P_iP_j)=\frac{N-d}{d(N-1)}
\quad(i\neq j).
```

Here $`\mathrm{Tr}(P_iP_j)`$ is the squared overlap between the rays. At $`N=d^2`$, the frame and projective-design characterizations agree.

<a id="heading-c-2"></a>
<a id="app-optimal-design-operator-representation"></a>

## 2. Operator representation

Use column vectorization with the input factor first.

<a id="equation-c-5"></a>
<a id="app-optimal-design-eq-7"></a>

**(C5)**

```math
|A\rangle\!\rangle
=\sum_{j,k}A_{jk}|k\rangle\otimes|j\rangle,
\qquad
\langle\!\langle A|B\rangle\!\rangle
=\mathrm{Tr}(A^\dagger B).
```

Define operators on this $`d^2`$-dimensional Hilbert space by

<a id="equation-c-6"></a>
<a id="app-optimal-design-eq-8"></a>

**(C6)**

```math
M=\sum_i p_i|P_i\rangle\!\rangle\langle\!\langle P_i|,
\qquad
\Pi_0=\frac{|I\rangle\!\rangle\langle\!\langle I|}{d},
\qquad
\mathsf Q=\rho_S^{\mathsf T}\otimes I-M.
```

The column index is the first tensor factor, so $`(\rho_S^{\mathsf T}\otimes I)|A\rangle\!\rangle=|A\rho_S\rangle\!\rangle`$. The two terms in $`\mathsf Q`$ give

```math
\begin{aligned}
\langle\!\langle A|(\rho_S^{\mathsf T}\otimes I)|A\rangle\!\rangle
 &=\mathrm{Tr}(A^\dagger A\rho_S)=\sum_i p_i\|A|\psi_i\rangle\|^2,\\
\langle\!\langle A|M|A\rangle\!\rangle
 &=\sum_i p_i|\mathrm{Tr}(P_iA)|^2
 =\sum_i p_i|\langle\psi_i|A|\psi_i\rangle|^2 .
\end{aligned}
```

The subtraction removes the component along the input ray, giving $`Q_S(A)=\langle\!\langle A|\mathsf Q|A\rangle\!\rangle`$. Since $`Q_S`$ is nonnegative and $`Q_S(I)=0`$, $`\mathsf Q`$ annihilates $`|I\rangle\!\rangle`$. The subspace perpendicular to this vector consists of traceless matrices, where the unit-sphere minimum gives

<a id="equation-c-7"></a>
<a id="app-optimal-design-eq-9"></a>

**(C7)**

```math
\mathsf Q\succeq0,
\qquad
\mathsf Q|I\rangle\!\rangle=0,
\qquad
\mathsf Q\succeq\mu_S(I-\Pi_0).
```

Each term in $`M`$ contributes trace $`p_i`$ because $`\|P_i\|_F=1`$. The range of $`M`$ lies in the span of the $`N`$ vectors $`|P_i\rangle\!\rangle`$. Since $`\rho_S^{\mathsf T}\otimes I`$ has trace $`d`$, the traces and rank on this operator space obey

<a id="equation-c-8"></a>
<a id="app-optimal-design-eq-10"></a>

**(C8)**

```math
\mathrm{Tr}\,M=1,
\qquad
\mathrm{rank}\,M\leq N,
\qquad
\mathrm{Tr}\,\mathsf Q=d-1.
```

To bound the gap by $`\lambda_{\min}(\rho_S)`$, choose a unit eigenvector $`v`$ for that eigenvalue and a unit vector $`u\perp v`$. The operator $`A=|u\rangle\langle v|`$ is traceless and has Frobenius norm one. It sends each probe to $`|u\rangle\langle v|\psi_i\rangle`$. Projecting off the input ray multiplies the squared norm of this vector by $`1-|\langle\psi_i|u\rangle|^2`$, so

<a id="equation-c-9"></a>
<a id="app-optimal-design-eq-11"></a>

**(C9)**

```math
Q_S(A)
=\langle v|\rho_S|v\rangle
-\sum_i p_i|\langle\psi_i|u\rangle|^2
                  |\langle v|\psi_i\rangle|^2
\leq\lambda_{\min}(\rho_S).
```

Thus $`\mu_S\leq\lambda_{\min}(\rho_S)`$. In particular, an ensemble that fails to span the ambient space has zero gap.

<a id="heading-c-3"></a>
<a id="app-optimal-design-bound-without-a-balance-assumption"></a>

## 3. Support bound for general mean states

For a positive gap, choose $`0\lt \mu\lt \mu_S`$. The estimate $`\mu_S\leq\lambda_{\min}(\rho_S)`$ keeps the shifted mean $`B`$ positive definite.

<a id="equation-c-10"></a>
<a id="app-optimal-design-eq-12"></a>

**(C10)**

```math
B=\rho_S-\mu I\succ0,
\qquad
H=B^{\mathsf T}\otimes I+\mu\Pi_0.
```

Substituting $`\mathsf Q=\rho_S^{\mathsf T}\otimes I-M`$ into $`\mathsf Q\succeq\mu(I-\Pi_0)`$ gives $`M\preceq H`$. The operator $`H`$ retains the full mean state. Multiplying on both sides by $`H^{-1/2}`$ gives $`0\preceq H^{-1/2}MH^{-1/2}\preceq I`$. Invertibility preserves the rank, so at most $`N`$ nonzero eigenvalues contribute at most one each. By cyclicity, the trace of the rescaled moment is $`\mathrm{Tr}(H^{-1}M)`$, giving

<a id="equation-c-11"></a>
<a id="app-optimal-design-eq-13"></a>

**(C11)**

```math
N\geq\mathrm{Tr}(H^{-1}M).
```

Write

<a id="equation-c-12"></a>
<a id="app-optimal-design-eq-14"></a>

**(C12)**

```math
s=\mathrm{Tr}\,B^{-1},
\qquad s_2=\mathrm{Tr}\,B^{-2},
\qquad
a=\mathrm{Tr}(\rho_SB^{-1})=d+\mu s,
\qquad
b=\mathrm{Tr}(\rho_SB^{-2})=s+\mu s_2.
```

Write $`D_B=B^{\mathsf T}\otimes I`$ and $`|w\rangle=|I\rangle\!\rangle/\sqrt d`$. Then $`H=D_B+\mu|w\rangle\langle w|`$ and $`\langle w|D_B^{-1}|w\rangle=s/d`$. Inverting this rank-one update gives

```math
H^{-1}
=D_B^{-1}
-\frac{\mu D_B^{-1}|w\rangle\langle w|D_B^{-1}}{1+\mu s/d}.
```

Here $`D_B^{-1}|P_i\rangle\!\rangle=|P_iB^{-1}\rangle\!\rangle`$. Since $`P_i^2=P_i`$, its diagonal element on $`|P_i\rangle\!\rangle`$ is $`\mathrm{Tr}(B^{-1}P_i)`$, averaging to $`a`$. The rank-one correction uses

```math
\langle w|D_B^{-1}|P_i\rangle\!\rangle
=\frac{\mathrm{Tr}(B^{-1}P_i)}{\sqrt d}
=\frac{\langle\psi_i|B^{-1}|\psi_i\rangle}{\sqrt d}.
```

Taking the weighted sum of the diagonal elements of $`H^{-1}`$ on the vectors $`|P_i\rangle\!\rangle`$ and using $`d(1+\mu s/d)=a`$ gives

<a id="equation-c-13"></a>
<a id="app-optimal-design-eq-15"></a>

**(C13)**

```math
\mathrm{Tr}(H^{-1}M)
=a-\frac{\mu}{a}
     \sum_i p_i\langle\psi_i|B^{-1}|\psi_i\rangle^2.
```

Cauchy–Schwarz on $`|\psi_i\rangle`$ and $`B^{-1}|\psi_i\rangle`$, followed by the weighted mean, gives

<a id="equation-c-14"></a>
<a id="app-optimal-design-eq-16"></a>

**(C14)**

```math
\sum_i p_i\langle\psi_i|B^{-1}|\psi_i\rangle^2
\leq\sum_i p_i\langle\psi_i|B^{-2}|\psi_i\rangle
=b,
```

an upper bound on the sum subtracted in Eq. [(C13)](#equation-c-13).

Since $`\mu/a>0`$, the substitution bounds $`\mathrm{Tr}(H^{-1}M)`$ from below.

<a id="equation-c-15"></a>
<a id="app-optimal-design-eq-17"></a>

**(C15)**

```math
N\geq F:=a-\frac{\mu b}{a}.
```

The bound $`F`$ depends only on the eigenvalues $`x_j=\lambda_j(\rho_S)-\mu>0`$ of $`B`$. With $`\tau=\sum_jx_j=1-d\mu`$, $`s=\sum_j x_j^{-1}`$, and $`s_2=\sum_j x_j^{-2}`$, we use

<a id="equation-c-16"></a>
<a id="app-optimal-design-eq-18"></a>

**(C16)**

```math
\tau s\geq d^2,
\qquad
\tau(s^2-s_2)\geq d(d-1)s.
```

The first follows by applying Cauchy–Schwarz to the vectors with entries $`\sqrt{x_j}`$ and $`1/\sqrt{x_j}`$. Their inner product is $`d`$, and equality holds exactly when all $`x_j`$ coincide.

For the second inequality, start from $`s^2-s_2=2\sum_{i\lt j}(x_i x_j)^{-1}`$ and multiply by $`\tau=\sum_k x_k`$. The terms in which $`k`$ equals $`i`$ or $`j`$ contribute $`2(d-1)s`$. For each triple of distinct indices the three choices of the numerator give the second term on the first line below.

<a id="equation-c-17"></a>
<a id="app-optimal-design-eq-19"></a>

**(C17)**

```math
\begin{aligned}
\tau(s^2-s_2)
&=2(d-1)s
 +2\sum_{i\lt  j\lt  k}
   \frac{x_i^2+x_j^2+x_k^2}{x_ix_jx_k}\\
&\geq2(d-1)s
 +2\sum_{i\lt  j\lt  k}
   \left(\frac1{x_i}+\frac1{x_j}+\frac1{x_k}\right)\\
&=d(d-1)s.
\end{aligned}
```

The inequality for each triple follows from the sum of its three squared pairwise differences. Each reciprocal occurs in $`\binom{d-1}{2}`$ triples, giving the final factor $`d(d-1)`$. For $`d=2`$ the triple terms are absent and the inequality is an identity.

To use these estimates, write the difference between $`F`$ and the proposed trace bound over the common denominator $`a\tau`$. The numerator is $`\tau(a^2-\mu b)-ad(1-\mu)`$. Substitute $`a=d+\mu s`$ and $`b=s+\mu s_2`$, then apply the second inequality of Eq. [(C16)](#equation-c-16) to the term containing $`s^2-s_2`$.

<a id="equation-c-18"></a>
<a id="app-optimal-design-eq-20"></a>

**(C18)**

```math
\begin{aligned}
a\tau\left(F-\frac{d(1-\mu)}{1-d\mu}\right)
&=(d-1)\mu\bigl[-d^2+(1-2d\mu)s\bigr]
  +\tau\mu^2(s^2-s_2)\\
&\geq(d-1)\mu(\tau s-d^2)\\
&\geq0.
\end{aligned}
```

Therefore

<a id="equation-c-19"></a>
<a id="app-optimal-design-eq-21"></a>

**(C19)**

```math
N\geq\frac{d(1-\mu)}{1-d\mu}.
```

The right-hand side exceeds $`d`$ by $`d(d-1)\mu/(1-d\mu)>0`$. This rules out a positive gap for $`N\leq d`$. For $`N>d`$, multiplying by $`1-d\mu>0`$ and collecting the terms proportional to $`\mu`$ gives $`d(N-1)\mu\leq N-d`$. Taking $`\mu\uparrow\mu_S`$ gives

<a id="equation-c-20"></a>
<a id="app-optimal-design-eq-22"></a>

**(C20)**

```math
\mu_S\leq\frac{N-d}{d(N-1)}.
```

<a id="heading-c-4"></a>
<a id="app-optimal-design-equality-and-the-potentially-singular-endpoint"></a>

## 4. Equality and the potentially singular endpoint

Suppose $`d\lt  N\leq d^2`$ and the cardinality bound is saturated. Define

<a id="equation-c-21"></a>
<a id="app-optimal-design-eq-23"></a>

**(C21)**

```math
q=\frac{N-d}{d(N-1)}=\mu_S>0.
```

At $`\mu=q`$, equality in $`\lambda_{\min}(\rho_S)\geq q`$ would make $`B`$ singular. Since $`1-dq=(d-1)/(N-1)>0`$, the leading term in the trace bound has a finite limit. To track the remaining contribution, retain the slack from Eq. [(C18)](#equation-c-18).

<a id="equation-c-22"></a>
<a id="app-optimal-design-eq-24"></a>

**(C22)**

```math
F-\frac{d(1-\mu)}{1-d\mu}
\geq
\frac{(d-1)\mu(\tau s-d^2)}{(d+\mu s)\tau}.
```

If $`\lambda_{\min}(\rho_S)=q`$, at least one term of $`s=\sum_j[\lambda_j(\rho_S)-\mu]^{-1}`$ diverges as $`\mu\uparrow q`$. Factor the slack as

```math
(d-1)\frac{\mu s}{d+\mu s}
\left(1-\frac{d^2}{\tau s}\right).
```

Both factors after $`d-1`$ tend to one because $`q>0`$ and $`\tau\to1-dq>0`$. Since the leading term tends to $`d(1-q)/(1-dq)=N`$, the lower bound on $`F`$ tends to $`N+d-1`$, contradicting $`N\geq F`$. Equality requires $`\lambda_{\min}(\rho_S)>q`$, so $`B`$ remains invertible at the endpoint.

The bound is then continuous up to $`\mu=q`$. Since $`N=d(1-q)/(1-dq)`$, the slack must vanish, so $`\tau s=d^2`$ there. The Cauchy–Schwarz equality condition in Eq. [(C16)](#equation-c-16) makes the $`x_j`$, and hence the eigenvalues of $`\rho_S`$, equal. Taking the trace yields

<a id="equation-c-23"></a>
<a id="app-optimal-design-eq-25"></a>

**(C23)**

```math
\rho_S=I/d.
```

Since each $`P_i`$ has trace one, $`M|I\rangle\!\rangle=|\rho_S\rangle\!\rangle=|I\rangle\!\rangle/d`$. Hermiticity then makes the perpendicular traceless subspace invariant under $`M`$. On that subspace $`\mathsf Q=I/d-M`$ has eigenvalues at least $`q`$, so the eigenvalues of $`M`$ are at most

<a id="equation-c-24"></a>
<a id="app-optimal-design-eq-26"></a>

**(C24)**

```math
c=\frac1d-q=\frac{d-1}{d(N-1)}.
```

Removing the identity direction leaves trace $`(d-1)/d=(N-1)c`$ and rank at most $`N-1`$. Since each eigenvalue is bounded by $`c`$, the traceless part has exactly $`N-1`$ nonzero eigenvalues, all equal to $`c`$.

Consider the weighted projector Gram matrix

<a id="equation-c-25"></a>
<a id="app-optimal-design-eq-27"></a>

**(C25)**

```math
G_{ij}=\sqrt{p_ip_j}\mathrm{Tr}(P_iP_j),
\qquad
v=(\sqrt{p_1},\ldots,\sqrt{p_N})^{\mathsf T}.
```

Let $`V`$ have columns $`\sqrt{p_i}|P_i\rangle\!\rangle`$, so $`M=VV^\dagger`$ and $`G=V^\dagger V`$. Since $`MV=VG`$, $`V`$ maps the eigenspace of $`G`$ at $`\lambda>0`$ to that of $`M`$, with inverse $`V^\dagger/\lambda`$. Thus the nonzero spectra agree with multiplicities. Also $`V^\dagger|I\rangle\!\rangle=v`$ and $`Vv=|\rho_S\rangle\!\rangle`$. Balance gives $`Gv=v/d`$, and $`v`$ is a unit vector because $`\sum_i p_i=1`$. The spectral decomposition is

<a id="equation-c-26"></a>
<a id="app-optimal-design-eq-28"></a>

**(C26)**

```math
G=cI_N+\left(\frac1d-c\right)vv^\dagger.
```

Since $`P_i^2=P_i`$, the diagonal entry $`G_{ii}`$ equals $`p_i`$. Comparing diagonal entries gives

<a id="equation-c-27"></a>
<a id="app-optimal-design-eq-29"></a>

**(C27)**

```math
p_i=c+\left(\frac1d-c\right)p_i,
\qquad\text{hence}\qquad p_i=\frac1N.
```

For distinct indices, the off-diagonal entries in Eq. [(C26)](#equation-c-26) are $`(1/d-c)\sqrt{p_i p_j}`$. Dividing by the positive factor $`\sqrt{p_i p_j}`$ in Eq. [(C25)](#equation-c-25) gives

<a id="equation-c-28"></a>
<a id="app-optimal-design-eq-30"></a>

**(C28)**

```math
\mathrm{Tr}(P_iP_j)=\frac1d-c
=\frac{N-d}{d(N-1)}.
```

Conversely, a uniformly weighted equiangular tight frame is balanced. Its Gram matrix has diagonal entries $`1/N`$ and off-diagonal entries $`q/N`$. The normalized all-ones vector has eigenvalue $`[1+(N-1)q]/N=1/d`$, and its orthogonal complement has eigenvalue $`(1-q)/N=c`$. Therefore the smallest traceless eigenvalue of $`I/d-M`$ is $`1/d-c=q`$.

<a id="heading-c-5"></a>
<a id="app-optimal-design-absolute-optimum-and-projective-designs"></a>

## 5. Absolute optimum and projective designs

The trace $`d-1`$ of $`\mathsf Q`$ lies entirely on the traceless subspace. Its smallest eigenvalue there is at most the average.

<a id="equation-c-29"></a>
<a id="app-optimal-design-eq-31"></a>

**(C29)**

```math
\mu_S\leq\frac{d-1}{d^2-1}=\frac1{d+1}.
```

Equality requires every traceless eigenvalue to equal this average, so

<a id="equation-c-30"></a>
<a id="app-optimal-design-eq-32"></a>

**(C30)**

```math
\mathsf Q=\frac{I-\Pi_0}{d+1}.
```

To derive balance from this operator equation, write $`|P_i\rangle\!\rangle=|\overline{\psi_i}\rangle\otimes|\psi_i\rangle`$, where the bar denotes complex conjugation in the chosen basis. Each projector term in $`M`$ is then $`P_i^{\mathsf T}\otimes P_i`$. Taking the trace over the output factor therefore sends $`M`$ to $`\rho_S^{\mathsf T}`$ and $`\rho_S^{\mathsf T}\otimes I`$ to $`d\rho_S^{\mathsf T}`$. The partial trace of $`\Pi_0`$ is $`I/d`$, as follows by tracing the second factor of $`\sum_{j,k}|j\rangle\langle k|\otimes|j\rangle\langle k|/d`$. Applying these rules to Eq. [(C30)](#equation-c-30) gives

```math
(d-1)\rho_S^{\mathsf T}=\frac{dI-I/d}{d+1}=\frac{d-1}{d}I.
```

Hence $`\rho_S=I/d`$. Substituting this into $`\mathsf Q=I/d-M`$ and using Eq. [(C30)](#equation-c-30) yields

<a id="equation-c-31"></a>
<a id="app-optimal-design-eq-33"></a>

**(C31)**

```math
M=\frac{I+|I\rangle\!\rangle\langle\!\langle I|}{d(d+1)}.
```

Transposing the input factor of $`P_i^{\mathsf T}\otimes P_i`$ gives $`P_i\otimes P_i`$. On the right-hand side of Eq. [(C31)](#equation-c-31), the identity is unchanged, and the input transpose sends

```math
|I\rangle\!\rangle\langle\!\langle I|
=\sum_{j,k}|j\rangle\langle k|\otimes|j\rangle\langle k|
\quad\longmapsto\quad
\sum_{j,k}|k\rangle\langle j|\otimes|j\rangle\langle k|=\mathbb F.
```

The resulting state moment is

<a id="equation-c-32"></a>
<a id="app-optimal-design-eq-34"></a>

**(C32)**

```math
\sum_i p_iP_i\otimes P_i
=\frac{I+\mathbb F}{d(d+1)},
```

where $`\mathbb F`$ exchanges the two factors. The right-hand side is the Haar second moment, so this is the weighted complex projective $`2`$-design condition. Conversely, taking the output trace gives $`\rho_S=I/d`$ since $`\mathrm{Tr}_{\mathrm{out}}\mathbb F=I`$. Transposing the input factor gives Eq. [(C31)](#equation-c-31), and subtracting it from $`I/d`$ recovers Eq. [(C30)](#equation-c-30). The positive identity term in Eq. [(C31)](#equation-c-31) gives $`M`$ full rank $`d^2`$, so the rank bound requires $`N\geq d^2`$. At $`N=d^2`$ the attaining ETF gives a symmetric informationally complete measurement [[56](references.md#reference-56)]. Weighted unions of orthonormal bases provide other constructions of projective $`2`$-designs [[57](references.md#reference-57)].

<a id="heading-c-6"></a>
<a id="app-optimal-design-optimizing-weights-on-a-prescribed-menu"></a>

## 6. Optimizing weights on a prescribed menu

Use the sampling simplex $`\Delta_N`$ and the single-probe forms of Appendix [E 2](appendix-e.md#heading-e-2). Let $`\mathsf Q_i`$ represent each form on traceless matrices. The best gap and coefficient are

<a id="equation-c-33"></a>
<a id="app-optimal-design-eq-35"></a>

**(C33)**

```math
\mu_*=
\max_{p\in\Delta_N}
\lambda_{\min}\left(\left.\sum_i p_i\mathsf Q_i\right|_{\mathrm{Tr}\,A=0}\right),
\qquad
C_*=\frac1{(d+1)\mu_*}
\quad(\mu_*>0).
```

The gap is concave in $`p`$ because it is a minimum of linear functions. Each probe form takes values in $`[0,1]`$ on the traceless unit sphere, so the gap changes by at most $`\sum_i|p_i-p_i'|`$. It therefore attains its maximum on the compact simplex. Appendix [E 2](appendix-e.md#heading-e-2) explains why allowing zero weights leaves the supremum over positive weights unchanged.

The support theorem counts the $`m`$ rays of positive weight. The gap vanishes for $`m\leq d`$. For $`d\lt m\leq d^2`$, increasing the support size from $`m`$ to $`m+1`$ within this range raises the upper bound by $`(d-1)/[dm(m-1)]>0`$. Hence attaining the bound for an $`N`$-ray menu with $`d\lt N\leq d^2`$ requires all $`N`$ rays in the support and uniform weights on an equiangular tight frame. For $`N\geq d^2`$, $`C_*=1`$ exactly when the menu admits a weighted projective $`2`$-design, possibly on a smaller support.

Appendix [E 7](appendix-e.md#heading-e-7) converts this optimized coefficient into the leading cost of adaptive certification by using the common channel constructed in Appendix [E 5](appendix-e.md#heading-e-5).

<a id="heading-c-7"></a>
<a id="app-optimal-design-consequences-and-known-attaining-constructions"></a>

## 7. Consequences and known attaining constructions

Writing $`N=d+k`$ gives

<a id="equation-c-34"></a>
<a id="app-optimal-design-eq-36"></a>

**(C34)**

```math
C_*\geq\frac{d(d+k-1)}{(d+1)k}
\qquad(1\leq k\leq d^2-d).
```

For $`k\ll d`$, the bound is of order $`d/k`$. One extra ray can change the precision exponent, with coefficient still at least $`d^2/(d+1)`$. A dimension-independent coefficient requires $`\Omega(d)`$ extra rays. Two mutually unbiased bases suffice with $`d`$ extra rays and a coefficient below $`2`$.

At support size $`d+1`$, the uniform simplex attains the bound. Its rays can be chosen as

<a id="equation-c-35"></a>
<a id="app-optimal-design-eq-simplex"></a>

**(C35)**

```math
\lvert \phi_k\rangle =\frac1{\sqrt d}\sum_{j=0}^{d-1}
 e^{2\pi\mathrm i jk/(d+1)}\lvert j\rangle ,\qquad k=0,\ldots,d.
```

Let $`\omega=e^{2\pi\mathrm i/(d+1)}`$. The $`(j,j')`$ entry of the mean projector is $`(1/[d(d+1)])\sum_{k=0}^d\omega^{(j-j')k}`$. This sum is $`d+1`$ for $`j=j'`$ and zero otherwise, giving $`I/d`$. For $`k\neq k'`$, the full series $`\sum_{j=0}^d\omega^{j(k'-k)}`$ vanishes. The overlap in Eq. [(C35)](#equation-c-35) omits the last term, so its magnitude is $`1/d`$. The squared overlap $`1/d^2`$ is the value of Eq. [(C4)](#equation-c-4) at $`N=d+1`$.

For $`d=2^n`$, write $`j=\sum_{a=0}^{n-1}2^a j_a`$ and order the qubits by the bit index $`a`$. The amplitude phase factors as $`\omega^{jk}=\prod_a\omega^{2^a j_a k}`$, so each ray is the product

```math
\lvert \phi_k\rangle
=\bigotimes_{a=0}^{n-1}\frac{\lvert 0\rangle +\omega^{2^ak}\lvert 1\rangle }{\sqrt2}.
```

The menu has $`d+1`$ entries, exponential in $`n`$, and one ray is sampled per call.

For two equally sampled mutually unbiased bases, the contribution of each basis to $`M`$ is the projector onto its diagonal operator subspace, scaled by $`1/(2d)`$. Indeed, the rank-one projectors of an orthonormal basis are orthonormal in the Frobenius inner product. The two diagonal subspaces both contain the identity. Their traceless parts are orthogonal, since for one projector $`P`$ from the first basis and another $`P'`$ from the second,

```math
\begin{gathered}
\mathrm{Tr}[(P-I/d)(P'-I/d)]\\
=\mathrm{Tr}(PP')-1/d=0.
\end{gathered}
```

Thus $`M`$ has eigenvalue $`1/(2d)`$ on their traceless parts and is zero on the remaining traceless directions. The ensemble is balanced, so subtracting the largest traceless eigenvalue of $`M`$ from $`1/d`$ gives $`\mu_S=1/(2d)`$.

<a id="table-c-1"></a>

| Ensemble | Support size | Gap $`\mu_S`$ | Coefficient $`C_S`$ |
| --- | --- | --- | --- |
| Uniform equiangular tight frame, when it exists | $`N`$ | $`(N-d)/[d(N-1)]`$ | $`d(N-1)/[(d+1)(N-d)]`$ |
| Uniform simplex frame | $`d+1`$ | $`1/d^2`$ | $`d^2/(d+1)`$ |
| Two uniformly sampled mutually unbiased bases | $`2d`$ | $`1/(2d)`$ | $`2d/(d+1)`$ |
| Weighted complex projective $`2`$-design | At least $`d^2`$ | $`1/(d+1)`$ | $`1`$ |

Mayer and Knill gave the symmetric-frame constructions and their fidelity coefficients [[2](references.md#reference-2)]. Zhu and Zhang formulated process verification for arbitrary weighted ensembles and derived explicit spectral bounds for balanced ensembles [[4](references.md#reference-4)]. The rank argument above gives the support-size bound on the global linear coefficient and derives balance at equality.

A verifier can sample from a large menu without visiting every ray. Two $`d`$-element bases need an order-$`\log d`$ classical label. The coefficient in Appendix [E 7](appendix-e.md#heading-e-7) keeps $`d`$ and the menu fixed and counts fresh channel uses. Preparation and target measurements have their own costs.
