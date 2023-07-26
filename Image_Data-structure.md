The Image_Data struct is defined as:

```c
typedef struct {
	// Image Dimensions
	size_t height, length, width; // Absolute Dimension
	dataType **imageDataPtr; // Image Data Containers
        Point2D origin; // image origin
	VoxelSpacing spacing; // pixel size
	OrientationMatrix orientation; 
} Image_Data;
```

Read more about [dataType](https://github.com/ImageInLib/ImageInLib/wiki/dataType).