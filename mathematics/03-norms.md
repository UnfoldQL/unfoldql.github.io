# How Do We Measure an Error That Has Thousands of Dimensions?

*UnfoldQL · Mathematics for Research: From Equations to Theorems · Tutorial 03*

## Your destination

Compare L1, L2 and maximum norms of a high-dimensional error vector.

## Start with a question

Suppose a model makes small errors on many parameters. An individual error may look harmless, yet many such errors can accumulate.

## Build your intuition

A norm assigns a nonnegative size to a vector. L1 adds absolute errors, L2 measures Euclidean length, and L∞ reports the largest individual error. The experiment sets every component to the same error e.

## Explore it yourself

Keep the error per coordinate at 0.05. Compare 100 and 400 dimensions. Predict the change in each norm before calculating.

[Optional interactive experiment (download and open in a browser)](interactive/norms.html). Keep the accompanying assets folder with the experiment. You can also use the Python example below.

## Unfold the mathematics

$$
\|\mathbf e\|_1=\sum_i|e_i|,\quad \|\mathbf e\|_2=\sqrt{\sum_i e_i^2},\quad \|\mathbf e\|_\infty=\max_i|e_i|
$$

For n equal components of magnitude e, L1 = n|e|, L2 = √n|e| and L∞ = |e|. Norms satisfy positivity, absolute homogeneity and the triangle inequality.

## Connect to research

Convergence analysis often bounds squared L2 gradient norms. L1 regularisation can promote sparsity; L2 regularisation penalises parameter magnitude. Norm choice changes what a bound controls.

## Try it in Python

Run the following example and vary the parameters. NumPy examples require NumPy.

```python
import numpy as np
e = np.full(100, .05)
print(np.linalg.norm(e,1), np.linalg.norm(e), np.linalg.norm(e,np.inf))
```

## Beyond the concept

If the number of dimensions quadruples but each error remains unchanged, what happens to the L2 norm?

**Reasoning:** It doubles; √(4n)=2√n. L1 quadruples, while L∞ is unchanged.

---

*The Unfold Learning Framework: Destination → Curiosity → Story → Intuition → Mathematics → Experiment → Code → Discovery.*
