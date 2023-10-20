The aorta is the body's main artery that carry blood out of the heart.  The segmentation of the aorta is crucial for several reasons. Depending on imaging modality (MRI, CT), several approaches have been proposed by different researchers. Our approach to segment the aorta is based on minimal path between two given points inside the aorta. Here we are describing our method to find the minimal path which is based on the work of Deschamps and Cohen L. [] :


To find the shortest path connecting two given points inside the aorta, the following steps are performed: 

* Find manually one in the aorta root and one point at the end of the descending aorta 
* Fast marching (front propagation from the point at the end of the descending aorta)  
* Back propagation (steepest descend gradient) from the point in the aorta root.

## How to select the seed points ##

## References ##

1. Y. G. Chen, Y. Giga, and S. Goto Uniqueness and existence of viscosity solutions of generalized mean curvature flow equations, J. Differential Geom., Volume 33, Number 3 (1991), 749-786.
2. A.Sarti, R.Malladi, J.A.Sethian, Subjective Surfaces: A Method for Completing Missing Boundaries, PNAS, Vol. 12, Num. 97, pp. 6258-6263, 2000
3. K.Mikula, N.Peyrieras, M.Remesikova, A.Sarti, 3D embryogenesis image segmentation by the generalized subjective surface method using the finite volume technique, in Finite Volumes for Complex Applications V: Problems and Perspectives (Eds. R.Eymard, J.M.Herard), ISTE and WILEY, London, 2008, pp. 585-592
4. S.Corsaro, K.Mikula, A.Sarti, F.Sgallari, Semi-implicit co-volume method in 3D image segmentation, SIAM Journal on Scientific Computing, Vol. 28, No. 6 (2006) pp. 2248-2265
5. K.Mikula, M.Remesikova, Finite volume schemes for the generalized subjective surface equation in image segmentation, Kybernetika, Vol. 45, No. 4 (2009) pp. 646-656












 