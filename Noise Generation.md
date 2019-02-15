We have consider the following three types noise that can be added to data:

* Additive noise
* Salt and pepper noise
* Multiplicative noise 

The aforesaid types of noise have been implemented in the library.

## How to generate any of these types of noise ##

```
#!c

void addNoiseToImage(dataType ** array3DPtr, const size_t xDim, const size_t yDim, const size_t zDim, dataType density, const noiseType method)
```

* array3DPtr – pointer to 3D array that contains the input image to be noised
* xDim - length of the 3D array
* yDim - width  of the 3D array
* zDim - height of the 3D array
* density – constant which determines the intensity of the noise to be added
* method - this specifies the type noise to be added

```
#!c

typedef enum
{
	SALT_AND_PEPPER = 1,
	ADDITIVE_NOISE = 2,
	MULTIPLICATIVE_NOISE = 3
} noiseType;
```
Read more about [dataType](https://bitbucket.org/imageprocessors/imageinlib/wiki/dataType).

To call the addNoiseToImage, pass the inputs to the function as shown below:

```
#!c

#include "src/noiseGeneration.h" // Required!
 
int main()
{
   	// Preparation of input
   	// ...
   	// Apply filter to image …
 	addNoiseToImage(array3DPtr, xDim, yDim, zDim, density, SALT_AND_PEPPER);
   	// Store or use the results elsewhere
   	// ...
   	return EXIT_SUCCESS;
}
```

## Example of addition of salt and pepper noise to image ##

2D slice of sphere before addition of salt and pepper noise

![2D slice of sphere before addition of salt and pepper noise.png](https://bitbucket.org/repo/7EGgxAR/images/1785200930-2D%20slice%20of%20sphere%20before%20addition%20of%20salt%20and%20pepper%20noise.png)

2D slice of sphere after addition of salt and pepper noise

![2D slice of sphere with salt and pepper noise.png](https://bitbucket.org/repo/7EGgxAR/images/2938566356-2D%20slice%20of%20sphere%20with%20salt%20and%20pepper%20noise.png)

## References ##

1. [https://en.wikipedia.org/wiki/Salt-and-pepper_noise](https://en.wikipedia.org/wiki/Salt-and-pepper_noise)
2. [https://en.wikipedia.org/wiki/Multiplicative_noise](https://en.wikipedia.org/wiki/Multiplicative_noise)