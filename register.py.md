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