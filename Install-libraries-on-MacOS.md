Find homebrew at http://brew.sh

This link describes how to install scientific python: http://www.lowindata.com/2013/installing-scientific-python-on-mac-os-x/ (Python 2.7 is the right one for Nansat)

Follow the instructions under the Quickstart chapter, and afterwards add:
<pre>
brew install gdal --complete
</pre>

Check your brew stuff
<pre>
brew doctor
</pre>
and follow the given instructions.

To install Basemap, download the latest basemap from http://sourceforge.net/projects/matplotlib/files/matplotlib-toolkits/. Then:
<pre>
$ tar zxvf <downloads-dir>/basemap-1.0.7.tar.gz
$ cd basemap-1.0.7
$ export GEOS_DIR=/usr/local/Cellar/geos/3.3.8/ or whatever location it was installed in
$ python setup.py build
$ python setup.py install
</pre>

Finally, use pip to install netCDF4 if it is needed:
<pre>
pip install netCDF4
</pre>
plus any extra python packages. See the above link for tips. We strongly recommend to use virtual environments if you're developing!

### hdf4 support
To open, e.g., MODIS images with Nansat you'll need hdf4, which is not easily installed with homebrew (if you find a way to get all the tests working, please tell us).


This should provide all the dependencies required by Nansat.