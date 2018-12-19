## Purpose
This file contains functions which are responsible for balancing the colour in input images (i.e. correcting the white balance). Removing dominant hues from an image (particularly in forest environments) can improve the quality of registration and intersection algorithms.

This page will detail the functions in this file and their uses.

## Functions
```python
def applyMask(matrix, mask, fill_value)
```
This function is used to apply a mask to a matrix (i.e. cv2 image channel) with a specified fill_value. It is called from within ```applyThreshold()``` to apply thresholds to the image.

---

```python
def applyThreshold(matrix, low_val, high_val)
```
This function is used to apply a threshold to a matrix (i.e. cv2 image channel). Using this function the image can be saturated below the low percentile and above the high percentile.

---

```python
def balanceColour(img, percent)
```
This function is used to correct the colour balance of an image. This can be done by scaling the red, green and blue channels of an input image to cover the entire 0-255 scale, removing any dominant hues. By increasing the degree of colour correction, the colour in the output image will be more balanced.
