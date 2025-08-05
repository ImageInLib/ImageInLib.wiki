# ImageInLife Image Processing Library

**ImageInLib** is an image processing library created by the [ImageInLife](http://imageinlife.eu) teams from [TatraMed Software s.r.o](https://tatramed.sk) and [Slovak University of Technology](https://www.stuba.sk) for the **Training European Experts in Multilevel Bioimaging, Analysis and Modelling of Vertebrate Development and Disease**. The current version include some additions and updates from the [INFLANET](http://inflanet.eu). The updates allows more image processing applications.

## Features of the **ImageInLib**

The following image processing techniques have been implemented in the library:

* [Affine transformation](https://github.com/ImageInLib/ImageInLib/wiki/Affine%20Transformation%20of%203D%20Images)
* [Distance functions](https://github.com/ImageInLib/ImageInLib/wiki/Computing%20distance%20function%20on%20a%20pixel-based%20grid)
* [File management](https://github.com/ImageInLib/ImageInLib/wiki/File%20Management)
* [Image (Distance map) registration](https://github.com/ImageInLib/ImageInLib/wiki/Image%20(Distance%20Map)%20Registration)
* [Image filtering](https://github.com/ImageInLib/ImageInLib/wiki/Image%20Filtering)
* [Image segmentation](https://github.com/ImageInLib/ImageInLib/wiki/Image%20Segmentation)
* [Noise generation](https://github.com/ImageInLib/ImageInLib/wiki/Noise%20Generation)
* [Shape generation](https://github.com/ImageInLib/ImageInLib/wiki/Shape-Generation)
* [Statistical shape analysis](https://github.com/ImageInLib/ImageInLib/wiki/Statistical%20Shape%20Analysis)
* [Connected-component Labelling](https://github.com/ImageInLib/ImageInLib/wiki/Connected-component-Labelling)
* [Image interpolation](https://github.com/ImageInLib/ImageInLib/wiki/Image-interpolation)
* [Morphological filters (changes)](https://github.com/ImageInLib/ImageInLib/wiki/Morphological-filters-(changes))
* [Move 3D curve in vector field](https://github.com/ImageInLib/ImageInLib/wiki/Move-3D-curve-in-vector-field)

We also have a **[VTK Library](https://github.com/ImageInLib/ImageInLib/wiki/VTK-Library)** imaging library which offers support for reading and storing vtk files. Our chosen data format is vtk.

All the implementations are for **3D data** and uses the **C/C++** language. To use various functionalities please visit their respective pages.

##  Use cases of **ImageInLib**
* [Locate the Liver in Patient CT image](https://github.com/ImageInLib/ImageInLib/wiki/Locate-the-liver-in-CT-image)
* [Segment the liver in Patient CT image by threshold, morphological operation and Labelling](https://github.com/ImageInLib/ImageInLib/wiki/Segment-the-liver-from-CT-data)
* [Extract statistics in image around given point](https://github.com/ImageInLib/ImageInLib/wiki/Extract-statistics-image-around-given-point)
* [Find the centroid of binary image](https://github.com/ImageInLib/ImageInLib/wiki/Find-the-centroid-of-binary-image)
* [Find the shortest path connecting two given points inside the aorta](https://github.com/ImageInLib/ImageInLib/wiki/Find-the-shortest-path-between-two-given-points)
* [Center a given path in a tubular structure](https://github.com/ImageInLib/ImageInLib/wiki/Center-a-3D-curve-along-the-aorta-in-CT-image-data)
* [Segment the aorta from a centered path](https://github.com/ImageInLib/ImageInLib/wiki/Segment-the-aorta-shape-based-on-centered-path-in-CT-image-data)
### How To Use

To use this library, you must have an **existing C/C++ solution!**

1. Download the repository as a zip
2. Extract the zip to a folder
3. Open the ImageInLib solution file in the extracted folder and build it. To find it see [solution file location](https://github.com/ImageInLib/ImageInLib/tree/master/ImageInLib)
3. To continue, the next steps can be found here --> [How To Use Library in an Existing Solution](https://github.com/ImageInLib/ImageInLib/wiki/how_to_use)

### Licensing

ImageInLib is licensed under the **[BSD 3-Clause "New" or "Revised" License](https://github.com/ImageInLib/ImageInLib/blob/master/LICENSE)**

**This project has received funding from the European Union’s Horizon 2020 research and innovation programme under the Marie Sklodowska-Curie grants agreement No. 721537 and  No. 955576.**

![]( https://github.com/ImageInLib/ImageInLib/blob/master/ImageInLib/ImageInLib/data/horizon.jpg)