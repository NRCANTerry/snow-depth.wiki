## Purpose
This file contains functions which are responsible for unpacking the two summary dictionaries used in the program and outputting PDF summaries. Two summary files are created:
- ```summary.pdf``` - contains global run details
- ```image_summary.pdf``` - contains details about each image at each stage

This page will detail the functions in this file and their uses. 

## Functions
```python
def insertHeader(string)
```
This function is used to indicate when a header should be inserted in the ```summary.pdf``` file. The headers are stored inside a dictionary:
```python
headers = {
    "Lower HSV 1": "General",
    "Filtering Time": "Image Selection",
    "Equalization Time": "Equalization",
    "Registration Time": "Registration",
    "Check Time": "Stake Verification",
    "Intersection Time": "Intersection",
    "Calculation Time": "Depth Calculation"
}
```

which indicates the header locations and header texts (the keys indicate the text before which the header should be placed, and the values the header text).

Each line that is written to the PDF file is run through this function. If the string is in ```headers.keys()```, this function will indicate that a header should be written.

---

```python
def getHeader(string)
```
This function is used to retrieve the header text once it is known that a header should be inserted. If the input string is in ```headers.keys()``` the value that corresponds with that key will be returned.

---

```python
def insertIndividualHeader(string)
```
This function is used to indicate when a header should be inserted in the ```image_summary.pdf``` file. The headers are stored inside a list:
```python
individualHeaders = []
```

which is updated when the ```individualSummary``` dictionary is unpacked. The ```individualSummary``` dictionary has image names as keys and a dictionary of relevant information as values. In ```generate()``` the dictionary is unpacked and the image names are appended to ```individualHeaders```. 

Each line that is written to the PDF file is run through this function. If the string is "Valid Image" (the first piece of information about each image, this function will indicate that a header should be written (i.e. the function indicates that a header should be written when information pertaining to a new image is written to the file).

---

```python
def getIndividualHeader(string)
```
This function is used to retrieve the header text once it is known that a header should be inserted. If the input string is "Valid Image" the appropriate image name from ```individualHeaders``` will be returned.

---

```python
def generate(summary, individualSummary, path)
```
This function is used to generate PDF summaries for the run. It is passed two dictionaries (```summary``` and ```individualSummary```) which contain information about the run. The dictionaries are unpacked to form datasources that can be used to create ```Report``` objects. The ```pageheader```, ```detailband```, ```groupheaders``` and ```pagefooter``` attributes are specified for each of the two PDF summaries. For more information on the ```Report``` object, please see https://pythonhosted.org/PollyReports/docs.html.
