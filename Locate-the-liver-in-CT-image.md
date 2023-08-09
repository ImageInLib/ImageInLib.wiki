The Liver is the largest solid internal organ in it is involved with almost all of the biochemical pathways in human body. Liver segmentation is crucial for several reasons like Assistance in the diagnosis of disease or Assessing therapy response. As part of the [INFLANET](https://inflanet.eu/) project, we are segmenting the Liver in order to assess on the vasculitis. Most of the segmentation approach need seed to be implement. Here we explain how from patient CT [DICOM](https://dicom.innolitics.com/ciods/ct-image) data we can locate the Liver and define seed for segmentation.

To locate the Liver from CT data we performed the following steps : 

* Create .raw data from DICOM data
* Threshold according Liver CT informations
* Distance map on thresholded data
* Locate the point with the highest distance

## How to create raw data from DICOM with ImageJ ##

In ImageJ we do : File > Import > Image Sequence > . At this step we will to set the dicom repository. 
After loading, we save it as follow :  File > Save As > Raw Data.