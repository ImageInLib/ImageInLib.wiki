Steepest descent gradient

## How to compute action field by fast marching


```c
bool shortestPath3d(dataType** distanceFuncPtr, dataType** resultedPath, const size_t length, const size_t width, const size_t height, dataType h, Point3D* seedPoints);
```

* distanceFuncPtr - pointer holding the action field (defined as [dataType](https://github.com/ImageInLib/ImageInLib/wiki/dataType) )
* resultedPath - pointer to hold the path obtained. (defined as [dataType](https://github.com/ImageInLib/ImageInLib/wiki/dataType) )
* length, width, height : image dimensions
* seedPoints : start and end points 

To call the image interpolation function, pass the inputs to the function as shown below:

```c
#include "distanceForPathFinding.h" // Required!
 
int main()
{
   	// Preparation of containers
   	// ...
        shortestPath3d(distanceFuncPtr, resultedPath, length, width, height, h, seedPoints);
   	// ...
   	return EXIT_SUCCESS;
}
```