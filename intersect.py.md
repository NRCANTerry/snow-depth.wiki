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
This function is used to find the correct peak in the intensity signal. Peaks are identified by orange "x"'s in the intensity signal (as can be seen below).

![mfdc4272stake0-0](https://user-images.githubusercontent.com/43354925/50180028-8e969180-02d6-11e9-87e0-6ec6e1933a96.JPG)

The peaks are found using scipy's find_peaks
```python
peaks, properties = find_peaks(lineVals_smooth, height=params[0], width=5)
```

Once the peaks are found they are sorted in increasing order (going down the stake)
```python
sorted_index = np.argsort(peaks)
```

Next, the peaks are iterated through
``` python
for index in sorted_index:
```

The first peak which meets all the criteria is selected.  

### Peak is Not Last 
If there is another peak after the peak in question, and it meets the follow criteria it will be selected:  
  
**1.** The percentage of the signal which is before the peak and is identified as stake (below snow threshold) is greater than the threshold set in the GUI _**OR**_ the peak is past the lowest stake edge  
  
**2.** The percentage of the signal which is after the peak and is identified as snow (above snow threshold) is greater than the threshold set in the GUI _**OR**_ the peak is past the lowest stake edge  

**3.** The intensity of the peak is greater than 75% of the max intensity _**OR**_ (the intensity of the next peak is greater than 75% of the max intensity _**AND**_ the peaks are closer than 75 mm _**AND**_ the intensity of the peak is 50% of the next peak) _**OR**_ the peak is past the lowest stake edge

**4.** The width of the peak is greater than 50 mm _**OR**_ (the sum of the peak's width and the next peak's width is greater than 50 mm _**AND**_ the peaks are closer than 100 mm) _**OR**_ (the minimum between the peaks is less than 100 _**AND**_ the peak is past the lowest stake edge) _**OR**_ (the peaks are closer than 50 mm _**AND**_ the peak is past the lowest stake edge)

**5.** The minimum between the peaks is less than 100 _**OR**_ the distance between the peaks is greater than 200 mm _**OR**_ the peak is past the lowest stake edge

**6.** There are no more large amounts of stake remaining (less than 40% of remaining signal is stake or peak is in upper 75% of signal)

### Peak is Last
If there is no peak after the peak in question, and it meets the follow criteria it will be selected:  

**1.** The percentage of the signal which is before the peak and is identified as stake (below snow threshold) is greater than the threshold set in the GUI
  
**2.** The intensity of the peak is greater than 75% of the max intensity

**3.** The percentage of the signal which is after the peak and is identified as snow (above snow threshold) is greater than 2/3 of the threshold set in the GUI  _**OR**_ the peak is in the upper 75% of the signal