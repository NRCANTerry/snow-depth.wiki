## Purpose
This file contains functions which are responsible for determining the intersection points and blob to stake distances for each stake in an image. This data is used in ```calculate_depths.py``` to determine the snow depth. 

The snow depth in an image is calculated in two ways:  
  
**1. Intersection Point Coordinates**  
When the user creates a reference template in the template GUI they either select the intersection point manually (no-snow images or images where the intersection point is difficult to calculate) or the algorithm determines the intersection point. Since each input image is registered to the reference template, the intersection point in the template now represents the coordinates of the no-snow (or relative no-snow point) in the input image. Hence, by using the change in the coordinates of the intersection point the change in the snow depth can be calculated. Lastly, using the calculated tensor, the snow depth can be converted from pixels to a standard unit such as mm.  

**2. Blob to Intersection Point Distances**  
When the user creates a reference template they specify the coordinates of the reference blobs/markers and the intersection point is either specified or calculated. The distances from the center of each blob to the intersection point are determines and saved. This calculation is then repeated for each input image. The change in distance from the center of a blob to the intersection point represents the change in length of the stake and hence the change in snow depth. Again, using the tensor, this snow depth estimate can be converted from pixels to a standard unit such as mm. This secondary measurement is used as an estimate since it is highly dependent on the quality of reference blob/marker detection (and HSV filter) to find the center of each blob. However, it is less dependent on the quality of registration since as long as the blob lies within the search window, its center can be found. As such, it serves as a good indicator of the quality of registration and HSV filtering. If there is a significant difference between the two measurements, it means that either the registration quality is poor, and thus the primary measurement is skewed, or the calculated blob centers were not accurate (and thus the secondary measurement is skewed). You can easily see the difference between these two measurements by checking the depth plot in Results.

This page will detail the functions in this file and their uses.

## Functions
```python
def lineIntersections(pt1, pt2, ptA, ptB)
```
This function is used to determine the intersection of two lines each defined by two points. It is used in ```intersect()``` to determine the intersection point of the line passing through the uppermost and lowermost blobs with the bottom of the stake bounding box. This yields a line that passes through the lowermost blob and ends at the stake boundary giving total coverage of the zone where the intersection point could lie.

```python
def getPeakIndex(sorted_index, peaks, params, lineVals, peakWidths, last_index,
    maxLineVal, properties, index_edge, line_length, y, lowest_edge_y)
```
This function is used to find the correct peak in the intensity signal. 