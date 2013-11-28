### Linux / Mac:

* [Download](wiki/Download) the code into directory nansat
* Add path to the directory which contains nansat and to nansat/mappers to environment variable PYTHONPATH (E.g. if you placed nansat in your home dir add: ```PYTHONPATH=PYTHONPATH:/home/user:/home/user/nansat/mappers```)
* Add path to nansat/pixelfunctions to environment variable GDAL_DRIVER_PATH (E.g. ```GDAL_DRIVER_PATH=/home/user/nansat/pixelfunctions```)
* Run ```make``` inside nansat/pixelfunctions
* For using Nansat.watermask() download the prepared MODIS 250M watermask product from our server and add path to the directory with these data to environment variable MOD44WPATH (e.g. ```MOD44WPATH=/Data/sat/auxdata/mod44w```). Data with watermask can be downloaded from here: ftp://ftp.nersc.no/pub/nansat/MOD44W.tgz

### Windows:

* Copy gdal_i.lib in nansat/pixelfunctions
* Run ```nmake -f MakefileWin``` inside nansat/pixelfunctions