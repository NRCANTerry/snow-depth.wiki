## Purpose
This file contains functions which are responsible for equalizing input images. The process of equalization involves performing local adaptive histogram equalization using ```cv2.createCLAHE()``` as well as correcting the brightness and saturation of images. This pre-processing improves the quality of registration (quality of feature-based matches increases) and intersection algorithms.

This page will detail the functions in this file and their uses.

## Functions
``` python
def brighten(img, val)
```
This function is used to increase the brightness and decrease the saturation of an input image. The image is converted to HSV (hue, saturation, value) colour space and then split into its respective channels. By increasing the value channel, the brightness of the image can be increased. By decreasing the saturation channel, the saturation can be decreased. These processes recover shadow detail and flatten the image colours which improves the quality of matches found by the registration algorithm.

---

```python
def equalizeHistogramColour(img, clip_limit, tile_size)
```
This function equalizes the histogram of colour images. First, the images are converted to LAB colour space and CLAHE (contrast limited adaptive histogram equalization) is applied on the L channel using the specified clip limit and tile size. Next, the image is run through the ```brighten()``` function.

---

```python
def equalizeHistogram(img, clip_limit, tile_size)
``` 
This function equalizes the histogram of grayscale images. First, the images are subjected to CLAHE (contrast limited adaptive histogram equalization). Next, the image is run through the ```brighten()``` function.

---

```python
def equalizeImage(img, clipLimit, tileSize, name, debug, debug_directory, params)
```
This function is used to perform equalization operations on images. 

```params``` contains parameters from the GUI for the bilateral filter operation

Two images are returned by this function:
1. ```img_eq_gray``` this is a grayscale image that is first subjected to a bilateral filter (keeps edges sharp) to remove background noise, then colour balanced using ```balanceColour()``` and finally equalized using ```equalizeHistogram()```
    - this denoised image will be used in feature based registration (using a denoised images results in fewer poor matches and improves the robustness of the registration algorithm)
2. ```img_eq``` this is a colour image that is subjected to the same operations as ```img_eq_gray``` except for ```equalizeHistogram``` since it is a colour image (run through ```equalizeHistogramColour```)
    - this image is not denoised and is used in ECC registration (using denoised images reduces the quality of intensity based registration)

---

```python
def equalizeTemplate(templatePath, clipLimit, tileSize, upperBorder, lowerBorder, params)
```
This function is used to crop and equalize a template image according to parameters specified by the user in the GUI. The template image associated with the profile run by the user is subjected to the same equalization operations as the input images to ensure the highest quality registration.

Again, two images are returned with one being denoised (and hence used in feature-based registration along with ```img_eq_gray```) and the other being solely equalized (and used in ECC registration with ```img_eq```)

---

```python
def equalizeImageSet(images_filtered, filtered_names, templatePath, upperBorder,
    lowerBorder, clipLimit, tileSize, debug, debug_directory_img,
    debug_directory_template, params)
```
This function is used to equalize a set of images. It is called from ```snow_depth.py``` and does not make use of a parallel pool. Hence, it is only used to equalize small sets of images.

Each image in the filtered set (```images_filtered```) is equalized using ```equalizeImage()```. Additionally, the provided template is equalized using ```equalizeTemplate()```.

---

```python
def unpackArgs(args)
```
This function is used to unpack arguments explicitly and call the equalizeImage() function. It is used in conjunction with the parallel pool to perform multi-argument function calls within the pool.imap method.

---

```python
def equalizeImageSetParallel(pool, images_filtered, filtered_names, templatePath,
    upperBorder, lowerBorder, clipLimit, tileSize, debug, debug_directory_img,
    debug_directory_template, params)
```
This function performs the same tasks as ```equalizeImageSet()``` but makes use a parallel pool to improve computation times when processing larger sets of images. This function is called from ```snow_depth.py``` when the number of images exceeds a defined threshold.