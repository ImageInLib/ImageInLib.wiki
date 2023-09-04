Image thresholding is a simple form of image segmentation. It is a way to create a binary image from a grayscale or full-color image. This is typically done in order to separate "object" or foreground pixels from background pixels in image processing. 

Threshold can be performed in several ways :

* manual : one threshold value or threshold value difined by range (usually two values)
* automatic : by approach like the OTSU's method we can separate background and foreground pixels in given image 

## How to threshold 3D patient image ##

```c
bool thresholding3dFunctionN(dataType** image3DPtr, const size_t lenght, const size_t width, const size_t height, dataType thres_min, dataType thres_max, dataType backGround, dataType forGround);
```

* image3DPtr – the input image that will be thresholded
* length, width and height - the image dimensions
* thres_min and thresh_max : define the threshold range
* backGround, foreGround : new pixels value (we mostly use 0 and 1)

To call the image thresholding function, pass the inputs to the function as shown below:

```c
#include "thresholding.h" // Required!
 
int main()
{
   	// Preparation of containers
   	// ...
        thresholding3dFunctionN(image3DPtr, length, width, height, thres_min, thres_max, backGround, forGround);
        // Save the result or use it in another function
   	// ...
   	return EXIT_SUCCESS;
}
```
