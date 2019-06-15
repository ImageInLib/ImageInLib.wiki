To read a vtk file, use the funtion [readVtkFile](https://github.com/ImageInLib/ImageInLib/wiki/Read-VTK-File-Function) as follows:


```c

#include "common_vtk.h" // Required !

int main()
{
	// Set up core struct - Important and managed by the user for custom data created by the user
	Vtk_File_Info * vtkDataContainer = (Vtk_File_Info *)malloc(sizeof(Vtk_File_Info));
	// Path to input file
	const char inputFilePath[] = "..//pathToFile.vtk";
	// Function Read
	readVtkFile(inputFilePath, vtkDataContainer);
	// You can access the read contents from vtkDataContainer 
	....
	return EXIT_SUCCESS;

}
```

The read file and it properties are are stored in the **[vtkDataContainer](https://github.com/ImageInLib/ImageInLib/wiki/VTK-File-Info-Struct)**, which can be used further by the user.