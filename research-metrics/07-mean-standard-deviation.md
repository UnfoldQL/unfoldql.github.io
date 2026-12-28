# Can Two Algorithms Have the Same Average but Different Reliability?

*UnfoldQL · Beyond the Numbers: Understanding Research Metrics · Article 07*

## Your destination

Interpret mean ± sample standard deviation across repeated experimental runs.

## Start with a question

Two classifiers are trained under five independent runs. Both average 0.80 F1. One is always close to 0.80; the other changes dramatically. The mean alone cannot tell us which is more consistent.

## Build your intuition

The mean summarises the centre. Sample standard deviation (SD) quantifies dispersion around the mean. Squaring deviations prevents opposite signs cancelling; division by n−1 estimates variance under independent identically distributed sampling, and the square root restores the original units.

## A worked example

| Run | A | B |
|---|---:|---:|
| 1 | 0.79 | 0.60 |
| 2 | 0.81 | 0.70 |
| 3 | 0.80 | 0.80 |
| 4 | 0.82 | 0.90 |
| 5 | 0.78 | 1.00 |
| Mean ± sample SD | 0.800 ± 0.016 | 0.800 ± 0.158 |

## Unfold the mathematics

$$
\bar x=\frac1n\sum_{i=1}^n x_i,\qquad s=\sqrt{\frac{\sum_i(x_i-\bar x)^2}{n-1}}
$$

The values are illustrative F1 scores, not measured research outcomes. A's squared deviations sum to 0.001; B's sum to 0.10. Dividing by four and taking square roots yields the reported SDs. A smaller SD indicates less observed run-to-run dispersion; it is not proof of mathematical convergence or robustness to every perturbation.

## Explore it yourself

Keep the mean fixed at 0.80 but double each deviation from the mean. The SD doubles. Try changing the number of runs while preserving the same example scores.

[Optional interactive metrics lab](interactive/metrics-lab.html) — download and open in a browser to test the same ideas.

## Try it in Python

```python
from statistics import mean,stdev
for v in [[.79,.81,.80,.82,.78],[.60,.70,.80,.90,1.0]]:
    print(f'{mean(v):.3f} ± {stdev(v):.3f}')
```

## What should we report in a research paper?

Report the number and definition of independent runs, randomisation, sample SD convention and per-run values. Do not interpret mean ± SD as a confidence interval. Do not compute an SD over epochs and present it as independent-run variability.

## Beyond the concept

Can a small SD coexist with bad performance? Yes; a consistently poor model can be stable. Performance and observed variability answer different questions.

---

*The Unfold Learning Framework: Destination → Curiosity → Story → Intuition → Mathematics → Experiment → Code → Discovery.*
