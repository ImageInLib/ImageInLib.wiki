The liver segmentation is crucial for several reasons like assistance in the diagnosis of diseases or assessing therapy response.
As part of the [INFLANET](https://www.inflanet.eu) project, we are segmenting the Liver in order to assess on [vasculitis](https://www.nhs.uk/conditions/vasculitis/). 

Our approach to segment the liver in CT data can be achieved in a few steps : 
* Apply [threshold](https://github.com/ImageInLib/ImageInLib/wiki/Thresholding) on the input image to have binary image
* Apply [erosion](https://github.com/ImageInLib/ImageInLib/wiki/Morphological-filters-(changes)) on the binary image in order to have several non connected regions
* Apply [labelling](https://github.com/ImageInLib/ImageInLib/wiki/Connected-component-Labelling) on binary image to find the largest volume which is the liver

## Example of the liver's segmentation by our approach 

2D Slice with the liver

![](https://github.com/ImageInLib/ImageInLib/blob/master/ImageInLib/ImageInLib/data/liver_gray_scale.png)

Binary image of the input image

![](https://github.com/ImageInLib/ImageInLib/blob/master/ImageInLib/ImageInLib/data/liver_threshold.png)

Binary image after erosion

![](https://github.com/ImageInLib/ImageInLib/blob/master/ImageInLib/ImageInLib/data/liver_erosion.png)

Result of segmentation after labelling

![](https://github.com/ImageInLib/ImageInLib/blob/master/ImageInLib/ImageInLib/data/liver_labelling.png)

3D view of the segmentation result by our approach 

![](https://github.com/ImageInLib/ImageInLib/blob/master/ImageInLib/ImageInLib/data/segmented_liver_3d.png)

3D view of the thorax in patient CT image

![](https://github.com/ImageInLib/ImageInLib/blob/master/ImageInLib/ImageInLib/data/patient_liver.png)

3D view of our segmentation result and patient thorax showing the liver

![](https://github.com/ImageInLib/ImageInLib/blob/master/ImageInLib/ImageInLib/data/segmented_and_patient_liver.png)

## Comments

Because of the erosions, the segmented liver, by our approach, is a shrink version of the whole liver. The result can be improved by sophisticated segmentation method like [SUBSURF](https://github.com/ImageInLib/ImageInLib/wiki/Image%20Segmentation) or [GSUBSURF](https://github.com/ImageInLib/ImageInLib/wiki/Image%20Segmentation)   

Segmentation result improved by [GSUBSURF](https://github.com/ImageInLib/ImageInLib/wiki/Image%20Segmentation)

![](https://github.com/ImageInLib/ImageInLib/blob/master/ImageInLib/ImageInLib/data/improved_by_gsubsurf.png)

3D view of our improved segmentation result and patient thorax

![](https://github.com/ImageInLib/ImageInLib/blob/master/ImageInLib/ImageInLib/data/improved_and_patient_liver.png)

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
