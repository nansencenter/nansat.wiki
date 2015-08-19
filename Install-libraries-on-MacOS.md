Find homebrew at http://brew.sh

This link describes how to install scientific python: http://www.lowindata.com/2013/installing-scientific-python-on-mac-os-x/ (Python 2.7 is the right one for Nansat)

Follow the instructions under the Quickstart chapter, and afterwards add:
<pre>
brew tap homebrew/versions
brew install hdf4 --disable-netcdf --disable-fortran
brew install homebrew/science/netcdf
brew link --overwrite netcdf
brew install gdal --with-complete --with-unsupported --with-hdf4
</pre>

Edit 19 Aug. 2015: the gdal installation fails (see https://github.com/Homebrew/homebrew/issues/42031). But poppler is (probably) not needed, so disable it by ```brew edit gdal``` and remove the line with ```depends_on "poppler"```.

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

Finally, use pip to install netCDF4
<pre>
pip install netCDF4
</pre>
plus any extra python packages. See the above link for tips. We strongly recommend to use virtual environments if you're developing!

### Add hdf4 support to existing installation

<pre>
brew uninstall netcdf
brew uninstall gdal
brew install hdf4 --disable-netcdf --disable-fortran
brew install netcdf
brew link --overwrite netcdf
brew install gdal --enable-unsupported --with-hdf4 --complete
</pre>
