# Article: Efficient 3D shape registration y using distance maps and stochastic gradient descent method

***

## Overview

This an implementation of an efficient 3D shape registration by using distance maps and [stochastic gradient descent method](https://en.wikipedia.org/wiki/Stochastic_gradient_descent). The proposed algorithm aims to find the optimal [affine transformation parameters](https://en.wikipedia.org/wiki/Affine_transformation) (translation, scaling and rotation) that maps two distance maps to each other **- we are maping two shapes represented as distance functions (resp. their zero isosurfaces. If you find optimal transformation between two shapes and apply it to distance function, you do not obtain same distance functions, but same isosurfaces)**. These distance maps represent the shapes as an interface and we apply [level sets]() methods to calculate the signed distance to these interfaces. To maximise the similarity between the two distance maps, we apply sum of squared difference (SSD) optimisation and gradient descent methods to minimise it. To address the shortcomings of the standard gradient descent method i.e. many iterations to compute the minimum, we implemented the stochastic gradient descent method. The outcome of these two methods are compared to show the advantages of using stochastic gradient
descent method. In addition we implement computational optimisation's such as parallelization to speed up the registration process.

***

## Introduction

We followed the general registration principles. to register two 3D shapes, moving and fixed shapes. The objective being to find an [affine 3D transformation](https://github.com/ImageInLib/ImageInLib/wiki/Affine%20Transformation%20of%203D%20Images) matrix that maps the shapes onto each other while maximising the similarity between them. In our approach, we used **[signed distance maps](https://github.com/ImageInLib/ImageInLib/wiki/Computing%20distance%20function%20on%20a%20pixel-based%20grid)** to represent the shapes, then performed a [distance map registration](https://github.com/ImageInLib/ImageInLib/wiki/Image%20(Distance%20Map)%20Registration) of the two distance maps. Because of this approach, a zero level set represent the shape, and distance is calculated from this surface. Our chosen approach for optimization was sum of squared difference and we used stochastic gradient method to minimize it while performing [distance map registration](https://github.com/ImageInLib/ImageInLib/wiki/Image%20(Distance%20Map)%20Registration).

While at it, we applied several computational optimisation to make the whole process more efficient. These are:

1. Selection of the **narrow band size δ**
2. Bounding box around the region of interest
3 Narrow band updated along with the transformation update
4. Calculation of distance values to the interface only in points required by stochastic gradient descent method
5. Identification and parallelization of resource intensive sections. We used the [OpenMp](https://en.wikipedia.org/wiki/OpenMP) standard API

***

## Data

For our experiments, we used anonymized image data of human bladders, supplied to us by [TatraMed Software s.r.o](https://tatramed.sk). The data was saved in the [vtk]() file format. We used the [vtk functionality](https://github.com/ImageInLib/ImageInLib/wiki/File%20Management) in the library to read and store this files. Sample dataset is shown below

![Bladder Anterior](https://github.com/ImageInLib/ImageInLib/blob/master/ImageInLib/ImageInLib/data/pelvis_bladder.PNG)

![Bladder Posterior](https://github.com/ImageInLib/ImageInLib/blob/master/ImageInLib/ImageInLib/data/bladders_posterior.PNG)

![Bladder 3D](https://github.com/ImageInLib/ImageInLib/blob/master/ImageInLib/ImageInLib/data/bladder3D.png)

The resolution for the data was 100x100x40 voxels each

***

## Dependencies applied from the Library

The following are the major functionalities used from the library and useful to doing the same procedure as ours

* [File management](https://github.com/ImageInLib/ImageInLib/wiki/File%20Management) - reading and storing the vtk files
* [Distance maps](https://github.com/ImageInLib/ImageInLib/wiki/Computing%20distance%20function%20on%20a%20pixel-based%20grid) - for representation of the shapes as distance maps
* [Affine transformation](https://github.com/ImageInLib/ImageInLib/wiki/Affine%20Transformation%20of%203D%20Images) - applying transformations during the registration process
* [Image Distance registration](https://github.com/ImageInLib/ImageInLib/wiki/Image%20(Distance%20Map)%20Registration) - registration of two distance maps

While using the above functionalities, we chose the optimization method as either standard or stochastic and other registration parameters as discussed in the article. See [Image Distance registration](https://github.com/ImageInLib/ImageInLib/wiki/Image%20(Distance%20Map)%20Registration)

***

## Some results

In our numerical experiments, we measured rotations in radians, translation was in pixels. Here are some results from the article.
We were interested in finding the following affine transformation

![Known transfoormation](https://github.com/ImageInLib/ImageInLib/blob/master/ImageInLib/ImageInLib/data/table_tofind.png)
**Particular columns should be explained (units should be added)**

Our results, comparing standard vs stochastic (100 and 1000 random points) gradient descent methods are given in the following table. **Sgd. stands for Stochastic gradient descent**

![Results comparing gradient decent methods](https://github.com/ImageInLib/ImageInLib/blob/master/ImageInLib/ImageInLib/data/table_found_1.png)

and accompanying plot Energy vs iteration figure, showing convergence of the above gradient methods during the registration process.

![Energy vs Iteration](https://github.com/ImageInLib/ImageInLib/blob/master/ImageInLib/ImageInLib/data/figure_found_1.png)

In our second experiment, we used **brute force method** to calculate the distance values for the selected random points (100 and 1000 random points) instead of Fast Sweeping Method (FSM), that calculates the distance map in the whole domain, we got the following results when using Stochastic gradient descent method (**Sgd.**)

![Bruteforce vs Fast sweeping](https://github.com/ImageInLib/ImageInLib/blob/master/ImageInLib/ImageInLib/data/table_found_bf_1.png)

We also applied parallelization using [OpenMp](https://en.wikipedia.org/wiki/OpenMP) to the new approach, use of Brute force method to calculate distance values for the points. The results after applying parallelization to the Stochastic gradient approach, is shown in the following table. **test0** represents the sequential implementation (no parallelization), **test1** we parallelized **each** brute force distance value calculation using **4** threads and in **test2** we parallelized the [Affine transformation](https://github.com/ImageInLib/ImageInLib/wiki/Affine%20Transformation%20of%203D%20Images) using **2** threads plus **4** threads for **all** distances calculation

![Run times](https://github.com/ImageInLib/ImageInLib/blob/master/ImageInLib/ImageInLib/data/table_found_times_1.png)

Accompanying figures of the above table are shown below

![Times bar chart](https://github.com/ImageInLib/ImageInLib/blob/master/ImageInLib/ImageInLib/data/figure_times_1.png)

In Sgd. + FSM we calculated distance maps using Fast sweeping method, in Sgd. + BF we calculated distance values using the brute force approach.

We used a workstation with 6 cores/12 threads [**Intel® Core™ i7-5820K Processor**](https://ark.intel.com/content/www/us/en/ark/products/82932/intel-core-i7-5820k-processor-15m-cache-up-to-3-60-ghz.html) for these experiments

***

## Further Improvements

In future release, we plan to parallelize the methods using [CUDA](https://en.wikipedia.org/wiki/CUDA). In addition, other computational optimization techniques to be considered include downsampling of the shapes and performing registration to the downsampled shapes.

***

## How To Run 

When using the imageinlib library, your main.py file should be structured as follows

```c
/* Headers from ImageInLib*/
//==============================================================================
#include "common_vtk.h" // Required to read, store vtk files!
//==============================================================================
#include "transformation.h"
#include "registration.h" // Required to for registration!
//==============================================================================
int main()
{
	//==============================================================================
	// Set up core struct - Important and managed by the user for custom data created by the user
	Vtk_File_Info * vtkFixedDataContainer = (Vtk_File_Info *)malloc(sizeof(Vtk_File_Info));
	Vtk_File_Info * vtkMovingDataContainer = (Vtk_File_Info *)malloc(sizeof(Vtk_File_Info));
	//==============================================================================
	// Initialise Empty container to store Registration results
	Vtk_File_Info * vtkRegisteredDataContainer = (Vtk_File_Info *)malloc(sizeof(Vtk_File_Info));
	// .... Initialise other parameters in the vtkRegisteredDataContainer 
	//==============================================================================
	// Path to input files for registration - Fixed and Moving Images
	const char inputFilePathFixed[] = "..//pathToFile.vtk";
	const char inputFilePathMoving[] = "..//pathToFile.vtk";
	// Read Files
	readVtkFile(inputFilePathFixed, vtkFixedDataContainer);
	readVtkFile(inputFilePathMoving, vtkMovingDataContainer);
	//==============================================================================
	// Set Up Registration Parameters
	// Create Registration Params
	Registration_Params * regParams = (Registration_Params*)malloc(sizeof(Registration_Params));
	// Set Up Registrations parameters - optmization, tolerance, step_size etc.
	// ............
	//==============================================================================
	// Apply registration
	imageRegistration(vtkMovingDataContainer->dataPointer, vtkFixedDataContainer->dataPointer, vtkRegisteredDataContainer ->dataPointer, vtkFixedDataContainer->height, vtkFixedDataContainer->length, vtkFixedDataContainer->width, *regParams, optimization);
	//==============================================================================
	// Store registered results
	// Path to output file
	const char outputRegisteredFilePath[] = "..//pathToFile.vtk";
	// Function Store
	storeVtkFile(outputRegisteredFilePath, vtkRegisteredDataContainer);
	//==============================================================================
	return EXIT_SUCCESS;
	//==============================================================================
}

For usage of each function, see the dependencies section how to use each.
```

***
### Access and citing this Paper
**The article is till under review.**
