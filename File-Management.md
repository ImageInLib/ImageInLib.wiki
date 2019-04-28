Two file operations has been implemented:

* Read more about [Loading and Storage of vtk files](https://github.com/ImageInLib/ImageInLib/wiki/VTK-Library)
* Loading and Storage of raw files

```c
bool manageFile(void  ** imageDataPtr, const size_t length, const size_t width,
	const size_t height, unsigned char * pathPtr, operationType operation, loadDataType dType, storageFlags flags
```

* ImageData – the input image structure that will hold the content of file to be loaded or stored (defined as [dataType](https://github.com/ImageInLib/ImageInLib/wiki/dataType) **)
* Image data dimension (3D) which comprises the following: height, length and width
* pathPtr - location where the file will be loaded from or saved to
* OperationType - the operation types indicates whether the operation will be loading or storage
* LoadDataType - option for writing or storing data as either binary or Ascii.
* Storage_Flags - determines what file mode operation to use when writing the file and whether to revert bytes when writing the data

The operationType is defined as:

```c
typedef enum
{
	LOAD_DATA_RAW = 1,
	STORE_DATA_RAW
} OperationType;

```
The Storage_Flags is defined as:

```c
typedef struct {
	bool revertDataBytes;
	bool appendToFile;
} Storage_Flags;
```
And LoadDataType as:

```c
typedef enum {
	BINARY_DATA = 1,
	ASCII_DATA
} LoadDataType;
```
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