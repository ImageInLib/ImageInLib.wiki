```c

typedef struct
{
	Point3D translation;
	Point3D scaling;
	Point3D rotation;
	dataType centroid[3];
	dataType imageBackground;
} affineTransformParameters;
```

* translation – a struct that stores the translation for x, y, z directions
* scaling – a struct that stores the scaling for x, y, z directions
* rotation – a struct that stores the rotation for x, y, z directions
* centroid[3] – centroid array with mean centers for x, y, z directions
* imageBackground – image background to fill during transformation process

Read more about [dataType](https://github.com/ImageInLib/ImageInLib/wiki/dataType).

Read more about [Point3D](https://github.com/ImageInLib/ImageInLib/wiki/Point3D-structure).