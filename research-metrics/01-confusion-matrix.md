# Where Exactly Is Our Model Making Mistakes?

*UnfoldQL · Beyond the Numbers: Understanding Research Metrics · Article 01*

## Your destination

Read a confusion matrix as four distinct types of decisions rather than a collection of counts.

## Start with a question

Imagine an intrusion detector examining 100 connections. Ten are attacks. It detects eight of them, misses two, and incorrectly flags four normal connections. Before asking how good the detector is, we need to know what kinds of mistakes it makes.

## Build your intuition

Every prediction is compared with its actual label. A true positive (TP) correctly detects an attack; a false negative (FN) misses one. A true negative (TN) correctly identifies normal traffic; a false positive (FP) raises an unnecessary alarm.

## A worked example

| Actual / predicted | Normal | Attack |
|---|---:|---:|
| Normal | 86 (TN) | 4 (FP) |
| Attack | 2 (FN) | 8 (TP) |

## Unfold the mathematics

$$
N=TP+TN+FP+FN=100
$$

Rows represent actual labels and columns predicted labels in this convention. The sum of each row gives class support. For multiclass tasks, diagonal entries are correct decisions; off-diagonal entries identify which classes are confused.

## Explore it yourself

Calculate how many attacks were missed and how many alarms were unnecessary. If four more normal connections were flagged, which entry changes? FP increases to 8 and TN falls to 82.

[Optional interactive metrics lab](interactive/metrics-lab.html) — download and open in a browser to test the same ideas.

## Try it in Python

```python
tp,fp,fn,tn=8,4,2,86
print('Missed attacks:',fn, 'False alarms:',fp)
print('Total:',tp+fp+fn+tn)
```

## What should we report in a research paper?

The confusion matrix reveals error types, but does not tell you their relative cost. Report the label order, class supports and whether entries are counts or normalised proportions.

## Beyond the concept

Can a model with only one erroneous prediction still be unacceptable? Yes, if that error has a substantial task-specific consequence; the number alone is not enough.

---

*The Unfold Learning Framework: Destination → Curiosity → Story → Intuition → Mathematics → Experiment → Code → Discovery.*
