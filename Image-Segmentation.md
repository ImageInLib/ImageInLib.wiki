Three methods of segmentation have been considered:

* SUBSURF segmentation method
* GSUBSURF segmentation method

However, only SUBSURF and GSUBSURF segmentation model has been implemented in the library.

## How to apply the SUBSURF segmentation model ##

```c
void segmentImage(Image_Data inputImageData, Segmentation_Parameters segParameters, Filter_Parameters explicit_lhe_Parameters, Point3D * centers, size_t no_of_centers, unsigned char * outputPathPtr, const SegmentationMethod model)
```

* inputImageData – input [Image_Data](https://github.com/ImageInLib/ImageInLib/wiki/Image_Data-structure) that contains the input image to be segmented
* [Segmentation_Parameters](https://github.com/ImageInLib/ImageInLib/wiki/Segmentation_Parameters) - the structure that contains the parameters used for segmentation
* centers - a [Point3D](https://github.com/ImageInLib/ImageInLib/wiki/Point3D%20structure) pointer contains 3D centers
* size_t no_of_centers - number of centers for objects to be segmented. If only one object is needed to be segmented, then no_of_centers is just one.
* outputPathPtr - pointer path to location where the segmentation result (s) will be saved
* [SegmentationMethod](https://github.com/ImageInLib/ImageInLib/wiki/SegmentationMethod) - the segmentation model to apply
* [Filter_Parameters](https://github.com/ImageInLib/ImageInLib/wiki/Filter_Parameters) - a struct that stores parameters needed for pre-smoothing

Read more about [dataType](https://github.com/ImageInLib/ImageInLib/wiki/dataType).

To call the filterImage, pass the inputs to the function segmentImage

```c
#include "segmentation.h" // Required!
 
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

![](https://github.com/ImageInLib/ImageInLib/blob/master/ImageInLib/ImageInLib/data/3D%20sphere%20with%20six%20symmetric%20hole.png)

## Example of  3D sphere with six symmetric hole after application of SUBSURF segmentation model ##

![](https://github.com/ImageInLib/ImageInLib/blob/master/ImageInLib/ImageInLib/data/3D%20sphere%20with%20six%20symmetric%20hole%20after%2050%20subsurf%20seg%20time%20steps.png)

## References ##

1. Y. G. Chen, Y. Giga, and S. Goto Uniqueness and existence of viscosity solutions of generalized mean curvature flow equations, J. Differential Geom., Volume 33, Number 3 (1991), 749-786.
2. A.Sarti, R.Malladi, J.A.Sethian, Subjective Surfaces: A Method for Completing Missing Boundaries, PNAS, Vol. 12, Num. 97, pp. 6258-6263, 2000
3. K.Mikula, N.Peyrieras, M.Remesikova, A.Sarti, 3D embryogenesis image segmentation by the generalized subjective surface method using the finite volume technique, in Finite Volumes for Complex Applications V: Problems and Perspectives (Eds. R.Eymard, J.M.Herard), ISTE and WILEY, London, 2008, pp. 585-592
4. S.Corsaro, K.Mikula, A.Sarti, F.Sgallari, Semi-implicit co-volume method in 3D image segmentation, SIAM Journal on Scientific Computing, Vol. 28, No. 6 (2006) pp. 2248-2265
5. K.Mikula, M.Remesikova, Finite volume schemes for the generalized subjective surface equation in image segmentation, Kybernetika, Vol. 45, No. 4 (2009) pp. 646-656