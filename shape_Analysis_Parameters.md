The shape_Analysis_Parameters is defined as:

```c
typedef struct
{
	Registration_Params regParams; // struct for registration parameters
	Optimization_Method gdescentMethod; // the user can choose whether to use Standard or Stochastic gradient descent method
	size_t initEstimateShape; // the shape number in the set to use as the initial estimate of the mean shape
	size_t meanCalcSteps; // number of steps to use to calculate the mean shape
} shape_Analysis_Parameters;
```

Read more about the following

* [Registration_Params](https://github.com/ImageInLib/ImageInLib/wiki/Registration_Params) – registration parameters
* [Optimization_Method](https://github.com/ImageInLib/ImageInLib/wiki/Optimization_Method) - the user can choose whether to use Standard or Stochastic gradient descent method as the optimization.