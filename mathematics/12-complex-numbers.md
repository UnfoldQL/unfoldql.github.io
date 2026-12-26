# Why Are Real Numbers Not Enough to Describe Quantum Computing?

*UnfoldQL · Mathematics for Research: From Equations to Theorems · Tutorial 12*

## Your destination

Interpret a complex number as magnitude and phase, and see why phase can affect interference.

## Start with a question

Two waves can have the same strength but arrive at different phases. Depending on their relative phase, they can reinforce or cancel each other.

## Build your intuition

A complex number z=a+ib has real and imaginary coordinates. Its polar representation uses magnitude r and phase φ. A rotation changes phase while leaving magnitude unchanged.

## Explore it yourself

Set r = 1 and vary phase from 0° to 90° to 180°. Predict the squared magnitude of the sum 1+z.

[Optional interactive experiment (download and open in a browser)](interactive/complex-numbers.html). Keep the accompanying assets folder with the experiment. You can also use the Python example below.

## Unfold the mathematics

$$
i^2=-1,\qquad z=r(\cos\phi+i\sin\phi)=re^{i\phi},\qquad |z|^2=a^2+b^2
$$

Multiplying by eⁱᵠ rotates a complex number. The experiment adds z to a fixed amplitude 1; |1+z|² depends on relative phase. These are illustrative amplitudes, not normalised quantum-state probabilities.

## Connect to research

Quantum amplitudes are complex. Relative phase affects interference; a global phase multiplying an entire state does not change measurement probabilities. Complex inner products conjugate the first vector.

## Try it in Python

Run the following example and vary the parameters. NumPy examples require NumPy.

```python
import cmath
r,phi=1.,cmath.pi
z=r*cmath.exp(1j*phi)
print(z,abs(1+z)**2)
```

## Beyond the concept

Set magnitude to 1. Which phase gives complete cancellation with the fixed amplitude 1?

**Reasoning:** 180°, because e^{iπ}=−1 and 1+(−1)=0.

---

*The Unfold Learning Framework: Destination → Curiosity → Story → Intuition → Mathematics → Experiment → Code → Discovery.*
