# How Does a Machine Represent an Entire World Using Numbers?

*UnfoldQL · Mathematics for Research: From Equations to Theorems · Tutorial 01*

## Your destination

Represent a small object as a vector and predict how a matrix changes it.

## Start with a question

Imagine a photo editor changing the position of a point in an image. A location needs two numbers: horizontal and vertical coordinates. A model similarly represents objects by collections of numerical features.

## Build your intuition

A vector stores ordered quantities. A matrix is a rule that combines them; each row tells us how to compute one output coordinate. In the experiment, a shear leaves the vertical coordinate unchanged but shifts the horizontal coordinate by half the vertical coordinate.

## Explore it yourself

Predict the output for (1, 2), then for (1, −2). Change only the vertical coordinate. Which output coordinates change?

[Optional interactive experiment (download and open in a browser)](interactive/vectors-matrices.html). Keep the accompanying assets folder with the experiment. You can also use the Python example below.

## Unfold the mathematics

$$
\mathbf v=\begin{bmatrix}x\\y\end{bmatrix},\quad A=\begin{bmatrix}1&0.5\\0&1\end{bmatrix},\quad A\mathbf v=\begin{bmatrix}x+0.5y\\y\end{bmatrix}
$$

Multiplying each row by the vector and adding its entries gives the corresponding output. This is a linear map: A(u+v)=Au+Av and A(cv)=cAv.

## Connect to research

Neural layers use matrix–vector operations such as z = Wx + b. A bias makes the map affine, and a nonlinear activation makes the layer more expressive. Quantum gates are also matrices, but valid closed-system gates must be unitary.

## Try it in Python

Run the following example and vary the parameters. NumPy examples require NumPy.

```python
import numpy as np
v = np.array([2., 1.])
A = np.array([[1., .5], [0., 1.]])
print(A @ v)
```

## Beyond the concept

Predict the transformed point when x = 1 and y = −2. What would happen to two points on the same horizontal line?

**Reasoning:** Av = (0, −2)ᵀ. All points with the same y receive the same horizontal shift. The shear preserves horizontal distances.

---

*The Unfold Learning Framework: Destination → Curiosity → Story → Intuition → Mathematics → Experiment → Code → Discovery.*
