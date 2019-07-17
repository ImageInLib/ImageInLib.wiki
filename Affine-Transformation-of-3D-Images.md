We implement a linear transformation that preserves the operation of addition and scalar multiplication. We also consider the rotation operation as part of the transformation. With this consideration it becomes a subset of Affine transformation.

Examples of [affine transformations](https://en.wikipedia.org/wiki/Affine_transformation) include translation, scaling, homothety, similarity transformation, reflection, rotation, shear mapping, and compositions of them in any combination and sequence.
We have the following as inputs:

* Translation
* Scaling
* Rotation
* [Centroid](https://en.wikipedia.org/wiki/Centroid)

In addition, the transformation is calculated from the [centroid or geometric center](https://en.wikipedia.org/wiki/Centroid) of the reference image. 

## How to Affine transform an image ##

```c
void transformImage(Image_Data image, dataType **outputTransformedImage, Affine_Transform_Parameters affineTransformParam, TransformationMethod transform)
```


* image - the input [Image_Data](https://github.com/ImageInLib/ImageInLib/wiki/Image_Data-structure)  that contains the input image to be transformed and its dimension
* outputTransformedImage – the resultant transformed image (defined as [dataType](https://github.com/ImageInLib/ImageInLib/wiki/dataType) **)
* affineTransformParam – [Affine_Transform_Parameters](https://github.com/ImageInLib/ImageInLib/wiki/Affine_Transform_Parameters-structure) containing the parameters needed for transformation:
* transform – a user can choose to apply forward or inverse transformation to the data by selecting one of the methods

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

* translation, scaling and rotation are of structure [Point3D](https://github.com/ImageInLib/ImageInLib/wiki/Point3D%20structure).

The transformation method TransformationMethod struct is defined as:

```c
typedef enum
{
	FORWARD_TRANSFORM = 1,
	INVERSE_TRANSFORM
} TransformationMethod;
```

To perform transformation, the set inputs are passed to the function `transformImage`


```c
#include "transformation.h" // Required!

int main()
{
	// Preparation of input
	//.....
	// Calls function to transform
	transformImage(imageData, outputTransformedImage, affineTransformParam, FORWARD_TRANSFORM);
	// store Results or use them in another function
	//.....

	return 0;
}
```

## Example Result of Image Transformation ##

The original (green) compared with transformed (red) images respectively.

![](https://github.com/ImageInLib/ImageInLib/blob/master/ImageInLib/ImageInLib/data/transfImage.png)

## References ##

1. Hazewinkel, Michiel, ed. (2001) [1994], "Affine transformation", Encyclopedia of Mathematics, Springer Science+Business Media B.V. / Kluwer Academic Publishers, ISBN 978-1-55608-010-4
2. Gentle, James E. (2007). "Matrix Transformations and Factorizations". Matrix Algebra: Theory, Computations, and Applications in Statistics