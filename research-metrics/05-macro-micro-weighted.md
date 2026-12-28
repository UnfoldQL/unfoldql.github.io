# Does Our Model Perform Well for Everyone or Only the Majority?

*UnfoldQL · Beyond the Numbers: Understanding Research Metrics · Article 05*

## Your destination

Distinguish macro, micro and support-weighted scores on an imbalanced multiclass dataset.

## Start with a question

Imagine 100 examples: 90 class A and 10 class B. A classifier predicts A for every example. Overall accuracy is high, yet class B is never recognised.

## Build your intuition

Compute F1 separately for each class, treating that class as positive against the others. Then choose how to combine the class scores. Macro counts each class equally; weighted counts each according to support; micro pools TP, FP and FN first.

## A worked example

| Class | Support | F1 |
|---|---:|---:|
| A | 90 | 180/190 = 0.9474 |
| B | 10 | 0 |
| Macro F1 | — | 0.4737 |
| Weighted F1 | — | 0.8526 |
| Micro F1 | — | 0.9000 |

## Unfold the mathematics

$$
F_{1,\mathrm{macro}}=\frac1K\sum_k F_{1,k},\quad F_{1,\mathrm{weighted}}=\frac{\sum_k n_kF_{1,k}}{\sum_k n_k}
$$

Micro F1 uses 2ΣTP/(2ΣTP+ΣFP+ΣFN). In ordinary single-label multiclass classification with all labels included, micro F1 equals accuracy. It need not equal accuracy for multilabel tasks or restricted label sets.

## Explore it yourself

Imagine redistributing support equally while keeping class F1 values fixed as an illustrative calculation. Weighted F1 then equals macro F1. In an actual dataset, changing supports may also change class scores.

## Try it in Python

```python
f=[180/190,0]; support=[90,10]
print('macro',sum(f)/len(f))
print('weighted',sum(x*n for x,n in zip(f,support))/sum(support))
```

## What should we report in a research paper?

Macro F1 is valuable when each class deserves equal attention. Weighted F1 describes performance weighted by observed class frequency. Report averaging explicitly, per-class scores, label support and zero-division conventions.

## Beyond the concept

Is weighted F1 always higher than macro F1? No. It is higher in this example because the majority class performs better.

---

*The Unfold Learning Framework: Destination → Curiosity → Story → Intuition → Mathematics → Experiment → Code → Discovery.*
