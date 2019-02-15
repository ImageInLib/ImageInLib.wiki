The computed distance function can be classified based on:

1. **distance definition** – the distance function found as a solution of the eikonal equation or Euclidean distance
2. **pixel visit order strategy** – multi-visit, wavefront or sweeping

We have the following implementations of distance functions:

* Brute force, BF
* Time-Relaxed Rouy-Tourin scheme, TRRT
* Fast Sweeping method, FSM
* Fast Marching method, FMM

An overview of the distance function methods according to their classification

| | Multi-visit | Wavefront | Sweeping
| -- | ------------- | --------- | --------
| __Eikonal Equation__ | TRRT | FMM | FSM
| __Euclidian distance__ | BF |  |

## How to compute distance ##


```
#!c

void computeDistanceMap(void **outputDistanceData, void **inputImageData, const size_t imageLength, const size_t imageWidth, const size_t imageHeight, distanceMapParams distParams, distanceMapMethod method)
```


* outputDistanceData – an initially empty 3D container that will contain the calculated distance function output (defined as [dataType](https://bitbucket.org/imageprocessors/imageinlib/wiki/dataType) **)
* inputImageData – an 3D input which we calculate the distance function for. Must be a valid image data (defined as [dataType](https://bitbucket.org/imageprocessors/imageinlib/wiki/dataType) **)
* Image data dimension (3D) which comprises the following: height, length and width
* distParams - [distanceMapParams](https://bitbucket.org/imageprocessors/imageinlib/wiki/distanceMapParams%20structure) containing the parameters needed for distance map calculation
* distanceMapMethod – the distance function method to use to compute the distance functions


And the distanceMapMethod is a enum defined as:


```
#!c

typedef enum
{
   	FAST_SWEEP = 1,
   	FAST_MARCH,
   	ROUY_TOURIN,
   	BRUTE_FORCE
} distanceMapMethod;
```

To use any of the defined distance function method, pass the selected names as an input to compute distance function as shown below.


```
#!c

#include "distanceMaps.h" // Required!

int main()
{
	// Preparation of input
	.....
	// Calls function to calculate distance function
	computeDistanceMap(outputDistanceData, inputImageData, length, width, height, ROUY_TOURIN);
	// store Results or use them in another function
	.....

	return 0;
}
```

The calculated distance functions are saved in 
```
#!c
outputDistanceData 
```
and can be stored as a .vtk file (read more in [File Management](https://bitbucket.org/imageprocessors/imageinlib/wiki/File%20Management)) and viewed using an external vtk viewer program or can be used as an input to another function.

## Example Result (Images) of computed distance function ##

A sphere object with the distance map (distance represented by changing intensity from its surface.

![distMap.png](https://bitbucket.org/repo/7EGgxAR/images/1151204862-distMap.png)

## References ##

1. Zhao, Honkhai: A fast sweeping method for Eikonal equations. Mathematics of computations (AMS)
2. Sethian, J.A., Level Set Methods and Fast Marching Methods, Cambridge University Press, 1999
3. E. Rouy, A. Tourin, Viscosity solutions approach to shape-from-shading , SIAM Journal on Numerical Analysis 29 No. 3 (1992), 867-884