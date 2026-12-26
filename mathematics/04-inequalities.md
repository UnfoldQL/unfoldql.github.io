# How Can We Guarantee Something Without Knowing Its Exact Value?

*UnfoldQL · Mathematics for Research: From Equations to Theorems · Tutorial 04*

## Your destination

Use Cauchy–Schwarz to bound an unknown interaction between two vectors.

## Start with a question

Imagine an optimiser receives a noisy gradient. If you know how large the noise is but not where it points, you can still bound its interaction with the true gradient.

## Build your intuition

Two real vectors have the largest absolute dot product when parallel or antiparallel. Their magnitudes alone therefore provide a worst-case bound.

## Explore it yourself

Set the error magnitude to 0.8 and compare 0°, 90° and 180°. At which angles is the upper bound tight? When is it loose?

[Optional interactive experiment (download and open in a browser)](interactive/inequalities.html). Keep the accompanying assets folder with the experiment. You can also use the Python example below.

## Unfold the mathematics

$$
|\langle \mathbf g,\mathbf e\rangle|\leq\|\mathbf g\|_2\|\mathbf e\|_2
$$

$$
2|\langle \mathbf g,\mathbf e\rangle|\leq a\|\mathbf g\|_2^2+\frac{\|\mathbf e\|_2^2}{a},\quad a>0
$$

The first inequality is Cauchy–Schwarz. From |cos θ| ≤ 1, the geometric formula gives the bound for real Euclidean vectors. The second follows from 2xy ≤ ax² + y²/a, which follows from a nonnegative square.

## Connect to research

Bounds on cross terms help control gradient noise, federated client drift and measurement errors. A worst-case bound is not necessarily a typical error.

## Try it in Python

Run the following example and vary the parameters. NumPy examples require NumPy.

```python
import numpy as np
g = np.array([2., 0.])
e = np.array([.2,.3])
assert abs(g @ e) <= np.linalg.norm(g)*np.linalg.norm(e)+1e-12
```

## Beyond the concept

When is the bound tight? Why can the bound be loose in an actual optimisation run?

**Reasoning:** Equality holds for linearly dependent vectors (including zero vectors). Actual noise may be nearly orthogonal to the gradient, making the interaction much smaller.

---

*The Unfold Learning Framework: Destination → Curiosity → Story → Intuition → Mathematics → Experiment → Code → Discovery.*
