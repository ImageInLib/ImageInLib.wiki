The shapeAnalysisParameters is defined as:

```
#!c

typedef struct
{
	registrationParams regParams; // struct for registration parameters
	optimizationMethod gdescentMethod; // the user can choose whether to use Standard or Stochastic gradient descent method
	size_t initEstimateShape; // the shape number in the set to use as the initial estimate of the mean shape
	size_t meanCalcSteps; // number of steps to use to calculate the mean shape
} shapeAnalysisParameters;
```