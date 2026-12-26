# How Can an Algorithm Know What Lies Ahead on a Loss Landscape?

*UnfoldQL · Mathematics for Research: From Equations to Theorems · Tutorial 06*

## Your destination

Interpret positive and negative directional curvature in a two-dimensional quadratic.

## Start with a question

Two roads can have the same slope at your current location but curve differently ahead. A slope alone cannot distinguish a valley bottom from a saddle.

## Build your intuition

For F(x,y)= (x² + b y²)/2, the gradient is (x, by) and the Hessian is diagonal with entries 1 and b. A unit direction d=(cos θ,sin θ) sees curvature cos²θ+b sin²θ.

## Explore it yourself

Set b = −1. Compare θ = 0°, 45° and 90°. Predict which cross-section bends upwards, which is flat and which bends downwards.

[Optional interactive experiment (download and open in a browser)](interactive/hessian.html). Keep the accompanying assets folder with the experiment. You can also use the Python example below.

## Unfold the mathematics

$$
H=\begin{bmatrix}1&0\\0&b\end{bmatrix},\qquad \mathbf d^\top H\mathbf d=\cos^2\theta+b\sin^2\theta
$$

In general, the Hessian has entries $H_{ij}=\partial^2F/(\partial x_i\partial x_j)$. Positive definite H implies strictly positive curvature in every nonzero direction; a negative eigenvalue gives a negative-curvature direction. For this quadratic, b<0 creates a saddle at the origin. A general Hessian describes local, not global, behaviour.

## Connect to research

Second-order optimisation and stability analysis use Hessian curvature; a quantum Fisher information matrix describes a different, geometric notion of sensitivity.

## Try it in Python

Run the following example and vary the parameters. NumPy examples require NumPy.

```python
import numpy as np
H = np.diag([1., -.5])
d = np.array([0.,1.])
print(d @ H @ d)
```

## Beyond the concept

Set b to −1 and find a direction with zero directional curvature. Does the Hessian become the zero matrix?

**Reasoning:** At 45° (also 135° in this interval), the contributions cancel. H remains diag(1,−1).

---

*The Unfold Learning Framework: Destination → Curiosity → Story → Intuition → Mathematics → Experiment → Code → Discovery.*
