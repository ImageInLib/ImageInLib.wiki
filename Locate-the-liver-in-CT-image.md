The Liver is the largest solid internal organ in the body. It is involved with almost all of the biochemical pathways in human body. Liver segmentation is crucial for several reasons like Assistance in the diagnosis of disease or assessing therapy response. As part of the [INFLANET](https://inflanet.eu/) project, we are segmenting the Liver in order to assess on the vasculitis. Most of the segmentation approaches need a seed to be implemented. Here we are explaining how from patient CT [DICOM](https://en.wikipedia.org/wiki/DICOM) data we can locate the Liver and define seed for segmentation.

To locate the Liver from CT data we performed the following steps : 

* Extract image data (pixels value) from DICOM data
* Threshold according Liver [Hounsfield Scale](https://en.wikipedia.org/wiki/Hounsfield_scale). It is important to avoid holes inside the Liver, so for our work, we extended the given value 60 HU to a new range including the value.  
* Distance map on thresholded data
* Locate the point with the highest distance

## How to extract image data from DICOM files with ImageJ ##

[DICOM](https://en.wikipedia.org/wiki/DICOM) is the standard for the communication and management of medical imaging information and related data. DICOM is a complex file format which contains patient personal information and information about the imaging modalities. For the purpose of anonymisation and simplicity, we will just extract image pixel intensity from DICOM files. 

Loading : File > Import > Image Sequence > dicom repository

Saving :  File > Save As > Raw Data.

## How to perform threshold ##

```c
bool thresholding3dFunctionN(dataType** image3DPtr, const size_t xDim, const size_t yDim, const size_t zDim, dataType thres_min, dataType thres_max, dataType backGround, dataType foreGround)
```

* image3DPtr defined as [dataType**](https://github.com/ImageInLib/ImageInLib/wiki/dataType) : pointer to hold the input image and the thresholded image
* xDim, yDim, zDim : image dimension
* thres_min, thres_min : the range of thresholding
* backGround, foreGround : the components of the binary(thresholded) image

```c
#include "file.h" // Required!
#include "thresholding.h" // Required!

int main()
{
	// Preparation of input
	//.....
        // Calls function to load the image (patient CT image)
        manageFile(inputImageData, length, width, height, inputDataFile, LOAD_DATA_RAW);
        //.....
        
        //.....
	// Calls function to treshold
	thresholding3dFunctionN(image3DPtr, xDim, yDim, zDim, thres_min, thres_max, background, foreground);
	// store Results or use them in another function
	//.....

	return 0;
}
```

## How to perform distance map ##

The description of the function to compute distance map is [here](https://github.com/ImageInLib/ImageInLib/wiki/Computing-distance-function-on-a-pixel-based-grid)

## How to find the approximative Liver's Centroid ##

The distance map gives the distance of each point to the closest edge. So as the Liver is the largest solid internal organ, and the threshold is performed according the Liver pixel value range, then we have the point with the highest distance in the distance map is an approximation of the Liver's centroid. 

## Examples ##

2D Slice of CT data showing large surface of the Liver

![](https://github.com/ImageInLib/ImageInLib/blob/master/ImageInLib/ImageInLib/data/Liver3.png)

Distance map of the initial 2D slice 
 
![](https://github.com/ImageInLib/ImageInLib/blob/master/ImageInLib/ImageInLib/data/Liver4.png)

