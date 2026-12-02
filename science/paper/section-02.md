<a id="section-ii"></a>
<a id="main-model"></a>

# II. The certification task and a two-probe obstruction

[Paper contents](README.md)

<a id="heading-ii-a"></a>

## A. Losses and physical access

Let $`d\ge2`$, and fix a finite weighted ensemble of distinct normalized pure rays,

<a id="equation-1"></a>
<a id="main-ensemble"></a>

**(1)**

```math
\begin{aligned}
 S&=\{(p_i,P_i)\}_{i=1}^N,\qquad
 P_i=\lvert \psi_i\rangle \langle \psi_i\rvert ,\\
 p_i&>0,\qquad \sum_i p_i=1.
 \end{aligned}
```

The target is a unitary $`U`$ with channel $`\mathcal U(X)=UXU^\dagger`$. The implementation $`\mathcal V`$ is an arbitrary CPTP map. The survival test measures the projector $`UP_iU^\dagger`$ on the device output $`\mathcal V(P_i)`$. The relative channel $`\mathcal E(X)=U^\dagger\mathcal V(X)U`$ expresses that output in target coordinates.

All logarithms are natural.

The survival losses and their weighted mean are

<a id="equation-2"></a>
<a id="main-loss"></a>

**(2)**

```math
\begin{aligned}
 e_i(\mathcal E)&=1-\mathrm{Tr}[P_i\mathcal E(P_i)],\\
 \epsilon_S(\mathcal E)&=\sum_i p_i e_i(\mathcal E).
 \end{aligned}
```

Our test risk is Haar-average gate infidelity,

<a id="equation-3"></a>
<a id="main-risk"></a>

**(3)**

```math
R(\mathcal E)=\int\left[1-\langle \psi\rvert \mathcal E(\lvert \psi\rangle \langle \psi\rvert )\lvert \psi\rangle \right]d\psi,
```

where $`d\psi`$ is normalized. For a composite register, the integral ranges over all pure states of the full register, including entangled states. For Kraus matrices $`K_a`$ of $`\mathcal E`$, Schumacher’s entanglement fidelity at $`I/d`$ [[18](references.md#reference-18)] and the average-to-entanglement fidelity relation [[19](references.md#reference-19), [20](references.md#reference-20)] give

<a id="equation-4"></a>
<a id="main-entanglement-fidelity"></a>

**(4)**

```math
\begin{aligned}
 F_e(\mathcal E)&=\frac1{d^2}\sum_a|\mathrm{Tr} K_a|^2,\\
 R(\mathcal E)&=\frac d{d+1}[1-F_e(\mathcal E)].
 \end{aligned}
```

Here $`F_e`$ is entanglement fidelity relative to the identity. In the normalized Jamiołkowski–Choi representation it is the overlap of the channel state with the maximally entangled state [[21](references.md#reference-21), [22](references.md#reference-22)]. Thus process and average infidelities differ by a known dimension factor.

Certification must distinguish $`H_0:\mathcal E=\mathrm{id}`$, the exact target, from $`H_1:R(\mathcal E)\ge\delta`$, with each error at most $`\alpha\in(0,1/2)`$. In the worst case the verifier has at most $`T`$ calls to the same memoryless channel. On each call, the verifier chooses a classical label $`i`$ and prepares a fresh $`P_i`$, which may be entangled within the system. Conditional on $`i`$, this preparation is independent of the verifier’s memory and passes through the device once. On receiving the system output, the verifier may process it jointly with retained outputs and ancillary memory to select later labels or make a collective final measurement.

Conditional on the classical label, the returned output arrives as a tensor factor of the verifier’s state before any joint processing. The fidelity proof in Sec. [VI](section-06.md#section-vi) uses this independence.

Ideal target-output projectors give the sharp call-count coefficients. Section [VIII](section-08.md#section-viii) gives the precision laws for a verifier supplied with trusted pure target copies.

<a id="heading-ii-b"></a>

## B. A dissipative error that is hard to detect

To see why the two probes can miss a first-order error, consider a jump that annihilates $`\lvert 0\rangle`$ and sends $`\lvert +\rangle`$ into its own ray. On $`\lvert 1\rangle`$, the same jump has a component perpendicular to the input. With equal weights on $`S_2=\{\lvert 0\rangle ,\lvert +\rangle \}`$, use the following Kraus matrices, with $`t`$ controlling the strength of the jump:

<a id="equation-5"></a>
<a id="main-qubit-kraus"></a>

**(5)**

```math
\begin{aligned}
 L&=\begin{pmatrix}0&1\\0&1\end{pmatrix},\qquad
 K_1(t)=\sqrt t\,L,\\
 K_0(t)&=\begin{pmatrix}1&0\\0&r\end{pmatrix},\qquad
 r=\sqrt{1-2t},\quad 0\le t\le\tfrac12.
 \end{aligned}
```

The matrix $`K_0(t)`$ makes the channel exactly trace-preserving. Write $`e_\ell`$ for the survival loss on $`\lvert \ell\rangle`$. The three survival losses are

<a id="equation-6"></a>
<a id="main-qubit-errors"></a>

**(6)**

```math
e_0=0,\qquad e_+=\frac{(1-r)^2}{4},\qquad e_1=t.
```

Consequently,

<a id="equation-7"></a>
<a id="main-qubit-curve"></a>

**(7)**

```math
\begin{aligned}
 \epsilon_{S_2}&=\frac{(1-r)^2}{8},\\
 R&=\frac{1-r}{3}+\frac t6
   =\sqrt{2\epsilon_{S_2}}-\frac23\epsilon_{S_2}.
 \end{aligned}
```

The relation holds exactly throughout the physical interval. Add $`\lvert 1\rangle`$ and give all three probes equal weights; the resulting mean loss is $`\epsilon_{S_3}=[t+(1-r)^2/4]/3`$. As $`t\to0`$, the Haar risk and the two-probe loss behave as $`R\sim t/2`$ and $`\epsilon_{S_2}\sim t^2/8`$, respectively. The third probe restores a first-order signal, $`\epsilon_{S_3}\sim t/3`$.

The channel has a local Stinespring realization [[23](references.md#reference-23)] using one initialized environment qubit and a constant number of gates. Apply amplitude damping of probability $`2t`$, apply a Hadamard when the environment flags a jump, and discard the environment. Appendix [D 5](appendix-d.md#heading-d-5) gives the isometry. The system output can still change at first order when the survival loss is quadratic. Section [VI](section-06.md#section-vi) shows how this small survival signal limits even a verifier who keeps the full outputs.
