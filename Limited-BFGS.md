## Overview

Assume the objective *f(w) = ℓ(w) + r(w)*

## Implementation

Iterating implemented in `LBFGSLearner::RunScheduler`

```c++
PrepareData();
InitServer();
InitWorker();
for (int k = 0; k < max_num_epochs; ++k) {
  PushGradient(k);
  PrepareCalcDirection(k);
  CalcDirection(k);
  α = 1;
  while (wolfe_condition_not_satisfied) {
     PushGradient(k);
     LineSearch(k, α);
     α *= ρ;
  }
}
```

The wolfe condition 

1. *f(w<sub>k</sub>+αp<sub>k</sub>) <= f(w<sub>k</sub>)+c<sub>1</sub>αp<sub>k</sub><sup>T</sup>∂f(w<sub>k</sub>)*
2. *p<sub>k</sub><sup>T</sup>∂f(w<sub>k</sub>+αp<sub>k</sub>) >= c<sub>2</sub>p<sub>k</sub><sup>T</sup>∂f(w<sub>k</sub>)*

| method | Worker nodes | Server nodes |
| --- | --- | --- |
| PrepareData | 1. find the unique feature IDs <br> 2. count the feature appearance <br> 3. push all to severs <br> **Return:** number of examples read | - |
| InitServer | - | 1. initialize *w<sub>0</sub>* <br> **Return:** *r(w<sub>0</sub>)* |
| InitWorker | 1. pull *w<sub>0</sub>* from servers <br> 2. calculate *∂ℓ(w<sub>0</sub>)* <br> **Return:** *ℓ(w<sub>0</sub>)* | - |
| PushGradient(k) | 1. push *∂ℓ(w<sub>k</sub>)* to servers | - |
| PrepareCalcDirection(k) | - | 1. *∂f(w<sub>k</sub>)=∂ℓ(w<sub>k</sub>)+∂r(w<sub>k</sub>)* <br> 2. add *∂f(w<sub>k</sub>) - ∂f(w<sub>k-1</sub>)* to *s* <br> 3. add *w<sub>k</sub> - w<sub>k-1</sub>* to *y* <br> **Return:** *B = [s,y,∂f]<sup>T</sup>[s,y,∂f]* |  
| CalcDirection(k, B) | - | 1. calculate *p<sub>k</sub>* by the two-loop <br> **Return** *p<sub>k</sub><sup>T</sup>∂ℓ(w<sub>k</sub>)* |
| LineSearch(k,α) | 1. pull *p<sub>k</sub>* from server if hasn't yet <br> 2. *w<sub>k+1</sub> = w<sub>k</sub>+αp<sub>k</sub>* <br> 3. calculate *∂ℓ(w<sub>k+1</sub>)* <br> **Return:** [*ℓ(w<sub>k+1</sub>), ∂ℓ(w<sub>k+1</sub>)<sup>T</sup>p<sub>k</sub>*] | 1. *w<sub>k+1</sub> = w<sub>k</sub>+αp<sub>k</sub>* <br>  **Return:** [*r(w<sub>k+1</sub>)*, *∂r(w<sub>k+1</sub>)<sup>T</sup>p<sub>k</sub>*] |

the actual implementation may be slightly different in order to save the computation and memory. 