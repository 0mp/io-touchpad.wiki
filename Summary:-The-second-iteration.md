# Overall

* `app.py` was tested on Debian based distributions.
* We configured [Landscape](https://landscape.io/github/0mp/io-touchpad) and [Travis CI](https://travis-ci.org/0mp/io-touchpad).
* We created a tool (`app/tools/matrixanalyser.py`) to visual the density of events being recorded by the touchpad. 

# Components

## `app/app.py`

* The app can launch programs.  

 The executor module launches `x-www-browser` which is a default web browser on the user's system.

* The app can recognize symbols drawn on the touchpad. 

 ###&#x1F534; **SECTION MISSING** @michał, @piotr

 The symbols must be either hardcoded or previously taught by the user during a learning session.  

* One hardcoded symbol was added and is recognised by the app.

 The _K_ letter as the hardcoded symbol for both 32-bit and 64-bit architectures.  

 The user has to start the app with either `--system 32` or `--system 64` arguments to start the app with the hardcoded symbol.

* The user is able to draw their own symbols and teach them to the app.  

 They just have to start the app with the `-l SIZE` and draw the symbol SIZE many times. Then they are able to use the symbol simply running `sudo ./app`.
 
## `src/touchpadlib.h`

* Implementation of the automatic detection of that the touchpad parameters.  

 The interface for this functionality was added to the `src/touchpadlib.h`. The interface in Python was implemented in the `app/touchpadlib/touchpadlib.py` file. It is used by the `app/tools/matrixanalyser.py`. 

* Automatic detection of the touchpad device.  

 The user is no longer prompted to choose the touchpad device for the list of all available devices in the `/dev/input`.

## 'app/classifier/classifier.py'

* Implementation of tool for learning and classifying drawn symbols. 

* Tool can be used in the learning mode. In that case, t waits for user to
  draw given number of symbol versions, and then runs the learning. 

* Tool can be used in the classifying-mode. In this case, it gives 
  a possibility to compare the symbol drawn by user with the learned symbol.

* For now, there is only the possibility of comparing to exactly one symbol.
  It can be both hard-coded letter "k" (running app with -s) 
  and the user-made own symbol that can be provided in the learning mode.  

* For learning and similarity measuring we use scikit-learn library,
  specifically the nearest neighbour methods.

## `Tests`

Tests  were added to all important functionality

* Test for learning and classifying for module classifier
* Test for all calculation done in module featureextractor
* Test for connecting and loading touchpadlib
* Test for signalcollection
* Test for touchpadsignal structure and its functionality