## Purpose
This file contains functions which are responsible for determining which stakes in an image are valid along with the actual coordinates of the reference blobs/markers and the tensor (mm/px) for each stake. These details are later used to determine the intersection points and snow depths. 

This page will detail the functions in this file and their uses.

## Functions
```python
def getActualCoords(dilatedCoords, upper_border)
```
This function is used to get the undilated coordinates from template roi. When a template is created, the user specifies the coordinates of each reference blob/marker. In order to form a "search window" in which a reference blob/marker can be searched for in an input image, this square/rectangle (that the user specified) is enlarged. This function takes the dilated coordinates and returns the original coordinates that were specified by the user. It is used to get the blob coordinates of reference markers/blobs identified using the deep learning neural network. Since the reference blob/marker could not be found using the HSV filter, the template reference marker/blob coordinates must be used but must be run through ```getActualCoords()``` to determine the actual coordinates of the reference blob and not those of the "search window".

---

```python
def roiValid(coordinates, blobs)
```
This function is used to determine if a randomly sample roi intersects with any blobs. When the deep learning neural network is being trained, positively identified blobs (using the HSV filter) are saved to the training folder. However, negative training samples are also required. The validation algorithm generates random boxes throughout the images that could be used as negative training samples. However, it is important that these samples don't intersect with any blobs or the training weights could be improper. Thus, randomly sampled roi are run through ```roiValid()``` to ensure that they don't conflict with any existing blobs and thus represent proper negative training data.

---

```python
def imageValid(img_, coordinates, hsvRanges, blobSizes, upper_border, debug, name,
    debug_directory, dataset, dataset_enabled, NUM_STD_DEV, validPath, invalidPath,
    model, modelInitialized, validIndex, invalidIndex, flattened_list, DLActive)
```
This function is used to determine which stakes in an image are valid. This process of validation is important as attempting to measure intersection points where there is no longer a stake or the stake has been deformed could lead to skewed measurements. At least 2 valid blobs are required on a stake for it to be valid. This function iterates through the "search windows" on each stake looking for a contour of approximately the same size as the blob specified in the template. Furthermore, once all the reference blobs/markers have been identified, their coordinates are used to calculate a tensor (mm/px ratio) for each stake that will be used to convert pixel snow depths into standard units (mm).

The function iterates through each stake
```python
for j, stake in enumerate(coordinates):
```

and each "search window" in each stake
```python
for i, rectangle in enumerate(stake):
```

and looks for a single contour of appropriate size in the image which is subjected to a user specified HSV filter. This contour represents the reference blob/marker. If a single positive contour is found, the coordinates of the reference blob/marker are saved, and it is marked as valid. 

If a positive contour cannot be found, but a deep learning network is trained for the template, the "search window" image will be run through the neural network using ```classify()``` and marked as valid if the neural network confirms it is a reference blob/marker. However, the coordinates of the blob will not be saved since the HSV filter failed. Instead, the adjusted template coordinates (run through ```getActualCoords()```) will be saved.

Next, once all the "search windows" have been checked, the stakes will be validated based off how many positive reference blobs/markers were found (2 minimum for valid stake). The tensors for each valid stake will then be calculated using the coordinates of the reference blobs/markers.

Lastly, the highest and lowest positive reference blobs/markers will be saved and will later be used in ```intersect.py``` to fit a line along the stake which will be processed to find the intersection point.

---

```python
def getModelData(validPath, invalidPath, coordinates)
```
This function is used to get the training image indices and a flattened list of coordinates. The training images for a template are saved to AppData/training and are named using a number. This function reads the images in the ```validPath``` and ```invalidPath``` and finds the filenames with the highest number which corresponds to how many training images are in each folder. Lastly, a flattened list of reference blob/marker coordinates is formed. This is necessary in ```roiValid()``` to check the randomly sampled roi against the coordinates of all known reference blobs/markers.

---

```python
def updateDatset(dataset, tensor_vals, dataset_enabled):
```
This function updates the tensor dataset (history of tensors) for each stake based on the calculated tensors for a set of images. It is provided with the calculated tensors and proceeds to either update the mean and standard deviation (of an initialized dataset) or append the values to the dataset (non-initialized dataset). The tensor dataset is used to eliminate stakes whose tensors don't match the historical trend (indicating a stake that is deformed and thus should be measured).

---

```python
def getValidStakes(imgs, coordinates, hsvRanges, blobSizes, upper_border, debug,
    img_names, debug_directory, dataset, dataset_enabled, NUM_STD_DEV,
    training_path, model_path, DLActive, imageSummary)
```
This function is used to determine which stakes in a series of images are valid. As mentioned above, at least two reference blobs/markers must be detected in the template generated "search windows" for a stake to be considered valid. The function returns a dictionary indicating which stakes in each image are valid. The function is called from ```snow_depth.py``` and does not use a parallel pool. Hence, it is only used for small image sets. Each input is validated using ```imageValid()``` and a dictionary indicating which stakes in each image are valid is returned.

Lastly, if after the images are validated there are sufficient training images to train a neural network model, this function will create a new neural network using ```LeNet(model_path, validPath, invalidPath)``` and have it saved to AppData/models.

---

```python
def unpackArgs(args)
```
This function is used to unpack arguments explicitly and call the imageValid() function. It is used in conjunction with the parallel pool to perform multi-argument function calls within the pool.imap method.

---

```python
def getValidStakesParallel(pool, imgs, coordinates, hsvRanges, blobSizes, upper_border,
    debug, img_names, debug_directory, dataset, dataset_enabled, NUM_STD_DEV,
    training_path, model_path, DLActive, imageSummary)
```
This function performs the same tasks as ```getValidStakes()``` but makes use of a parallel pool to improve computation times when processing larger sets of images. This function is called from ```snow_depth.py``` when the number of images exceeds a defined threshold. 