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

```python
def fieldsFilledHSV(self)
```
This function is similar to the one defined above but is specified to the HSV range tk.Entry widgets. When the user elects to save an HSV range to the preferences file, this function is called to ensure that all required fields are filled in (i.e. all single range fields if a second HSV range is not selected, or all fields if a second HSV range is selected). This ensures that saved HSV ranges follow the same format and are all complete. 

```python
def toggleAdvancedOptions(self, status)
```
This function is called to open or close the advanced panel of the main GUI window. If the user clicks the arrow on the right of the main window, an advanced panel will open allowing the user to specify the types of output they would like and specify a date range for the images they would like to process.

```python
def checkImage(self, path)
```
This function is called to check whether a file is of image type. It is called in the ```selectDirectory()``` method to ensure that the user cannot select a folder which contains files which are not images. This is to ensure that the application does not crash in such scenarios and that important files are not accidentally modified.

```python
selectDirectory(self):
```
This function is called when the user presses the "Select" button in the main GUI. It opens the directory selector allowing the user to specify which folder contains the images they would like to process. Once the directory is selected, it is scanned using the ```checkImage()``` function to ensure that all of the files inside are of image type.

```python
def saveValues(self)
```
This function is called to save the inputted values and close the window. It is called when the user presses the "Run" button commencing the algorithm. The function saves all changes to the preferences file and destroys the GUI windows.

```python
def getValues(self)
```
This function is called immediately after ```saveValues()``` has been executed to retrieve the user specified parameters for the "run". The function checks to ensure that the window was closed via the ```saveValues()``` method and not through the "X" in the top right corner. If the latter is the case, the function will stop the execution of the algorithm.

```python
def updateSelections(self)
```
This function is used to update the appearance of the main GUI window based on the status of the "Second HSV Range" checkbox. Initially, the checkbox is not selected and the second HSV range widgets are grayed out and disabled to prevent user entry. If the checkbox is enabled, the widgets will be enabled again.

```python
def on_closing(self)
```
This function handles closing of the main GUI window via the "X" in the top right corner. It ensures that preferences are saved to the preferences.cfg file before the window is destroyed.

```python
def change_HSV_dropdown(self, *args)
```
This function updates the HSV values in ```self.systemParameters``` based on the user's selection via the dropdown menu.

```python
def change_Preferences_dropdown(self, *args)
```
This function updates the respective parameters in ```self.systemParameters``` based on the user's selection via the preferences/Settings dropdown menu.

```python
def getSavePageWidgets(self, master, pack=0)
```
This function returns the necessary widgets to build a save page such as the one that is opened when you save a profile or HSV range.

```python
def addHSVRange(self)
```
This function is used to get a name for an HSV range and save it to the preferences file.


```python
def getRemovePageWidgets(self, master, text, options)
```
This function returns the necessary widgets to build a remove page such as the one that is opened when you remove a profile, template or HSV range.

```python
def removeSavedHSVRange(self)
```
This function opens a remove menu and allows the user to select and remove a previously saved HSV range from the HSV dropdown menu and the preferences file.

```python
def resetBlobNet(self)
```
This function allows the user to reset the neural network for a specified template. This is done by removing the .model file from AppData/models and re-creating the necessary directory to save training files in AppData/training. The user may elect to reset the neural network for the template if the neural network is no recovering blobs correctly or misidentifying non-blob features as blobs. The application will resume saving training images and re-train the neural network with future input images.

```python
def addTemplate(self)
```
This function allows the user to create a template and save the appropriate parameters to the preferences files. Template creation is handled by the ```createTemplate``` class in template.py. 

```python
def removeTemplate(self)
```
This function is used to remove a template from the dropdown menu, the preferences file and the AppData directory.

```python
def createProfile(self)
```
This function launches the profile GUI window allowing the user to customize numerous parameters for each stage of the algorithm. Once the user has filled out the necessary fields, they may save the profile to the preferences file allowing them to use the settings on future "runs".

```python
def removeProfile(self)
```
This function is used to remove a profile from the dropdown menu and preferences file.

```python
def previewProfile(self)
```
This function is used to launch a window previewing the options and template in a specified profile. It may be used by user to ensure that a selected profile contains the template and settings they desire to use. 

```python
def previewProfile(self)
```
This function is used to launch a preview utility in which the user can determine the correct HSV range(s) for their images. The user can select an image (typically from the set they are wishing to process) and use the built-in sliders to refine the HSV range. Once this is complete, they may have the HSV range to the main GUI window where they can run the algorithm or save the HSV range then run the algorithm.