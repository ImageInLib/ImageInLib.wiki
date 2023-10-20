The Fast Marching method is a computationnal technique for tracking propagating interfaces. It was introduced in [1](https://www.sciencedirect.com/science/article/abs/pii/S0021999185710984?via%3Dihub) and  used for solving the stationnary level set equation.

## How to compute action field by fast marching


```c
bool fastMarching3D_N(dataType** imageDataPtr, dataType** distanceFuncPtr, dataType** potentialFuncPtr, const size_t length, const size_t width, const size_t height, Point3D seedPoint);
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

## References ##

1. D. Adalsteinson, J.A Sethian, A fast level set method for propagating interfaces., Journal of Computing Physics, 118(2):269–277, May 1995.