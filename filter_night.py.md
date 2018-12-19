## Purpose
This file contains functions which are responsible for selecting the appropriate images to process. Images are filtered on two criteria.
1. Night images cannot be processed since the reference blobs/markers and intersection points cannot always be seen
2. Images outside of the time and date range is specified will not be processed

This page will detail the functions in this file and their uses.

## Functions
```python
def calculate_weighted_means(data)
```
This function is used to calculate the weighted means for the histogram data and returns the weighted means for the red, green and blue channels. If an image is taken during the daytime, the weighted means for the r, g, and b channels will have different weighted means. However, for night time images, the maximum difference between the weighted means of the channels will be small. Hence, the difference between the weighted means of the three channels will be used to filter out night images in ```isDay()```

---

```python
def get_histogram(img)
```
This function is used to calculate the histogram of an input image so that the weighted means can be determined and used as a filter for night time images.

---

```python
def isDay(img, name)
```
This function is used to determine whether an image is taken during the day or not. It makes calls to ```calculate_weighted_means()``` and ```get_histogram()``` to determine the maximum difference between the weighted means of the r, g and b channels in an input image. If the delta is greater than a pre-defined threshold, the image is considered day.

---

```python
def filterNight(directory, upperBorder, lowerBorder, dateRange, imageSummary)
```
This function is used to select images to process and return a filtered list of images. It is called from ```snow_depth.py``` and does not use a parallel pool. Hence, it is only used for small image sets. For each input image, the date is obtained from its EXIF data. If a date range has been defined, the date will be checked against this range. Furthermore, the image will be run through the ```isDay()``` function to verify that it is a daytime image. Lastly, if the image size is larger than 4k (3840 x 2160) it will be resized to these dimensions to improve processing time.

---

```python
def unpackArgs(args)
```
This function is used to unpack arguments explicitly and call the ```isDay()``` function. It is used in conjunction with the parallel pool to perform multi-argument function calls within the ```pool.imap``` method.

---

```python
def filterNightParallel(pool, directory, upperBorder, lowerBorder, imageSummary)
```
This function performs the same tasks as ```filterNight()``` but makes use of a parallel pool to improve computation times when processing large sets of images. This function is called from ```snow_depth.py``` when the number of images exceeds a defined threshold. However, this function does not handle date range filtering as the computational cost of running such a high number of images through a parallel pool to simply check if they are in a date range is too expensive (faster using single core function).