# How Can We Prove That an Algorithm Will Eventually Learn?

*UnfoldQL · Mathematics for Research: From Equations to Theorems · Tutorial 10*

## Your destination

Derive an exact convergence condition for gradient descent on a simple quadratic.

## Start with a question

An algorithm can take tiny steps, jump directly to the solution, oscillate, or run away from it. The update rule determines which behaviour occurs.

## Build your intuition

Let F(x)=x²/2. Its gradient is x, so one gradient-descent step multiplies the parameter by 1−η. Repeating gives a geometric sequence.

## Explore it yourself

Use x₀ = 2. Compare learning rates 0.5, 1, 1.5, 2 and 2.1 over 12 iterations. Which choices converge, oscillate or diverge?

[Optional interactive experiment (download and open in a browser)](interactive/convergence.html). Keep the accompanying assets folder with the experiment. You can also use the Python example below.

## Unfold the mathematics

$$
x_{t+1}=(1-\eta)x_t,\qquad x_t=(1-\eta)^t x_0,\qquad |x_t|=|1-\eta|^t|x_0|
$$

For nonzero x₀, convergence to zero occurs exactly when |1−η|<1, i.e. 0<η<2. At η=2 the signs alternate without shrinking. For η>2 the magnitude grows.

## Connect to research

This proof demonstrates the role of an explicit model and conditions. It does not prove convergence of arbitrary deep networks or QNNs; general analyses need smoothness, boundedness and appropriate gradient-error assumptions.

## Try it in Python

Run the following example and vary the parameters. NumPy examples require NumPy.

```python
x,eta=2.,.8
for t in range(8):
    x=(1-eta)*x
    print(x)
```

## Beyond the concept

Compare η=0.8 and η=1.2. Do they have the same magnitude convergence rate?

**Reasoning:** Yes. Their contraction factors are +0.2 and −0.2; both magnitudes shrink by 0.2 per iteration, but the second alternates signs.

---

*The Unfold Learning Framework: Destination → Curiosity → Story → Intuition → Mathematics → Experiment → Code → Discovery.*
