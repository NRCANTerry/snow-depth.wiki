## Purpose
This file contains the function:
``` python
def overlay(imgs, templateIntersections, roiCoordinates, upperBorder, img_names, debug_directory):
```
This function is used in debugging and overlays the regions of interest (roi) gathered from the template onto the registered input images. The modified images are written to the "template-overlay" folder.

## Parameters
```imgs```  list of registered images

```templateIntersections```  list of lists where each element represents an intersection point for a stake in the template image. For example the templateIntersections list may appear as below where there are five sets of intersection points.
```python
[[178.42783112624562, 1097.869934967484], [554.300475819305, 1097.3376688344172], [904.8536259280082, 1089.023511755878], [1256.387819658332, 1079.3616808404201], [1598.455227613807, 1064.025012506253]]
```

```roiCoordinates``` list of lists of coordinates. The format is as follows:
```python
[[stake[roi[point1[x,y],point2[x,y]]...]...]
```

```upperBorder``` crop of upper border (typically to remove metadata). This is required as the roi coordinates correspond to a no crop image.

```img_names``` list of non-night image names corresponding to the images in the ```imgs``` list. Used to generate write files and update progress bar.

```debug_directory``` used to determine which directory the images should be written to
