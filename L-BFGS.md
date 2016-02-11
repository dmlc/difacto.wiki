## Overview

Assume the objective *f(w) = ℓ(w) + r(w)*

## Implementation

Iterating implemented in `LBFGSLearner::RunScheduler`

```c++
PrepareData();
InitServer();
InitWorker();
for (int epoch = 0; epoch < max_num_epochs; ++epoch) {
  PushGradient();
  PrepareCalcDirection();
  CalcDirection();
  real_t alpha = 1;
  while (wolf_condition_not_satisfied) {
     PushGradient();
     LinearSearch(alpha);
     alpha *= rho;
  }
}
```

| method | Worker nodes | Server nodes |
| --- | --- | --- |
| PrepareData | 1. find the unique feature IDs and the counts of appearance <br> 2. push to severs <br> **Return:** number of examples read | - |
| InitServer | - | 1. initialize *w* <br> **Return:** *r(w)* |
| InitWorker | 1. pull *w* from servers <br> 2. calculate *∇ℓ(w)* <br> **Return:** *ℓ(w)* | - |
| PushGradient | 1. push *∇ℓ(w)* to servers | - |
| LineSearch | 1. 