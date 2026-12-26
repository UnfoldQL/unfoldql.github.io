# How Do We Know Whether We Have Found the Best Solution?

*UnfoldQL · Mathematics for Research: From Equations to Theorems · Tutorial 09*

## Your destination

Distinguish a convex objective from a non-convex objective using curvature and the chord condition.

## Start with a question

Imagine a smooth bowl with one global minimum compared with a landscape that contains two valleys. Finding a nearby low point is not generally enough to establish global optimality.

## Build your intuition

Convexity means a straight chord between any two graph points lies on or above the function. In this family F(x)=x⁴−bx², positive b produces a non-convex region near zero.

## Explore it yourself

Set b = 1, and compare the chord endpoints ±0.5 and ±1.2. Does either chord directly violate convexity at the midpoint?

[Optional interactive experiment (download and open in a browser)](interactive/convexity.html). Keep the accompanying assets folder with the experiment. You can also use the Python example below.

## Unfold the mathematics

$$
F(\lambda x+(1-\lambda)y)\leq\lambda F(x)+(1-\lambda)F(y),\quad 0\leq\lambda\leq1
$$

$$
F(x)=x^4-bx^2,\qquad F''(x)=12x^2-2b
$$

If b≤0, the second derivative is nonnegative everywhere, so F is convex. If b>0, F″(0)<0; the minima are ±√(b/2). These claims follow by solving F′(x)=0 and checking the function.

## Connect to research

Convex optimisation has useful global guarantees under suitable assumptions. Neural-network and variational quantum objectives are often non-convex, so stationary-point guarantees are common.

## Try it in Python

Run the following example and vary the parameters. NumPy examples require NumPy.

```python
import numpy as np
b=1.5
print(np.sqrt(b/2), -np.sqrt(b/2))
```

## Beyond the concept

Why does x=0 fail to be a local minimum for b=1?

**Reasoning:** F″(0)=−2, so nearby nonzero x with |x|<1 have smaller function values. Zero is a local maximum.

---

*The Unfold Learning Framework: Destination → Curiosity → Story → Intuition → Mathematics → Experiment → Code → Discovery.*
