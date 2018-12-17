## Purpose
This file contains the ```classify()``` function that is called by the application to classify an image using a pre-trained neural network. It is used within validate_stakes to recover reference blobs/markers that could not be identified using the HSV range(s). 

```python
def classify(img, model):
```

## Parameters
```img``` the image to be classified
```model``` the loaded model to be used for classification

## Overview
First, the image is pre-processed by resizing the image and scaling it to the range [0, 1], converting it to an array and adding an extra dimension.

```python
img = cv2.resize(img, (28, 28))
img = img.astype("float") / 255.0
img = img_to_array(img)
img = np.expand_dims(img, axis=0)
```

Next, the image is classified and the results returned.\
```python
(notValidPct, validPct) = model.predict(img)[0]

# determine valid / notValid
valid = True if validPct > notValidPct else False
prob = validPct if valid else notValidPct

# return validity and probability
return valid, prob
```