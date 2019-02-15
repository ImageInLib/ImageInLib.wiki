The ImageData struct is defined as:

```c
typedef struct {
	// Image Dimensions
	size_t height, length, width; // Absolute Dimension

	dataType **imageDataPtr; // Image Data Containers
} ImageData;
```

Read more about [dataType](https://github.com/ImageInLib/ImageInLib/wiki/dataType).