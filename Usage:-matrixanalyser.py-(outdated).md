### Note:
_This tutorial is compatible with matrixanalyser.py from the [7ab75e5](https://github.com/0mp/io-touchpad/pull/31/commits/7ab75e56dce3cd2aeb36b42996d0c00cc44d1818) commit._

---

Walkthrough
---

1. Run the following commands:

        git pull
        git checkout matrix-analysis
        make
        cd tools/matrixanalyser
        ./manage.sh setup
        cd ../..
        sudo ./app.py
    
2. Draw something now and hit <kbd>^C</kbd> when you finish.

3. Now

        cd tools/matrixanalyser

4. Get your touchpad's minimal and maximal x and y axis values using `evtest`.

        sudo evtest

 Add them to the `tools/matrixanalyser/matrixanalyser.py`.

5. Download `matplotlib`

        sudo apt-get udpate && sudo apt-get install python3-matplotlib

6. Run the script!

        ./matrixanalyser.py

7. Your picture will be saved to `tools/matrixanalyser/figures`.
 