```
#!/bin/bash

# Consider puppet, chef, vagrant or ansible?
timestamp() {
  TIME="$(date +"%T")"
  echo "${TIME}:$1"
  echo "${TIME}:$1" >> /tmp/nansat_timeline.log
}

timestamp "Starting installation"

##Promt the user to ask for these
BRANCH="develop"
BASE_DIR="/opt/nansat"
sudo mkdir $BASE_DIR
sudo chmod a+w $BASE_DIR

echo Setting up ssh access on port 22
sudo apt-get install openssh-server -y
sudo cp /etc/ssh/sshd_config /etc/ssh/sshd_config.original
sudo sed -i 's/Port\ 22/Port\ 22/g' /etc/ssh/sshd_config
sudo service ssh restart

timestamp "Setting up pip"
sudo apt-get install python-pip -y
sudo pip install pip --upgrade
sudo pip install virtualenv

sudo pip install virtualenvwrapper
export WORKON_HOME=$BASE_DIR/Envs
sudo echo "export WORKON_HOME=$BASE_DIR/Envs" >> /etc/bash.bashrc
source /usr/local/bin/virtualenvwrapper.sh
sudo echo "source /usr/local/bin/virtualenvwrapper.sh" >> /etc/bash.bashrc

timestamp "Installing system dependencies"
sudo add-apt-repository ppa:ubuntugis/ubuntugis-unstable -y
sudo apt-get update
sudo apt-get upgrade -y

sudo apt-get install gdal-bin -y
sudo apt-get install libgdal-dev -y
sudo apt-get install build-essential -y
sudo apt-get install gfortran  -y
sudo apt-get install liblapack-dev libatlas-dev -y
sudo apt-get install freetype* -y
sudo apt-get install libgrib-api-dev -y
sudo apt-get install libgrib-api-tools -y
sudo apt-get install libgrib2c-dev -y
sudo apt-get install libhdf5-serial-dev -y
sudo apt-get install libproj-dev -y
sudo apt-get install python-dev -y
sudo apt-get install python-qt4 qt4-dev-tools -y
sudo apt-get install libhdf4-0 libhdf5-7 libcurl3 netcdf-bin -y
sudo apt-get install unzip -y

mkvirtualenv nansat
workon nansat
sudo echo "workon nansat" >> /etc/bash.bashrc

timestamp "Installing PIP: ipython numpy scipy pillow netCDF4 nose ipdb gdal"
pip install ipython numpy scipy pillow netCDF4 nose ipdb
export CPLUS_INCLUDE_PATH=/usr/include/gdal
export C_INCLUDE_PATH=/usr/include/gdal
pip install gdal

timestamp "Downloading source codes - PyQt, matplotlib, sip, basemap, nansat"
cd /tmp
wget http://sourceforge.net/projects/pyqt/files/PyQt4/PyQt-4.11.2/PyQt-x11-gpl-4.11.2.tar.gz
wget http://downloads.sourceforge.net/project/matplotlib/matplotlib/matplotlib-1.4.2/matplotlib-1.4.2.tar.gz
wget http://sourceforge.net/projects/pyqt/files/sip/sip-4.16.4/sip-4.16.4.tar.gz
wget http://downloads.sourceforge.net/project/matplotlib/matplotlib-toolkits/basemap-1.0.7/basemap-1.0.7.tar.gz
wget https://github.com/nansencenter/nansat/archive/$BRANCH.zip

timestamp "Unzipping source codes - PyQt, matplotlib, sip, basemap, nansat"
tar -zxvf PyQt-x11-gpl-4.11.2.tar.gz
tar -zxvf sip-4.16.4.tar.gz
tar -zxvf matplotlib-1.4.2.tar.gz
tar -zxvf basemap-1.0.7.tar.gz
unzip $BRANCH.zip


timestamp "Installing sip"
cd sip-4.16.4/
##Requires to enter "yes" to accept license at some stage
python configure.py
make
sudo make install
timestamp "Installing PyQt"
cd ../PyQt-x11-gpl-4.11.2/
python configure-ng.py
make
make install

cd /tmp
timestamp "Installing matplotlib"
cd matplotlib-1.4.2
python setup.py install

cd /tmp
timestamp "Installing geoss and basemap"
cd basemap-1.0.7/geos-3.3.3
export GEOS_DIR=$BASE_DIR/local
./configure --prefix=$GEOS_DIR
make
make install
cd ..
python setup.py install

cd /tmp
timestamp "Installing nansat"
mv nansat-$BRANCH $BASE_DIR/nansat
cd $BASE_DIR/nansat
python setup.py build_ext --inplace
ln -s $BASE_DIR/nansat/nansat $WORKON_HOME/nansat/lib/python2.7/site-packages/nansat
ln -s $BASE_DIR/nansat/nansat/mappers $WORKON_HOME/nansat/lib/python2.7/site-packages/mappers

timestamp "running tests"
## testing
cd $BASE_DIR/nansat/nansat
nosetests
```