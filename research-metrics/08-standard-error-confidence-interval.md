# How Certain Are We About the Performance We Report?

*UnfoldQL · Beyond the Numbers: Understanding Research Metrics · Article 08*

## Your destination

Distinguish variation between runs from uncertainty in their estimated mean.

## Start with a question

Imagine knowing a model's average score across five trials. That average is itself an estimate: a different set of trials could produce a different mean.

## Build your intuition

SD describes dispersion of individual scores; standard error (SE) estimates the sampling variability of the mean. Under independent identically distributed runs, SE = sample SD divided by the square root of n. A Student-t interval is exact for independent normal observations and approximate otherwise.

## A worked example

| Quantity | Example: 5 runs, mean 0.80, SD 0.04 |
|---|---:|
| Standard error | 0.0179 |
| 95% t multiplier (df=4) | 2.776 |
| Margin of error | 0.0497 |
| 95% confidence interval | [0.7503, 0.8497] |

## Unfold the mathematics

$$
SE=\frac{s}{\sqrt n},\qquad CI_{95\%}=\bar x\pm t_{0.975,n-1}\frac{s}{\sqrt n}
$$

A frequentist 95% procedure has 95% long-run coverage under its assumptions. It is not a claim that 95% of runs lie in the interval, nor that this fixed parameter has a 95% posterior probability. Small samples and bounded or skewed outcomes may make the normality approximation poor.

## Explore it yourself

Compare n=5 with n=20 while holding the illustrative SD fixed. The SE halves; the t multiplier also changes. Adding independent runs can narrow uncertainty, but duplicated or correlated runs do not provide the same information.

[Optional interactive metrics lab](interactive/metrics-lab.html) — download and open in a browser to test the same ideas.

## Try it in Python

```python
from math import sqrt
mean,sd,n,t=.80,.04,5,2.776445
se=sd/sqrt(n)
print(se,(mean-t*se,mean+t*se))
```

## What should we report in a research paper?

State the confidence level, interval method, unit of replication and sample size. An interval across random seeds on a fixed dataset measures uncertainty over the defined training randomness, not automatically over new datasets or deployment populations. For bounded scores consider suitable interval methods and avoid overinterpreting tiny samples.

## Beyond the concept

Can two methods have overlapping individual confidence intervals yet a statistically meaningful paired difference? Yes. The difference depends on their within-pair covariance; directly analyse paired differences.

---

*The Unfold Learning Framework: Destination → Curiosity → Story → Intuition → Mathematics → Experiment → Code → Discovery.*
