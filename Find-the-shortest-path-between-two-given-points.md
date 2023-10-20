The aorta is the body's main artery that carry blood out of the heart.  The segmentation of the aorta is crucial for several reasons. Depending on imaging modality (MRI, CT, Angiography), several approaches have been proposed by different researchers [2](https://arxiv.org/pdf/2108.02998.pdf). Our approach to segment the aorta is based on minimal path between two given points inside the aorta. Here we are describing our method to find the minimal path which is based on the work of Deschamps T. and Cohen L. [1](https://www.ceremade.dauphine.fr/~cohen/index.php?article4/laurent-cohen-s-main-publications-thematic-listing) :


To find the shortest path connecting two given points inside the aorta, the following steps are performed: 

* Find manually one in the aorta root and one point at the end of the descending aorta 
* Fast marching (front propagation from the point at the end of the descending aorta)  
* Back propagation (steepest descend gradient) from the point in the aorta root.

## How to select the seed points ##

## References ##

1. Thomas Deschamp, Laurent Cohen, Fast extraction of minimal paths in 3D images and applications to virtual endoscopy, Medical Image Analysis., 5 (2001), , 281-299.
2. Yuan Jin et al., AI-based Aortic Tree Segmentation for Cardiovascular Diseases Treatment : Status Quo, arXiv:2018.02998v2[eess.IV] 2023













 