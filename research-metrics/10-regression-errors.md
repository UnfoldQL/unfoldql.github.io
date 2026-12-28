# How Should We Measure the Size of a Prediction Error?

*UnfoldQL · Beyond the Numbers: Understanding Research Metrics · Article 10*

## Your destination

Understand why MAE, MSE, RMSE and R² can tell different stories about the same predictions.

## Start with a question

Suppose four predictions have errors of 1, 1, 1 and 5 units. Most are close, but one is substantially wrong. A metric that squares errors makes the largest one matter more.

## Build your intuition

MAE averages absolute error. MSE averages squared error, which upweights large deviations. RMSE takes the square root of MSE to restore the original units. R² compares squared residual error to the constant-mean prediction reference.

## A worked example

| Quantity | Value for absolute errors 1,1,1,5 |
|---|---:|
| MAE | 2 |
| MSE | 7 |
| RMSE | √7 ≈ 2.646 |

## Unfold the mathematics

$$
MAE=\frac1n\sum_i|y_i-\hat y_i|,\quad MSE=\frac1n\sum_i(y_i-\hat y_i)^2,\quad RMSE=\sqrt{MSE}
$$

For R², $R^2=1-\sum_i(y_i-\hat y_i)^2/\sum_i(y_i-\bar y)^2$ when the denominator is nonzero. It can be negative on held-out data if predictions are worse by squared error than the held-out mean reference. A constant target makes the formula undefined.

## Explore it yourself

Change the last error from 5 to 10. MAE becomes 3.25; MSE becomes 25.75; RMSE≈5.074. Large errors grow disproportionately in squared-error metrics.

## Try it in Python

```python
from math import sqrt
e=[1,1,1,5]
mae=sum(map(abs,e))/len(e); mse=sum(x*x for x in e)/len(e)
print(mae,mse,sqrt(mse))
```

## What should we report in a research paper?

Specify units, target transformations, aggregation and evaluation split. A model's training loss need not coincide with its reported evaluation metric. Use MAE for interpretable average absolute errors and RMSE when larger errors deserve greater emphasis.

## Beyond the concept

Does R²=0.8 mean 80% of individual predictions are correct? No; it is a relative squared-error measure against a stated reference.

---

*The Unfold Learning Framework: Destination → Curiosity → Story → Intuition → Mathematics → Experiment → Code → Discovery.*
