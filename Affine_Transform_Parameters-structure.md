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

* translation – a struct that stores the translation for x, y, z directions
* scaling – a struct that stores the scaling for x, y, z directions
* rotation – a struct that stores the rotation for x, y, z directions
* centroid[3] – centroid array with mean centers for x, y, z directions

Read more about [dataType](https://github.com/ImageInLib/ImageInLib/wiki/dataType) and [Point3D](https://github.com/ImageInLib/ImageInLib/wiki/Point3D-structure).