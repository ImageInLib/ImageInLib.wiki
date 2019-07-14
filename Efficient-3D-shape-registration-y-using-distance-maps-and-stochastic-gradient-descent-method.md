# Article: Efficient 3D shape registration y using distance maps and stochastic gradient descent method

## Overview

This an implementation of an efficient 3D shape registration by using distance maps and stochastic gradient descent method. The proposed algorithm aims to find the optimal affine transformation parameters (translation, scaling and rotation) that maps two distance maps to each other. These distance maps represent the shapes as an interface and we apply level sets methods to calculate the signed distance to these interfaces. To maximize the similarity between the two distance maps, we apply sum of squared difference (SSD) optimization and gradient descent methods to minimize it. To address the shortcomings of the standard gradient descent method i.e. many iterations to compute the minimum, we implemented the stochastic gradient descent method. The outcome of these two methods are compared to show the advantages of using stochastic gradient
descent method. In addition we implement computational optimization’s such as parallelization to speed up the registration process.

## Introduction

We followed the general registration principles. to register two 3D shapes, moving and fixed shapes. The objective being to find an [affine 3D transformation]() matrix that maps the shapes onto each other while maximising the similarity between them. In our approach, we used **signed distance maps** to represent the shapes, then performed a [distance map registration]() of the two distance maps. Because of this approach, a zero level set represent the shape, and distance is calculated from this surface. Our chosen approach for optimization was sum of squared difference and we used stochastic gradient method to minimize it while performing [distance map registration]().

While at it, we applied several computational optimization to make the whole process more efficient. These are
## Data

## Dependencies applied from the Library

## Some results

## Further Improvements

### Citing this Paper

