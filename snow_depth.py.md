## Purpose
This is the main file of the application that is executed by the user using ```python snow_depth.py```. This file contains calls to the functions inside the ```Include/``` directory.

## Overview
First the GUI window is opened, allowing the user to selecting settings for the "run". All parameters can be configured/change using the GUI.

```python
root = tk.Tk()
gui = GUI(root)
root.mainloop()

# get parameters
params = gui.getValues()
```

Next, the GUI parameters are unpacked and the summary dictionary is updated with the parameters. Two dictionaries are used to create summary files once the "run" has completed.

```summary = Map()``` this dictionary contains information related to the setup and the results of individual steps  
```individualSummary = Map``` this dictionary contains information about the processing of each image

The status of the datasets and deep learning model are also output to the user at this stage. After this, the appropriate directories are created to hold the program's output.

Next, if there are sufficient images to process and the user has not disabled parallel pool functionality, a parallel pool will be created using Python's multiprocessing package which uses 75% of available cores.

``` python
num_cores = float(cpu_count()) * 0.75
pool = Pool(int(num_cores))
```

Once these initial steps are completed, the processing of the images can begin.

### Step 1: Select Valid Images
- Filter out night images (cannot process these as stakes and intersection points are not fully visible)
- Select images from a date and time range if appropriate (if the user selected a range in the advanced menu of the GUI

### Step 2: Equalize Images
- Apply adaptive local histogram equalization to images along with colour balancing
- Value channel is increased while saturation is decreased to improve quality of registration
- The same equalization is done to the template image

### Step 3: Registration to Template
- The input images are registered to the selected template image using a 2 step alignment
  - First, the images are registered using ORB, a feature-based alignment method
  - Next, the feature based images are subjected to ECC alignment (intensity based)
  - ORB alignment handles the majority of the transformation (large shift) while the ECC alignment is used more so as a "fine-tuning" tool to ensure that the correlation being the images is maximized

### Step 4: Extract EXIF Data
- EXIF data is taken from images if possible to obtain the date and time of images

### Step 5: Overlay ROI on Images (Debug Only)
- This step is only executed if the user is running the application in debugging mode
- The stake and reference blob/marker bounding boxes selecting by the user in template creation are overlayed onto the input image prior to stake validation (this is purely a debugging tool and has no impact on the remainder of the algorithm)

### Step 6: Validate Stakes
- Using the stake and reference blob/marker roi from the template image, an algorithm is run to check which stakes are still standing (haven't been distorted)
- This is important as it is not beneficial to perform measurements on a stake which either is not longer present or is overlay distorted (bent, broken, etc.) and hence would give inconsistent results
- This step returns which stakes are valid in each image along with the coordinates of the reference blobs/markers which is later used to determine the blob to snow point distances

### Step 7: Determine Intersection Point
- Using the coordinates of the reference blobs/markers, three lines can be fitted along each stake (passing through the uppermost and lowermost blobs on each stake)
- The intensity signal along each line is processed to determine the point at which the stake meets the snow pack
- Once the three intersection points have been calculated, the median point is passed to the next function where the actual snow depth is calculated

### Step 8: Snow Depth Calculation
- Two snow depth measurements are calculated at this stage
  1. Using the change in the intersection point coordinates from the template image to the input image, the snow depth can be calculated in pixels. Using the tensor (or mm/px ratio) derived using the coordinates of the reference blobs/markers, this can be converted into a snow depth measurement in mm.
  2. Using the median change in blob to snow point distance measurement between the template and input image, an estimate of the snow depth can be calculated in pixels. Again, this value can be converted to mm using the tensor.
- The degree of agreement between the two measurements is suggestive of the quality of registration and the quality of the HSV filter/blob detection
  - The first measurement is entirely dependent on the quality of registration as it is a relative change in the coordinates of the intersection point
  - The second measurement is less dependent on the quality of registration since the blob to snow point distances can be calculated as long as the reference blobs/markers are within the "search windows" for each stake ("search windows" being dilated roi from the template)
  - However, the second measurement is dependent on the quality of the HSV filter as the center of each blob must be calculated to determine individual blob to snow point distances
  - Hence, if there is poor agreement between the two metrics, either the HSV filter is incorrect (or the blobs are difficult to filter such as in forest scenarios) or the quality of the registration is poor

### Step 8: Calculate Snow Depth
- Using the derived tensor (mm/px) and intersection point the snow depth for each stake can be calculated
- The snow depth in the image is taken to be the median of the individual snow depths
- At this stage, a plot of snow depth versus date is also generated along with an Excel file

### Step 9: Summary Report
- The last step is to generate the two summary files (global run summary and individual image summary)
- The two dictionaries are unpacked and the data within transferred to PDF documents which are available to the user 