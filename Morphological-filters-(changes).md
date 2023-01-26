Morphology is a set of image processing operations that process images based on shapes. In a morphological filter, each pixel in the image is adjusted based on the value of other pixels in its neighborhood.

The morphological operations implemented in the library are : 
* Erosion : removes pixels on object boundaries.
* Dilatation : adds pixels to the boundaries of objects in an image

## How to apply erosion on binary image ##

```c
bool erosion3dHeighteenNeigbours(dataType** imageDataPtr, const size_t length, const size_t width, const size_t height, dataType foreground, dataType background);
```
* imageDataPtr – the input image structure that will be eroded (defined as [dataType](https://github.com/ImageInLib/ImageInLib/wiki/dataType) **)
* Image data dimension (3D) which comprises the following: height, length and width

To call the erosion function, pass the inputs to the function as shown below :

```c
#include "morphological_change.h" // Required!
 
int main()
{
   	// Preparation of containers
   	// ...
 	erosion3dHeighteenNeigbours(imageDataPtr, length, width, height, foreground, background);
   	// ...
   	return EXIT_SUCCESS;
}
```

## How to apply dilatation on binary image ##

```c
bool dilatation3dHeighteenNeigbours(dataType** imageDataPtr, const size_t xDim, const size_t yDim, const size_t zDim, dataType foreground, dataType background);
```
To call the dilatation function, pass the inputs to the function as shown below:

```c
#include "morphological_change.h" // Required!
 
int main()
{
   	// Preparation of containers
   	// ...
 	dilatation3dHeighteenNeigbours(imageDataPtr, length, width, height, foreground, background);
   	// ...
   	return EXIT_SUCCESS;
}
```