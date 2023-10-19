The aorta is the body's main artery that carry blood out of the heart.  The segmentation of the aorta is crucial for several reasons. Depending on imaging modality (MRI, CT), several approaches have been proposed by different researchers. Our approach to segment the aorta is based on minimal path between two given points inside the aorta. Here we are describing our method to find the minimal path which is based on the work of Deschamps and Cohen L. [] :


To find the shortest path connecting two given points inside the aorta, the following steps are performed: 

* Find manually one in the aorta root and one point at the end of the descending aorta 
* Fast marching (front propagation from the point at the end of the descending aorta)  
* Back propagation (steepest descend gradient) from the point in the aorta root.

## How to select the seed points ##












 