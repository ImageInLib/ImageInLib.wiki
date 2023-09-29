The Liver is the largest solid internal organ in the body[1]. It is involved with almost all of the biochemical pathways in human body. Liver segmentation is crucial for several reasons like assistance in the diagnosis of diseases or assessing therapy response. As part of the [INFLANET](https://inflanet.eu/) project, we are segmenting the Liver in order to assess on the vasculitis. Most of the segmentation approaches need a seed to be implemented. Here we are explaining how, from patient CT image [DICOM](https://en.wikipedia.org/wiki/DICOM) we can locate the Liver and define seed for segmentation.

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
        
	// Calls function to threshold
	thresholding3dFunctionN(inputImageData, length, width, height, thres_min, thres_max, background, foreground);
	// store Results or use them in another function

        // Calls function to calculate distance function
	computeDistanceMap(outputDistanceData, inputImageData, length, width, height, FAST_SWEEP);
        //store Results or use them in another function

       // call the function to find the point with highest distance
       Point3D point_inside_liver = getPointWithTheHighestValue(distanceMapPtr, length, width, height);
       // use the result in another function

	return 0;
}
```

## Examples ##

2D Slice of CT data showing large surface of the Liver

![](https://github.com/ImageInLib/ImageInLib/blob/master/ImageInLib/ImageInLib/data/liver_gray_scale.png)

2D Slice showing small circle around the found point inside the liver
 
![](https://github.com/ImageInLib/ImageInLib/blob/master/ImageInLib/ImageInLib/data/point_inside_gray_scale.png)

3D view of small ball around the found point inside the liver
 
![](https://github.com/ImageInLib/ImageInLib/blob/master/ImageInLib/ImageInLib/data/ball_view2.png)


## References ##

1. Bandiera, S., Pfeffer, S., Baumert, T.F., and Zeisel, M. B.,  ** mir-122-a key factor and therapeutic target in liver disease.** Journal of hepatology, 62(2):448–457.

