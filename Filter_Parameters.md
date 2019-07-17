The Filter_Parameters is defined as:

```c
typedef struct
{
   	dataType timeStepSize; //size of time step
   	dataType h; //the voxel length
   	dataType sigma; //size of time step used for presmoothing
   	dataType edge_detector_coefficient; //contant in Perona-Malik function
   	dataType omega_c; //relaxation parament in SOR method
   	dataType tolerance; //acceptable tolerance for the Gauss-Sediel iterations
   	dataType eps2; //regularization factor (Evans–Spruck)
   	size_t p;
   	size_t timeStepsNum; //number of time step
   	size_t maxNumberOfSolverIteration;
   	size_t maxNumberOftimeSteps;
} Filter_Parameters;
```