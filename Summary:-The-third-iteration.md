# Overall

* We've added 5 new hardcoded symbols:
    * small a
    * large k
    * small gamma
    * small gamma with a dot in the lower right corner
    * large sigma

    The default behaviour is that small a launches `x-www-browser`. Every other symbol creates a file if detected. The file is stored in `/tmp` and the pattern for the names is _created-by-\<symbol's name\>_.

# Classifier
* classifier.py has been modified to work with many symbols.
* Before classifying/learning, the drawn symbol is transformed to feature vector using featureextractor.py.
* Classifying is being carried out by k-nn algorithm implemented in skcit-learn library.
* After classifying the drawn symbol to the closest symbol from training set, there is a checking if the drawn symbol 
  is close enough to the symbol found by k-nn. The "distance tolerance" is also computed using Nearest Neighbors tools
  available in skcit-learn.