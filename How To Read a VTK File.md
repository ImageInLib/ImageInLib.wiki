To read a vtk file, use the funtion [readVtkFile](https://bitbucket.org/deaspo/vtkproject/wiki/Read%20VTK%20File%20Function) as follows:


```
#!c++

#include "common_vtk.h" // Required !

int main()
{
	// Set up core struct - Important and managed by the user for custom data created by the user
	vtkFileInfo * vtkDataContainer = (vtkFileInfo *)malloc(sizeof(vtkFileInfo));
	// Path to input file
	const char inputFilePath[] = "..//pathToFile.vtk";
	// Function Read
	readVtkFile(inputFilePath, vtkDataContainer);
	// You can access the read contents from vtkDataContainer 
	....
	return EXIT_SUCCESS;

}
```

The read file and it properties are are stored in the ** vtkDataContainer **, which can be used further by the user. Read more about [Read VTK File Function](https://bitbucket.org/deaspo/vtkproject/wiki/Read%20VTK%20File%20Function)