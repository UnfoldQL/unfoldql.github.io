# How Can We Turn a Research Idea Into a Mathematical Guarantee?

*UnfoldQL · Mathematics for Research: From Equations to Theorems · Tutorial 14*

## Your destination

Construct a precise claim, state assumptions and prove an aggregate-error guarantee.

## Start with a question

Two devices contribute imperfect gradient estimates. You want to guarantee that the combined error never exceeds a budget, even if the directions are unknown.

## Build your intuition

Suppose the true gradient is g and estimates are g+e₁ and g+e₂. The aggregate is ĝ=(1−α)(g+e₁)+α(g+e₂). If the component norms are bounded by ε₁ and ε₂, the weighted error is bounded by a weighted sum.

## Explore it yourself

Fix α = 0.5, then vary the angle between the two errors from 0° to 180°. Compare the actual norm against the bound. What is guaranteed regardless of the error direction?

[Optional interactive experiment (download and open in a browser)](interactive/mathematical-proofs.html). Keep the accompanying assets folder with the experiment. You can also use the Python example below.

## Unfold the mathematics

$$
\|\hat{\mathbf g}-\mathbf g\|_2\leq (1-\alpha)\varepsilon_1+\alpha\varepsilon_2,\quad 0\leq\alpha\leq1,\quad\|\mathbf e_i\|_2\leq\varepsilon_i
$$

Proof: expand ĝ−g=(1−α)e₁+αe₂, apply the triangle inequality, then absolute homogeneity and the assumed bounds. This completes a deterministic guarantee. No independence or unbiasedness is required. The experiment uses ‖e₁‖=1, ‖e₂‖=0.6, and varies direction and weight.

## Connect to research

To develop a research theorem, identify a novel mechanism, justify assumptions, derive a relevant guarantee, and compare with prior results. This illustrative bound is standard, not a claim of novelty.

## Try it in Python

Run the following example and vary the parameters. NumPy examples require NumPy.

```python
import numpy as np
a=.4
e1=np.array([1.,0.]); e2=np.array([0.,.6])
actual=np.linalg.norm((1-a)*e1+a*e2)
bound=(1-a)+.6*a
assert actual<=bound+1e-12
```

## Beyond the concept

Extend the statement to K clients with nonnegative weights pᵢ summing to one. Which assumption would fail if some weights were negative?

**Reasoning:** The same argument gives ‖Σᵢpᵢeᵢ‖≤Σᵢpᵢεᵢ. For negative weights, homogeneity requires |pᵢ|, and the stated bound may fail.

---

*The Unfold Learning Framework: Destination → Curiosity → Story → Intuition → Mathematics → Experiment → Code → Discovery.*
