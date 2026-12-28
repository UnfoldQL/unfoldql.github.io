# Can a Model Be 99% Accurate and Still Be Useless?

*UnfoldQL · Beyond the Numbers: Understanding Research Metrics · Article 02*

## Your destination

Explain why overall accuracy can conceal failure on an underrepresented class.

## Start with a question

Suppose 990 of 1,000 network connections are normal. An algorithm labels everything normal. It gets 990 right, yet detects none of the 10 attacks.

## Build your intuition

Accuracy answers: what fraction of all decisions were correct? Balanced accuracy gives each true class equal importance by averaging class recall.

## A worked example

| Class | Correct / support | Recall |
|---|---:|---:|
| Normal | 990 / 990 | 1.00 |
| Attack | 0 / 10 | 0.00 |
| Overall | 990 / 1000 | accuracy = 0.99 |

## Unfold the mathematics

$$
\mathrm{Accuracy}=\frac{TP+TN}{N},\qquad \mathrm{BA}=\frac{1}{K}\sum_{k=1}^{K}\mathrm{Recall}_k
$$

Binary balanced accuracy is the average of sensitivity and specificity: (1+0)/2 = 0.50. For three or more classes it is the unweighted average of per-class recalls. For absent classes, state the evaluation convention; their recall cannot be estimated from the test data.

## Explore it yourself

Change the number of attacks to 100 while retaining the always-normal classifier. Accuracy becomes 90%; balanced accuracy remains 50%.

[Optional interactive metrics lab](interactive/metrics-lab.html) — download and open in a browser to test the same ideas.

## Try it in Python

```python
tp,tn,fp,fn=0,990,0,10
print((tp+tn)/(tp+tn+fp+fn))
print((tp/(tp+fn)+tn/(tn+fp))/2)
```

## What should we report in a research paper?

Use accuracy when the overall error rate reflects the question of interest. Use balanced accuracy when class-wise detection matters equally despite unequal support. Neither alone describes precision or application-specific costs.

## Beyond the concept

Which result is more relevant if all attack types must be detected? Balanced accuracy alongside per-class recall and confusion matrices.

---

*The Unfold Learning Framework: Destination → Curiosity → Story → Intuition → Mathematics → Experiment → Code → Discovery.*
