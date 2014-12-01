### Concept of mapping between GDAL-Dataset and geophysical variables
GDAL can read most of the data-formats we are interested in. However, as GDAL is a generic software, it does not attach meaning to the raster bands it reads, e.g. it does not recognise whether the bands it returns are among the variables which are meaningful to us and our applications, such as e.g. "NRCS" or "water-leaving-radiance". In our application (Nansat) we provide "mapping" between these variable names and the raster bands in the Datasets returned by GDAL.

We have a list of NANSAT "well known variables" (WKV), E.g.:

* NRCS
* incidence_angle
* solar_zenith_angle
* instrument_look_azimuth_direction  (relevant for SAR in particular)
* water_leaving_radiance
* eastwards_wind_velocity
* northwards_wind_velocity

Each variable has the following compulsory attributes:
* standard_name (CF-compliant name)
* long_name (Human readable name used in captions)
* short_name (usually one word or one letter for using within code)
* units (CF-compliant representation of units of geophysical variable)
* minmax (default min/max values for visualization)
* colormap (default colormap for visualization)

We have a set of mappers each containing information how to map bands in input Dataset to the list of WKV. E.g. the simplest mapper for MERIS L1 data knows that the first 15 bands are upwelling_spectral_radiance at 15 wavelengths and 16th band is quality flags.

When we open a file with Nansat:

```
#!python
n = Nansat(filename)
```

these steps follow:

* Nansat constructor calls gdal.Open(filename) to open the file with GDAL, and returns a GDAL Dataset with a list of available raster bands;
* it loops through available mappers and parses the Dataset to the mapper;
* each mapper checks if the input Dataset is appropriate for the mapper, i.e. if the format, the metadata and the set of bands in the Dataset correspond to the mapper. If the Dataset is not valid, the mapper silently fails and the next mapper is tested;
* if the mapper fits the Dataset: the mapper creates a  [GDAL VRT file](http://www.gdal.org/gdal_vrttut.html) which has Raster Bands corresponding to the "well known variables" and adds respective metadata to each band (standard_name, units, etc).
* The mapper open the VRT file with gdal.Open(VRTFileName) and returns this GDAL dataset back to Nansat.

The output of the steps above is a VRT GDAL Dataset which has the following properties:
 * it is still a GDAL Dataset, so that:
  * we can use any available GDAL API functions e.g. warping or exporting
  * it contains georeferencing recognised by GDAL
 * being a VRT Dataset we can add PixelFunctions, such as e.g. "speed" if we have two vector components of wind or current
 * still it contains only Raster Bands with metadata which correspond to any of the NANSAT "Well Known Variables"

Thus the application we build on top may loop through the Raster Bands to fetch the geophysical variable which might be of interest for the application. Thus at this stage we do not need to determine which applications/algorithms are foreseen, this could be naturally limited by the "well known variables" which are actually available.

The VRT Dataset now available to the user/application may be e.g. subsetted, reprojected, merged etc by simply modifying the VRT-file, either automatically by the GDAL high level applications/functions, or with NANSAT-specific Python logic. An important benefit of this approach is that we utilize the lazy processing concept in GDAL: no processing or file reading/writing are performed before it is really needed.
At any time needed or desired, the raster bands (or metadata) may be extracted as numpy arrays for further processing or plotting. With this approach we basically use the GDAL Datamodel, and do not need to design our own.

### Technical details
* VRT-file is stored in memory using GDAL VSI-approach
* The [wiki:Nansat/Documentation/VRT VRT-class] is a wrapper around the VRT-file. It has methods for generating, modifying, copying and other operations with VRT-files. VRT-class uses both GDAL methods and direct writing for modifying the VRT-file.
* Each mapper inherits the VRT-class.

### Common logic of mappers

1. Test if the input Dataset fits the mapper: Retrieve metadata and find keywords that correspond only to this mapper. If Dataset doesn't fit - raise error.
1. Call VRT-class constructor. That will create VRT-opbject with empty GDAL Dataset with no bands but the georefernce will be copied from the input Dataset
1. Create list {{{metaDict}}} with mapping between GDAL Rasetr Bands in the input Dataset and WKV. Each band in the list is a dictionary with 'src' and 'dst' keys pointing to dictionaries describing source band (in the input Dataset) and destination band (in the to-be-generated VRT file). Description of 'src' and 'dst' see below.
1. Call the function VRT._create_bands() which loops through the {{{metaDict}}} items and calls the VRT._create_band() method for actually adding bands with all metadata to the GDAL Dataset of the VRT-object

### Where to put new mappers?
If you have a new mapper but you are not sure if your mapper is good enough for sharing yet or if you would like to keep it close (not a fair approach ;) ) you can create your own package to keep you 'mapper_fancy_name.py' file. In order to make these mappers visible to Nansat you should make the so called [namespace package](http://chimera.labs.oreilly.com/books/1230000000393/ch10.html#_solution_169) the following way:
1. Create a directory called ```nansat_mappers``` within a directory belonging to $PYTHONPATH (e.g. you home)
1. Inside ```nansat_mappers``` create file ```__init__.py``` which contains only the following lines:
```
# __init__.py
from pkgutil import extend_path
__path__ = extend_path(__path__, __name__)
```
1. Add your files with mappers (which should start with ```mapper_``` and end with ```.py```) to the ```nansat_mappers```. 
1. Reload your shell and start Python, now it should find you mapper. Remember, that user defined mappers have higher priority than standard mappers.

### How to add tests for the mappers?
If you have developed a new mapper, make sure it work for and only for your data. We use automatic unittests for that purpose:
https://github.com/nansencenter/nansat/blob/master/mapper_tests/test_mappers.py
If you want your test data to be available to everyone put it on FTP (or send it to NERSC and ask anton.korosov@nersc.no or morten.hansen@nersc.no to put it on our FTP). And add the following line to the method ```DataForTestingMappers.download_all_test_data``` inside 
https://github.com/nansencenter/nansat/blob/master/mapper_tests/mapper_test_archive.py:
```self.download_test_file('ftp://address.of/your.file', 'your_mapper_name')```

