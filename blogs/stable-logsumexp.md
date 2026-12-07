---
title: "Computing log-sum-exp without overflow"
date: 2026-12-07
description: "A two-line trick that keeps softmax and log-likelihoods finite."
---

The log-sum-exp function shows up everywhere softmax does:

$$
\operatorname{LSE}(x) = \log \sum_{i=1}^{n} e^{x_i}
$$

Evaluated naively, $$e^{x_i}$$ overflows to `inf` once $$x_i \gtrsim 710$$ in float64.

## The fix

Subtract the maximum before exponentiating. Since $$\log \sum_i e^{x_i} = m + \log \sum_i e^{x_i - m}$$ for any $$m$$,
choosing $$m = \max_i x_i$$ makes every exponent at most zero.

```python
import numpy as np

def logsumexp(x):
    m = np.max(x)  # shift so the largest term is e^0 = 1
    return m + np.log(np.sum(np.exp(x - m)))
```

## Takeaways

- The shift changes nothing mathematically, only numerically.
- The same shift is why `softmax(x)` and `softmax(x - max(x))` agree.
