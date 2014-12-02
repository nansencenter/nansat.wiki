There are two options to install 3rd party libraries for Nansat
#### 1. The easy way``
Use the script at [Installation script for Ubuntu](https://github.com/nansencenter/nansat/wiki/Installation-script-for-Ubuntu) and run it with root access. 

#### 2. The anaconda way - not updated for latest version
Install and use the Python distribution [Anaconda](https://store.continuum.io/cshop/anaconda/):

Here is an example for a 64-bit machine:
<pre><code>
# download the minimal anaconda distribution
wget http://repo.continuum.io/miniconda/Miniconda-latest-Linux-x86_64.sh -O miniconda.sh

# make the installer executable
chmod +x miniconda.sh

# run the installer and let it install miniconda
# into your home directory
./miniconda.sh -b -p $HOME/miniconda

# set the path to contain miniconda executables first
# add this line in the end of your .bashrc
# to make the miniconda work next time
export PATH=$HOME/miniconda/bin:$PATH

# update the anaconda distro
# 'conda' is the command to manipulate with the distro
conda update --yes conda

# install the required packages into
# $HOME/miniconda/lib/python2.7/site-packages
# in addition that will install all the requirements
conda install --yes ipython setuptools numpy scipy gdal pillow basemap nose

# install GDAL data files from jjhelmus repo
# which is not included by default in anaconda.gdal
# https://groups.google.com/a/continuum.io/forum/#!topic/anaconda/608MwtlekKk
conda install -c jjhelmus gdal-data

# add path to the gdal data (add that to your .bashrc)
export GDAL_DATA=$HOME/miniconda/share/gdal

# install proj4 library from rsignell repo
# not included in the anaconda repo by default
conda install -c rsignell proj4
</code></pre>

OK, that should install everything. Proceed to [installation of Nansat](https://github.com/nansencenter/nansat/wiki/Install-nansat)

#### 3. The way for geeks - not updated for latest version
If you have your python already installed and use it a lot then you can create a system wide installation of all requirements as described below. 
<pre><code>
sudo add-apt-repository ppa:ubuntugis/ubuntugis-unstable
sudo apt-get install gdal-bin
sudo apt-get install libgdal-dev
sudo apt-get install libgeos-dev
sudo apt-get install libgeos-3.3.8
sudo apt-get install build-essential (?)
sudo apt-get install python-dev
sudo apt-get install gfortran
sudo apt-get install liblapack-dev libatlas-dev
sudo apt-get install freetype*
sudo apt-get install libpng12-dev
sudo apt-get install libgrib-api-dev
sudo apt-get install libgrib-api-tools
sudo apt-get install libgrib2c-dev
sudo apt-get install libhdf5-serial-dev (also takes care of libjpeg-dev, libjpeg-turbo8-dev, libjpeg8-dev)
sudo apt-get install libjasper-dev
sudo apt-get install libnetcdf-dev
sudo apt-get install libproj-dev
sudo apt-get install python-gdal
</code></pre>

<code><pre>
pip install requirements.txt
</code></pre>

Nansat requires basemap, which must be compiled. Check the installation
directory of libgeos (dpkg -L libgeos-3.3.8). Download basemap from
http://sourceforge.net/projects/matplotlib/files/matplotlib-toolkits/ and
compile (in the virtualenv):

<pre><code>
export GEOS_DIR=/usr/lib
python setup.py build 
python setup.py install
</code></pre>

The build may complain that there is no lgeos. In that case make a symbolic
link to libgeos-3.3.8.so called libgeos.so. If you work in a virtualenv, make
symbolic links to gdal and  osgeo in <virtualenv>/lib/python2.7/site-packages.