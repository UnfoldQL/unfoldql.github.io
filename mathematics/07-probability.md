# How Can Machines Make Decisions Under Uncertainty?

*UnfoldQL · Mathematics for Research: From Equations to Theorems · Tutorial 07*

## Your destination

Use Bayes' rule to see why a positive signal need not imply a high probability of an event.

## Start with a question

A detector flags unusual activity. Even a reasonably accurate detector may produce many false alarms when the true event is very rare.

## Build your intuition

Start with P(event), the prior probability. A positive detector result is evidence. Here sensitivity is 90% and the false-positive rate is 10%; changing the prior changes how much a positive signal means.

## Explore it yourself

Keep sensitivity at 90% and the false-positive rate at 10%. Compare prior probabilities of 1%, 10% and 50%. Why does the posterior change?

[Optional interactive experiment (download and open in a browser)](interactive/probability.html). Keep the accompanying assets folder with the experiment. You can also use the Python example below.

## Unfold the mathematics

$$
P(E\mid +)=\frac{P(+\mid E)P(E)}{P(+\mid E)P(E)+P(+\mid\neg E)P(\neg E)}
$$

The denominator is the total probability of a positive signal. The numerator is the joint probability that an event occurs and is flagged. The ratio is defined when the evidence has nonzero probability.

## Connect to research

Bayesian classification and uncertainty-aware systems must account for base rates. Accuracy or sensitivity alone does not determine precision.

## Try it in Python

Run the following example and vary the parameters. NumPy examples require NumPy.

```python
p = .01
sensitivity, fpr = .9,.1
print(sensitivity*p/(sensitivity*p+fpr*(1-p)))
```

## Beyond the concept

With prior 1%, sensitivity 90% and false-positive rate 10%, is a positive signal more likely true or false?

**Reasoning:** True-positive probability among positives is about 8.3%; the majority are false positives under these assumptions.

---

*The Unfold Learning Framework: Destination → Curiosity → Story → Intuition → Mathematics → Experiment → Code → Discovery.*
