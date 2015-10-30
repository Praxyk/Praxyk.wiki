### POD Environment Config

Prediction on Demand is a service that has actively running ML models encapsulated in linux containers. This environments can handle many different containers at once and must manage getting data from the master-server into the right container and then out the same path.

**Build Script as of 10/19/2015**

This will install the necessary Tesseract library and other dependencies on an Ubuntu 14.04 VM.

```sh
sudo apt-get update
sudo apt-get install cmake git ssh libboost-math-dev libboost-program-options-dev libboost-random-dev \
libboost-test-dev libxml2-dev libarmadillo-dev automake autotools-dev libtool cmake swig python-dev \
libleptonica-dev libfann-dev libicu-dev libpango1.0-dev libcairo2-dev libboost-thread-dev \
libopencv-dev
git clone https://github.com/tesseract-ocr/tesseract -b 3.02.02
cd tesseract
./autogen.sh
./configure
sudo make install
cd ..
git clone https://github.com/tesseract-ocr/tessdata
sudo cp -r tessdata/* /usr/local/share/tessdata
git clone https://github.com/mlpack/mlpack.git -b mlpack-1.0.12
mkdir mlpack/build
cd mlpack/build
cmake ..
sudo make install
```
TODO: adding custom Tesseract training data

Note that Tesseract and MLPack are built from source. This is because Tesseract's Ubuntu package does not come with its training utilities and because MLPack didn't have Ubuntu packages until 14.10.

**Building Praxyk's POD code**
The Praxyk POD library can be built with the following commands.
```sh
git clone https://github.com/jhallard/Praxyk -b pod
mkdir Praxyk/pod/build
cd Praxyk/pod/build
cmake ..
sudo make install
```
TODO: Remove automatic checkout of pod branch when it's merged in

**The LD_LIBRARY_PATH Environment Variable**

By default, CMake will install Praxyk into /usr/local; however, by default, Linux will not look in /usr/local/lib for libraries, so the following line will need to be added to the relevant user's .bashrc:

```
export LD_LIBRARY_PATH=/usr/local/lib:$LD_LIBRARY_PATH
```