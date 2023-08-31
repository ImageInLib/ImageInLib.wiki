The Liver is the largest solid internal organ in the body. Liver segmentation is crucial for several reasons like assistance in the diagnosis of diseases or assessing therapy response.
As part of the [INFLANET](https://www.inflanet.eu) project, we are segmenting the Liver in order to assess on [vasculitis](https://www.nhs.uk/conditions/vasculitis/). 

Our approach to segment the liver in CT data can be achieved in a few steps : 
* Apply threshold on the input image to have binary image
* Apply [erosion](https://github.com/ImageInLib/ImageInLib/wiki/Morphological-filters-(changes)) on the binary image in order to have several non connected regions
* Apply [labelling](https://github.com/ImageInLib/ImageInLib/wiki/Connected-component-Labelling) on binary image to find the largest volume which is the liver

## Example of segmentation of the liver by our approach 