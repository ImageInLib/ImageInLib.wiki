## How to find the center of gravity of the segmented liver

```c
void centroidImage(dataType ** imageDataPtr, dataType *centroid, size_t height, size_t length, size_t width, dataType imageBackground)
```

* image3DataPtr – the binary image we want to find the centroid
* length, width and height - the image dimensions
* backGround, foreGround : new pixels value (we mostly use 0 and 1)

To call the function to find binary image centroid, pass the inputs to the function as shown below:

```c
#include "shape_registration.h" // Required!
 
int main()
{
   	// Preparation of containers
   	// ...
        centroidImage(imageDataPtr, centroid, height, length, width, imageBackground);
        // Save the result or use it in another function
   	// ...
   	return EXIT_SUCCESS;
}
```

3D view, of segmented liver(gray) by our [approach](), improved segment(red) by [GSUBSURF](https://github.com/ImageInLib/ImageInLib/wiki/Image%20Segmentation). The purple ball is the point found when we [locate](https://github.com/ImageInLib/ImageInLib/wiki/Locate-the-liver-in-CT-image) the liver, the green ball is the centroid of the segmented liver by our [approach]() and the red ball is the centroid of the improved segment by [GSUBSURF](https://github.com/ImageInLib/ImageInLib/wiki/Image%20Segmentation)

![](https://github.com/ImageInLib/ImageInLib/blob/master/ImageInLib/ImageInLib/data/centroid_and_segment.png)
