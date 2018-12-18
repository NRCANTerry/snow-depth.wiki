## Purpose
This file contains the function:
```python
def getDepths(imgs, img_names, intersectionCoords, stakeValidity, templateIntersections,
    upperBorder, tensors, actualTensors, intersectionDist, blobDistTemplate, debug, debug_directory,
    image_dates, imageSummary)
```

This function is used to calculate the snow depth and snow depth estimate for a set of images. The snow depth measurement is based off the change in the coordinates of the intersection point, while the snow depth estimate is based off the change in the blob to snow intersection distance (which is representative of the change in the length of the exposed stake).

## Parameters
```imgs``` list of images (used solely for debugging purposes)  

```img_names``` list of corresponding image file names  

```intersectionCoords``` list containing intersection coordinates for input images  

```stakeValidity``` list indicating which stakes in input images are valid  

```templateIntersections``` list containing intersection coordinates for template  

```upperBorder``` upper crop parameter  

```tensors``` tensors from template image  

```actualTensors``` tensors calculated for input images  

```intersectionDist``` list containing distances from blobs to intersection points for input images  

```blobDistTemplate``` list containing blob to intersection point distances from template  

```debug``` bool flag indicating whether output images should be saved  

```debug_directory``` directory where output images should be written  

```image_dates``` list containing dates of images extracted from EXIF data  

```imageSummary``` dictionary containing information about each run  

## Overview
This function outputs an xlsx sheet named ```snow-depths.xlsx```. 

The function iterates through the images
```python
for img_ in tqdm.tqdm(imgs):
```

and the stakes in the image
```python
for i, stake in enumerate(coords_stake):
```

If a stake is valid (from ```validate_stakes.py```) the snow depth and snow depth estimates will be calculated. The snow depth is based off the change in coordinates of the intersection point in the template image and the input image. 

```python
depth_change = ((templateIntersections[i][1] - upperBorder) - stake["average"][1]) * tensor
```

The snow depth estimate is based off the median change in the distance from each reference blob/marker center to the intersection point. 
```python
distances_stake = list()
for w, x in enumerate(intersection_dist_stake[i]):
if x != False:
    distances_stake.append((abs(blobDistTemplate[i][w]) - abs(x)) * tensor)
distance_estimate = statistics.median(distances_stake) if len(distances_stake) > 0 else 0
```

The depth and estimates are then added to the excel worksheet. This process is repeated for all stakes in the image. Once all depths and estimates have been calculated, the median depth and estimate for the image is calculated using the median of the depths and estimates for the stakes. 

```python
valid_depths = [x for x in depths_stake if x != False]
valid_estimates = [x for x in estimate_stake if x != False]

if(len(valid_depths) > 0):
    median = statistics.median(valid_depths)
    median_est = statistics.median(valid_estimates)
else:
    median = False
    median_est = False
```

This data is also added to the excel file and the summary file under snow depth calculation. Lastly, a plot of snow depth versus date is generated using the EXIF data from the images and the calculated snow depths and snow depth estimates. This is done using Python's matplotlib. 

```python
# generate plot
fig,ax = plt.subplots(1)
plt.plot(image_dates, median_depths)
plt.plot(image_dates, median_depths_est)
plt.gcf().autofmt_xdate()
plt.legend(['Median Depth', 'Median Estimate'], loc='upper left')
ax.set_xlabel("Date")
ax.set_ylabel("Snow Depth (mm)")
plt.xticks(rotation=75)
plt.tight_layout()
```