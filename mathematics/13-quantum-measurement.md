# How Do We Extract Information From a Quantum State?

*UnfoldQL · Mathematics for Research: From Equations to Theorems · Tutorial 13*

## Your destination

Predict measurement probabilities and investigate finite-shot statistical fluctuations.

## Start with a question

Imagine repeating a quantum experiment many times from the same prepared state. Each measurement produces one classical bit, but the distribution of bits reveals information about the state.

## Build your intuition

Starting from |0⟩, an Rᵧ rotation by θ produces cos(θ/2)|0⟩+sin(θ/2)|1⟩. In the computational basis, the squared amplitudes give outcome probabilities.

## Explore it yourself

Set θ = 90° and compare 100 and 400 shots. Resample several times. Why might the estimated fraction move even though the theoretical probability is unchanged?

[Optional interactive experiment (download and open in a browser)](interactive/quantum-measurement.html). Keep the accompanying assets folder with the experiment. You can also use the Python example below.

## Unfold the mathematics

$$
|\psi\rangle=\cos(\theta/2)|0\rangle+\sin(\theta/2)|1\rangle,\qquad P(1)=\sin^2(\theta/2)
$$

$$
\operatorname{SE}(\hat p)=\sqrt{\frac{p(1-p)}N}
$$

The Born rule gives P(0)+P(1)=1. For N independent identically prepared shots, the sample fraction p̂ estimates P(1). The stated standard error is the theoretical standard deviation of that fraction.

## Connect to research

Quantum machine learning estimates observable expectations using repeated circuit executions. For Pauli Z, E[Z]=P(0)−P(1). A single computational-basis measurement cannot recover an arbitrary quantum state.

## Try it in Python

Run the following example and vary the parameters. NumPy examples require NumPy.

```python
import numpy as np
rng=np.random.default_rng(7)
theta=np.pi/3; p=np.sin(theta/2)**2
print(rng.binomial(1000,p)/1000)
```

## Beyond the concept

What happens at θ=90°? How much does the theoretical standard error shrink if you quadruple the shot count?

**Reasoning:** P(0)=P(1)=0.5. The standard error halves when N is quadrupled.

---

*The Unfold Learning Framework: Destination → Curiosity → Story → Intuition → Mathematics → Experiment → Code → Discovery.*
