# Scientific map

Suppose we test a quantum operation on a finite set of pure states. What do those tests tell us about the average error on a Haar-random input? An exact operator identity turns that question into one about probe geometry. The same geometry leads to a design bound and a certification theorem.

[Read the full arXiv v1 article](paper/README.md), [start with a worked qubit example](worked_example.md), or [find an item in the paper map](../review/PAPER_MAP.md). The pages below develop the companion arguments and examples by topic.

## Manuscript statements

The [reviewer route](../review/README.md#statements-proofs-and-finite-checks) connects the paper’s four theorems, corollary, and proposition to their assumptions, companion proofs, and finite checks.

## Read the argument

For a guided introduction, follow the [30 milestones](../learning/MILESTONES.md). The topic pages below give the canonical statements, proofs, and source attribution.

| Page | Question answered | Main dependencies |
|---|---|---|
| [Model](model.md) | What is observed, what is the test risk, and which physical resources are supplied? | Finite-dimensional channels, pure states, and average fidelity. |
| [Robustness](robustness.md) | When is loss transfer linear, what is its best coefficient, and when is the square-root exponent unavoidable? | The model and the Kraus representation. |
| [Probe geometry](probe_geometry.md) | How can the criterion be checked, and what happens for minimal and slightly enlarged probe sets? | The variance form and its common right-eigenoperator kernel. |
| [Optimal design](optimal_design.md) | What can any weighted ensemble achieve at a prescribed support size? | The variance gap, positive operators, and finite-dimensional spectral inequalities. |
| [Nonunitality](nonunitality.md) | Which part of the obstruction is dissipative, and what does a bound on nonunitality buy? | The Kraus identities and a commutator gap. |
| [Certification](certification.md) | How many fresh examples are necessary and sufficient, even with adaptive choice and quantum output memory? | Robustness, squared fidelity, and convex minimax. |
| [Product channels](product_channels.md) | How does one extra global probe change the cost for independent qubit channels? | The qubit construction, the certification converse, and exact tensor factorization. |
| [Interpretation](interpretation.md) | What do the theorems imply for quantum training and for an actual resource count? | The conclusions above; detailed proofs can be followed through the links. |

The [worked qubit example](worked_example.md) starts from exact survival losses and connects them to the number of calls for a register. To follow the proofs, read from robustness through certification in the table, then turn to product channels.

## The chain of claims

For a fixed weighted ensemble of rays, the Kraus identities express training error and Haar risk as quadratic forms on operators. Their ratio gives the optimal coefficient. If the menu spans, its overlap graph is connected, and the variance gap vanishes, a nonscalar, nonnormal operator in the kernel yields a physical channel with a weak survival-loss signal.

The geometry page makes this criterion explicit in basis coordinates. The design page then bounds the best coefficient over all ensembles with a given support size and characterizes equality, including unbalanced ensembles and unequal weights.

The certification proof constructs a single alternative channel that is hard to distinguish from the target on every probe in the menu. The fidelity converse turns that construction into a call lower bound for every allowed adaptive strategy, including collective measurements on its outputs. Random survival tests give the matching upper bound. Optimizing over the probe weights gives the coefficient in the optimal leading call count for the fixed menu.

Unitality and tensor factorization enter as additional physical assumptions. Their pages show exactly which conclusions change under each assumption and why.

## Notation and conventions

| Symbol | Meaning |
|---|---|
| $`d`$ | General system dimension. |
| $`N`$ | Number of distinct pure rays in a menu; repetitions are counted separately. |
| $`p_i`$ | Probability assigned to probe $`i`$. Fixed-ensemble results use positive weights. |
| $`\mathcal E`$ | The hypothesis composed algebraically with the inverse target unitary. |
| $`e_i,\epsilon_S`$ | Individual and weighted mean survival infidelity. |
| $`R`$ or $`R_H`$ | Haar-average gate infidelity; these are the same quantity. |
| $`Q_S,\mu_S`$ | The operator variance form and its minimum on unit-norm traceless complex operators. |
| $`C_S`$ | Best global linear coefficient, with $`C_S=+\infty`$ when no finite coefficient exists. |
| $`\mu_*`$ | The variance gap optimized over sampling probabilities on a fixed menu. |
| $`\delta,\alpha,T`$ | Required test-risk separation, maximum decision error, and worst-case device-call cap. |
| $`D=2^n`$ | The full register dimension in the product-channel application. |

State fidelity in the statistical proof is **squared Uhlmann fidelity**. A textbook using root fidelity must be converted before importing a fidelity inequality. Process and Haar infidelities differ by the factor $`d/(d+1)`$.

## Sources and checks

[Related work](../references/RELATED_WORK.md) records the provenance of the identification criterion, the imported square-root upper bound, established frame and verification constructions, and the discrimination converse framework. It also states the boundary of the extensions proved here.

[Finite numerical checks](../verification/README.md) corroborate explicit examples and constants. The analytical proofs establish the statements for all dimensions, channels, ensembles, and permitted adaptive strategies within their stated assumptions.
