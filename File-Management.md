Two file operations has been implemented:

* Read more about [Loading and Storage of vtk files](https://github.com/ImageInLib/ImageInLib/wiki/VTK-Library)
* Loading and Storage of raw files

```c
bool manageFile(dataType  ** imageDataPtr, const size_t length, const size_t width,
	const size_t height, unsigned char * pathPtr, operationType operation, loadDataType dType, storageFlags flags
```

* ImageData – the input image structure that will hold the content of file to be loaded or stored (defined as [dataType](https://github.com/ImageInLib/ImageInLib/wiki/dataType) **)
* Image data dimension (3D) which comprises the following: height, length and width
* pathPtr - location where the file will be loaded from or saved to
* [OperationType](https://github.com/ImageInLib/ImageInLib/wiki/operationType) - the operation types indicates whether the operation will be loading or storage
* [LoadDataType](https://github.com/ImageInLib/ImageInLib/wiki/LoadDataType) - option for writing or storing data as either binary or Ascii.
* [Storage_Flags](https://github.com/ImageInLib/ImageInLib/wiki/Storage_Flags) - determines what file mode operation to use when writing the file and whether to revert bytes when writing the data

To call the manageFile, pass the inputs to the function as shown below:

```c
#include "file.h" // Required!
 
int main()
{
   	// Preparation of input
   	// ...
   	// Apply filter to image …
 	manageFile(inputImageData, length, width, height, inputDataFile, LOAD_DATA_RAW);
   	// Store or use the results elsewhere
   	// ...
   	return EXIT_SUCCESS;
}
```

* In addition to general data type [dataType](https://github.com/ImageInLib/ImageInLib/wiki/dataType), we also have the template version of loading and saving of raw file function. That template version allows to processed more data type (short, unsigned int, int, ...)  

To call the load3dArrayRAW with the template version, pass the inputs to the function as shown below:

```c
#include "template_functions.h" // Required!
 
int main()
{
   	// Preparation of input
   	// ...
 	load3dArrayRAW<data type>(imageDataPtr, xDim, yDim, zDim, pathPtr);
   	// ...
   	return EXIT_SUCCESS;
}
```

To call the store3dRawData with the template version, pass the inputs to the function as shown below:

```c
#include "template_functions.h" // Required!
 
int main()
{
   	// Preparation of input
   	// ...
 	store3dRawData<data type>(imageDataPtr, xDim, yDim, zDim, pathPtr);
   	// ...
   	return EXIT_SUCCESS;
}
```