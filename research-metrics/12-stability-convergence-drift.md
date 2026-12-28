# Does Our Model Learn Reliably, or Does It Only Perform Well at the End?

*UnfoldQL · Beyond the Numbers: Understanding Research Metrics · Article 12*

## Your destination

Distinguish final performance, training trajectories, observed stability and federated client drift.

## Start with a question

Two learning algorithms both finish at loss 0.20. One decreases smoothly, and the other fluctuates considerably before reaching the same final loss. In federated learning, local models can also move far from the shared model despite similar final global scores.

## Build your intuition

Final score is an endpoint. Empirical convergence is behaviour over iterations; a convergence theorem establishes a guarantee under assumptions. Drift is a distance between specified model states, not a generic synonym for instability.

## A worked example

| Round | Loss A | Loss B |
|---|---:|---:|
| 0 | 0.80 | 0.80 |
| 1 | 0.60 | 0.30 |
| 2 | 0.40 | 0.70 |
| 3 | 0.30 | 0.20 |
| 4 | 0.20 | 0.20 |

## Unfold the mathematics

$$
D_t=\sum_{k=1}^K p_k\|\theta_{k,t}^{\mathrm{local}}-\theta_t^{\mathrm{global}}\|_2,\qquad \sum_kp_k=1,\quad p_k\ge0
$$

This is one explicitly defined example of client drift, not a universal definition. If the global scalar is 0 and two local scalars are 1 and −1 with equal weights, drift is 1 even though their weighted aggregate equals 0. Parameter distance need not equal prediction divergence. For periodic quantum parameters, define whether distances wrap around the circle.

## Explore it yourself

Plot both loss trajectories. Compare final loss, total variation Σ|L(t+1)−L(t)| and peak loss. Try local parameters +2 and −2: the aggregate is still 0 but drift doubles.

## Try it in Python

```python
a=[.8,.6,.4,.3,.2]; b=[.8,.3,.7,.2,.2]
for v in [a,b]:
    print('Final',v[-1],'total variation',sum(abs(y-x) for x,y in zip(v,v[1:])))
print('Drift',.5*abs(1)+.5*abs(-1))
```

## What should we report in a research paper?

Report drift definition, normalisation, aggregation weights, time points and whether measurements are pre- or post-aggregation. Show trajectories and across-seed variability, not only the final score. Reduced drift does not necessarily establish better accuracy, noise robustness or theoretical convergence.

## Beyond the concept

Can a method with lower mean drift have worse F1? Yes. Stability and task utility can trade off; report both and explain the mechanism.

---

*The Unfold Learning Framework: Destination → Curiosity → Story → Intuition → Mathematics → Experiment → Code → Discovery.*
