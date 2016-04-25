# Overall

- Tested on Debian based distributions.

# Components

## `app/app.py`

- The executor module launches `x-www-browser` which is a default web browser on the user's system.

## `app/tools/matrixanalyser.py`
 
- Created a tool to visual the density of events being recorded by a touchpad. 
 
## `src/touchpadlib.h`

- Implemented automatic detection of that the touchpad parameters.  
The interface for this functionality was added to the `src/touchpadlib.h`. The interface in Python was implemented in the `app/touchpadlib/touchpadlib.py` file. It is used by the `app/tools/matrixanalyser.py`. 

- Automatic detection of the touchpad device. The user is no longer prompted to choose the touchpad device for the list of all available devices in the `/dev/input`.

