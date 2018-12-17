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
This function is called when the user presses the "Continue" 