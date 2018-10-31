## Purpose
This is the preferences file that is used to store data in between runs of the snow depth utility. This page will detail the data that is stored in the preferences file and how it is accessed.

## HSV Ranges
In the main GUI window the user has the option to save HSV ranges and later access them using a specified name. When the user elects to save an HSV range the GUI class writes a list to the preferences file in the following format:

```python
[(lowerHSV1), (upperHSV1), (lowerHSV2), (upperHSV2)]
```

where lowerHSV2 and upperHSV2 are optional (second HSV range is not always required. For instance an entry in the preferences file may appear as:

```python
red = [( 0,50,50),( 10,255,255),(160, 50, 50),(180,255,255)]
```

where [0,50,50] to [10,255,255] is the first range and [160,50,50] to [180,255,255] the second.

## Profiles
In the main GUI window the user must create a profile in order to run the snow depth utility. A profile contains the following information:
* ```Lower Border (pixels)```
  * crop that is applied to the lower section of the image (to remove metadata)
* ```Upper Border (pixels)```
  * crop that is applied to the upper section of the image (to remove metadata)
* ```Template name```
  * name of template that is used in the profile
* ```Clip Limit```
* ```Tile Size```
  * parameters used in equalization (see https://www.mathworks.com/help/images/ref/adapthisteq.html)

When the user elects to save a profile the GUI class writes a list to the preferences file in the following format:

```python
[lowerBorder, upperBorder, templateName, clipLimit, tileSize1, tileSize2]
```

where tile size is (tileSize1, tileSize2).

## Template Coordinates
After template creation, the main GUI class writes the region of interest (roi) coordinates to the preferences file. The roi for a template are stored in the following format:

```python
[[stake[roi[point1[x,y],point2[x,y]]...]...]
```

The template coordinate list is composed of a series of lists. There is a list for each stake in the template image (i.e. if there are 5 stakes in the image, ```len(templateCoordinates) = 5```). 

Within each of these lists are a number of lists each of which contains the roi for a feature on the stake. The first element of the list contains the coordinates of the stake in the template in the format ```[point1[x,y], point2[x,y]]``` where point1 is the upper left coordinate of the bounding rectangle and point2 the lower right coordinate. The remaining elements of the list are the coordinates of the reference blobs on the stake in the same format.

## Template Intersections
After template creation, the main GUI class writes the coordinates of the intersection points to the preferences file. The intersection coordinates are stored in a list of lists where each element represents an intersection point for a stake in the template image. For example the list may appear as below where they are five sets of intersection points (five stakes in the template image).

```python
[[178.42783112624562, 1097.869934967484], [554.300475819305, 1097.3376688344172], [904.8536259280082, 1089.023511755878], [1256.387819658332, 1079.3616808404201], [1598.455227613807, 1064.025012506253]]
```

## Template Images
After template creation, the main GUI class writes an unmarked and marked version of the provided template image to the /templates folder. The template images portion of the preferences file stored the paths to the template images. The paths are used to import the template images prior to registration.

### Template Tensors
During template creation the tensor (mm to pixel ratio) for each stake is calculated using the precise coordinates of the reference blobs provided by the user. The main GUI class writes a list containing the tensor for each stake to the preferences file. The format is as follows:

``` python
[tensor1, tensor2, tensor3, tensor4, tensor5, etc.]
```
where each tensor corresponds to a stake in the template image.

## Template Blob Sizes
During template creation, the sizes (area) of the reference blobs are recorded and a range is derived. This range of contour areas is used in check_stakes.py to determine whether blobs are valid. The blob sizes are written to the preferences file in the following format:

``` python
[stake1[blobSizeLower, blobSizeUpper], stake2[blobSizeLower, blobSizeUpper], ...]
```

## Template Registration Dataset
