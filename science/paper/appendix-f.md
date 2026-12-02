<a id="appendix-f"></a>
<a id="app-product-channels"></a>

# Appendix F: Uniform bounds for independent qubit channels

[Paper contents](README.md)

The proof of Theorem [4](section-07.md#theorem-4) starts from product identities that express full-register risk and probe loss in terms of local errors. For two directions, they give the square-root upper bound and calibrate the hard channel at a fixed global risk. For three probes, a product inequality transfers the local linear bound to the register, and noise at a single site gives the sharp coefficient.

<a id="heading-f-1"></a>
<a id="app-product-channels-product-promise-and-operational-task"></a>

## 1. Independent-channel model and task

Let $`n\ge1`$, set $`D=2^n`$, and suppose the relative channel is

<a id="equation-f-1"></a>
<a id="app-product-channels-eq-1"></a>

**(F1)**

```math
\mathcal E=\bigotimes_{j=1}^n\mathcal E_j,
```

where each $`\mathcal E_j`$ is an arbitrary qubit CPTP map fixed across uses. The maps may vary by site. The target is a product unitary. The full-channel factorization gives the product formulas for probe survival and entanglement fidelity below.

For one global use, the verifier prepares an $`n`$-qubit product input and receives all $`n`$ output qubits. The verifier has the fresh-input access specified in Appendix [E](appendix-e.md#appendix-e), including arbitrary quantum output memory and adaptive classical choice of later inputs. Its task is to distinguish the exact target from $`R(\mathcal E)\ge\delta`$, with both errors at most $`\alpha`$. We write $`T_k^\star(\delta,\alpha)`$ for the smallest worst-case global call cap on the menu $`S_k`$. The upper bounds use ideal target-output tests on the global menus

<a id="equation-f-2"></a>
<a id="app-product-channels-eq-2"></a>

**(F2)**

```math
S_2=\{|0\rangle^{\otimes n},|+\rangle^{\otimes n}\},
\qquad
S_3=S_2\cup\{|1\rangle^{\otimes n}\},
\quad |+\rangle=\frac{|0\rangle+|1\rangle}{\sqrt2}.
```

The two-direction lower bound includes all $`2^n`$ mixed tensor strings of local $`|0\rangle`$ and $`|+\rangle`$ inputs.

<a id="heading-f-2"></a>
<a id="app-product-channels-product-identities"></a>

## 2. Product identities

For a probe label $`r`$, let $`P_r=\lvert r\rangle \langle r\rvert`$. The local entanglement infidelity enters the full-register risk, and the local survival loss enters the corresponding probe test. Write

<a id="equation-f-3"></a>
<a id="app-product-channels-eq-3"></a>

**(F3)**

```math
x_j=1-F_e(\mathcal E_j),\qquad
y_{jr}=1-\mathrm{Tr}[P_r\mathcal E_j(P_r)],
\qquad r\in\{0,+,1\}.
```

For a vector with coordinates in $`[0,1]`$, define

<a id="equation-f-4"></a>
<a id="app-product-channels-eq-4"></a>

**(F4)**

```math
F(z)=1-\prod_{j=1}^n(1-z_j).
```

The quantity $`F(z)`$ is the probability of at least one failure in independent trials with failure probabilities $`z_j`$. In particular, it is nondecreasing in every coordinate, and $`z_j\le F(z)\le\sum_k z_k`$ for each $`j`$. For a uniform product probe $`P_r^{\otimes n}`$, the output and the ideal relative-output projector both factor, so the survival probability is

```math
\mathrm{Tr}\!\left[P_r^{\otimes n}\mathcal E(P_r^{\otimes n})\right]
 =\prod_{j=1}^n\mathrm{Tr}[P_r\mathcal E_j(P_r)]
 =\prod_{j=1}^n(1-y_{jr}).
```

The same argument for a mixed tensor string uses the direction chosen at each site.

To express the risk, choose local Kraus operators $`K_{ja}`$ for $`\mathcal E_j`$ and use the tensor products $`\bigotimes_j K_{ja_j}`$ as Kraus operators for the product channel. Its entanglement fidelity factors because traces multiply under tensor products and the sum over Kraus labels $`a_1,\ldots,a_n`$ separates. In the normalization of Appendix [A 1](appendix-a.md#heading-a-1), this gives

```math
F_e(\mathcal E)=\prod_{j=1}^n\left(\frac14\sum_a|\mathrm{Tr} K_{ja}|^2\right)
 =\prod_{j=1}^n(1-x_j).
```

Writing $`x=(x_1,\ldots,x_n)`$ and $`y_r=(y_{1r},\ldots,y_{nr})`$ therefore gives

<a id="equation-f-5"></a>
<a id="app-product-channels-eq-5"></a>

**(F5)**

```math
R(\mathcal E)=\frac D{D+1}F(x),
\qquad
Y_r:=e_{r^{\otimes n}}(\mathcal E)=F(y_r).
```

The risk averages over all pure inputs of the $`D`$-dimensional register, including entangled states.

If $`Y_r=0`$, the product of the local survival probabilities equals one, forcing each local probability to equal one. Thus exact survival of both global probes in $`S_2`$ makes each map preserve $`|0\rangle`$ and $`|+\rangle`$. The rays are spanning and nonorthogonal, so they identify the local identity channel (Appendix [A 3](appendix-a.md#heading-a-3)). Hence $`S_2`$ identifies the product target.

<a id="heading-f-3"></a>
<a id="app-product-channels-matching-two-direction-law"></a>

## 3. Matching two-direction law

For any fixed $`0\lt \alpha_*\lt  1/2`$, there are positive constants independent of $`n,\delta,\alpha`$ such that, for $`0\lt  \delta\le1/8`$ and $`0\lt  \alpha\le\alpha_*`$,

<a id="equation-f-6"></a>
<a id="app-product-channels-eq-6"></a>

**(F6)**

```math
T_2^\star(\delta,\alpha)
=\Theta\!\left(\frac n{\delta^2}\log\frac1\alpha\right).
```

The same order holds if the two-input menu is expanded to all tensor strings from the two local directions.

<a id="heading-f-3-a"></a>
<a id="app-product-channels-upper-bound"></a>

### a. Upper bound

The fixed two-ray qubit robustness theorem gives an absolute constant $`C_0`$ such that

<a id="equation-f-7"></a>
<a id="app-product-channels-eq-7"></a>

**(F7)**

```math
x_j\le C_0\sqrt{y_{j0}+y_{j+}}.
```

The square-root bound in Appendix [A 4](appendix-a.md#heading-a-4) applies with local mean loss $`(y_{j0}+y_{j+})/2`$ and Haar risk $`2x_j/3`$. Since the two rays and the qubit dimension are fixed, $`C_0`$ is independent of $`n`$ and of the local channels.

Let $`\epsilon_2=(Y_0+Y_+)/2`$. If $`\epsilon_2\le1/4`$, then each $`Y_r\le1/2`$ and

<a id="equation-f-8"></a>
<a id="app-product-channels-eq-8"></a>

**(F8)**

```math
\sum_jy_{jr}
\le -\sum_j\log(1-y_{jr})
=-\log(1-Y_r)
\le2Y_r.
```

The first inequality uses $`-\log(1-y)\ge y`$, and the last uses $`-\log(1-Y_r)\le Y_r/(1-Y_r)\le2Y_r`$. Adding the two inequalities for $`r=0,+`$ bounds $`\sum_j(y_{j0}+y_{j+})`$ by $`4\epsilon_2`$. Cauchy–Schwarz bounds the sum of the sitewise square roots by the square root of the product of $`n`$ and this sum. Since $`F(x)\le\sum_jx_j`$ and $`D/(D+1)\le1`$, we obtain

<a id="equation-f-9"></a>
<a id="app-product-channels-eq-9"></a>

**(F9)**

```math
R(\mathcal E)
\le C_0\sum_j\sqrt{y_{j0}+y_{j+}}
\le2C_0\sqrt{n\epsilon_2}.
```

For $`\epsilon_2>1/4`$, we have $`\sqrt{n\epsilon_2}>1/2`$, so $`R\le1`$ gives the same inequality with an enlarged absolute constant $`C`$. Every alternative with $`R\ge\delta`$ then has $`\epsilon_2\ge\delta^2/(C^2n)`$. The independent all-pass test of Appendix [E 6](appendix-e.md#heading-e-6), with equal weights on the two global probes, has false-acceptance probability at most $`\exp[-T\delta^2/(C^2n)]`$ and perfect completeness. The protocol gives the same upper bound on the full string menu by using those two global probes.

<a id="heading-f-3-b"></a>
<a id="app-product-channels-lower-bound-and-its-uniform-calibration"></a>

### b. Lower bound and its uniform calibration

Use the trace-preserving qubit witness of Appendix [B 2](appendix-b.md#heading-b-2) at every site. In the notation here its Kraus operators are

<a id="equation-f-10"></a>
<a id="app-product-channels-eq-10"></a>

**(F10)**

```math
K_0(t)=\begin{pmatrix}1&0\\0&s\end{pmatrix},
\qquad
K_1(t)=\sqrt t\begin{pmatrix}0&1\\0&1\end{pmatrix},
\qquad s=\sqrt{1-2t}.
```

On the physical interval $`0\le t\le1/2`$, Eq. [(B7)](appendix-b.md#equation-b-7) gives $`y_0`$ and $`y_+`$. Multiplying the local Haar risk in Eq. [(B8)](appendix-b.md#equation-b-8) by $`3/2`$ gives the entanglement infidelity $`x(t)`$. Thus

<a id="equation-f-11"></a>
<a id="app-product-channels-eq-11"></a>

**(F11)**

```math
y_0=0,\qquad
y_+=\frac{(1-s)^2}{4}=\frac{t^2}{(1+s)^2},
\qquad
x(t)=\frac{1-s}{2}+\frac t4.
```

With this channel on all $`n`$ sites, Eq. [(F5)](#equation-f-5) gives $`R=D[1-(1-x(t))^n]/(D+1)`$. The equality $`R=\delta`$ fixes the local channel strength through

<a id="equation-f-12"></a>
<a id="app-product-channels-eq-12"></a>

**(F12)**

```math
x(t)=x_\delta
:=1-\left(1-\frac{D+1}{D}\delta\right)^{1/n}.
```

For $`0\lt  \delta\le1/8`$, put $`z=(D+1)\delta/D`$. Since $`D\ge2`$, we have $`\delta\le z\le3\delta/2\le3/16`$. For the lower bound, $`z=1-(1-x_\delta)^n\le nx_\delta`$. For the upper bound, write $`x_\delta=1-\exp[\log(1-z)/n]`$ and use

```math
x_\delta\le\frac{-\log(1-z)}{n}
 \le\frac{z}{n(1-z)}
 \le\frac{24}{13}\frac{\delta}{n}.
```

Also, $`x_\delta\le z`$ since taking an $`n`$th root of a number in $`[0,1]`$ cannot decrease it. These estimates give

<a id="equation-f-13"></a>
<a id="app-product-channels-eq-13"></a>

**(F13)**

```math
\frac\delta n\le x_\delta\le\frac{2\delta}{n},
\qquad x_\delta\le\frac3{16}.
```

The function $`x(t)`$ is continuous and strictly increasing, with $`x(0)=0`$ and $`x(1/4)=9/16-1/(2\sqrt2)>3/16`$. Thus a unique solution of Eq. [(F12)](#equation-f-12) lies in $`[0,1/4]`$. In this interval, $`1/2\le s\le1`$ and $`x(t)=t/(1+s)+t/4`$. It follows that $`3t/4\le x(t)\le t`$. Together with Eq. [(F13)](#equation-f-13) this gives

<a id="equation-f-14"></a>
<a id="app-product-channels-eq-14"></a>

**(F14)**

```math
\frac\delta n\le t\le\frac{8\delta}{3n}.
```

A string with $`k`$ occurrences of $`|+\rangle`$ has failure probability $`1-(1-y_+)^k`$. The all-plus string maximizes this probability because the remaining inputs have $`y_0=0`$. Since $`s\ge1/2`$, the formula for $`y_+`$ gives $`y_+\le t^2/2`$. The probability of any site failing is at most the sum of the site failure probabilities. Thus for every allowed string the loss is at most

<a id="equation-f-15"></a>
<a id="app-product-channels-eq-15"></a>

**(F15)**

```math
b=1-(1-y_+)^n
\le ny_+
\le\frac{nt^2}{2}
\le\frac{32\delta^2}{9n}.
```

The ideal output is pure, so its squared fidelity with the alternative output is at least $`1-b`$ on every allowed string. The adaptive binary-testing bound of Appendix [E 3](appendix-e.md#heading-e-3) gives

<a id="equation-f-16"></a>
<a id="app-product-channels-eq-16"></a>

**(F16)**

```math
T\ge
\frac{\log[1/(4\alpha(1-\alpha))]}{-\log(1-b)}
=\Omega\!\left(\frac n{\delta^2}\log\frac1\alpha\right).
```

Equation [(F15)](#equation-f-15) gives $`b\le1/(18n)\le1/18`$, so the denominator is at most $`2b`$. The uniform confidence comparison in Appendix [E 7](appendix-e.md#heading-e-7) bounds the numerator below by a positive multiple of $`\log(1/\alpha)`$ for $`0\lt \alpha\le\alpha_*`$. This gives a lower bound uniform in $`n,\delta,\alpha`$. The same alternative works for every input label, so the bound covers adaptive choices and collective measurements of retained outputs.

<a id="heading-f-4"></a>
<a id="app-product-channels-an-exact-three-probe-inequality"></a>

## 4. An exact three-probe inequality

The sharp uniform qubit coefficient in Eq. [(B11)](appendix-b.md#equation-b-11) is $`2+\sqrt2`$. Apply it to mean loss $`\sum_r y_{jr}/3`$ and local Haar risk $`2x_j/3`$ to get

<a id="equation-f-17"></a>
<a id="app-product-channels-eq-17"></a>

**(F17)**

```math
x_j\le\kappa\sum_{r\in\{0,+,1\}}y_{jr},
\qquad \kappa=\frac{2+\sqrt2}{2}\ge1.
```

The following inequality transfers the bound from local losses to the observed global losses $`F(y_r)`$ with no factor of $`n`$.

<a id="heading-f-4-a"></a>
<a id="app-product-channels-product-inequality"></a>

### a. Product inequality

If $`x_j\le\sum_r c_r y_{jr}`$ and every $`c_r\ge1`$, then

<a id="equation-f-18"></a>
<a id="app-product-channels-eq-18"></a>

**(F18)**

```math
F(x)\le\sum_r c_r F(y_r).
```

Let $`w=\sum_r c_r y_r`$. If some $`w_j\ge1`$, then $`\sum_r c_rF(y_r)\ge w_j\ge1`$ since $`F(y_r)\ge y_{jr}`$. This proves the bound because $`F(x)\le1`$. If every $`w_j\lt 1`$, then $`w`$ and each $`c_r y_r`$ belong to the unit cube. Since $`x_j\le w_j`$ for each $`j`$, monotonicity gives the first inequality in the chain

<a id="equation-f-19"></a>
<a id="app-product-channels-eq-19"></a>

**(F19)**

```math
F(x)\le F\!\left(\sum_r c_ry_r\right)
\le\sum_r F(c_ry_r)
\le\sum_r c_rF(y_r).
```

For the second inequality, put $`z_r=c_r y_r`$. Independently at each site $`j`$, select one category $`r`$ with probability $`(z_r)_j`$ or no category with the remaining probability. Category $`r`$ occurs at some site with probability $`F(z_r)`$, and at least one category occurs with probability $`F(\sum_r z_r)`$. A union bound over categories gives the inequality.

For the third inequality, fix a nonnegative vector $`z`$ and restrict $`t`$ to the interval where $`tz`$ lies in the cube. The function $`f(t)=F(tz)`$ has $`f(0)=0`$ and

<a id="equation-f-20"></a>
<a id="app-product-channels-eq-20"></a>

**(F20)**

```math
f''(t)=-\sum_{i\ne j}z_i z_j\prod_{k\ne i,j}(1-tz_k)\le0
```

throughout that interval. If $`c\ge1`$ and $`cz`$ lies in the cube, concavity at $`1=(1/c)c+(1-1/c)0`$ gives $`f(1)\ge f(c)/c`$. Hence $`F(cz)\le cF(z)`$, which proves the last inequality in Eq. [(F19)](#equation-f-19).

<a id="heading-f-4-b"></a>
<a id="app-product-channels-global-coefficient"></a>

### b. Global coefficient

With uniform three-probe loss $`\epsilon_3=(Y_0+Y_++Y_1)/3`$, apply Eq. [(F18)](#equation-f-18) with $`c_r=\kappa`$. It gives $`F(x)\le\kappa\sum_r Y_r=3\kappa\epsilon_3`$. The Haar normalization in Eq. [(F5)](#equation-f-5) gives the exact, global bound

<a id="equation-f-21"></a>
<a id="app-product-channels-eq-21"></a>

**(F21)**

```math
R(\mathcal E)
\le\frac{3(2+\sqrt2)D}{2(D+1)}\epsilon_3.
```

With noise at site $`j`$ and identity channels elsewhere, $`F(x)=x_j`$ and $`Y_r=y_{jr}`$. Equation [(F5)](#equation-f-5) therefore preserves the mean loss and scales the risk by $`g_D=3D/[2(D+1)]`$. The local ratio can approach $`2+\sqrt2`$, making Eq. [(F21)](#equation-f-21) sharp.

The optimal qubit weights $`(p_0,p_+,p_1)=(3/10,2/5,3/10)`$ give the local Haar coefficient $`10/3`$ (Appendix [B 4 b](appendix-b.md#heading-b-4-b)). The bound on $`x_j`$ has coefficients $`5p_r`$ after the same $`3/2`$ conversion, giving

<a id="equation-f-22"></a>
<a id="app-product-channels-eq-22"></a>

**(F22)**

```math
x_j\le\frac32y_{j0}+2y_{j+}+\frac32y_{j1}.
```

All three coefficients are at least one, as required by Eq. [(F18)](#equation-f-18). Define the optimized global loss by $`\epsilon_p=(3/10)Y_0+(2/5)Y_++(3/10)Y_1`$. Applying the transfer inequality and multiplying by $`D/(D+1)`$ yields

<a id="equation-f-23"></a>
<a id="app-product-channels-eq-23"></a>

**(F23)**

```math
R(\mathcal E)\le\frac{5D}{D+1}\epsilon_p(\mathcal E).
```

Restricting noise to one site shows that any global weight choice has coefficient at least $`g_D`$ times the sharp local coefficient for those same weights. The local coefficient is at least $`10/3`$, so Eq. [(F23)](#equation-f-23) attains the best global coefficient $`5D/(D+1)`$ over all weights on this menu.

<a id="heading-f-5"></a>
<a id="app-product-channels-three-direction-sample-complexity-and-exact-coefficient"></a>

## 5. Three-direction sample complexity and exact coefficient

Write $`C_n=5D/(D+1)\le5`$. The optimized test rejects with probability at least $`\delta/C_n`$ when the risk is at least $`\delta`$. The all-pass cap in Eq. [(25)](section-06.md#equation-25) is therefore of order $`\delta^{-1}\log(1/\alpha)`$ uniformly in $`n`$.

For the lower bound, apply $`\mathcal D_q(X)=(1-q)X+q\mathrm{Tr}(X)I/2`$ at one site and the identity elsewhere. The mixed component fails any pure-input survival test with probability $`1/2`$, so the local Haar risk is $`q/2`$ and the entanglement infidelity is $`3q/4`$. Choosing $`q=4(D+1)\delta/(3D)\le1/4`$ gives global risk $`\delta`$ by Eq. [(F5)](#equation-f-5).

The survival loss is $`b=q/2\le\delta`$ on every global probe. Using $`-\log(1-b)\le2\delta`$ and the uniform confidence comparison in the fidelity bound [(31)](section-06.md#equation-31) gives the matching lower order. Thus

<a id="equation-f-24"></a>
<a id="app-product-channels-eq-24"></a>

**(F24)**

```math
T_3^\star(\delta,\alpha)
=\Theta\!\left(\frac1\delta\log\frac1\alpha\right)
```

uniformly in $`n`$ in the same small-error range.

For the exact coefficient, place the multi-Kraus adversary of Appendix [E 5](appendix-e.md#heading-e-5) at one site. The qubit gap $`\mu_*=1/10`$ gives $`R_{\mathrm{local}}\ge t/3`$ and $`e_i\le t/10+t^2`$ on all three rays. The single-site embedding preserves each probe loss and gives

<a id="equation-f-25"></a>
<a id="app-product-channels-eq-25"></a>

**(F25)**

```math
R_{\mathrm{global}}=\frac{3D}{2(D+1)}R_{\mathrm{local}}.
```

Choose $`t=3\delta/g_D=2(D+1)\delta/D`$, giving $`R_{\mathrm{global}}\ge g_Dt/3=\delta`$. Substitution into $`t/10+t^2`$ bounds every global probe loss by

<a id="equation-f-26"></a>
<a id="app-product-channels-explicit-coefficient-adversary"></a>

**(F26)**

```math
b_{D,\delta}=\frac{D+1}{5D}\delta
       +\frac{4(D+1)^2}{D^2}\delta^2,
```

and for sufficiently small $`\delta`$, the lower denominator $`-\log(1-b_{D,\delta})`$ and the upper denominator $`-\log(1-\delta/C_n)`$ are both $`\delta/C_n+O(\delta^2)`$ at fixed $`n`$. The confidence ratio and ceiling estimates in Appendix [E 7](appendix-e.md#heading-e-7) then give, for fixed $`n`$ and ideal target projectors,

<a id="equation-f-27"></a>
<a id="app-product-channels-eq-26"></a>

**(F27)**

```math
\lim_{\delta\downarrow0,\,\alpha\downarrow0}
\frac{\delta T_3^\star(\delta,\alpha)}{\log(1/\alpha)}
=\frac{5D}{D+1}.
```

To reproduce Table [I](section-07.md#table-1), compute $`x_\delta`$ from Eq. [(F12)](#equation-f-12). Substituting $`t=(1-s^2)/2`$ in Eq. [(F11)](#equation-f-11) gives $`8x_\delta=5-4s-s^2`$, so $`s=\sqrt{9-8x_\delta}-2`$. Compute $`y_+=(1-s)^2/4`$ and $`b=1-(1-y_+)^n`$, then round up the lower-bound ratio in Eq. [(F16)](#equation-f-16). The three-probe column uses the all-pass ceiling at rejection probability $`\delta/C_n`$.

<a id="heading-f-6"></a>
<a id="app-product-channels-a-local-physical-realization-of-the-hard-channel"></a>

## 6. A local physical realization of the hard channel

Use the local dilation in Eq. [(D19)](appendix-d.md#equation-d-19) at every site. The dilations can run in parallel, with a constant number of gates and one reset environment qubit per site and call. Tracing out each local environment gives the product of the reduced system outputs used in the fidelity bound.

<a id="heading-f-7"></a>
<a id="app-product-channels-physical-resources-and-scope"></a>

## 7. Physical resource scaling

Each global call uses the $`n`$ local channels once and returns $`n`$ output qubits. Thus multiplying the two repetition laws by $`n`$ gives total local channel applications of

<a id="equation-f-28"></a>
<a id="app-product-channels-eq-29"></a>

**(F28)**

```math
\Theta\!\left(n^2\delta^{-2}\log(1/\alpha)\right)
\quad\text{and}\quad
\Theta\!\left(n\delta^{-1}\log(1/\alpha)\right),
```

respectively. The ideal product test is implemented by joint acceptance of the local projectors. With ideal primitives, preparation and measurement each take $`O(n)`$ one-qubit operations; gate synthesis and calibration enter the implementation budget. Each call of the SWAP comparison in Appendix [E 9](appendix-e.md#heading-e-9) uses a fresh $`n`$-qubit target register. Doubling the leading call bound suffices, with both precision exponents preserved.

The product promise transfers the local linear bound to the whole register with three global probes. For arbitrary $`D`$-dimensional CPTP alternatives, linear robustness requires $`N>D`$ (Appendix [C](appendix-c.md#appendix-c)).
