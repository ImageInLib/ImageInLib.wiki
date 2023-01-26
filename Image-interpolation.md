Image interpolation occurs in all digital photos at some stage. It happens anytime you resize or remap your image from one pixel/voxel grid to another. Image resizing is necessary when you need to increase or decrease the total number of pixels/voxels. Here we increase the number of voxels by adding new slices in order to make voxel as cube.

We have consider the following two types of interpolation for our images:

* linear interpolation
* nearest neighbor interpolation

## How to interpolate an image by linear interpolation ##

```c
bool linear2dInterpolation(dataType** originalImage, dataType** newImage, size_t length, size_t width, size_t height, dataType originalSpacing, dataType newSpacing);
```

* originalImage – the input image structure that will be interpolated (defined as [dataType](https://github.com/ImageInLib/ImageInLib/wiki/dataType) **)
* newImage - the interpolated image (defined as [dataType](https://github.com/ImageInLib/ImageInLib/wiki/dataType) **)
* Image data dimension (3D) which comprises the following: height, length and width

To call the linear interpolation of image, pass the inputs to the function as shown below:

```c
#include "imageInterpolation.h" // Required!
 
int main()
{
   	// Preparation of containers
   	// ...
 	linear2dInterpolation(originalImage, newImage, length, width, height, originalSpacing, newSpacing);
   	// ...
   	return EXIT_SUCCESS;
}
```

## How to interpolate an image by nearest neighbor ##

```c
nearestNeighborInterpolation(dataType ** originalImage, dataType ** newImage, size_t length, size_t width, size_t height, dataType originalSpacing, dataType newSpacing);
```

To call the nearest neighbor interpolation of image, pass the inputs to the function as shown below:

```c
#include "imageInterpolation.h" // Required!

int main()
{
   	// Preparation of containers
   	// ...
 	nearestNeighborInterpolation(originalImage, newImage, length, width, height, originalSpacing, newSpacing);
   	// ...
   	return EXIT_SUCCESS;
}
```