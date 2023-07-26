Two important interpolation methods are implemented in the Library :

```c
typedef enum
	{
		NEAREST_NEIGHBOR = 1,
		BILINEAR, // for 2D image
		TRILINEAR // for 3D image
	} interpolationMethod;
```