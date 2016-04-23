# Overall

- Tested on Debian based distributions.

# Components

## `app/tools/matrixanalyser.py`
 
- Created a tool to visual the density of events being recorded by a touchpad. 

## `app`

- The executor module launches `x-www-browser` which is a default web browser on the user's system.
 
## `src/touchpadlib`

- Implemented automatic detection of that the touchpad parameters.  
The interface for this functionality was added to the `src/touchpadlib.h`. The interface in Python was implemented in the `app/touchpadlib/touchpadlib.py` file. It is used by the `app/tools/matrixanalyser.py`. 

