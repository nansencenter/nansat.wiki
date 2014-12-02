### System specifications:
* Python: /python2.7/
* MacOS x10.8 (Mountain Lion)

### 1. Instal several libraries using homebrew 

Find home-brew at http://brew.sh

This link describes how to install scientific python: http://www.lowindata.com/2013/installing-scientific-python-on-mac-os-x/

<pre>
brew install python
brew install gfortran
brew install freetype (not sure if needed)
brew install pyqt (not sure if needed)
brew install zmq (not sure if needed)
brew install gdal --complete
brew install geos
</pre>

To install Basemap, download basemap from http://sourceforge.net/projects/matplotlib/files/matplotlib-toolkits/. Then:
<pre>
$ export GEOS_DIR=/usr/local/Cellar/geos/3.3.8/ or whatever location it was installed in
$ python setup.py build
$ python setup.py install
</pre>

Finally use pip to install the python packages needed. See the above link for tips. We'll add a requirements file hopefully soon...

Note: if you're in a virtualenv and try to install gdal using pip, it may not work because the pip version is different from the one installed with homebrew. In this case just make a symbolic link from the site-packages in your virtualenv to the system-wide site-packages for gdal and osgeo.

### 2. Instal more libraries using MacPorts

<pre>
#install MacPorts (free of charge)
download and install MacPorts http://www.macports.org/ 

#install Xcode
App Store-  Xcode (free of charge)

#Xcode 4 and later users need to first accept the Xcode EULA by either launching Xcode or running
xcodebuild -license

#install python
sudo port install py27-ipython

#install an opensource library of scientific tools
sudo port install py27-scipy

#find and install matplotlib library
port search matplotlib
sudo port install py27-matplotlib

# find and install matplotlib-basemap library
port search matplotlib baseman
sudo port install py27-matplotlib-basemap

# find and install pil library
port search pil
port search py27-pil

# find and install gdal library
port search python gdal
sudo port install py27-gdal
</pre>