# How Can a Machine Know Which Direction to Learn?

*UnfoldQL · Mathematics for Research: From Equations to Theorems · Tutorial 05*

## Your destination

Use local slope to predict a gradient-descent update and identify overshooting.

## Start with a question

Imagine walking down a valley while only sensing the slope beneath your feet. The slope tells you which way to go locally, not whether the whole mountain contains a better valley.

## Build your intuition

For F(x)=x², the slope is positive to the right of zero and negative to the left. Moving opposite the slope reduces the loss when the step is suitable.

## Explore it yourself

Start at x = 2. Try learning rates 0.25, 0.5 and 1.1. Predict the next parameter and whether the loss falls.

[Optional interactive experiment (download and open in a browser)](interactive/derivatives.html). Keep the accompanying assets folder with the experiment. You can also use the Python example below.

## Unfold the mathematics

$$
F'(x)=\lim_{h\to0}\frac{F(x+h)-F(x)}h=2x,\qquad x^+=x-\eta F'(x)
$$

Expanding (x+h)² gives 2xh+h²; dividing by h and taking the limit gives 2x. The learning rate η sets the size of the update. In multiple dimensions, the gradient collects partial derivatives.

## Connect to research

Classical and variational quantum models use gradients of objectives. Quantum gradient estimation may involve circuit evaluations rather than ordinary backpropagation through hardware.

## Try it in Python

Run the following example and vary the parameters. NumPy examples require NumPy.

```python
x, eta = 2., .3
print(x - eta*2*x)
```

## Beyond the concept

At x=2, what happens for η=0.5? What changes if η=1.1?

**Reasoning:** η=0.5 reaches x=0 exactly. η=1.1 gives x⁺=−2.4, increasing the loss from 4 to 5.76.

---

*The Unfold Learning Framework: Destination → Curiosity → Story → Intuition → Mathematics → Experiment → Code → Discovery.*
