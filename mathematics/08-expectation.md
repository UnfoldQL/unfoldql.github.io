# How Can We Reason About Outcomes Before They Happen?

*UnfoldQL · Mathematics for Research: From Equations to Theorems · Tutorial 08*

## Your destination

Calculate the expected value of a random outcome and distinguish it from one observed result.

## Start with a question

Suppose a game pays +r on success and −1 on failure. Before playing, you do not know the outcome. You can calculate its probability-weighted average.

## Build your intuition

Expectation weights each possible value by its probability. It may be a number that never occurs in one trial.

## Explore it yourself

Set r = 3. Compare success probabilities 0.1, 0.25 and 0.8. Predict when the mean changes sign.

[Optional interactive experiment (download and open in a browser)](interactive/expectation.html). Keep the accompanying assets folder with the experiment. You can also use the Python example below.

## Unfold the mathematics

$$
\mathbb E[X]=\sum_x xP(X=x)=pr-(1-p),\qquad \operatorname{Var}(X)=p(1-p)(r+1)^2
$$

The weights sum to one. For this two-outcome experiment, variance measures the expected squared deviation around the mean. Independent repeated trials with a finite mean obey the law of large numbers.

## Connect to research

Expected loss is a population objective; finite datasets estimate it. Stochastic gradients may estimate the full gradient under appropriate sampling assumptions. Quantum observables also have Born-rule expectations.

## Try it in Python

Run the following example and vary the parameters. NumPy examples require NumPy.

```python
p,r = .4, 3
mean=p*r-(1-p)
variance=p*(1-p)*(r+1)**2
print(mean,variance)
```

## Beyond the concept

With reward 3 and loss 1, which success probability gives expected value zero?

**Reasoning:** 3p−(1−p)=0 gives p=0.25. This does not guarantee a zero outcome in a single trial.

---

*The Unfold Learning Framework: Destination → Curiosity → Story → Intuition → Mathematics → Experiment → Code → Discovery.*
