## Purpose
This file contains functions which are responsible for registering input images to a provided reference template. Registration is performed using an initial feature-based alignment (ORB) followed by a intensity-based alignment (ECC) to finalize the alignment. 

This page will detail the functions in this file and their uses.

## Functions
```python
def register(img, name, template, template_reduced_noise, img_apply, debug,
    debug_directory_registered, debug_directory_matches, dataset, dataset_enabled,
    NUM_STD_DEV, max_mean_squared_error, MAX_ROTATION, MAX_TRANSLATION, MAX_SCALING,
    params, misc_params)
```
This function is used to register input images to the reference template created in the template GUI. Images must be aligned/registered for stake validation and intersection since theses steps are based off the template stake and reference blob regions of interest. Registration is done in a two step process:

**1. Feature-based Registration (ORB)**  
```img``` equalized image that has been denoised using bilateral filter
```template_reduced_noise``` equalized template that has been denoised using bilateral filter

The keypoints and descriptors are computed for these two images.
```python
orb = cv2.ORB_create(nfeatures=params[0])
kp1, desc1 = orb.detectAndCompute(img, None)
kp2, desc2 = orb.detectAndCompute(template_reduced_noise, None)
```

The descriptors are then matched using a brute-force matcher
```python
bf = cv2.BFMatcher(cv2.NORM_HAMMING, crossCheck=True)
matches = bf.match(desc1, desc2)
```

Poor matches are then filtered out. This is very important as many of the matches (especially in forest environments) will be poor. The matches are filtered based of the distance between the coordinates in the input and template image with a maximum of 1000 matches used for determining the affine transformation matrix.

Once the transformation matrix has been calculated, it is checked against user defined maximum transformation criteria:  
```MAX_ROTATION``` -- maximum allowable rotation  
```MAX_TRANSLATION``` -- maximum allowable translation  
```MAX_SCALING``` -- maximum allowable image scaling  

If robust registration is in use, the affine transformation matrix will also be checked against a historical record of matrices to determine if it follows the trend. If the affine transformation is deemed to be non-destructive (i.e. is correct and won't destroy the image) it will be applied.

**2. Intensity-based Registration (ECC)**  
After the image has been aligned using ORB, the image is aligned again using ECC. This step can be thought of as a fine-tuning step to improve the quality of the registration. ECC is a much slower algorithm that ORB and does not rely on feature-based matching. Hence, it is good at making minor adjustments to image alignment but very slow and often ineffective at making larger adjustments (these are better handled by feature-based methods such as ORB). Thus, it is important that the feature-based alignment is accurate and successful (if the matches are of low quality, the image will not be feature aligned). 

To ensure the highest accuracy in the registration step of the algorithm, the template image should be taken from a time series close to the one that is being processed. This reduces the difference in scenery and camera shift between the template and input images, giving ORB a greater chance of success and improving the ECC alignment accuracy should ORB fail. 
  
Regardless, once ORB has completed (either successful or unsuccessful), the image will be registered using the ECC method. For this method two solely equalized images (not denoised) are used.  
```img_apply``` -- colour image that is registered using ORB and then converted to grayscale for use in ECC alignment  
```template``` -- template image that is equalized only  

The ECC method will first attempt to register the ORB aligned image to the template. If the ECC alignment algorithm throws an error (couldn't converge) this exception is handled and alignment will be re-attempted using the original (non-ORB aligned) images. 

Again, once the transformation matrix has been derived, it will be checked in a similar manner to the ORB transformation matrix. Lastly, if SSIM (Structural Similarity Index) is selected, the ECC and ORB registered images will be compared to the template and the image with the highest similarity to the template image will be used (this helps in cases where the ECC algorithm makes the alignment worse, but should only be used in those cases).

Lastly, this function returns the aligned image along with the affine matrices.

---

```python
def validTransform(MAX_ROTATION, MAX_TRANSLATION, MAX_SCALING, matrix)
```
This function is used to verify whether an affine transformation matrix is within the maximum transformation boundaries specified by the user. The affine matrix (```matrix```) is broken down into its components and checked against the criteria.

---

```python
def getMaxError(MAX_ROTATION, MAX_TRANSLATION, MAX_SCALING)
```
This function calculates the maximum mean squared error given the user's maximum transformation criteria. This metric is used to check affine transformation matrices in ```register()```.

---

```python
def updateDataset(dataset, MSE_vals, dataset_enabled)
```
This function is used to update the dataset (history of registrations) after a series of registrations have been completed. It is provided with the mean squared errors of the successful registrations and proceeds to either update the mean and standard deviation (of an initialized dataset) or append the values to the dataset (non-initialized dataset).

---

```python
def alignImages(imgs, template, template_reduced_noise, img_names, imgs_apply,
    debug_directory_registered, debug_directory_matches, debug, dataset,
    dataset_enabled, MAX_ROTATION, MAX_TRANSLATION, MAX_SCALING, NUM_STD_DEV, params,
    imageSummary, misc_params)
```
This function is used to align a series of images to the provided reference template. It is called from ```snow_depth.py``` and does not use a parallel pool. Hence, it is only used for small image sets. Each input is registered using the ```register()``` function and a list of registered images is returned.

---

```python
def unpackArgs(args)
```
This function is used to unpack arguments explicitly and call the register() function. It is used in conjunction with the parallel pool to perform multi-argument function calls within the pool.imap method.

---

```python
def alignImagesParallel(pool, imgs, template, template_reduced_noise, img_names,
     imgs_apply, debug_directory_registered, debug_directory_matches, debug, dataset,
    dataset_enabled, MAX_ROTATION, MAX_TRANSLATION, MAX_SCALING, NUM_STD_DEV, params,
    imageSummary, misc_params)
```
This function performs the same tasks as ```alignImages()``` but makes use of a parallel pool to improve computation times when processing large sets of images. This function is called from ```snow_depth.py``` when the number of images exceeds a defined threshold. 