The Liver is the largest solid internal organ in the body. It is involved with almost all of the biochemical pathways in human body. Liver segmentation is crucial for several reasons like assistance in the diagnosis of diseases or assessing therapy response. As part of the [INFLANET](https://inflanet.eu/) project, we are segmenting the Liver in order to assess on the vasculitis. Most of the segmentation approaches need a seed to be implemented. Here we are explaining how, from patient CT image [DICOM](https://en.wikipedia.org/wiki/DICOM) we can locate the Liver and define seed for segmentation.

To locate the Liver from CT data we performed the following steps : 

* Extract image data (pixels value) from [DICOM](https://en.wikipedia.org/wiki/DICOM) data
* Threshold according Liver [Hounsfield Scale](https://en.wikipedia.org/wiki/Hounsfield_scale). It is important to avoid holes inside the Liver, so for our work, we extended the given value 60 HU to a new range including the value.  
* Distance map on binary image
* Locate the point with the highest distance

## How to extract image data from DICOM files with ImageJ ##

[DICOM](https://en.wikipedia.org/wiki/DICOM) is the standard for the communication and management of medical imaging information and related data. DICOM is a complex file format which contains patient personal information and information about the imaging modalities. For the purpose of anonymization and simplicity, we will just extract image pixel intensity from DICOM files. 

Loading : File > Import > Image Sequence > dicom repository

Saving :  File > Save As > Raw Data.

## How to find a point inside the liver from CT image ##

The distance map gives the distance of each point to the closest edge. So as the Liver is the largest solid internal organ, and the threshold is performed according the Liver pixel value range, then we have the point with the highest distance in the distance map is an approximation of the Liver's centroid. 

```c
#include "file.h" // Required!
#include "thresholding.h" // Required!
#include "distanceMaps.h" // Required!

int main()
{
	// Preparation of input
	//.....
        // Calls function to load the image (patient CT image)
        manageFile(inputImageData, length, width, height, inputDataFile, LOAD_DATA_RAW);
        
	// Calls function to treshold
	thresholding3dFunctionN(inputImageData, length, width, height, thres_min, thres_max, background, foreground);
	// store Results or use them in another function

        // Calls function to calculate distance function
	computeDistanceMap(outputDistanceData, inputImageData, length, width, height, FAST_SWEEP);
        //.....

       // find the point with highest distance
       datatype distance_max = 0.0;
       Point3D point_inside_liver;
       for(size_t k = 0; k < height; k++){
           for(size_t i = 0; i < length; i++){
              for(size_t j = 0; j < width; j++){
                  size_t x = x_new(i, j, lenght);
                  if(outputDistanceData[k][x] > distance_max){
                     distance_max = outputDistanceData[k][x];
                     point_inside_liver = {i, j, k};
                  }
              } 
           }      
        }

	return 0;
}
```

## Examples ##

2D Slice of CT data showing large surface of the Liver

![](https://github.com/ImageInLib/ImageInLib/blob/master/ImageInLib/ImageInLib/data/Liver3.png)

Distance map of the initial 2D slice 
 
![](https://github.com/ImageInLib/ImageInLib/blob/master/ImageInLib/ImageInLib/data/Liver4.png)

