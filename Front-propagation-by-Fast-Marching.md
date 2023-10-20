The Fast Marching method is a computationnal technique for tracking propagating interfaces. It was introduced in [1](https://www.sciencedirect.com/science/article/abs/pii/S0021999185710984?via%3Dihub) and  used for solving the stationnary level set equation.

## How to compute action field by fast marching


```c
bool fastMarching3D_N(dataType** imageDataPtr, dataType** distanceFuncPtr, dataType** potentialFuncPtr, const size_t length, const size_t width, const size_t height, Point3D seedPoint);
```

* imageDataPtr – pointer for the input image (defined as [dataType](https://github.com/ImageInLib/ImageInLib/wiki/dataType) )
* distanceFuncPtr - pointer to hold the action field (defined as [dataType](https://github.com/ImageInLib/ImageInLib/wiki/dataType) )
* potentialFuncPtr - pointer to hold the speed. (defined as [dataType](https://github.com/ImageInLib/ImageInLib/wiki/dataType) )
* length, width, height : image dimensions
* seedPoint : the propagation starting point 

To call the image interpolation function, pass the inputs to the function as shown below:

```c
#include "distanceForPathFinding.h" // Required!
 
int main()
{
   	// Preparation of containers
   	// ...
        fastMarching3D_N(imageDataPtr, distanceFuncPtr, potentialFuncPtr, length, width, height, seedPoint);
   	// ...
   	return EXIT_SUCCESS;
}
```

## References ##

1. D. Adalsteinson, J.A Sethian, A fast level set method for propagating interfaces., Journal of Computing Physics, 118(2):269–277, May 1995.