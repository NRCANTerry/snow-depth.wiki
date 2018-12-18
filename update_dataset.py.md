## Purpose
This file contains functions which are responsible for initializing datasets and writing changes in datasets to the ```preferences.cfg``` file. Two datasets are used in the application.

**1. Registration dataset**
- Tracks the mean squared error of the affine transformation matrix 
- Once 50 registrations are completed, a dataset is initialized
- The MSE of new affine transformation matrices are compared against the dataset to determine is a registration follows the historical trend
- If it does not fall within the specified number of standard deviations away from the mean, the registration will not be applied

**2. Tensor dataset**
- This dataset contains an individual dataset for each stake in the template image
- Tracks the tensor for each stake in the template image
- Once 50 tensor calculations are completed, a dataset for the stake is initialized
- The tensors of new stakes in ```validate_stakes.py``` are compared against the dataset to determine if the tensor follows the historical trend
- If it does not fall within the specified number of standard deviations away from the mean, the corresponding stake will be marked as invalid

The two functions in this file are responsible for initializing and writing the two datasets described above to the ```preferences.cfg``` file.

## Registration Dataset
```python
def createDataset(template_name, dataset, dataset_enabled)
```
This function is used to initialize the dataset of registration matrices (mean squared error). The dataset itself is updated in ```updateDataset()``` in ```register.py```. If the dataset is not initialized but now has more than 50 MSE's appended to it, this function will determine the mean of a 25% trimmed set. If the dataset is already initialized, nothing will be done. The dataset is then written to the config file using ConfigParser().

## Tensor Dataset
```python
def createDatasetTensor(template_name, dataset, dataset_enabled)
```
This function is used to initialize the tensor dataset which tracks the calculated tensors for each stake. The dataset itself is updated in ```updateDatset()``` in ```validate_stakes.py```. If the dataset is not initialized but now has more than 50 tensors appended to it, this function will determine the mean of a 25% trimmed set. If the dataset is already initialized, nothing will be done. The dataset is then written to the config file using ConfigParser().
