# Is It Worse to Miss a Problem or Raise a False Alarm?

*UnfoldQL · Beyond the Numbers: Understanding Research Metrics · Article 03*

## Your destination

Distinguish the three denominators behind precision, recall and specificity.

## Start with a question

An intrusion detector raises 12 alarms. Eight are genuine attacks and four are false alarms. Two additional attacks remain undetected.

## Build your intuition

Precision asks: of the flagged cases, how many are genuine? Recall asks: of all genuine attacks, how many are detected? Specificity asks: of all normal cases, how many are correctly ignored?

## A worked example

| Metric | Example | Value |
|---|---|---:|
| Precision | 8/12 | 0.667 |
| Recall | 8/10 | 0.800 |
| Specificity | 86/90 | 0.956 |
| False-positive rate | 4/90 | 0.044 |

## Unfold the mathematics

$$
P=\frac{TP}{TP+FP},\quad R=\frac{TP}{TP+FN},\quad S=\frac{TN}{TN+FP},\quad FPR=1-S
$$

These ratios condition on different sets. In particular, false-positive rate is not 1 − precision. The latter is the false discovery proportion among predicted positives. Undefined denominators require an explicitly documented convention.

## Explore it yourself

Imagine a stricter threshold produces TP=6 and FP=1. Precision becomes 6/7≈0.857; recall becomes 6/10=0.60. The detector flags fewer attacks but produces fewer false alarms.

[Optional interactive metrics lab](interactive/metrics-lab.html) — download and open in a browser to test the same ideas.

## Try it in Python

```python
tp,fp,fn,tn=8,4,2,86
print('P,R,S,FPR:',tp/(tp+fp),tp/(tp+fn),tn/(tn+fp),fp/(fp+tn))
```

## What should we report in a research paper?

Choose the operating threshold using validation data and the costs of different errors. Report both precision and recall instead of declaring one model universally better from one metric.

## Beyond the concept

Should precision always be maximised? No. A detector can achieve perfect precision by flagging only a few easy cases and missing almost all others.

---

*The Unfold Learning Framework: Destination → Curiosity → Story → Intuition → Mathematics → Experiment → Code → Discovery.*
