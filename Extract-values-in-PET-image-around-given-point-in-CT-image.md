The Liver is the largest solid internal organ in the body. Liver segmentation is crucial for several reasons like assistance in the diagnosis of diseases or assessing therapy response.
As part of the [INFLANET](https://www.inflanet.eu) project, we want to assess on [vasculitis](https://www.nhs.uk/conditions/vasculitis/). The current approach is time consuming and results are based on human vision. Our investigation is dedicated to automatize the diagnosis in order to make it faster with less human interactions. To implement the current approach [1](https://doi.org/10.1007/s00259-018-3973-8), we need to extract values around the liver center of gravity in PET image.

## How to get statistics in PET image from given point

```c
#include "common_function.h" // Required!
#include "imageInterpolation.h"// Required!

int main()
{
	// Preparation of input
	//.....
        // Calls function to load the image (patient CT image)
        getStatisticsPET(imageData, point, radius);
	// store Results or use them in another function

	return 0;
}
```


## References ##

1. Riemer H.J.A Slart et al., **FDG-PET/CT(A) imaging in large vessel vasculitis and polymyalgia rheumatica: joint procedural recommendation of the EANM, SNMMI, and the PET Interest Group (PIG), and endorsed by the ASNC.** European Journal of Nuclear Medicine and Molecular Imaging (2018) 45:1250–1269, https://doi.org/10.1007/s00259-018-3973-8