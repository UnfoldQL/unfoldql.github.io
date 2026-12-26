# How Can Mathematics Measure Whether Two Things Are Similar?

*UnfoldQL · Mathematics for Research: From Equations to Theorems · Tutorial 02*

## Your destination

Explain why the direction of two vectors determines their inner product.

## Start with a question

Imagine two learners describing a document using features. Their vectors may point in similar directions even if one document contains more words. Directional agreement can be more useful than raw size.

## Build your intuition

The dot product multiplies corresponding components and sums them. For nonzero real vectors, normalising by their lengths isolates their directional alignment.

## Explore it yourself

Take u as a unit vector. Compare angles 0°, 90° and 180°. Then double the magnitude of v while holding the angle fixed. Which quantity changes: the inner product, cosine similarity, or both?

[Optional interactive experiment (download and open in a browser)](interactive/inner-products.html). Keep the accompanying assets folder with the experiment. You can also use the Python example below.

## Unfold the mathematics

$$
\langle \mathbf u,\mathbf v\rangle=\sum_i u_i v_i=\|\mathbf u\|_2\|\mathbf v\|_2\cos\theta
$$

For nonzero vectors, cosine similarity is $\langle\mathbf u,\mathbf v\rangle/(\|\mathbf u\|_2\|\mathbf v\|_2)=\cos\theta$. For unit vectors the dot product equals cos θ. It is +1 when aligned, 0 when orthogonal and −1 when opposite. Cosine similarity is undefined for a zero vector. The complex inner product additionally conjugates the first argument.

## Connect to research

Dot products occur in attention, kernel methods, gradient analysis and quantum state overlaps. Quantum fidelity for pure states is |⟨ψ|φ⟩|², not the signed real cosine similarity.

## Try it in Python

Run the following example and vary the parameters. NumPy examples require NumPy.

```python
import numpy as np
u = np.array([1., 0.])
theta = np.deg2rad(60)
v = np.array([np.cos(theta), np.sin(theta)])
print(u @ v)
```

## Beyond the concept

Find the angle at which two unit vectors have zero inner product. Does zero imply that either vector has zero length?

**Reasoning:** 90 degrees. Both can have unit length; orthogonality means no projection in the other direction.

---

*The Unfold Learning Framework: Destination → Curiosity → Story → Intuition → Mathematics → Experiment → Code → Discovery.*
