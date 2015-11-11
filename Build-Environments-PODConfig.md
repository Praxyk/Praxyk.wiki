### POD Environment Config

Prediction on Demand is a service that has actively running ML models encapsulated in UNIX containers. The Praxyk repository contains a build script for setting up the POD environment. To install it on an Ubuntu system, run the following commands:

```
sudo apt-get install git build-essential
git clone https://github.com/Praxyk/Praxyk
cd Praxyk/pod
sudo ./build.sh
echo 'export LD_LIBRARY_PATH=/usr/local/lib:$LD_LIBRARY_PATH' >> $HOME/.bashrc
echo 'export PYTHONPATH=/usr/local/lib/python2.7/dist-packages:$PYTHONPATH' >> $HOME/.bashrc
. $HOME/.bashrc
```

**NOTE:** The value to add to the PYTHONPATH variable can change from system to system. If the given value does not work, run the following Python commands to find your system's destination:

```
from distutils import sysconfig
print(sysconfig.get_python_lib(plat_specific=True, prefix=''))
```

Now that Praxyk is installed, go to the [[POD|POD]] page for details on how to use the library.