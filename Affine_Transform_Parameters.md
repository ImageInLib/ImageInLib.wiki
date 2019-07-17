The Affine_Transform_Parameters struct is defined as:

```c
typedef struct
{
	Point3D translation;
	Point3D scaling;
	Point3D rotation;
	dataType centroid[3];
	dataType imageBackground;
	dataType imageForeground;
	bool parallelize; // Use Parallelized or Sequential code
} Affine_Transform_Parameters;
```

Note

* translation, scaling and rotation are of structure [Point3D](https://github.com/ImageInLib/ImageInLib/wiki/Point3D%20structure).