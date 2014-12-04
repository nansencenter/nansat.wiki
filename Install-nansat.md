### Get Nansat code and dependencies
* [Install the requirements](https://github.com/nansencenter/nansat/wiki/Required-libs)
* [Download](https://github.com/nansencenter/nansat/wiki/Download) the code

## Install Nansat
### For regular users
```
python setup.py install
```

### For developers (working directly with the source)
```
python setup.py build_ext --inplace
```
### Masking land/water in figures

To add land- or water-masks to your figures, you will need to use the watermask() method in the main Nansat class. Download the prepared MODIS 250M water-mask product from our server and add the path to the directory with this data to an environment variable named MOD44WPATH (e.g. ```MOD44WPATH=/Data/sat/auxdata/mod44w```). The water-mask can be downloaded from here: ftp://ftp.nersc.no/pub/nansat/MOD44W.tgz

## Stay updated

Keep an eye on the [releases](https://github.com/nansencenter/nansat/releases) or join the [mailing list](https://groups.google.com/forum/#!forum/nansat-dev).