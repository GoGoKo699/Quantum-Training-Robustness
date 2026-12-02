<a id="section-ix"></a>
<a id="main-conclusion"></a>

# IX. Conclusion

[Paper contents](README.md)

The operator variance gap links finite-probe geometry to the cost of quantum gate certification. A positive gap gives the sharp global coefficient relating weighted mean survival loss to Haar-average gate infidelity, accounting for both the probe rays and their sampling weights.

The support bound makes the tradeoff between probe settings and repetitions explicit. For $`d\lt N\le d^2`$, it holds for arbitrary weights and mean input states, and equality characterizes uniformly weighted equiangular tight frames. Whenever such a frame exists, it minimizes the global linear coefficient at that support size. In particular, $`d+1`$ probes suffice for linear robustness, but their best coefficient is $`d^2/(d+1)`$; keeping the coefficient bounded as $`d`$ grows requires $`N-d`$ to grow at least proportionally to $`d`$.

For a fixed dimension and menu with positive optimized gap, independent sampling and ideal target-output tests attain the optimal leading call count as the infidelity threshold and decision error tend jointly to zero. The matching converse includes adaptive classical probe choices and collective measurements on retained outputs within the stated fresh-probe model.

For a product-unitary target and exact products of $`n`$ qubit channels, adding $`\lvert 1\rangle ^{\otimes n}`$ to the two global probes $`\lvert 0\rangle ^{\otimes n}`$ and $`\lvert +\rangle ^{\otimes n}`$ changes the optimal call count from order $`n\delta^{-2}\log(1/\alpha)`$ to order $`\delta^{-1}\log(1/\alpha)`$, uniformly in $`n`$. Product preparations and local survival measurements realize both protocols with $`O(n)`$ ideal primitives per whole-register call. The change in repetition cost comes from improving the response to error directions that the two-probe menu detects only weakly.

<a id="acknowledgments"></a>

## Acknowledgments

This work was partially supported by the National Natural Science Foundation of China (Grant No. 62402206), the Guangdong Provincial Quantum Science Strategic Initiative (Grant No. GDZX2503001), and the Shenzhen Science and Technology Program (Grant No. ZDYJ20251211120859002).

<a id="use-of-artificial-intelligence"></a>

## Use of artificial intelligence

Several models in OpenAI’s GPT-6 and GPT-6.2 families were used throughout the development of this work. The authors set the scientific direction and scope, guided the investigation, and selected and refined the results and arguments presented in the manuscript. Iterative exchanges with these models contributed to identifying and formulating the research problem, developing preliminary theorem statements, and generating proof strategies and proof drafts. The models also assisted with deriving explicit examples, searching and comparing the literature, developing and running numerical checks, and drafting and revising the manuscript. The authors made the final scientific and editorial decisions and take full responsibility for the correctness, originality, and presentation of the work.

<a id="data-availability"></a>

## Data availability

The analytical notes, numerical checks, and supporting data are available in the project repository [[50](references.md#reference-50)].
