## Overview

Assume the objective 

f(w) = ℒ (w) + r(w)

```mathjax
a + b \sum
```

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
     LinearSearch(alpha);
     alpha *= rho;
  }
}
```

| method | Worker nodes | Server nodes |
| --- | --- | --- |
| PrepareData | 1. find the unique feature IDs and the counts of appearance <br> 2. push to severs <br> **Return:** number of examples read | - |
| InitServer | 