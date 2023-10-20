The action computed by fast marching is similar to convex in the sense that its only local minimum is the global minimum found at the front propagation start point p0, where U(p0) = 0. The gradient of U is orthogonal to the propagating front since these are its level sets. Therefore, the minimal action path between any point p and the start point p0 is found by sliding back the map U until it converges to p0. For how work, we are using steepest descent gradient.[1](https://www.ceremade.dauphine.fr/~cohen/mypapers/deschamps_eccv00.pdf)

## How to find minimal path between two points by steepest descent gradient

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

## References ##

1. Thomas Deschamps and Laurent Cohen, Minimal Paths in 3D Images and Application to Virtual Endoscopy, n: Vernon, D. (eds) Computer Vision — ECCV 2000. ECCV 2000. Lecture Notes in Computer Science, vol 1843. Springer, Berlin, Heidelberg. https://doi.org/10.1007/3-540-45053-X_35