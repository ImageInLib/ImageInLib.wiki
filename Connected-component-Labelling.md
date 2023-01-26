Connected-component labeling, blob extraction, region labeling, or region extraction is an algorithmic application of [graph theory](https://en.wikipedia.org/wiki/Graph_theory), where subsets of [connected components](https://en.wikipedia.org/wiki/Connected_component_(graph_theory)) are uniquely labeled based on a given [heuristic](https://en.wikipedia.org/wiki/Heuristic).

Connected-component labeling is used in [computer vision](https://en.wikipedia.org/wiki/Computer_vision) to detect connected [regions](https://en.wikipedia.org/wiki/Region) in [binary](https://en.wikipedia.org/wiki/Binary_image) [digital images](https://en.wikipedia.org/wiki/Digital_image).

## How to label regions in given image ##


```c
bool labelling3D(dataType** imageDataPtr, int** segmentedImage, bool** statusArray, const size_t length, const size_t width, const size_t height, dataType object);
```

* ImageData – the input image structure that will hold the content of file to be labeled (defined as [dataType](https://github.com/ImageInLib/ImageInLib/wiki/dataType) **)
* Image data dimension (3D) which comprises the following: height, length and width
* segmentedImage - structure to hold label of the different regions (defined as [int] **)
* statusArray - structure to hold the status (processed or not) of each pixel (defined as [int] **)
* object : foreground or background pixel

To call the connected-components labeling function , pass the inputs to the function as shown below:

```c
#include "Labelling.h" // Required!
 
int main()
{
   	// Preparation of containers
   	// ...
 	labelling3D(imageDataPtr, segmentedImage, statusArray, length, width, height, object);
   	// ...
   	return EXIT_SUCCESS;
}
```
