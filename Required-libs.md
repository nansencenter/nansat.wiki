These are external packages which you will need to install before installing Nansat:
*  [Python (2.6 or higher)](http://www.python.org/)
* [Numpy](http://www.numpy.org/)
* [Scipy](http://scipy.org/SciPy)
* [Matplotlib](http://matplotlib.org/)
* [Basemap](http://matplotlib.org/basemap/)
* [Python Imaging Library (PIL)](http://www.pythonware.com/products/pil/)
* [GDAL](http://www.gdal.org)
* [Pillow](https://python-pillow.github.io/)
* [Nesrc-metadata](https://github.com/nansencenter/nersc-metadata)

The most tricky is to install GDAL and Basemap. One can find pre-built binaries available for different platforms. However, we recommend to download the source and build GDAL on your computer for reading e.g. NetCDF or HDF5 files. Some hints are given on the [GDAL web-site](http://trac.osgeo.org/gdal/wiki/BuildHints).

Another option is to use a virtual machine managed by Virtualbox and provisioned using Vagrant and Ansible. We provide [configuration for virtual machine](https://github.com/nansencenter/nersc-vagrant) for learning and development of Nansat.

Here are **instructions** how to initialize a virtual machine and materials for [Nansat lectures](https://github.com/nansencenter/nansat-lectures) 