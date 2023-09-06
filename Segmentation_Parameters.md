The Segmentation_Parameters is defined as:

```c
typedef struct
{
   	size_t maxNoGSIteration; // Maximum number of Gauss-Seidel iterations
	dataType coef; // constant K in the Perona-Malik function G for the image
	dataType eps2; // epsilon is the regularization factor (Evans-Spruck)
	size_t numberOfTimeStep; // Number of current time step
	size_t maxNoOfTimeSteps; // Maximum number of time step
	size_t mod; // Kind of writing density
	dataType segTolerance; // Tolerance for stopping of the segmentation process
	dataType tau; // time step for the segmentation process
	dataType h; // Grid size
	dataType omega_c; // relaxation parameter in SOR implementation using Gauss-Seidel
	dataType gauss_seidelTolerance; // acceptable tolerance for Gauss-Seidel iterations
        dataType coef_conv; // convection coefficient in gsubsurf
        dataType coef_dif; // diffusion coefficient in gsubsurf
} Segmentation_Parameters;
```