Image interpolation occurs in all digital photos at some stage. It happens anytime you resize or remap your image from one pixel/voxel grid to another. Image resizing is necessary when you need to increase or decrease the total number of pixels/voxels.

We have consider the following two types of interpolation for our images:

* bilinear interpolation
* trilinear interpolation
* nearest neighbor interpolation

## How to interpolate 3D patient image ##

```c
bool imageInterpolation3D(Image_Data src_image, Image_Data dest_image, interpolationMethod method);
```

* src_image – the input image structure that will be interpolated (defined as [Image_Data](https://github.com/ImageInLib/ImageInLib/wiki/Image_Data-structure) )
* dest_image - the interpolated image structure (defined as [Image_Data](https://github.com/ImageInLib/ImageInLib/wiki/Image_Data-structure))
* method - interpolation method (defined as [interpolationMethod](https://github.com/ImageInLib/ImageInLib/wiki/InterpolationMethod))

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