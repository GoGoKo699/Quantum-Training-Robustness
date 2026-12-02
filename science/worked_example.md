# A worked example of adding one probe

Test the identity gate on one qubit. The jump operator of the paper’s [dissipative channel](paper/section-02.md#equation-5) annihilates $`\lvert 0\rangle`$ and sends $`\lvert +\rangle`$ into its own ray. The same jump sends $`\lvert 1\rangle`$ to a vector with a perpendicular component. Adding $`\lvert 1\rangle`$ exposes an error that the first two survival tests barely register.

## One qubit

Take the jump parameter $`t=31/512`$, so $`r=\sqrt{1-2t}=15/16`$. A survival loss is the probability that an ideal projector onto the target output rejects the state. Substituting these parameters into [Eqs. (6)–(7)](paper/section-02.md#equation-6) gives the following values.

| Quantity | Exact value | Approximate percentage |
|---|---:|---:|
| Loss on $`\lvert 0\rangle`$ | $`0`$ | 0% |
| Loss on $`\lvert +\rangle`$ | $`1/1024`$ | 0.098% |
| Loss on $`\lvert 1\rangle`$ | $`31/512`$ | 6.055% |
| Mean loss on two equally weighted probes | $`1/2048`$ | 0.049% |
| Mean loss on three equally weighted probes | $`21/1024`$ | 2.051% |
| Haar-average gate infidelity | $`95/3072`$ | 3.092% |

As $`t`$ approaches zero, the same formulas give

```math
\epsilon_{S_2}\sim t^2/8,\qquad
\epsilon_{S_3}\sim t/3,\qquad R\sim t/2.
```

The two rays identify the ideal gate exactly. Their mean loss vanishes to first order. The added ray restores a first-order signal. The [companion derivation](probe_geometry.md#an-exact-qubit-example) also shows how the three-ray variance gap controls every channel at these fixed weights.

### Reproduce the numbers

After installing [the verification dependency](../verification/README.md#run-the-checks), run this from the repository root. It uses the same survival-loss and Haar-risk calculations as the finite checks.

```bash
PYTHONPATH=verification python3 - <<'PY'
import numpy as np

from check_math import risk, survival_errors

t = 31 / 512
r = np.sqrt(1 - 2 * t)
zero = np.array([1.0, 0.0])
one = np.array([0.0, 1.0])
plus = (zero + one) / np.sqrt(2)
jump = np.array([[0.0, 1.0], [0.0, 1.0]])
kraus = [np.diag([1, r]), np.sqrt(t) * jump]
losses = survival_errors(kraus, [zero, plus, one])

print("Probe losses:", *(f"{loss:.8f}" for loss in losses))
print(f"Two-ray loss:   {losses[:2].mean():.8f}")
print(f"Three-ray loss: {losses.mean():.8f}")
print(f"Haar risk:      {risk(kraus):.8f}")
PY
```

```text
Probe losses: 0.00000000 0.00097656 0.06054688
Two-ray loss:   0.00048828
Three-ray loss: 0.02050781
Haar risk:      0.03092448
```

## From one qubit to an independent register

The register theorem assumes a product-unitary target and an exact product of fixed qubit channels. The achievable bound uses fresh product probes and ideal target-output projectors. The two-direction menu uses the all-zero and all-plus strings. The three-probe protocol adds the all-one string and uses weights $`(3/10,2/5,3/10)`$. For the two-direction lower bound, the proof calibrates the local jump strength to the chosen **global** risk threshold. The value of $`t`$ above illustrates the single-qubit mechanism.

For $`n=32`$, a global Haar-infidelity threshold of 5%, and a decision-error cap of 5%, [Table I](paper/section-07.md#table-1) gives **at least 45,489** whole-register calls with two directions and a **sufficient cap of 299** with three probes. Each call applies all 32 local channels once. The lower bound permits adaptive classical selection of fresh probes and collective readout on retained outputs. The exact-product promise makes the passage from the local witness to the register bound possible. See the [proof](product_channels.md#3-matching-two-direction-law) and the [Table I reproduction](../verification/Graph/README.md#reproduce-the-manuscript-table).
