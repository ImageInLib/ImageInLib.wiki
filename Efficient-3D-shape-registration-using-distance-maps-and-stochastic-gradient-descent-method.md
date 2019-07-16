# Article: Efficient 3D shape registration y using distance maps and stochastic gradient descent method

## Overview

This an implementation of an efficient 3D shape registration by using distance maps and [stochastic gradient descent method](https://en.wikipedia.org/wiki/Stochastic_gradient_descent). The proposed algorithm aims to find the optimal [affine transformation parameters](https://en.wikipedia.org/wiki/Affine_transformation) (translation, scaling and rotation) that maps two distance maps to each other **- we are maping two shapes represented as distance functions (resp. their zero isosurfaces. If you find optimal transformation between two shapes and apply it to distance function, you do not obtain same distance functions, but same isosurfaces)**. These distance maps represent the shapes as an interface and we apply [level sets]() methods to calculate the signed distance to these interfaces. To maximise the similarity between the two distance maps, we apply sum of squared difference (SSD) optimisation and gradient descent methods to minimise it. To address the shortcomings of the standard gradient descent method i.e. many iterations to compute the minimum, we implemented the stochastic gradient descent method. The outcome of these two methods are compared to show the advantages of using stochastic gradient
descent method. In addition we implement computational optimisation's such as parallelization to speed up the registration process.

## Introduction

We followed the general registration principles. to register two 3D shapes, moving and fixed shapes. The objective being to find an [affine 3D transformation](https://github.com/ImageInLib/ImageInLib/wiki/Affine%20Transformation%20of%203D%20Images) matrix that maps the shapes onto each other while maximising the similarity between them. In our approach, we used **[signed distance maps](https://github.com/ImageInLib/ImageInLib/wiki/Computing%20distance%20function%20on%20a%20pixel-based%20grid)** to represent the shapes, then performed a [distance map registration](https://github.com/ImageInLib/ImageInLib/wiki/Image%20(Distance%20Map)%20Registration) of the two distance maps. Because of this approach, a zero level set represent the shape, and distance is calculated from this surface. Our chosen approach for optimization was sum of squared difference and we used stochastic gradient method to minimize it while performing [distance map registration](https://github.com/ImageInLib/ImageInLib/wiki/Image%20(Distance%20Map)%20Registration).

While at it, we applied several computational optimisation to make the whole process more efficient. These are:

1. Selection of the **narrow band size δ**
2. Bounding box around the region of interest
3 Narrow band updated along with the transformation update
4. Calculation of distance values to the interface only in points required by stochastic gradient descent method
5. Identification and parallelization of resource intensive sections. We used the [OpenMp](https://en.wikipedia.org/wiki/OpenMP) standard API

## Data

For our experiments, we used anonymized image data of human bladders, supplied to us by [TatraMed Software s.r.o](https://tatramed.sk). The data was saved in the [vtk]() file format. We used the [vtk functionality](https://github.com/ImageInLib/ImageInLib/wiki/File%20Management) in the library to read and store this files. Sample dataset is shown below

![Bladder Anterior](https://github.com/ImageInLib/ImageInLib/blob/master/ImageInLib/ImageInLib/data/pelvis_bladder.PNG)

![Bladder Posterior](https://github.com/ImageInLib/ImageInLib/blob/master/ImageInLib/ImageInLib/data/bladders_posterior.PNG)

![Bladder 3D](https://github.com/ImageInLib/ImageInLib/blob/master/ImageInLib/ImageInLib/data/bladder3D.png)

## Dependencies applied from the Library

The following are the major functionalities used from the library and useful to doing the same procedure as ours

* [File management](https://github.com/ImageInLib/ImageInLib/wiki/File%20Management) - reading and storing the vtk files
* [Distance maps](https://github.com/ImageInLib/ImageInLib/wiki/Computing%20distance%20function%20on%20a%20pixel-based%20grid) - for representation of the shapes as distance maps
* [Affine transformation](https://github.com/ImageInLib/ImageInLib/wiki/Affine%20Transformation%20of%203D%20Images) - applying transformations during the registration process
* [Image Distance registration](https://github.com/ImageInLib/ImageInLib/wiki/Image%20(Distance%20Map)%20Registration) - registration of two distance maps

While using the above functionalities, we chose the optimization method as either standard or stochastic and other registration parameters as discussed in the article. See [Image Distance registration](https://github.com/ImageInLib/ImageInLib/wiki/Image%20(Distance%20Map)%20Registration)

## Some results

Here are some example results, case of the **first** human bladder **of resolution ...**

We were interested in finding the following affine transformation

![Known transfoormation](https://github.com/ImageInLib/ImageInLib/blob/master/ImageInLib/ImageInLib/data/table_tofind.png)
**Particular columns should be explained (units should be added)**

Our results, comparing standard vs stochastic (100 and 1000 points) gradient descent methods are given in the following table

![Results comparing gradient decent methods](https://github.com/ImageInLib/ImageInLib/blob/master/ImageInLib/ImageInLib/data/table_found_1.png)

and accompanying Energy vs iteration figure

![Energy vs Iteration](https://github.com/ImageInLib/ImageInLib/blob/master/ImageInLib/ImageInLib/data/figure_found_1.png)

When we used brute force method to calculate the distance values instead of Fast Sweeping Method, we had the following results

![Bruteforce vs Fast sweeping](https://github.com/ImageInLib/ImageInLib/blob/master/ImageInLib/ImageInLib/data/table_found_bf_1.png)

The effects of applying parallelization to the Stochastic gradient approach, is shown in the following table

![Run times](https://github.com/ImageInLib/ImageInLib/blob/master/ImageInLib/ImageInLib/data/table_found_times_1.png)

where **test1** and **test2** are the parallelized implementation of the brute force method using [OpenMp](https://en.wikipedia.org/wiki/OpenMP). The results are shown in the following figure

![Times bar chart](https://github.com/ImageInLib/ImageInLib/blob/master/ImageInLib/ImageInLib/data/figure_times_1.png)

In Sgd. + FSM we calculated distance maps using Fast sweeping method, in Sgd. + BF we calculated distance values using the brute force approach whereares in **test1** and **test2** we parallelized the brute force approach and affine transformations plus brute force method respectively. **+ parameters of test machine should be added**

## Further Improvements

In future release, we plan to parallelize the methods using [CUDA](https://en.wikipedia.org/wiki/CUDA). In addition, other computational optimization techniques to be considered include downsampling of the shapes and performing registration to the downsampled shapes. Also we plan to consider using some of the interface points instead of all points in the interface. The selection of interface points will be random

### Access and citing this Paper
**The article is till under review.**
