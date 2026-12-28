# Is Our Proposed Algorithm Really Better, or Were We Just Lucky?

*UnfoldQL · Beyond the Numbers: Understanding Research Metrics · Article 09*

## Your destination

Evaluate a paired performance difference using the same experimental conditions and avoid overstating small gains.

## Start with a question

Suppose we compare a proposed method against a baseline over five independent paired seeds. Common data partitions and controlled randomness help reduce irrelevant variability between the two methods.

## Build your intuition

Subtract the baseline score from the proposed score within each matched seed. The differences directly represent the improvement of interest. A paired t-test tests a zero population mean difference under independent, approximately normal differences; its t confidence interval indicates uncertainty.

## A worked example

| Seed | Baseline | Proposed | Difference |
|---|---:|---:|---:|
| 1 | 0.79 | 0.80 | +0.01 |
| 2 | 0.80 | 0.81 | +0.01 |
| 3 | 0.81 | 0.80 | −0.01 |
| 4 | 0.78 | 0.81 | +0.03 |
| 5 | 0.82 | 0.83 | +0.01 |

## Unfold the mathematics

$$
d_i=x_i-y_i,\qquad t=\frac{\bar d}{s_d/\sqrt n},\qquad CI_{95\%}=\bar d\pm t_{0.975,n-1}\frac{s_d}{\sqrt n}
$$

The illustrative mean difference is +0.010 (one percentage point on a 0–1 F1 scale), SD of differences≈0.01414, SE≈0.00632 and 95% t CI≈[−0.0076, 0.0276]. The interval includes zero, so this small study does not establish a positive mean difference at the corresponding two-sided 5% level. It also does not establish equivalence. A p-value is not the probability that the null hypothesis is true.

## Explore it yourself

Replace the negative difference with +0.02 and recalculate. Ask whether the resulting effect would be practically important even if statistically distinguishable from zero.

## Try it in Python

```python
from statistics import mean,stdev
from math import sqrt
d=[.01,.01,-.01,.03,.01]
m=mean(d); se=stdev(d)/sqrt(len(d))
print('mean',m,'t',m/se,'95% CI',(m-2.776445*se,m+2.776445*se))
```

## What should we report in a research paper?

Use paired analyses when experimental pairs really are matched and independent across pairs. Pre-specify metrics and comparisons, account for multiplicity, show effect sizes and uncertainty, and justify the test. With five or six seeds, inference is limited; exact paired randomisation/sign-flip or rank procedures can be useful under their own assumptions, but may have coarse p-values. Avoid treating clients, batches or epochs as independent runs.

## Beyond the concept

What is the difference between statistical and practical significance? Statistical inference concerns evidence and uncertainty; practical significance concerns whether the size of improvement is meaningful in the application.

---

*The Unfold Learning Framework: Destination → Curiosity → Story → Intuition → Mathematics → Experiment → Code → Discovery.*
