<a id="section-vii"></a>
<a id="main-product"></a>

# VII. Two versus three global probes for independent qubits

[Paper contents](README.md)

We return to the three rays of the qubit example to see how their choice changes the cost of certifying an entire register. Let $`D=2^n`$ and suppose the relative channel is exactly

<a id="equation-32"></a>
<a id="main-product-promise"></a>

**(32)**

```math
\mathcal E=\bigotimes_{j=1}^n\mathcal E_j,
```

where the target is a product unitary. The qubit channels $`\mathcal E_j`$ are fixed across calls and may differ between sites. One global call sends a fresh $`n`$-qubit product input through all $`n`$ local channels once and returns all $`n`$ outputs. Consider the two menus $`S_2=\{\lvert 0\rangle ^{\otimes n},\lvert +\rangle ^{\otimes n}\}`$ and $`S_3=S_2\cup\{\lvert 1\rangle ^{\otimes n}\}`$.

Let $`T_k^\star(\delta,\alpha)`$ be the smallest worst-case number of these whole-register calls for the menu $`S_k`$, with both decision errors at most $`\alpha`$ under the fresh-input access model of Sec. [II](section-02.md#section-ii). Let $`Y_r=e_{r^{\otimes n}}(\mathcal E)`$ be the survival loss on the global input $`\lvert r\rangle ^{\otimes n}`$, for $`r=0,+,1`$. For the ordered menu $`(0,+,1)`$, set

```math
\begin{aligned}
 p&=(3/10,2/5,3/10),\\
 \epsilon_p&=\sum_r p_rY_r,\qquad C_n=\frac{5D}{D+1}.
 \end{aligned}
```

The risk $`R`$ remains the full-register Haar-average infidelity, including entangled test states.

<a id="theorem-4"></a>
<a id="thm:product"></a>

**Theorem 4 (Certification of independent qubits).**

Under the exact-product promise in Eq. [(32)](#equation-32), with ideal target-output projectors available, the following statements hold.

<span class="nodecor">(i)</span> For every fixed $`0\lt \alpha_*\lt 1/2`$, constants independent of $`n,\delta,\alpha`$ give

<a id="equation-33"></a>
<a id="main-product-sample-laws"></a>

**(33)**

```math
\begin{aligned}
 T_2^\star&=\Theta\!\left(n\delta^{-2}\log(1/\alpha)\right),\\
 T_3^\star&=\Theta\!\left(\delta^{-1}\log(1/\alpha)\right)
 \end{aligned}
```

for all $`n\ge1`$, $`0\lt \delta\le1/8`$, and $`0\lt \alpha\le\alpha_*`$. The two-direction lower bound also holds when all $`2^n`$ tensor strings of local $`\lvert 0\rangle ,\lvert +\rangle`$ inputs are available.

<span class="nodecor">(ii)</span> Every channel satisfying the product promise obeys

<a id="equation-34"></a>
<a id="main-product-coefficient"></a>

**(34)**

```math
R(\mathcal E)\le C_n\epsilon_p(\mathcal E).
```

The coefficient $`C_n`$ is the smallest global linear coefficient over all sampling weights on $`S_3`$. For each fixed $`n`$,

<a id="equation-35"></a>
<a id="main-product-leading"></a>

**(35)**

```math
\lim_{\substack{\delta\to0\\\alpha\to0}}
 \frac{\delta T_3^\star(\delta,\alpha)}{\log(1/\alpha)}=C_n,
```

where $`\delta`$ and $`\alpha`$ may tend to zero independently.

The proof uses exact product identities and the local qubit bounds. For $`P_r=\lvert r\rangle \langle r\rvert`$, write $`x_j=1-F_e(\mathcal E_j)`$ and $`y_{jr}=e_r(\mathcal E_j)`$, with vectors $`x=(x_1,\ldots,x_n)`$ and $`y_r=(y_{1r},\ldots,y_{nr})`$. Define $`F(z)=1-\prod_j(1-z_j)`$ for $`z\in[0,1]^n`$. Then

<a id="equation-36"></a>
<a id="main-product-identities"></a>

**(36)**

```math
R=\frac D{D+1}F(x),\qquad Y_r=F(y_r).
```

If both global inputs in $`S_2`$ survive perfectly, every local channel preserves both $`\lvert 0\rangle`$ and $`\lvert +\rangle`$. Those two rays identify the local target, so $`S_2`$ identifies the product target exactly. Appendix [F](appendix-f.md#appendix-f) proves the quantitative bounds.

For the two-probe upper bound, set $`\epsilon_2=(Y_0+Y_+)/2`$. By local square-root robustness, each $`x_j`$ is at most a constant times $`\sqrt{y_{j0}+y_{j+}}`$. Combining Cauchy–Schwarz with the product identities gives $`R\le C\sqrt{n\epsilon_2}`$ with an absolute constant (Appendix [F 3 a](appendix-f.md#heading-f-3-a)). Risk at least $`\delta`$ therefore implies mean survival loss at least $`\delta^2/(C^2n)`$. The all-pass protocol detects this loss using the two uniform strings.

For the two-probe lower bound, use the qubit witness in Eq. [(5)](section-02.md#equation-5) at every site. With $`s=\sqrt{1-2t}`$, the common local entanglement infidelity is $`x(t)=(1-s)/2+t/4`$. The local survival losses on $`\lvert 0\rangle`$ and $`\lvert +\rangle`$ are $`y_0=0`$ and $`y_+=(1-s)^2/4`$. Choose $`t`$ by

<a id="equation-37"></a>
<a id="main-product-calibration"></a>

**(37)**

```math
x(t)=1-\left(1-\frac{D+1}{D}\delta\right)^{1/n},
```

so that the global risk is exactly $`\delta`$. This calibration gives $`t`$ of order $`\delta/n`$ uniformly in the stated range. The local plus loss is quadratic in $`t`$, and even the all-plus input has loss

<a id="equation-38"></a>
<a id="main-product-hardness"></a>

**(38)**

```math
b=1-(1-y_+)^n=O(\delta^2/n).
```

Every mixed string of the two local inputs has survival loss at most $`b`$, because its local losses are either $`0`$ or $`y_+`$. Equation [(31)](section-06.md#equation-31) then gives the matching lower order for all those strings (Appendix [F 3 b](appendix-f.md#heading-f-3-b)).

For the three-probe bound, the optimal qubit weights give $`x_j\le(3/2)y_{j0}+2y_{j+}+(3/2)y_{j1}`$. The product inequality

<a id="equation-39"></a>
<a id="main-product-inequality"></a>

**(39)**

```math
\begin{gathered}
 x_j\le\sum_r c_ry_{jr},\quad c_r\ge1\\
 \Longrightarrow\quad F(x)\le\sum_r c_rF(y_r)
 \end{gathered}
```

transfers this estimate to the register (Appendix [F 4](appendix-f.md#heading-f-4)). Since the local coefficients are $`5p_r`$, it gives Eq. [(34)](#equation-34) at every error level. With noise confined to one site, the mean probe loss is unchanged and the local risk-to-loss ratio can approach its sharp value. Converting local Haar risk to register risk gives the corresponding global coefficient. Sampling the three global strings assigns the same weights to the three local rays; the locally optimal weights therefore also optimize $`C_n`$ on this global menu. The all-pass protocol gives the upper bound on the three-probe call count. For the converse, a depolarizing alternative at one site has risk $`\delta`$ and loss of order $`\delta`$ on every probe. It gives the matching lower order uniformly in $`n`$ (Appendix [F 5](appendix-f.md#heading-f-5)).

For the exact coefficient, put the optimized qubit minimax adversary at one site and leave the other sites noiseless. If $`R_{\mathrm{local}}`$ is the risk at that site, the full-register risk is $`R=g_D R_{\mathrm{local}}`$ with $`g_D=3D/[2(D+1)]`$. For small $`\delta`$, setting $`t=3\delta/g_D`$ in the qubit construction with $`\mu_*=1/10`$ gives full-register risk at least $`\delta`$ and loss at most $`\delta/C_n+O(\delta^2)`$ on every allowed probe. The lower and upper bounds therefore have the same leading term, proving Eq. [(35)](#equation-35) at fixed $`n`$ (Appendix [F 5](appendix-f.md#heading-f-5)).

The finite bounds give the call counts in Table [I](#table-1). Here the necessary count for two directions is Eq. [(31)](section-06.md#equation-31) rounded up. Evaluate $`b`$ using the exact calibration in Eq. [(37)](#equation-37) and the exact all-plus loss in Eq. [(38)](#equation-38). For three probes, the sufficient count is the all-pass cap in Eq. [(25)](section-06.md#equation-25) with $`c=1/C_n`$ and weights $`(3/10,2/5,3/10)`$.

<a id="table-1"></a>
<a id="main-table-certification"></a>

**Table I.** Finite call bounds for exact products of $`n`$ qubit channels, with a product-unitary target, ideal target-output projectors and decision error $`\alpha=0.05`$. The two-direction menu uses $`\lvert 0\rangle ^{\otimes n}`$ and $`\lvert +\rangle ^{\otimes n}`$. The three-probe menu adds $`\lvert 1\rangle ^{\otimes n}`$. Each whole-register call uses all $`n`$ local channels.

| Qubits $`n`$ | Risk $`\delta`$ | Two directions<br>Calls required at least | Three probes<br>Calls sufficient |
| --- | --- | --- | --- |
| 8 | 5% | 11,312 | 297 |
| **32** | **5%** | **45,489** | **299** |
| 128 | 5% | 181,831 | 299 |
| 32 | 10% | 10,792 | 149 |
| 32 | 2.5% | 186,626 | 598 |

At $`\delta=0.05`$, increasing $`n`$ raises the necessary count for two directions while the sufficient count for three probes stays near 300. At $`n=32`$, decreasing $`\delta`$ raises both bounds, with a larger increase for the two-direction lower bound.

At fixed small global accuracy and confidence, the change is from order $`n`$ global repetitions to order one. Total local channel uses are respectively $`\Theta(n^2\delta^{-2}\log(1/\alpha))`$ and $`\Theta(n\delta^{-1}\log(1/\alpha))`$. The all-pass protocols use product preparations and local survival measurements with $`O(n)`$ ideal primitives per global call.

The product identities rely on exact tensor factorization. Experimental crosstalk measurements can probe departures from independent operation [[39](references.md#reference-39)]. For arbitrary CPTP channels, the $`0`$-fidelity $`F_0`$ averages survival fidelities over $`4^n`$ product rays built from single-qubit symmetric informationally complete (SIC) measurements [[40](references.md#reference-40)], and Mayer proved the dimension-independent bound $`1-F_e\le(3/2)(1-F_0)`$ [[41](references.md#reference-41)]. For product channels, the three-probe construction gives dimension-independent precision bounds with matching lower bounds.
