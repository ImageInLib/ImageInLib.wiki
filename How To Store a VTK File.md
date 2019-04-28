To store a vtk file, use the funtion [storeVtkFile](https://bitbucket.org/deaspo/vtkproject/wiki/Read%20VTK%20File%20Function) as follows:


```
#!c++

#include "common_vtk.h" // Required !

int main()
{
	// Data preparation by the User and stored to vtkDataContainer
	...
	...
	// Path to output file
	const char outputFilePath[] = "..//pathToFile.vtk";
	// Function Store
	storeVtkFile(outputFilePath, vtkDataContainer);

	return EXIT_SUCCESS;

}
```

The user passes [vtkDataContainer](https://bitbucket.org/deaspo/vtkproject/wiki/VTK%20File%20Info%20Struct) with already filled data and its desired properties to the function. Read more about [Store VTK FIle Function](https://bitbucket.org/deaspo/vtkproject/wiki/Store%20VTK%20FIle%20Function)