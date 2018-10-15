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

## Overview

The function iterates through the images
``` python
for count, img_ in enumerate(imgs):
```

and iterates through the stakes in each image.
``` python
for j, stake in enumerate(roiCoordinates):
```

The intersection point from the templateIntersections list is overlayed.
``` python
cv2.circle(img_write, (int(templateIntersections[j][0]),
    int(templateIntersections[j][1] - upperBorder)), 5, (0,255,0), 3)
```

Afterwards, each roi box (representing a blob on the template stake) is overlayed.
``` python
for i, rectangle in enumerate(stake):
    # stake itself
    if(i == 0):
        cv2.rectangle(img_write, (rectangle[0][0], rectangle[0][1]-upperBorder),
            (rectangle[1][0], rectangle[1][1]-upperBorder), (0, 0, 255), 3)
    # blobs
    else:
    cv2.rectangle(img_write, (rectangle[0][0], rectangle[0][1]-upperBorder),
        (rectangle[1][0], rectangle[1][1]-upperBorder), (0, 255, 0), 3)
```

Lastly, the image is written to the provided debug directory
``` python
cv2.imwrite(debug_directory + img_names[count], img_write)
```