### POD Environment Config

Prediction on Demand is a service that has actively running ML models encapsulated in linux containers. This environments can handle many different containers at once and must manage getting data from the master-server into the right container and then out the same path.

**Build Script as of 10/4/2015**

This will install the necessary tesseract-ocr ML library and other dependencies on an Ubuntu 14.04 VM.
```sh
sudo apt-get install cmake swig python-dev tesseract-ocr-dev libtiff-dev libleptonica-dev libfann-dev
git clone https://github.com/tesseract-ocr/tessdata
sudo cp -r tessdata/* /usr/share/tesseract-ocr/tessdata
```

**The LD_LIBRARY_PATH Environment Variable**

By default, CMake will install Praxyk into /usr/local; however, by default, Linux will not look in /usr/local/lib for libraries, so the following line will need to be added to the relevant user's .bashrc:

```
export LD_LIBRARY_PATH=/usr/local/lib:$LD_LIBRARY_PATH
```