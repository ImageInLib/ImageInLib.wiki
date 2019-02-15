Filtration has been classified into linear and nonlinear:

* linear filters
    * explicit linear heat equation
    * implicit linear heat equation
* nonlinear filters
    * explicit regularized Perona-Malik equation
    * implicit regularized Perona-Malik equation
    * Mean curvature equation
    * Geodesic mean curvature equation

The aforementioned filter have been implemented in the library.

## How to apply these filters ##


```
#!c

void filterImage(ImageData inputImageData, FilterParameters filterParameters, const size_t maxNumberOfSolverIteration,
	dataType  coef, dataType  eps2, size_t numberOfTimeStep, const filterMethod method)
```


* inputImageData – the input [ImageData](https://bitbucket.org/imageprocessors/imageinlib/wiki/ImageData%20structure) that contains the input image to be filtered
* filterMethod - the structure that contains the various types of filters implemented in the library
* FilterParameters – a struct that stores parameters needed for filteration:


```
#!c

typedef enum
{
        	LINEAR_HEATEQUATION_EXPLICIT = 1,
        	LINEAR_HEATEQUATION_IMPLICIT,
        	NONLINEAR_HEATEQUATION_EXPLICIT,
        	NONLINEAR_HEATEQUATION_IMPLICIT,
        	MEAN_CURVATURE_FILTER,
        	GEODESIC_MEAN_CURVATURE_FILTER
} filterMethod;

```

The filterParameters is defined as:


```
#!c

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
} filterParameters;
```




Read more about [dataType](https://bitbucket.org/imageprocessors/imageinlib/wiki/dataType).
 
To call the filterImage, pass the inputs to the function as shown below:

```
#!c

#include "filtering.h" // Required!
 
int main()
{
   	// Preparation of input
   	// ...
   	// Apply filter to image …
 	filterImage(inputImageData,filterParameters, maxNumberOfSolverIteration,    edge_detector_coefficient, eps2, numberOfTimeStep, NONLINEAR_HEATEQUATION_IMPLICIT);
 
   	// Store or use the results elsewhere
   	// ...
   	return EXIT_SUCCESS;
}
```

## Example of salt and pepper noise removal using regularized Perona-Malik filter ##

2D slice of sphere with salt and pepper noise

![2D slice of sphere with salt and pepper noise.png](https://bitbucket.org/repo/7EGgxAR/images/1238098861-2D%20slice%20of%20sphere%20with%20salt%20and%20pepper%20noise.png)

2D slice of sphere after filteration using regularized Perona-Malik filter

![2D slice of sphere after filteration.png](https://bitbucket.org/repo/7EGgxAR/images/2274991538-2D%20slice%20of%20sphere%20after%20filteration.png)

## References ##

1. J. Weickert,  Anisotropic Diffusion in Image Processing, B. G. Teubner (Stuttgart), 1998.
2. Perona p. and Malik J., Scale space and edge detection using anisotropic diffusion, Proc. IEEE Comp. Soc. Workshop on Computer Vision (Miami Beach, Nov. 30 – Dec. 2, 1987), IEEE Computer Society Press, Washington, 16–22, 1987
3. Y. G. Chen, Y. Giga, and S. Goto Uniqueness and existence of viscosity solutions of generalized mean curvature flow equations, J. Differential Geom., Volume 33, Number 3 (1991), 749-786.