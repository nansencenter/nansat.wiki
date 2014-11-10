```
#!/bin/bash

BRANCH="develop"

timestamp() {
  date +"%T"
}

timestamp
echo Setting up pip
sudo apt-get install python-pip -y
sudo pip install pip --upgrade
sudo pip install virtualenv

sudo pip install virtualenvwrapper
export WORKON_HOME=$HOME/Envs
echo "export WORKON_HOME=$HOME/Envs" >> $HOME/.bashrc
source /usr/local/bin/virtualenvwrapper.sh
echo "source /usr/local/bin/virtualenvwrapper.sh" >> $HOME/.bashrc

timestamp
echo Installing system dependencies
sudo add-apt-repository ppa:ubuntugis/ubuntugis-unstable -y
sudo apt-get update
sudo apt-get upgrade -y

sudo apt-get install gdal-bin -y
sudo apt-get install libgdal-dev -y
sudo apt-get install build-essential -y
sudo apt-get install gfortran  -y
sudo apt-get install liblapack-dev libatlas-dev -y
## liblapack-dev libatlas-dev needed?(?)
sudo apt-get install freetype* -y
sudo apt-get install libgrib-api-dev -y
sudo apt-get install libgrib-api-tools -y
sudo apt-get install libgrib2c-dev -y
sudo apt-get install libhdf5-serial-dev -y
sudo apt-get install libproj-dev -y
sudo apt-get install python-dev -y
sudo apt-get install python-qt4 qt4-dev-tools -y
sudo apt-get install libhdf4-0 libhdf5-7 libcurl3 netcdf-bin -y

mkvirtualenv nansat
workon nansat
echo "workon nansat" >> $HOME/.bashrc

# Might not be needed 
# cd /tmp
# wget https://pypi.python.org/packages/source/d/dap.plugins.gdal/dap.plugins.gdal-0.1.1.tar.gz
# tar -zxvf dap.plugins.gdal-0.1.1.tar.gz
# cd dap.plugins.gdal-0.1.1
# python setup.py install

timestamp
echo Installing PIP: ipython numpy scipy pillow netCDF4 nose ipdb gdal
pip install ipython numpy scipy pillow netCDF4 nose ipdb
export CPLUS_INCLUDE_PATH=/usr/include/gdal
export C_INCLUDE_PATH=/usr/include/gdal
pip install gdal

timestamp
echo Downloading source codes - PyQt, matplotlib, sip, basemap, nansat
cd /tmp
wget http://sourceforge.net/projects/pyqt/files/PyQt4/PyQt-4.11.2/PyQt-x11-gpl-4.11.2.tar.gz
wget http://downloads.sourceforge.net/project/matplotlib/matplotlib/matplotlib-1.4.2/matplotlib-1.4.2.tar.gz
wget http://sourceforge.net/projects/pyqt/files/sip/sip-4.16.4/sip-4.16.4.tar.gz
wget http://downloads.sourceforge.net/project/matplotlib/matplotlib-toolkits/basemap-1.0.7/basemap-1.0.7.tar.gz
wget https://github.com/nansencenter/nansat/archive/$BRANCH.zip

timestamp
echo Unzipping source codes - PyQt, matplotlib, sip, basemap, nansat
tar -zxvf PyQt-x11-gpl-4.11.2.tar.gz
tar -zxvf sip-4.16.4.tar.gz
tar -zxvf matplotlib-1.4.2.tar.gz
tar -zxvf basemap-1.0.7.tar.gz
unzip $BRANCH.zip


timestamp
echo Installing sip
cd sip-4.16.4/
##Requires to enter "yes" to accept license at some stage
python configure.py
make
sudo make install
timestamp
echo Installing PyQt
cd ../PyQt-x11-gpl-4.11.2/
python configure-ng.py
make
make install

cd /tmp
timestamp
echo Installing matplotlib
cd matplotlib-1.4.2
python setup.py install

cd /tmp
timestamp
echo Installing geoss and basemap
cd basemap-1.0.7/geos-3.3.3
export GEOS_DIR=$HOME/local
./configure --prefix=$GEOS_DIR
make
make install
cd ..
python setup.py install


cd /tmp
timestamp
echo Installing nansat
mv nansat-$BRANCH $HOME/nansat
cd $HOME/nansat
python setup.py build_ext --inplace
ln -s $HOME/nansat/nansat $WORKON_HOME/nansat/lib/python2.7/site-packages/nansat
ln -s $HOME/nansat/nansat/mappers $WORKON_HOME/nansat/lib/python2.7/site-packages/mappers

timestamp
echo running tests
## testing
cd $HOME/nansat/nansat
nosetests

# (nansat)nansat@nansat-test5:~/nansat/nansat$ nosetests
# ...........................Warning 1: creating geographic file without lon/lat values!
# ..Warning 6: Driver GTiff does not support WRITE_BOTTOMUP creation option
# 02:07:36|30|mapper_generic|__init__|Use generic mapper - OK!
# .Warning 6: Driver GTiff does not support WRITE_BOTTOMUP creation option
# ....../home/nansat/nansat/nansat/nansat.py:1765: UserWarning: 
        # Python is started with -pylab option, transect will not work.
        # Please restart python without -pylab.
  # Please restart python without -pylab.''')
# .........................................
# ----------------------------------------------------------------------
# Ran 77 tests in 4.212s

# OK


# All but the last line work in https://github.com/nansencenter/nansat/wiki/Tutorial
# get_transect() has been changed and this is not reflected in the tutorial

```