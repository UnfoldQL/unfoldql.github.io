# Why Do We Need Another Metric When Precision and Recall Already Exist?

*UnfoldQL · Beyond the Numbers: Understanding Research Metrics · Article 04*

## Your destination

Understand why F1 rewards models that simultaneously achieve precision and recall.

## Start with a question

Two detectors have precision/recall pairs of 1.0/0.2 and 0.6/0.6. Both have an arithmetic mean of 0.6. But one misses 80% of genuine attacks. Should they really receive the same summary score?

## Build your intuition

F1 is the harmonic mean. It penalises imbalance: a very small precision or recall constrains the result, even if the other is excellent.

## A worked example

| Model | Precision | Recall | Arithmetic mean | F1 |
|---|---:|---:|---:|---:|
| A | 1.00 | 0.20 | 0.60 | 0.333 |
| B | 0.60 | 0.60 | 0.60 | 0.600 |

## Unfold the mathematics

$$
F_1=\frac{2PR}{P+R}=\frac{2TP}{2TP+FP+FN}
$$

The harmonic mean follows from taking the reciprocal of the average of the reciprocal values. It lies between P and R and is closer to the smaller positive value. If TP=0 and FP+FN>0, F1 is zero; when all three counts are zero, state the undefined-score convention. True negatives do not appear in F1.

## Explore it yourself

Hold precision at 0.9 and vary recall from 0.1 to 0.9. F1 rises from 0.18 to 0.90. Try to make a high F1 while keeping recall very low.

[Optional interactive metrics lab](interactive/metrics-lab.html) — download and open in a browser to test the same ideas.

## Try it in Python

```python
for p,r in [(1,.2),(.6,.6),(.9,.1),(.9,.9)]:
    print(p,r,2*p*r/(p+r))
```

## What should we report in a research paper?

F1 is useful when precision and recall matter and true negatives need not dominate the score. It does not encode monetary or safety costs, calibration or true-negative performance. Specify positive class, averaging method and decision threshold.

## Beyond the concept

Why would a paper with high accuracy but low F1 need further analysis? The model may correctly classify a majority class while failing on minority positives; inspect class support and confusion counts.

---

*The Unfold Learning Framework: Destination → Curiosity → Story → Intuition → Mathematics → Experiment → Code → Discovery.*
