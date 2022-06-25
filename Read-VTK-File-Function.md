Functions reads a vtk file using the input path set and given by the user.


```c

int readVtkFile(const char * inputFilePath, Vtk_File_Info * vtkMetaInfo)
{
	// Set up the reader obj
	vtkSmartPointer<vtkGenericDataObjectReader> readGenericVtk = vtkSmartPointer<vtkGenericDataObjectReader>::New();
	// Set the input details
	readGenericVtk->SetFileName(inputFilePath);
	// Read the vtk file
	try
	{
		readGenericVtk->Update();
	}
	catch (const std::exception &)
	{
		std::cout << "Error reading file" << std::endl;
		return EXIT_FAILURE;
	}
	// If successful, save the info to vtkMetaInfo
	vtkDataObject * dataObject = readGenericVtk->GetOutput();
	vtkDataSet * dataSet = vtkDataSet::SafeDownCast(dataObject);
	vtkImageData* imageData = vtkImageData::SafeDownCast(dataSet);
	// Extract the Meta info and store to the vtkMetaInfo
	imageData->GetDimensions(vtkMetaInfo->dimensions);
	imageData->GetSpacing(vtkMetaInfo->spacing);
	imageData->GetOrigin(vtkMetaInfo->origin);
	// Sets the operation
	vtkMetaInfo->operation = copyTo;
	// Assign the data type and pointer to fill
	switch (imageData->GetScalarType())
	{
	case VTK_DOUBLE:
	{
		vtkMetaInfo->vDataType = dta_Dbl;
		// Assign the Data Pointer
		double * ptr_d = (double *)imageData->GetScalarPointer();
		fillPtr(ptr_d, vtkMetaInfo);
		break;
	}
	case VTK_FLOAT:
	{
		vtkMetaInfo->vDataType = dta_Flt;
		// Assign the Data Pointer
		float * ptr_f = (float *)imageData->GetScalarPointer();
		fillPtr(ptr_f, vtkMetaInfo);
		break;
	}
	case VTK_INT:
	{
		vtkMetaInfo->vDataType = dta_Int;
		// Assign the Data Pointer
		int * ptr_i = (int *)imageData->GetScalarPointer();
		fillPtr(ptr_i, vtkMetaInfo);
		break;
	}
	case VTK_UNSIGNED_CHAR:
	{
		vtkMetaInfo->vDataType = dta_UChar;
		// Assign the Data Pointer
		unsigned char * ptr_uc = (unsigned char *)imageData->GetScalarPointer();
		fillPtr(ptr_uc, vtkMetaInfo);
		break;
	}
	case VTK_UNSIGNED_INT:
	{
		vtkMetaInfo->vDataType = dta_UInt;
		// Assign the Data Pointer
		unsigned int * ptr_ui = (unsigned int *)imageData->GetScalarPointer();
		fillPtr(ptr_ui, vtkMetaInfo);
		break;
	}
        case VTK_SHORT: 
	{
		vtkMetaInfo->vDataType = dta_Shrt;
		// Assign the Data Pointer
		short* ptr_ui = (short *)imageData->GetScalarPointer();
		fillPtr(ptr_ui, vtkMetaInfo);
		break;
	}
	default:
		break;
	}
	return EXIT_SUCCESS;
}
```