The Image_Data struct is defined as:

```c
typedef struct {
	// Image Dimensions
	size_t height, length, width; // Absolute Dimension

	dataType **imageDataPtr; // Image Data Containers
} Image_Data;
```

Read more about [dataType](https://github.com/ImageInLib/ImageInLib/wiki/dataType).