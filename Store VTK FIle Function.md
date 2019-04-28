Function stores user data as vtk file. This user data is passed as []() together with the path to store the file. Defined as:

```
#!c++

int storeVtkFile(const char * outputFilePath, vtkFileInfo * vtkMetaInfo)
{
	// Creates A new imageData Pointer
	vtkSmartPointer<vtkImageData> imageData = vtkSmartPointer<vtkImageData>::New();
	// FIlls the correct meta data
	createVtkImageData(imageData, vtkMetaInfo);
	// VTK Reader
	// Create a Writer
	vtkSmartPointer<vtkGenericDataObjectWriter> writeGenericVtk = vtkSmartPointer<vtkGenericDataObjectWriter>::New();

	writeGenericVtk->SetInputData(imageData);
	writeGenericVtk->SetFileName(outputFilePath);
	writeGenericVtk->SetFileTypeToASCII();
	try
	{
		writeGenericVtk->Update();
	}
	catch (const std::exception&)
	{
		std::cout << "Error writing file" << std::endl;
		return EXIT_FAILURE;
	}
	return 0;
}
```

Uses the function [createVtkImageData](https://bitbucket.org/deaspo/vtkproject/wiki/Create%20VTK%20Image%20Data) to manually create a [vtkDataObject](https://vtk.org/doc/nightly/html/classvtkDataObject.html)