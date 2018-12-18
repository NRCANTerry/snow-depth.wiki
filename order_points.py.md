## Purpose
This file contains the function:

```python
def orderPoints(pts, numpy=True)
```

This function is used to order coordinate points and return in top-left, top-right, bottom-right, bottom-left order. This is necessary to ensure proper calculation of the tensor and intersection points. This function is called from '''imageValid()``` in ```validate_stakes.py``` to order the ```cv2.boxPoints()``` of the reference blob/marker. These are then added to the list of reference blob/marker coordinates and used for tensor calculation and fitting the intersection lines. 

## Parameters
```pts``` list of unordered bounding rectangle points
```numpy``` flag indicating whether to return a numpy array or python list

## Overview
First the points are sorted based on their x-coordinates
```python
xSorted = pts[np.argsort(pts[:, 0]), :]
```

Then the left-most points are sorted according to y-coordinates
```python
leftMost = leftMost[np.argsort(leftMost[:, 1]), :]
(tl, bl) = leftMost
```

Then thee bottom right and top right points are found
```python
D = dist.cdist(tl[np.newaxis], rightMost, "euclidean")[0]
(br, tr) = rightMost[np.argsort(D)[::-1], :]
```
Lastly, the points are returned in order
```python
if(numpy):
    return tl, tr, br, bl
else:
    return tl.tolist(), tr.tolist(), br.tolist(), bl.tolist()