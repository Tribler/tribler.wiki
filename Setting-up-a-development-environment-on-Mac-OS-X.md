This page contains information about setting up a Tribler development environment on OS X. Unlike Linux based systems where installing third-party libraries is often a single `apt-get` command, installing and configuring the necessary libraries requires more attention on OS X. This guide has been tested with OS X 10.10.5 (Yosemite) but should also work for OS X 10.11 (El Capitan).

## Introduction
Compilation of C/C++ libraries should be performed using Clang which is part of the Xcode Command Line Tools. The Python version shipped with OS X can be used and this guide has been tested using Python 2.7. The current installed version and binary of Python can be found by executing:

```
python --version # gets the python version
which python # prints the path of the Python executable
```

Note that the default location of third-party Python libraries (for example, installed with `pip`) can be found in `/Library/Python/2.7/site-packages`.

## Installing the required packages
In this section, the installation of the packages required by Tribler will be discussed in a step-by-step manner.

### Xcode tools
The installation of Xcode is required in order to compile some C/C++ libraries. Xcode is an IDE developed by Apple and can be downloaded for free from the Mac App Store. After installation, the Command Line Tools should be installed by executing:

```
xcode-select --install
```

### Swig
Swig is required for the compilation of the M2Crypto library. The easiest way to install it, it to download Swig from source [here](http://www.swig.org/download.html) and compile it using:

```
./configure
make
sudo make install
```

### Wx Python
Wx Python is the Graphical User Interface manager and an installer can be downloaded from [their website](http://www.wxpython.org/download.php). Note that at this point, Wx 2.8 should still be used but support for 2.8 will be dropped soon and the Wx 2.8 library should be replaced by Wx 3.0.