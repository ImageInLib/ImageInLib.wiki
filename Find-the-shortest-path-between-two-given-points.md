The aorta is the body's main artery that carry blood out of the heart.  The segmentation of the aorta is crucial for several reasons. Depending on imaging modality (MRI, CT, Angiography), several approaches have been proposed by different researchers [2](https://arxiv.org/pdf/2108.02998.pdf). Our approach to segment the aorta is based on minimal path between two given points inside the aorta. Here we are describing our method to find the minimal path which is based on the work of Deschamps T. and Cohen L. [1](https://www.ceremade.dauphine.fr/~cohen/index.php?article4/laurent-cohen-s-main-publications-thematic-listing) :


To find the shortest path connecting two given points inside the aorta, the following steps are performed: 

* Define two points inside the aorta
* Fast marching (front propagation from one point)  
* Back propagation (steepest descend gradient) from the second point.

## How to select the seed points ##
For our purpose, It will be good to select the initial point in the abdominal aorta close to the pelvis. The second point should be taken in the descending aorta close to the aortic root.
## How to compute action map by fast marching
See the page about [front propagation](https://github.com/ImageInLib/ImageInLib/wiki/Front-propagation-by-Fast-Marching)
## How to get path connecting two given points
See the page about [minimal path](https://github.com/ImageInLib/ImageInLib/wiki/Minimal-path-by-back%E2%80%90propagation)
## References ##

1. Thomas Deschamp, Laurent Cohen, Fast extraction of minimal paths in 3D images and applications to virtual endoscopy, Medical Image Analysis., 5 (2001), , 281-299.
2. Yuan Jin et al., AI-based Aortic Tree Segmentation for Cardiovascular Diseases Treatment : Status Quo, arXiv:2018.02998v2[eess.IV] 2023













 