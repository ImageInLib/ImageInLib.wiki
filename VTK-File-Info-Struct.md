This struct stores all the important meta information needed about a data read from or to a vtk file. These are:

* Spacing
* Origin
* Dimensions
* [vtk data type](https://github.com/ImageInLib/ImageInLib/wiki/VTK-Data-Type)
* Pointer to the data itself
* [vtk operation](https://github.com/ImageInLib/ImageInLib/wiki/VTK-Operations)

And it is represented by the following struct:

```c

typedef struct {
	double spacing[3]; // distance between neighboring pixels
	double origin[3]; // world coordinate position of the lower left hand corner of the data
	int dimensions[3]; // length, width. height
	vtkDataType vDataType; // datatype
	dataType ** dataPointer; // Pointer with data values
	vtkOperation operation;
} Vtk_File_Info;
```

It is **important (required) this be define** before use of any vtk read or store functions. It is enough to be initialized when [readVtkFile](https://github.com/ImageInLib/ImageInLib/wiki/Read-VTK-File-Function) is used, it will be populated with correct info when read is successful. When storing a vtk file make sure this struct has been defined and has all the needed parameters defined before passing it to the [storeVtkFile](https://github.com/ImageInLib/ImageInLib/wiki/Store-VTK-FIle-Function) function.