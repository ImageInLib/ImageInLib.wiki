Registration is the determination of the geometrical transformation that aligns points in view of an object with corresponding points in another view. An object in this case can be taken as an image with a set of pixels where every pixel is defined as under some spatial coordinates. Thereby we can use the distance map, which gives each pixel value to the nearest obstacle pixel (boundary of the image), to map the pixels that define an image creating the distance map of the image.

## How to perform Image registration ##


```c
void imageRegistration(dataType **, dataType **, dataType **, const size_t imageHeight, const size_t imageLength, const size_t imageWidth, Registration_Params params, Optimization_Method optimization)
```


* fixedImage – the image that is registered to (defined as [dataType](https://github.com/ImageInLib/ImageInLib/wiki/dataType) **). 
* movingImage – the image that is to be registered to the fixedImage (defined as [dataType](https://github.com/ImageInLib/ImageInLib/wiki/dataType) **).
* registeredImage – the resultant image after registering the movingImage to the fixedImage (defined as [dataType](https://github.com/ImageInLib/ImageInLib/wiki/dataType) **).
* Image data dimension (3D) which comprises the following: height, length and width
* [Registration_Params](https://github.com/ImageInLib/ImageInLib/wiki/Registration_Params) – registration parameters
* [Optimization_Method](https://github.com/ImageInLib/ImageInLib/wiki/Optimization_Method) - the user can choose whether to use Standard or Stochastic gradient or Block coordinate descent method as the optimization.

And the call to the registration function is made in the following way:

```c
#include "registration.h" // Required!

int main()
{
	// Preparation of input
	// ...
	// Apply registration
	imageRegistration(movingImage, fixedImage, registeredImage, height, length, width, registrationParams, GRADIENT_DESCENT);
	// Store or use the results registeredImage elsewhere
	// ...
return 0;
}
```

## Example Result (Images) of Before and After Registration ##

The fixed (red) and moving (green) images respectively and the registered (blue) image on the right.

![](https://github.com/ImageInLib/ImageInLib/blob/master/ImageInLib/ImageInLib/data/registration.png)

## References ##

1. J.Urban: The New Improvements of Atlas Based Image Segmentation. Slovak University of Technology, Reg.No.:SvF-10911-38875 
2. Paragios N., Rousson M., Ramesh V. (2002) Matching Distance Functions: A Shape-to-Area Variational Approach for Global-to-Local Registration. In: Heyden A., Sparr G., Nielsen M., Johansen P. (eds) Computer Vision — ECCV 2002. ECCV 2002. Lecture Notes in Computer Science, vol 2351. Springer, Berlin, Heidelberg