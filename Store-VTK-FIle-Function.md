Function stores user data as vtk file. This user data is passed as [vtkImageData ](https://vtk.org/doc/nightly/html/classvtkImageData.html) together with the path to store the file and data form **Type** to store the files i.e. binary or text. Data form type is defined by [vtkDataForm](https://github.com/ImageInLib/ImageInLib/wiki/Data-Form)

```c

int storeVtkFile(const char * outputFilePath, Vtk_File_Info * vtkMetaInfo, vtkDataForm dataForm)
{
	// Creates A new imageData Pointer
	vtkSmartPointer<vtkImageData> imageData = vtkSmartPointer<vtkImageData>::New();
	// FIlls the correct meta data
	createVtkImageData(imageData, vtkMetaInfo);
	// VTK Reader
	// Create a Writer
	vtkSmartPointer<vtkDataWriter> writeGenericVtk = vtkSmartPointer<vtkDataWriter>::New();

	writeGenericVtk->SetInputData(imageData);
	writeGenericVtk->SetFileName(outputFilePath);
	if (dataForm == dta_ascii)
	{
		writeGenericVtk->SetFileTypeToASCII();
	}
	else
	{
		writeGenericVtk->SetFileTypeToBinary();
	}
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

Uses the function [createVtkImageData](https://github.com/ImageInLib/ImageInLib/wiki/Create-VTK-Image-Data) to manually create a [vtkDataObject](https://vtk.org/doc/nightly/html/classvtkDataObject.html)