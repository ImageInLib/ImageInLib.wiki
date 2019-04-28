These defined when reading (copyTo) or when storing (copyFrom) vtk. When reading, we copy the read file data and it's metadata to the [vtkFileInfo](), whereas when writing a vtk file, we copy the data and metadata used to store vtk file from [vtkFileInfo](https://bitbucket.org/deaspo/vtkproject/wiki/VTK%20File%20Info%20Struct).

It is defined as:

```
#!c++

typedef enum {
	copyTo,
	copyFrom
} vtkOperation;
```