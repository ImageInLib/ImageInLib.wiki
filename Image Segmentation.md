Two methods of segmentation have been considered:

* SUBSURF segmentation method
* ATLAS based segmentation method

However, only SUBSURF segmentation model has been implemented in the library.

## How to apply the SUBSURF segmentation model ##

```
#!c

void segmentImage(ImageData inputImageData, SegParameters segParameters, FilterParameters explicit_lhe_Parameters, Point3D * centers, size_t no_of_centers, unsigned char * outputPathPtr, const segmentationMethod model)
```

* inputImageData – input [ImageData](https://bitbucket.org/imageprocessors/imageinlib/wiki/ImageData%20structure) that contains the input image to be segmented
* SegParameters - the structure that contains the parameters used for segmentation
* centers - a [Point3D](https://bitbucket.org/imageprocessors/imageinlib/wiki/Point3D%20structure) pointer contains 3D centers
* size_t no_of_centers - number of centers for objects to be segmented. If only one object is needed to be segmented, then no_of_centers is just one.
* outputPathPtr - pointer path to location where the segmentation result (s) will be saved
* segmentationMethod - the segmentation model to apply
* filterParameters - a struct that stores parameters needed presmoothing

The SegParameters is defined as:

```
#!c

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
} SegParameters;
```
 
The filterParameters is defined as:

```
#!c

typedef struct
{
   	dataType timeStepSize; // size of time step
   	dataType h; // voxel length
   	dataType sigma; // size of time step used for presmoothing
   	dataType edge_detector_coefficient; // contant in Perona-Malik function
   	dataType omega_c; // relaxation parament in SOR method
   	dataType tolerance; // acceptable tolerance for the Gauss-Sediel iterations
   	dataType eps2; // regularization factor (Evans–Spruck)
   	size_t p;
   	size_t timeStepsNum; // number of time step
   	size_t maxNumberOfSolverIteration;
   	size_t maxNumberOftimeSteps;
} filterParameters;
```
 
The segmentationMethod is defined as:
typedef enum

```
#!c

typedef struct
{
    GSUBSURF_MODEL = 1,
    GSUBSURF_ATLAS_MODEL
} segmentationMethod;
```
Read more about [dataType](https://bitbucket.org/imageprocessors/imageinlib/wiki/dataType).

To call the filterImage, pass the inputs to the function segmentImage

```
#!c

#include "src/segmentation.h" // Required!
 
int main()
{
   	// Preparation of input
   	// ...
   	// Apply filter to image …
 	segmentImage(inputImageData, segParameters, explicit_lhe_Parameters,
	centers, no_of_centers, outputPathPtr, SUBSURF_MODEL);
 
   	// Store or use the results elsewhere
   	// ...
   	return EXIT_SUCCESS;
}

```

## Example of  3D sphere with six symmetric hole before application of SUBSURF segmentation model ##

![3D sphere with six symmetric hole.png](https://bitbucket.org/repo/7EGgxAR/images/44986536-3D%20sphere%20with%20six%20symmetric%20hole.png)

## Example of  3D sphere with six symmetric hole after application of SUBSURF segmentation model ##

![3D sphere with six symmetric hole after 50 subsurf seg time steps.png](https://bitbucket.org/repo/7EGgxAR/images/3012160297-3D%20sphere%20with%20six%20symmetric%20hole%20after%2050%20subsurf%20seg%20time%20steps.png)

## References ##

1. Y. G. Chen, Y. Giga, and S. Goto Uniqueness and existence of viscosity solutions of generalized mean curvature flow equations, J. Differential Geom., Volume 33, Number 3 (1991), 749-786.
2. A.Sarti, R.Malladi, J.A.Sethian, Subjective Surfaces: A Method for Completing Missing Boundaries, PNAS, Vol. 12, Num. 97, pp. 6258-6263, 2000
3. K.Mikula, N.Peyrieras, M.Remesikova, A.Sarti, 3D embryogenesis image segmentation by the generalized subjective surface method using the finite volume technique, in Finite Volumes for Complex Applications V: Problems and Perspectives (Eds. R.Eymard, J.M.Herard), ISTE and WILEY, London, 2008, pp. 585-592
4. S.Corsaro, K.Mikula, A.Sarti, F.Sgallari, Semi-implicit co-volume method in 3D image segmentation, SIAM Journal on Scientific Computing, Vol. 28, No. 6 (2006) pp. 2248-2265
5. K.Mikula, M.Remesikova, Finite volume schemes for the generalized subjective surface equation in image segmentation, Kybernetika, Vol. 45, No. 4 (2009) pp. 646-656