# How Can We Evaluate a Model Without Choosing a Single Decision Threshold?

*UnfoldQL · Beyond the Numbers: Understanding Research Metrics · Article 06*

## Your destination

Interpret ranking metrics and distinguish ROC-AUC, PR curves and average precision.

## Start with a question

A detector produces a score, not simply an alarm. Lowering the decision threshold flags more connections; raising it generally flags fewer. A single threshold cannot describe the entire ranking behaviour.

## Build your intuition

ROC plots true-positive rate against false-positive rate. PR plots precision against recall. AUC summarises a curve; average precision (AP) weights precision by increments in recall and is not necessarily the same as trapezoidal PR-AUC.

## A worked example

| Score | Actual class |
|---:|---|
| 0.95 | positive |
| 0.80 | negative |
| 0.60 | positive |
| 0.10 | negative |

## Unfold the mathematics

$$
\mathrm{ROC\!\!-\!\!AUC}=P(s_+>s_-)+\tfrac12P(s_+=s_-),\qquad AP=\sum_j(R_j-R_{j-1})P_j
$$

Three of four positive-negative pairs are correctly ranked, giving ROC-AUC=0.75. With descending scores, precision at the two positive ranks is 1 and 2/3, so AP=(1+2/3)/2≈0.833. This example has no score ties. The horizontal no-skill PR reference is positive prevalence (random finite-sample AP can vary).

## Explore it yourself

At threshold 0.7, TP=1, FP=1, FN=1 and TN=1. At threshold 0.5, TP=2, FP=1, FN=0 and TN=1. Compare operating points with the ranking summary.

## Try it in Python

```python
pos=[.95,.60]; neg=[.80,.10]
auc=sum((p>n)+.5*(p==n) for p in pos for n in neg)/(len(pos)*len(neg))
print('ROC-AUC',auc, 'AP',(1+2/3)/2)
```

## What should we report in a research paper?

Under strong imbalance, ROC-AUC may remain high while precision is poor because negative cases are numerous. Report PR-based measures and a relevant operating point. State the exact integration convention, class averaging and positive label. Neither AUC establishes probability calibration.

## Beyond the concept

Can two models have the same ROC-AUC but different precision at a selected threshold? Yes; ranking performance does not guarantee the same operating point or score calibration.

---

*The Unfold Learning Framework: Destination → Curiosity → Story → Intuition → Mathematics → Experiment → Code → Discovery.*
