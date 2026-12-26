# How Can Machines Learn Together Without Sharing Their Data?

*UnfoldQL · Mathematics for Research: From Equations to Theorems · Tutorial 11*

## Your destination

Understand how weighted aggregation combines local models and why heterogeneous clients matter.

## Start with a question

Two hospitals may wish to learn a shared model while keeping patient records local. Each trains locally and sends model information for aggregation, rather than pooling raw records.

## Build your intuition

Consider two scalar models, w₁ and w₂. Weighted averaging gives a global parameter. In this toy example w₁=−2, while w₂ and the weight on it can be changed.

## Explore it yourself

Keep w₁ = −2 and w₂ = 3. Change α from 0 to 0.4 to 1. Explain the resulting global parameter.

[Optional interactive experiment (download and open in a browser)](interactive/federated-learning.html). Keep the accompanying assets folder with the experiment. You can also use the Python example below.

## Unfold the mathematics

$$
w^+=(1-\alpha)w_1+\alpha w_2,\qquad 0\leq\alpha\leq1,\quad \alpha=\frac{n_2}{n_1+n_2}
$$

The weights sum to one, so the average lies between the two scalar parameters. For local quadratic objectives with the same curvature and minima w₁,w₂, this weighted average also minimises the weighted objective. Real federated models need not satisfy those assumptions.

## Connect to research

Non-IID data may produce different client gradients and client drift. Federated learning does not automatically guarantee privacy; model updates may leak information, so protection may require additional mechanisms.

## Try it in Python

Run the following example and vary the parameters. NumPy examples require NumPy.

```python
w1,w2,alpha=-2.,3.,.6
print((1-alpha)*w1+alpha*w2)
```

## Beyond the concept

If w₁=−2 and w₂=3, what α gives a global value of zero? What if client 2 contains 80% of the samples?

**Reasoning:** α=0.4 yields zero. Sample-count weighting with α=0.8 yields −0.4+2.4=2.

---

*The Unfold Learning Framework: Destination → Curiosity → Story → Intuition → Mathematics → Experiment → Code → Discovery.*
