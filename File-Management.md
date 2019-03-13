Two file operations has been implemented:

* Loading of vtk and raw files
* Storage of vtk and raw files

```c
bool manageFile(void  ** imageDataPtr, const size_t length, const size_t width,
	const size_t height, unsigned char * pathPtr, VTKHeaderLines *lines, operationType operation, loadDataType dType, storageFlags flags
```

* ImageData – the input image structure that will hold the content of file to be loaded or stored (defined as [dataType](https://github.com/ImageInLib/ImageInLib/wiki/dataType) **)
* Image data dimension (3D) which comprises the following: height, length and width
* pathPtr - location where the file will be loaded from or saved to
* VTKHeaderLines- the structure that contains the lines which store temporarily the vtk header
* operation - the operation types indicates whether the operation will be loading or storage
* loadDataType - option for writing or storing data as either binary or Ascii.
* storageFlags - determines what file mode operation to use when writing the file and whether to revert bytes when writing the data

The operationType is defined as:

```c
typedef enum
{
	LOAD_DATA_VTK = 1,
	LOAD_DATA_RAW,
	STORE_DATA_VTK,
	STORE_DATA_RAW
} operationType;

```
The storageFlags is defnied as:

```c
typedef struct {
	bool revertDataBytes;
	bool appendToFile;
} storageFlags;
```
And loadDataType as:

```c
typedef enum {
	BINARY_DATA = 1,
	ASCII_DATA
} loadDataType;
```
To call the manageFile, pass the inputs to the function as shown below:

```c
#include "file.h" // Required!
 
int main()
{
   	// Preparation of input
   	// ...
   	// Apply filter to image …
 	manageFile(inputImageData, length, width, height, inputDataFile, lines, LOAD_DATA_VTK);
   	// Store or use the results elsewhere
   	// ...
   	return EXIT_SUCCESS;
}
```