## Purpose
This file contains the class that is responsible for running the majority of the GUI functions (other than template creation and management which is handled by the template window class). All of the GUI for this application is built using tkinter. 

The page will detail the functions used in the class and the interaction of the GUI with the main python file (snow_depth.py).

## Preferences
One of the main advantages of the snow depth utility is its ability to store data such as templates, profiles and measurements between runs. Preferences management is done using the ConfigParser module in Python. The GUI classes read and write to "preferences.cfg" (this file is created when the GUI first runs).

For more information on the preferences file and the data it contains please see:
[preferences.cfg](https://github.com/NRCANTerry/snow-depth/wiki/preferences.cfg)

## Functions
```python
def __init__(self, master)
```
This function creates the tkinter widgets used in the main GUI window and establishes the ```self.systemParameters``` dictionary which contains all of the user specified parameters that are passed to snow_depth.py.

```python
def validate(self, new_text, entry_field, index, divisor=1.0)
```
This function is used to validate entries by the user into the tk.Entry widget. Several of these widgets (equivalent to text fields) are used to obtain user input which is in numerical form. The validate method prevents the entry of characters into these fields, preventing any unexpected actions later on in the application.

```python
def validateAdvanced(self, new_text, index)
```
This function is equivalent to the function defined above, but is specified tk.Entry widgets in the advanced panel (which can be opened by clicking the arrow on the right of the main GUI window). Here the user can enter date and time ranges for the images they would like to process. This function not only prevents the entry of characters but ensures that the time entries are in the correct range (i.e. [0, 23] for hours and [0, 59] for minutes).

```python
def fieldsFilled(self, directory = True)
```
This function checks that all the required tk.Entry fields are not empty when the user presses the "Run" button to start processing the images. If there are empty fields, the user will be notified via a pop-up window that they cannot start until all fields are filled

``python
