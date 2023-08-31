The Liver is the largest solid internal organ in the body. Liver segmentation is crucial for several reasons like assistance in the diagnosis of diseases or assessing therapy response.
As part of the [INFLANET](https://www.inflanet.eu) project, we are segmenting the Liver in order to assess on [vasculitis](https://www.nhs.uk/conditions/vasculitis/). 

Our approach to segment the liver in CT data can be achieved in a few steps : 
* Apply threshold on the input image to have binary image
* Apply [erosion](https://github.com/ImageInLib/ImageInLib/wiki/Morphological-filters-(changes)) on the binary image in order to have several non connected regions
* Apply [labelling](https://github.com/ImageInLib/ImageInLib/wiki/Connected-component-Labelling) on binary image to find the largest volume which is the liver

## Example of the liver's segmentation by our approach 

2D Slice with the liver

![](https://github.com/ImageInLib/ImageInLib/blob/master/ImageInLib/ImageInLib/data/patient_image.png)

Binary image of the input image

![](https://github.com/ImageInLib/ImageInLib/blob/master/ImageInLib/ImageInLib/data/binary.png)

Binary image after erosion

![](https://github.com/ImageInLib/ImageInLib/blob/master/ImageInLib/ImageInLib/data/after_erosion.png)

Result of segmentation after labelling

![](https://github.com/ImageInLib/ImageInLib/blob/master/ImageInLib/ImageInLib/data/biggest_region.png)

## Comments

Because of the erosions, the segmented liver, by our approach, is just the shrinked version of the whole liver. The result can be improved by sophisticated method of segmentation like [SUBSURF](https://github.com/ImageInLib/ImageInLib/wiki/Image%20Segmentation) or [GSUBSURF](https://github.com/ImageInLib/ImageInLib/wiki/Image%20Segmentation)   