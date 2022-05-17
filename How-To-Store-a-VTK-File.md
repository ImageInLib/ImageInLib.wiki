To store a vtk file, use the funtion [storeVtkFile](https://github.com/ImageInLib/ImageInLib/wiki/Store-VTK-FIle-Function) as follows:


```c

#include "common_vtk.h" // Required !

int main()
{
	// Data preparation by the User and stored to vtkDataContainer
	...
	...
	// Path to output file
	const char outputFilePath[] = "..//pathToFile.vtk";
	// Function Store
	storeVtkFile(outputFilePath, vtkDataContainer, dataForm);

	return EXIT_SUCCESS;

}
```

The user passes [vtkDataContainer](https://github.com/ImageInLib/ImageInLib/wiki/VTK-File-Info-Struct) and [dataForm](https://github.com/ImageInLib/ImageInLib/wiki/Data-Form) with already filled data and its desired properties to the function. Read more about [Store VTK FIle Function](https://github.com/ImageInLib/ImageInLib/wiki/Store-VTK-FIle-Function).