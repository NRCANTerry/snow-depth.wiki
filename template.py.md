## Purpose
This file contains the class that is responsible for running the template GUI window. All of the GUI for this application is built using tkinter.

This page will detail the functions used in the class.

## Functions
```python
def __init__(self, master)
```
This function creates the tkinter widgets used in the main template creation window and establishes the ```self.systemParameters``` dictionary which contains all of the specified and calculated parameters that are passed to ```addTemplate()``` in main.py.

```python
def getImage(self)
```
This function is called when the user presses "Select Template". A pop-up window allows them to select the image that they wish to use.

```python
def validate(self, new_text, entry_field)
```
This function is used to validate entries by the user into the tk.Entry widgets. Several of these widgets (equivalent to text fields) are used to obtain user input which is in numerical form. The validate method prevents the entry of characters into these fields.

```python
def fieldsFilled(self)
```
This function checks that all the required tk.Entry fields are not empty when the user presses the "Continue" button to begin selecting the stakes and reference blobs in the template image. If there are empty fields, the user will be notified via pop-up window that they cannot continue until all fields are filled.

```python
def generateTemplate(self)
```
This function is called when the user presses the "Continue" button in the template GUI. This function allows the user to select rectangles on the canvas (template image) which represent the stakes and reference blobs/markers. Using these coordinates, the regions of interest for the template image can be generated (i.e. coordinate locations of the stakes and their respective reference blobs/markers). 

```python 
def _on_mousewheel(self, event):
def _on_mousewheel_preview(self, event):
```
These two functions enable the user to use the mousewheel to scroll up and down when selecting the reference blobs on the template image canvas.

```python
def validateHeight(self, new_text)
```
This function is used to validate user input into the height tk.Entry widget which is visible when the user creates a no-snow template. By specifying the known height of their intersection point (i.e. clicking a point on the stake of a known height instead of estimating the intersection point) the user can obtain a more accurate reference intersection point. As with all tk.Entry widgets in the GUI which take numerical input only, user input into the height tk.Entry widget is validated using this function to prevent the input of invalid characters.

```python
def windowClick(self, event)
```
This function handles user click events on the canvas/image. When the user clicks on the canvas, this function will create a rectangle box using their last two click locations. This enables the user to select the stake and reference blob/marker bounding boxes.

```python
def undo(self)
```
This function allows the user to undo previous selections (for instance, to remove an improperly made stake bounding box). 

```python
def next(self, index = -1)
```
This function is executed after all rectangles in an image are selected. This happens after all the stakes are selected in the template image and once all reference blobs are selected in each cropped stake image. The function retrieves the rectangle coordinates and updates the coordinates list for the template image (which indicates where each stake is and which reference blobs correspond to it). The function also loads the next image to the canvas if necessary (i.e. loads a cropped image of the next stake so the user can continue selecting reference blobs/markers).

```python 
def calculateTensors(self)
```
This function is used to calculate the tensor for each stake given the coordinates of its reference blobs/markers.

```python
def adjustCoords(self, x0, x1, degree, status)
```
This function is used to adjust the start and end x-coordinates of the intersection signal lines (the three lines drawn down the stake to find the intersection point using signal analysis) towards the center of the stake. Doing so prevents the lines from going off the stake and returning invalid intersection points.

```python
def calculateIntersections(self)
```
This function is similar to ```intersect.py``` and is used to find the intersection of the snow pack with each stake in images where there is snow (in no-snow images the user manually selects this point).

```python
def undoIntersection(self)
```
This function is used to undo the user's intersection point selection (in no-snow template cases) allowing them to redo their selection.

```python
def windowClickIntersection(self, event)
```
This function handles window click events when the user is manually selecting the intersection point. When the user clicks the canvas to indicate where the snow/ground meets the stake, the x and y coordinates are saved.

```python
def createOverlay(self)
```
This function produces an overlay on the input template image showing where the user defined stake and reference blob/marker boundaries are, along with the tensors and intersection points for each stake in the image.

```python
def saveTemplate(self)
```
This function allows the user to save their template by updating all internal class variables and destroying the window allowing the ```addTemplate()``` function to process the data and save it appropriately.

```python
def getTemplate(self)
```
This is an accessor function called within ```addTemplate()``` within ```main.py``` which enables retrieval of the template image and calculated intersection points, tensors, distances, blob sizes, etc.

```python
def closeTemplateWindow(self)
```
This function handles closing of the template window through the "X" in the top right corner. The function closes all open windows and prevents the program from getting "hung up" at the template creation step. This also allows the user to cancel template creation mid-way without any issues. 

```python
def closePreviewWindow(self)
```
This function handles closing of the preview window which shows the template with overlay. This prevents the program from getting "hung up" at this stage.