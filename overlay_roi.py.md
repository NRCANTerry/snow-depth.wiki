## Purpose
This file contains the function:
``` python
def overlay(imgs, templateIntersections, roiCoordinates, upperBorder, img_names, debug_directory):
```
This function is used in debugging and overlays the regions of interest (roi) gathered from the template onto the registered input images. The modified images are written to the "template-overlay" folder.

## Parameters
```imgs```  list of registered images

```templateIntersections```  list of lists where each element represents an intersection point for a stake in the template image
e.g. ```python
[[178.42783112624562, 1097.869934967484], [554.300475819305, 1097.3376688344172], [904.8536259280082, 1089.023511755878], [1256.387819658332, 1079.3616808404201], [1598.455227613807, 1064.025012506253]]

```


