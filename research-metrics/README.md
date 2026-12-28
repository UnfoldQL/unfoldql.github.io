# Beyond the Numbers: Understanding Research Metrics

A destination-first series connecting statistical and machine-learning metrics to scientific interpretation. All numerical examples are synthetic learning examples, not published experimental findings.

A reference table researchers can revisit when writing your results sections.

## From Scientific Questions to Evaluation Metrics

Evaluation metrics should not be selected simply because they are commonly used in research papers. Each metric should address a specific scientific question and provide meaningful evidence to support the research findings.

| Scientific Question | Appropriate Evaluation Metric |
|---|---|
| How often does the model predict correctly? | Accuracy |
| Does the model recognise minority classes? | Balanced Accuracy, Macro F1, Per-class Recall |
| How many identified cases are genuine? | Precision |
| How many actual cases are detected? | Recall |
| How well are precision and recall balanced? | F1-score |
| How well does the model rank examples? | ROC-AUC, PR-AUC, Average Precision |
| How variable are repeated experiments? | Standard Deviation (SD) |
| How uncertain is the estimated mean? | Standard Error (SE), Confidence Interval (CI) |
| Is the observed improvement supported by statistical evidence? | Paired Differences, Confidence Intervals, Statistical Tests |
| Is the improvement practically worthwhile? | Effect Size, Computational and Communication Overhead |
| How far do local models move from the global model? | Explicitly Defined Client-Drift Metric |

> **UnfoldQL Philosophy:** Do not simply calculate a metric because it appears in other research papers. Understand why it exists, what it measures, what it cannot reveal, and how it contributes to answering your scientific question.
## Articles

1. [Where Exactly Is Our Model Making Mistakes?](01-confusion-matrix.md)
2. [Can a Model Be 99% Accurate and Still Be Useless?](02-accuracy-balanced-accuracy.md)
3. [Is It Worse to Miss a Problem or Raise a False Alarm?](03-precision-recall-specificity.md)
4. [Why Do We Need Another Metric When Precision and Recall Already Exist?](04-f1-score.md)
5. [Does Our Model Perform Well for Everyone or Only the Majority?](05-macro-micro-weighted.md)
6. [How Can We Evaluate a Model Without Choosing a Single Decision Threshold?](06-roc-pr-auc.md)
7. [Can Two Algorithms Have the Same Average but Different Reliability?](07-mean-standard-deviation.md)
8. [How Certain Are We About the Performance We Report?](08-standard-error-confidence-interval.md)
9. [Is Our Proposed Algorithm Really Better, or Were We Just Lucky?](09-paired-significance.md)
10. [How Should We Measure the Size of a Prediction Error?](10-regression-errors.md)
11. [Is a Better Model Worth Its Additional Cost?](11-computational-communication-overhead.md)
12. [Does Our Model Learn Reliably, or Does It Only Perform Well at the End?](12-stability-convergence-drift.md)

## How to use the series

Learn what each metric means; recreate the examples; change the numbers; and compare with your own research results. Each article includes interpretation, mathematical definitions, limitations, Python and reporting advice. Review the drafts and add relevant sources before publication.

## Optional interactive experiments

[Metrics lab](interactive/metrics-lab.html): download and open in a browser to explore the confusion matrix, F1, accuracy, balanced accuracy, SD, SE and confidence-interval arithmetic.
