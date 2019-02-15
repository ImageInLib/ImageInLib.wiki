When presented with a set of shape, one can perform the following type of analysis:

1. Calculation of the mean shape from the set as a representative of the set
2. Estimate a similar shape from a set of shapes.

We have the above implementations of shape analysis in the library for a set of shapes the user wishes to analyze.

# How to compute mean shape for a set of shapes #

```
#!c

void calcMeanShape(void **meanShapeOutput, Shapes * inputShapes, size_t height, size_t length, size_t width, size_t numShapes, shapeAnalysisParameters params)
```

* meanShapeOutput – the resultant computed mean shape from the set of shapes.
* inputShapes – input pointer to [Shape](https://bitbucket.org/imageprocessors/imageinlib/wiki/shapeContainer)that stores the set of shapes we wish to find their mean shape.
* Image data dimension (3D) which comprises the following: height, length and width
* numShapes - the number of shapes in the set.
* [shapeAnalysisParameters](https://bitbucket.org/imageprocessors/imageinlib/wiki/shapeAnalysisparameters) – a struct that stores parameters needed during calculation of mean shape:

Read more about [dataType](https://bitbucket.org/imageprocessors/imageinlib/wiki/dataType).

Note that they should have same dimension!

The shapeAnalysisParameters is defined as [shapeAnalysisParameters](https://bitbucket.org/imageprocessors/imageinlib/wiki/shapeAnalysisparameters):

To call the calcMeanShape, pass the inputs to the function calcMeanShape:

```
#!c

#include "src/statistics.h" // Required!

int main()
{
	// Preparation of input
	// ...
	// Calculate the mean shape ...
	calcMeanShape(meanShapeOutput, inputShapes, height, length, width, numShapes, shapeParams);
	// Store or use the results elsewhere
	// ...
	return EXIT_SUCCESS;
}
```
## Example of Mean Shape Computed (Images) ##

On the left is a set of shapes we want to find the mean and on the right is the mean shape calculated

![meanShapes.png](https://bitbucket.org/repo/7EGgxAR/images/4025893514-meanShapes.png)

# How to estimate a shape from a set of shapes #

```
#!c

void estimateSimilarShape(Shapes * inputShapes, void **shapeToEstimate, shapeAnalysisParameters shapeParam, dataType pcaThreshold, size_t height, size_t length, size_t width, size_t numShapes)
```

* inputShapes – input pointer to [Shape](https://bitbucket.org/imageprocessors/imageinlib/wiki/shapeContainer) that stores the set of shapes we wish to estimate from.
* shapeToEstimate – input shape that we wish to estimate from inputShapes.
* pcaThreshold – threshold cumulative energy to select subset of the eigenvalues used to select the subset of the eigenvectors i.e. >= threshold
* numShapes - the number of shapes in the set.
* [shapeAnalysisParameters](https://bitbucket.org/imageprocessors/imageinlib/wiki/shapeAnalysisparameters)– a struct that stores parameters needed during calculation of mean shape
* Image data dimension (3D) which comprises the following: height, length and width.

The shapeToEstimate is  [dataType](https://bitbucket.org/imageprocessors/imageinlib/wiki/dataType). It also the output which has been estimated. 

Note that they should have same dimension!

To call the estimateSimilarShape, pass the inputs to the function as shown below:

```
#!c

#include "src/statistics.h" // Required!

int main()
{
	// Preparation of input
	// ...
	// Estimate shape function
	estimateSimilarShape(inputShapes, shapeToEstimate, shapeParams, pcaThreshold, height, length, width, numShapes);
	// store Results shapeToEstimate or use them in another function
	// ...	
	return EXIT_SUCCESS;
}
```

## References ##

1. A brief introduction to statistical shape analysis (2002) by Mikkel B. Stegmann , David Delgado Gomez
2. Incorporating shape prior into geodesic active contours for detecting partially occluded object
Wen Fang, Kap Luk Chan
3. Statistical Models in Medical Image Analysis by Michael Emmanuel Leventon