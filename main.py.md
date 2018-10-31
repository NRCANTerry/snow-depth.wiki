## Purpose
This file contains the class that is responsible for running the majority of the GUI functions (other than template creation and management which is handled by the template window class).

The page will detail the functions used in the class and the interaction of the GUI with the main python file (snow_depth.py).

## Preferences
One of the main advantages of the snow depth utility is its ability to store data such as templates, profiles and measurements between runs. Preferences management is done using the ConfigParser module in Python. The GUI classes read and write to "preferences.cfg" (this file is created when the GUI first runs).

For more information on the preferences file and the data it contains please see:
[preferences.cfg](https://github.com/NRCANTerry/snow-depth/wiki/preferences.cfg)
