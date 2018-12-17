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