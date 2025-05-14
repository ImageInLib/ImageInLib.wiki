Curve evolution is used in various scientific fields to move an initial 2D/3D curve to a given position under the influence of a given vector field. It has been used for multiple applications such as segmentation and tubular structure centerline extraction. This section presents a 3D Lagrangian curve evolution to move an initial curve in a given vector field.

## How to move a curve in vector field ##

```c
void segmentImage(void* pInputImageData, void* pSegParameters, void* pfilterParameters, const SegmentationMethod model, unsigned char* outputPathPtr, void* resultSegment);
```