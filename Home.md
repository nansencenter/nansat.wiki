Scientist friendly Python toolbox for processing 2D satellite Earth observation data.

The main **goal** of Nansat is to facilitate:
* easy development and testing of scientific algorithms,
* easy analysis of geospatial data, and
* efficient operational processing.

[Nansat](http://nansencenter.github.io/nansat/) is a **framework** which:
* Reads geospatial data from different Earth Observation satellites and from models;
* Adds scientific meaning to the data stored in files;
* Performs basic operations with geospatial data: geo-referencing, visualization, averaging, etc;
* Exports data to figures and NetCDF/CF-files

Nansat supports a lot of instruments (see nansat/mappers) and is heavily based on **GDAL** (and Numpy, Scipy, Matplotlib, PIL, Basemap).

* [Download](wiki/Download) - download Nansat source code
* [Requirements](wiki/Required-libs) - list of required software and installation hints
* [Install Nansat](wiki/Install-Nansat) - how to install Nansat
* [Tutorial](wiki/Tutorial) - one page of code with examples and exhaustive explanations
* [BugReport](https://github.com/nansencenter/nansat/issues) - submit a ticket with bug/improvement description
* [API reference](http://nansencenter.github.io/nansat/) - detailed description of Nansat classes and every method
* For developers
 * [GIT-tutorial](wiki/GIT-tutorial) - brief instructions how to work with GIT with nansat
 * [nansat-dev](https://groups.google.com/forum/#!forum/nansat-dev) - mailing list and forum
 * [Programming conventions](wiki/Nansat-Conventions)
 * [How to create a new mapper](https://github.com/nansencenter/nansat/wiki/How-to-create-a-mapper) - instructions on how to add new satellites/sensors/data types
 * Remember to document your code with clear and updated docstrings (and [create online documentation](https://github.com/nansencenter/nansat/wiki/How-to-Create-Nansat-Online-Documentation))
 * [GDAL data model](http://gdal.org/gdal_datamodel.html)
 * [GDAL VRT file tutorial](http://www.gdal.org/gdal_vrttut.html)
 * [Create Online Documentation](https://github.com/nansencenter/nansat/wiki/How-to-Create-Nansat-Online-Documentation)

Poster about Nansat can be downloaded here: ftp://ftp.nersc.no/pub/nansat/wosc2015_korosov_nansat.pdf