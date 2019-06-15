These defined when reading (copyTo) or when storing (copyFrom) vtk. When reading, we copy the read file data and it's metadata to the [vtkFileInfo](https://github.com/ImageInLib/ImageInLib/wiki/VTK-File-Info-Struct), whereas when writing a vtk file, we copy the data and metadata used to store vtk file from [vtkFileInfo](https://github.com/ImageInLib/ImageInLib/wiki/VTK-File-Info-Struct).

It is defined as:

```c

typedef enum {
	copyTo,
	copyFrom
} vtkOperation;
```