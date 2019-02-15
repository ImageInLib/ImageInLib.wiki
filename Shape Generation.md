We have considered the following 3D shapes:

* Solid Sphere & Sphere
* Cuboid
* Sphere with holes

These 3D shapes have been implemented in the library.

## How to generate any of these shapes ##

```
#!c

void generateShape(dataType **inputDataPtr, unsigned char *outputDataPtr, Point3D center, Point3D blockCorner, dataType *fillBlockDimension, size_t length, size_t width, size_t height, dataType sphereRadius, dataType smallRadius, dataType fillValue, shapeType method)
```

* inputDataPtr– pointer to 3D array that will contain the 3D shape to be generated
* outputDataPtr- pointer to location where the shape generated will be saved
* center–  a [Point3D](https://bitbucket.org/imageprocessors/imageinlib/wiki/Point3D%20structure) that stores centers of the shape
* Point3D blockCorner– a [Point3D](https://bitbucket.org/imageprocessors/imageinlib/wiki/Point3D%20structure) that stores corners of the cuboid
* fillBlockDimension – pointer to block dimension to fill within - {Length, Width, Height}
* length - length of the 3D array that will contain the 3D shape
* width - width of the 3D array that will contain the 3D shape
* height - height of the 3D array that will contain the 3D shape
* sphereRadius - radius of sphere and solid sphere
* smallRadius - radius of hole to be introduced in sphere
* fillValue - shape intensity value
* method - type shape to be generated

```
#!c

typedef enum
{
	SPHERE = 1,
	SOLID_SPHERE = 2,
	SPHERE_WITH_HOLES = 3,
	CUBOID = 4
} shapeType;

```

Read more about [dataType](https://bitbucket.org/imageprocessors/imageinlib/wiki/dataType).
 
To call the generateShape, pass the inputs to the function generateShape

```
#!c

#include "src/shapeGeneration.h.h" // Required!
 
int main()
{
   	// Preparation of input
   	// ...
   	// Generate solid sphere …
 	generateShape(inputDataPtr, outputDataPtr, center, blockCorner,fillBlockDimension,
	length, width, height, sphereRadius, smallRadius, fillValue, SOLID_SPHERE);
 
   	// Store or use the results elsewhere
   	// ...
   	return EXIT_SUCCESS;
}
```


## Example of solid sphere on helix ##

![solid sphere on helix.png](https://bitbucket.org/repo/7EGgxAR/images/3399525502-solid%20sphere%20on%20helix.png)

## Example of cuboid on circle ##

![cuboid on circle.png](https://bitbucket.org/repo/7EGgxAR/images/2958652217-cuboid%20on%20circle.png)

## References ##

1. [https://en.wikipedia.org/wiki/Helix](https://en.wikipedia.org/wiki/Helix)