# Overall

* We've added 5 new hardcoded symbols:
    * small a
    * large k
    * small gamma
    * small gamma with a dot in the lower right corner
    * large sigma

    The default behaviour is that small a launches `x-www-browser`. Every other symbol creates a file if detected. The file is stored in `/tmp` and the pattern for the names is _created-by-\<symbol's name\>_.