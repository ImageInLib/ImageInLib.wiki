The Image_Data structure for 3D images is defined as:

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

The Image_Data2D structure for 2D images is defined as:

```c
typedef struct {
	// Image Dimensions
	size_t length, width; // Absolute Dimension
	dataType* imageDataPtr; // Image Data Containers
	Point2D origin; // image origin
	PixelSpacing spacing; // pixel size
	OrientationMatrix2D orientation;
} Image_Data2D;
```

Read more about [dataType](https://github.com/ImageInLib/ImageInLib/wiki/dataType).