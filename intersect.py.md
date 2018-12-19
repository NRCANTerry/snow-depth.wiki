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

---
```python
def getPeakIndex(sorted_index, peaks, params, lineVals, peakWidths, last_index,
    maxLineVal, properties, index_edge, line_length, y, lowest_edge_y)
```
This function is used to find the correct peak in the intensity signal. Peaks are identified by orange "x"'s in the intensity signal (as can be seen below).

![mfdc4272stake3-0](https://user-images.githubusercontent.com/43354925/50235950-2e135d00-0387-11e9-92eb-bdb85dde98a4.JPG)

For more information on the intensity signal please see https://github.com/NRCANTerry/snow-depth/wiki/Understanding-the-Intensity-Signal.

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

**3.** The intensity of the peak is greater than 65% of the max intensity _**OR**_ (the intensity of the next peak is greater than 65% of the max intensity _**AND**_ the peaks are closer than 75 mm _**AND**_ the intensity of the peak is 50% of the next peak) _**OR**_ the peak is past the lowest stake edge

**4.** The width of the peak is greater than 50 mm _**OR**_ (the sum of the peak's width and the next peak's width is greater than 50 mm _**AND**_ the peaks are closer than 100 mm) _**OR**_ (the minimum between the peaks is less than 100 _**AND**_ the peak is past the lowest stake edge) _**OR**_ (the peaks are closer than 50 mm _**AND**_ the peak is past the lowest stake edge)

**5.** The minimum between the peaks is less than 100 _**OR**_ the distance between the peaks is greater than 200 mm _**OR**_ the peak is past the lowest stake edge

**6.** There are no more large amounts of stake remaining (less than 40% of remaining signal is stake or peak is in upper 65% of signal)

**NOTE:**  
If the peak's intensity is less than 75% of the max value _**AND**_ the next peaks intensity is greater than 75% of the max value _**AND**_ the peak's are closer than 100 mm:
- the next peak will be chosen as the ```major_peak``` which is used to calculate the intersection threshold

### Peak is Last
If there is no peak after the peak in question, and it meets the follow criteria it will be selected:  

**1.** The percentage of the signal which is before the peak and is identified as stake (below snow threshold) is greater than the threshold set in the GUI
  
**2.** The intensity of the peak is greater than 65% of the max intensity

**3.** The percentage of the signal which is after the peak and is identified as snow (above snow threshold) is greater than 2/3 of the threshold set in the GUI  _**OR**_ the peak is in the upper 65% of the signal


---
```python
def getIntersectionIndex(peaks, selected_peak, major_peak, lineVals,
    properties, lowest_edge_y, index_edge, peakWidthsOutput)
```

This function is used to find the correct intersection point in the intensity signal. This function is executed after the correct peak has been identified. The function will traverse backwards from the peak (going up the stake) to identify the last point in the signal that can be identified as the stake. This is then the intersection point. 

First, the threshold below which a point is considered to be stake must be calculated. The average of the intensity at the left edge of the major peak and the left base of the selected peak is used. The stake threshold is restricted to a [65, 125] range or [65, 105] range depending on the maximum intensity in the signal.

Next, the function iterates through the points prior to the peak
```python
for t, intensity in enumerate(reversed(lineVals[:peak])):
```

For a point to be considered, it must meet the following conditions

**1.** The intensity must be less than the stake threshold _**AND**_ the maximum drop near point (gradient) must be greater than a calculated threshold _**OR**_ must be zero

Once a point meets these criteria it will be selected as the intersection point _**OR**_ if robust registration is enabled and a robust stake edge estimate has been derived, the intersection will be fine tuned.

```python
# if we have a robust edge estimate, use it to fine tune the intersection
# estimate by finding the point with the highest gradient
if intersection_index > index_edge + 5 and not intersection_adjusted:
```

The function will then search for the largest peak in the corresponding gradient signal and adjust the stake threshold accordingly. By decreasing the stake threshold this allows the function to better handle cases with larger shadows near the base of the stake and bright snow by the base of the stake bounding box. This results in a larger snow peak in the intensity signal where the average of the left edge and left base produces a stake threshold that is overly high and the actual intersection point is very close to the base of the peak.

---
```python
def intersect(img, boxCoords, stakeValidity, roiCoordinates, name, debug,
    debug_directory, signal_dir, params, tensors, upper_border, signal_var,
    template_tensors)
```
This function is used to determine the points of intersection and blob to intersection point distances for all the stakes in an image. An intersection point will only be calculated for stakes that were determined to be valid in ```validate_stakes.py```. 

Three lines will be fitted to each stake and the median intersection coordinates used as the intersection point for that stake. The first step to fitting the lines is to determine the coordinates of the uppermost and lowermost reference blob/markers. The function is passed a list of coordinates (```boxCoords```) from the stake validation steps. The lowermost and uppermost blobs are retrieved as follows:

```python
for i, box in enumerate(boxCoords):
   ...
   validCoordinates = [t for t in box if t != False]
   bottomBlob = validCoordinates[0]
   topBlob = validCoordinates[len(validCoordinates)-1]
```

The centers of the uppermost and lowermost blobs are calculated. Using the two centers and the bottom left and bottom right coordinates of the stake bounding box, the intersection between a line passing through the center of the stake with the bottom stake boundary is calculated. 
```python
# get endpoint for line
# intersection of line between points on blob with line defining bottom of stake
x1, y1 = (lineIntersections((x0,y0), (x1,y1), (roiCoordinates[i][0][0][0],
    roiCoordinates[i][0][1][1]), tuple(roiCoordinates[i][0][1])))
x0, y0 = temp # start line from bottom blob
```

The length of the line is then calculated. Using the tensor the length is scaled to 1 point per mm. This ensures that the intersection criteria discussed in the functions above are consistent for all applications. 

Next, the edges of the stake are found using canny edge detection (```cv2.Canny()```) followed by Hough Line Transform (```cv2.HoughLinesP()```). 
- Lines are filtered so that only lines which lie in the region where the stake edge should be are kept (this is done using the coordinates of the bottom blob and the known width of the stake)
- Lines are filtered so that only vertical lines are kept
- Lines are filtered so that only lines which have a counterpart (on the other edge) which are separated by a distance equivalent to the stake width are kept
- The lowest coordinate is saved as ```lowest_edge_y``` and represents the lowest portion of the line signal that is identified as stake (based on its edges)

The lines are created using the centers of the blobs and the left and right edges. The function iterates through these three combinations mapping the intensity values along the lines. 
```python
lineVals = ndimage.map_coordinates(np.transpose(img), np.vstack((x,y))).astype(np.float32)
```

Next, the peaks and properties of the lines are determined using ```find_peaks()```. The index of the peak which likely contains the intersection point is then found using ```getPeakIndex()``` (see above). Once the appropriate peak has been determined, the intersection index can be found using ```getIntersectionIndex()``` (see above). Once the index has been found, the x and y values of the intersection point can be obtained. A plot of the intensity signal is then outputted. 

After the three intensity signals for a stake have been processed, the median intersection point is used as the intersection point for the stake. The blob to intersection point distances are then calculated using this median intersection point. Lastly, the stake intersections, distances and results are returned.

---
```python
def getIntersections(imgs, boxCoords, stakeValidity, roiCoordinates, img_names,
    debug, debug_directory, params, tensors, upper_border, imageSummary, signal_var,
    template_tensors)
```
This function is used to get the intersection coordinates and distances for an image set. The function returns dictionaries indicating the intersection coordinates for each stake in an image along with the distances from each reference blob/marker to this point. The function is called from ```snow_depth.py``` and doers not use a parallel pool. Hence, it is only used for small image sets. The intersection points and distances for each image is determined using ```intersect()```. Also, this function updates an individual image summary indicating the intersection coordinates for each stake in each image. 

---
```python
def unpackArgs(args)
```
This function is used to unpack arguments explicitly and call the intersect() function. It is used in conjunction with the parallel pool to perform multi-argument function calls within the pool.imap method.

---
```python
def getIntersectionsParallel(pool, imgs, boxCoords, stakeValidity, roiCoordinates,
    img_names, debug, debug_directory, params, tensors, upper_border, imageSummary,
    signal_var, template_tensors)
```
This function performs the same tasks as ```getIntersections()``` but makes use of a parallel pool to improve computation times when processing larger sets of images. This function is called from snow_depth.py when the number of images exceeds a defined threshold. 