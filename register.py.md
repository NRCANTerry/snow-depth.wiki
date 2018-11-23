register()
``` python
    Function to align image to template
    @param img image to be aligned
    @param name name of image to be aligned
    @param template the template image
    @param img_apply the image that registration will be applied to
    @param debug flag indicating whether to write debug images
    @param debug_directory_registered path where registered images are saved
    @param debug_directory_matches path where match images are saved
    @param dataset list containing registration mean and std dev
    @param dataset_enabled flag indicating whether the dataset is in use
    @param NUM_STD_DEV number of standard deviations away from the mean the
        MSE of the affine matrix can be
    @param max_mean_squared_error maximum magnitude of registration
    @type img cv2.image
    @type name string
    @type template cv2.image
    @type img_apply cv2.image
    @type debug bool
    @type debug_directory_registered string
    @type debug_directory_matches string
    @type dataset list(list(mean, std_dev, number), list(data))
    @type dataset_enabled bool
    @type NUM_STD_DEV int
    @type max_mean_squared_error float
    @return imgECCAligned the aligned image
    @return name the name of the image
    @return mean_squared_error the MSE for ORB feature alignment
    @return ORB_aligned_flag flag indicating whether image was ORB aligned
    @return affine_matrix the affine transformation matrix for ORB alignment
    @return ECC_aligned_flag flag indicating whether iamge was ECC aligned
    @return warp_matrix the affine transformation matrix for ECC alignment
    @rtype imgECCAligned cv2.image
    @rtype name string
    @rtype mean_squared_error float
    @rtype ORB_aligned_flag bool
    @rtype affine_matrix np.array
    @rtype ECC_aligned_flag bool
    @rtype warp_matrix np.array
```

validTransform
``` python
    @param MAX_ROTATION maximum allowed rotation
    @param MAX_TRANSLATION maximum allowed translation
    @param MAX_SCALING maximum allowed scaling
    @param matrix the generated transformation matrix
    @type MAX_ROTATION float
    @type MAX_TRANSLATION float
    @type MAX_SCALING float
    @type matrix np.array()
    @return whether the transformation is valid (won't destroy image)
    @rtype bool
```

getMaxError()
``` python
    Determine maximum mean squared error for non-initialized dataset
    @param MAX_ROTATION maximum allowed rotation
    @param MAX_TRANSLATION maximum allowed translation
    @param MAX_SCALING maximum allowed scaling
    @type MAX_ROTATION float
    @type MAX_TRANSLATION float
    @type MAX_SCALING float
    @return max_error the maximum mean squared error for a vaild registration
    @rtype float
```

updateDataset()
``` python
    @param dataset the dataset to be updated
    @param MSE_vals the mean squared error values
    @param dataset_enabled whether the dataset is enabled or not
    @type dataset list(list(mean, std_dev, number), list(data))
    @type MSE_vals  list(float)
    @type dataset_enabled bool
    @return dataset
    @rtype dataset list(list(mean, std_dev, number), list(data))
```

alignImages()
``` python
    @param imgs the images to be aligned
    @param template the template image to which the images are aligned
    @param img_names the corresponding names of the images
    @param imgs_apply the colour images that the transformation matrices are
        applied to
    @param debug_directory_registered the directory where registered images
        are written if debugging
    @param debug_directory_matches the directory where matches images
        are written in debugging
    @param debug flag indicating whether running in debugging mode
    @param dataset registration dataset
    @param dataset_enabled flag indicating whether registration dataset is
        enabled
    @param MAX_ROTATION maximum allowed rotation
    @param MAX_TRANSLATION maximum allowed translation
    @param MAX_SCALING maximum allowed scaling
    @param NUM_STD_DEV number of standard deviations away from the mean the
        MSE of the affine matrix can be
    @type imgs list(cv2.image)
    @type template cv2.image
    @type img_names list(string)
    @type img_apply list(cv2.image)
    @type debug_directory_registered string
    @type debug_directory_matches string
    @type debug bool
    @type dataset list(list(mean, std_dev, number), list(data))
    @type dataset_enabled bool
    @type MAX_ROTATION float
    @type MAX_TRANSLATION float
    @type MAX_SCALING float
    @type NUM_STD_DEV int
    @return registeredImages list of registered images
    @return dataset updated dataset
    @return images_names_registered names of registered images
    @rtype registeredImages list(cv2.image)
    @rtype dataset list(list(mean, std_dev, number), list(data))
    @rtype images_names_registered list(string)
```

unpackArgs()
```python
    @param args function arguments
    @type args arguments
    @return output of register function
    @rtype (imgAligned, name, MSE, ORBFlag, ORBMatrix, ECCFlag, ECCMatrix)
```

alignImagesParallel()
``` python
@param pool the parallel pool used for computing
    @param imgs the images to be aligned
    @param template the template image to which the images are aligned
    @param img_names the corresponding names of the images
    @param imgs_apply the colour images that the transformation matrices are
        applied to
    @param debug_directory_registered the directory where registered images
        are written if debugging
    @param debug_directory_matches the directory where matches images
        are written in debugging
    @param debug flag indicating whether running in debugging mode
    @param dataset registration dataset
    @param dataset_enabled flag indicating whether registration dataset is
        enabled
    @param MAX_ROTATION maximum allowed rotation
    @param MAX_TRANSLATION maximum allowed translation
    @param MAX_SCALING maximum allowed scaling
    @param NUM_STD_DEV number of standard deviations away from the mean the
        MSE of the affine matrix can be
    @type pool multiprocessing pool
    @type imgs list(cv2.image)
    @type template cv2.image
    @type img_names list(string)
    @type img_apply list(cv2.image)
    @type debug_directory_registered string
    @type debug_directory_matches string
    @type debug bool
    @type dataset list(list(mean, std_dev, number), list(data))
    @type dataset_enabled bool
    @type MAX_ROTATION float
    @type MAX_TRANSLATION float
    @type MAX_SCALING float
    @type NUM_STD_DEV int
    @return registeredImages list of registered images
    @return dataset updated dataset
    @return images_names_registered names of registered images
    @rtype registeredImages list(cv2.image)
    @rtype dataset list(list(mean, std_dev, number), list(data))
    @rtype images_names_registered list(string)
```