## Purpose
This file contains the function

```python
def getTensor(ptA, ptB, distance)
```

This function is used to determine the tensor for a stake given two points and an actual distance. A tensor is a ratio of mm to pixels for a given stake and is used to convert pixel distances (snow depths) to standard units (such as mm). By dividing the known distance (in mm) by the pixel distance, a tensor can be calculated. It is called from ```imageValid()``` in ```validate_stakes.py``` to determine the tensor for each stake in an image.

## Parameters
```ptA``` coordinates of first point on stake
```ptB``` coordinates of second point on stake
```distance``` actual distance between the two points (in mm)

## Overview
The function calculates the pixel distance between the two points
```python
dist_px = sqrt((ptB[0] - ptA[0])**2 + (ptB[1] - ptA[1])**2)
```

and returns the tensor
```python
return float(distance / dist_px)
```