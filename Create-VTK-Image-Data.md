This function creates a [vtkImageData ](https://vtk.org/doc/nightly/html/classvtkImageData.html). Defined as follows:


```c

int createVtkImageData(vtkImageData * imageData, Vtk_File_Info * vtkInfo)
{
	imageData->SetDimensions(vtkInfo->dimensions);
	imageData->SetSpacing(vtkInfo->spacing);
	imageData->SetOrigin(vtkInfo->origin);
	// Sets the operation
	vtkInfo->operation = copyFrom;
	// Define Type of VTK data type method to use
	switch (vtkInfo->vDataType)
	{
	case dta_Dbl:
	{
		imageData->AllocateScalars(VTK_DOUBLE, 1);
		// Assign the Data Pointer
		double * ptr = (double *)imageData->GetScalarPointer();
		// Fill in the data
		fillPtr(ptr, vtkInfo);
		break;
	}
	case dta_Flt:
	{
		imageData->AllocateScalars(VTK_FLOAT, 1);
		// Assign the Data Pointer
		float * ptr = (float *)imageData->GetScalarPointer();
		// Fill in the data
		fillPtr(ptr, vtkInfo);
		break;
	}
	case dta_Int:
	{
		imageData->AllocateScalars(VTK_INT, 1);
		// Assign the Data Pointer
		int * ptr = (int *)imageData->GetScalarPointer();
		// Fill in the data
		fillPtr(ptr, vtkInfo);
		break;
	}
	case dta_UChar:
	{
		imageData->AllocateScalars(VTK_UNSIGNED_CHAR, 1);
		// Assign the Data Pointer
		unsigned char * ptr = (unsigned char *)imageData->GetScalarPointer();
		// Fill in the data
		fillPtr(ptr, vtkInfo);
		break;
	}
	case dta_UInt:
	{
		imageData->AllocateScalars(VTK_UNSIGNED_INT, 1);
		// Assign the Data Pointer
		unsigned int * ptr = (unsigned int *)imageData->GetScalarPointer();
		// Fill in the data
		fillPtr(ptr, vtkInfo);
		break;
	}
        case dta_Shrt:
	{
		imageData->AllocateScalars(VTK_SHORT, 1);
		// Assign the Data Pointer
		short* ptr = (short*)imageData->GetScalarPointer();
		// Fill in the data
		fillPtr(ptr, vtkInfo);
		break;
	}
	default:
		break;
	}
	return EXIT_SUCCESS;
}
```