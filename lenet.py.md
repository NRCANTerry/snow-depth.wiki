## Purpose
This file contains the ```LeNet``` class which defines the convolutional neural network architecture and enables the application to compile, train and save neural network models. The models are saved to the AppData/models directory.

```python
class LeNet:
	def __init__(self, path, validSetPath, invalidSetPath):
```

A new model can be created by calling using the __init__ function shown above. For instance, to create a model deep learning model for blob recovery (in validate_stakes.py), the following call is made. 

```python
LeNet(model_path, vaildPath, invalidPath)
```

where ```model_path``` points to AppData/models, and ```validPath``` and ```invalidPath``` point to the directories where the valid (in this case blob) images are saved and the invalid (not blob) images are saved respectively

## Parameters
The __init__ function for the class is as follows:
```python
def __init__(self, path, validSetPath, invalidSetPath):
```

```path``` path where the .model file should be saved   
```validSetPath``` path to a directory containing valid training images  
```invalidSetPath``` path to a directory containing invalid training images  

## Overview
The neural network that is created is based on the LeNet architecture.
* consists of two sets of convolutional, activation and pooling layers
```python
# first set of CONV ==> RELU ==> POOL layers
model.add(Conv2D(20, (5, 5), padding="same",
	input_shape=shape))
model.add(Activation("relu"))
model.add(MaxPooling2D(pool_size=(2, 2), strides=(2, 2)))

# second set of CONV ==> RELU ==> POOL layers
model.add(Conv2D(50, (5, 5), padding="same"))
model.add(Activation("relu"))
model.add(MaxPooling2D(pool_size=(2, 2), strides=(2, 2)))
```

* followed by fully-connected layer and activation layer
```python
# FC ==> RELU layers
model.add(Flatten())
model.add(Dense(500))
model.add(Activation("relu"))
```

* lastly, there is another fully-connected layer and a softmax classifier
```python
# softmax classifier layers
model.add(Dense(classes))
model.add(Activation("softmax"))
```

The network is implemented using the Keras deep learning library for Python.