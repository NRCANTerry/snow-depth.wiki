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
* ```Registration Parameters```
   * ```Number of ORB Features```
     * Maximum number of features the ORB algorithm will look for in an image
   * ```ORB Threshold (%)```
     * How aggressive the registration algorithm filters out feature based matches
     * The lower this number, the fewer and higher quality matches will be used
   * ```ECC Threshold (w/ ORB)```
     * Threshold of ECC algorithm if the image was be feature aligned
   * ```ECC Iterations (w/ ORB)```
     * Number of Iterations the ECC algorithm will run for if the image was feature aligned
   * ```ECC Threshold (no ORB)```
     * Threshold of ECC algorithm if the image could not be feature aligned (i.e. ORB Failed)
   * ```ECC Iterations (no ORB)```
     * Number of Iterations the ECC algorithm will run for if the image could not be feature aligned (i.e. ORB Failed)
   * ```Use SSIM Option```
     * If selected, the algorithm will compare the structural similarity of the feature (ORB) and intensity (ECC) aligned images and choose the one with the greatest similarity to the template as the registered image (see http://scikit-image.org/docs/dev/auto_examples/transform/plot_ssim.html)
   * ```Use Robust Registration Option```
     * If selected, the registration algorithm will compare the transformation matrix to a historical dataset and filter out transformations that do not follow the trend
   * ```Mode (Feature and Intensity, Feature Only, Intensity Only)```
     * Mode that should be used to perform registration (Feature being ORB and Intensity being ECC)
* ```Intersection Parameters```
   * ```Peak Height```
     * Minimum height (intensity) of a peak in the intensity signal for it to be considered as snow
   * ```Peak Threshold (%)```
     * The percentage of the maximum intensity point that is the minimum snow threshold (i.e. if the maximum intensity in the signal is 255 and the peak threshold is 0.5, all values above (255 * 0.5 = 127.5) will be considered snow)
   * ```Min Threshold```
     * Minimum intensity value for a point to be considered as snow
   * ```Stake Coverage (%)```
     * How much of the intensity signal should be identified as the stake before the intersection point (recommended at 50%)
   * ```Snow Coverage (%)```
     * How much of the intensity signal should be identified as snow after the intersection point (recommended at 50%)
   * ```Use Robust Intersection Option```
     * If this option is checked, the application will use Canny Edge detection and Hough Line Transform to estimate the stake boundaries. The stake boundaries will be used to refine the intersection point estimate.
* ```Option to use Deep Learning```
  * If this option is checked, the application will train a neural network as images are processed and use it to recover reference markers that are not detected using the HSV filter(s)
* ```Bilateral Filter Parameters (for Equalization)```
  * Diameter, sigmaColour and sigmaSpace (see https://docs.opencv.org/2.4/modules/imgproc/doc/filtering.html?highlight=bilateralfilter#bilateralfilter)
* ```Option to use Parallel Pool```
  * If this option is checked, the application will automatically use a parallel pool for computation if it will decrease processing time

When the user elects to save a profile the GUI class writes a list to the preferences file in the following format:

```python
[lowerBorder, upperBorder, templateName, clipLimit, tileSize1, tileSize2, ORB Features, ECC Threshold w/ ORB, ECC Iterations w/ ORB, ECC Threshold no ORB, ECC Iterations no ORB, Registration Mode, Peak Height, Peak Threshold, Min Threshold, Stake Coverage, Snow Coverage, Deep Learning Flag, SSIM Flag, Robust Registration Flag, Robust Intersection Flag, Diameter, sigmaColour, sigmaSpace, Use Parallel Pool Flag]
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
During template creation a dataset is established for the template. This dataset tracks the magnitude of the registration required to align input images with the template. This magnitude is calculated using the mean squared error of the derived affine transformation matrix (ORB feature alignment) compared to a zero transformation matrix. As images are processed the dataset will begin to grow. The format is as follows:

```python
[[mean, standard deviation, number images], [MSE1, MSE2, MSE3...]]
```

where MSE represents mean squared error. For the first 50 images that are processed using the template, the MSE for each image will be appended to the second list element. Once 50 or more images have been processed the mean and standard deviation from a trimmed set of the data (25% trim) will be determined and kept updated with further iterations of the algorithm. Once the dataset is established, the affine matrices calculated for new images are checked to see if they fall between "n" standard deviations from the mean (n is specified by the user during template creation).

## Tensor Dataset
The tensor dataset shares the same concept as the template registration dataset where 50 sets of data are gathered before the mean and standard deviation of that data is determined and updated with future iterations. The tensor for each stake is used as the data item in this case and as such there are numerous datasets within the tensor dataset (equal to the number of stakes in the template image). The format is as follows:

```python
[dataset1[[mean, standard deviation, number images], [tensor1, tensor2, ...]], dataset2[[[mean, standard deviation, number images], [tensor1, tensor2, ...]]]
```

Again, 50 images must be processed before initialization of the dataset and afterwards the tensors of input images are compared against the dataset to verify that the stakes are still standing (not deformed in a way that would reduce the 
accuracy of the snow depth calculation).

## Template Blob Distances
When a template is generated, the user specifies the locations of the reference blobs/markers on the stakes and the intersection point is either selected or calculated. Using these coordinates, the distances from the center of each marker to the intersection point is calculated for each marker on each stake. The measurements are then repeated for each input image. The difference in the distance from the center of a blob to the intersection point is used to derive an estimate of the snow depth which is not reliant on the quality of registration. Hence, the difference between the snow depth derived in this manner and the snow depth calculated using the change in intersection point coordinates can be used to assess the quality of registration and blob detection. The format is as follows:

``` python
[stake1[distance1, distance2, distance3,...], stake2[distance1, distance2, distance3,...], ...]

```

## Template Settings
When a template is generated, the user specifies the maximum standard deviation for the registration and tensor datasets (this is the "n" alluded to in the Template Registration Section). Furthermore, they provide the maximum acceptable transformations of an input image (in the form of maximum rotation, translation and scale). A list containing this data is written to the preferences file under the template settings section. The format is as follows:

```python
[STD DEV registration, STD DEV tensor, max rotation, max translation, max scaling]
```

The maximum transformation parameters are used to generate an affine matrix which represents the maximum allowable warp that may be applied during registration. The mean squared error of this matrix is determined and used to filter out bad registrations prior to the initialization of the template registration dataset.