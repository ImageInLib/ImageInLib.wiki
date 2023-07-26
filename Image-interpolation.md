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

To call the image interpolation function, pass the inputs to the function as shown below:

```c
#include "imageInterpolation.h" // Required!
 
int main()
{
   	// Preparation of containers
   	// ...
        imageInterpolation3D(src_image, dest_image, method);
   	// ...
   	return EXIT_SUCCESS;
}
```

## How to interpolate 2D patient image ##

```c
bool imageInterpolation2D(Image_Data2D src_image, Image_Data2D dest_image, interpolationMethod method);
```

* src_image – the input image structure that will be interpolated (defined as [Image_Data2D](https://github.com/ImageInLib/ImageInLib/wiki/Image_Data-structure) )
* dest_image - the interpolated image structure (defined as [Image_Data2D](https://github.com/ImageInLib/ImageInLib/wiki/Image_Data-structure))
* method - interpolation method (defined as [interpolationMethod](https://github.com/ImageInLib/ImageInLib/wiki/InterpolationMethod))

To call the interpolation function for 2D image, pass the inputs to the function as shown below:

```c
#include "imageInterpolation.h" // Required!

int main()
{
   	// Preparation of containers
   	// ...
 	imageInterpolation2D(src_image, dest_image, method);
   	// ...
   	return EXIT_SUCCESS;
}
```