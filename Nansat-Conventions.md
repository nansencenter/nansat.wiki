### Branching and merging
1. The following scheme of branches is accepted:
 1. **master** - numbered releases of the code. Never edited. Merged from **develop**. Long living.
 1. **develop** - rather stable version of code under development. Never edited. Merged from topic specific branches. Long living.
 1. **issue22** - topic specific branches. Main working area. Short living. Merged into **develop**.
1. Never edit code in the **master** or **develop** branch. Always make a new branch for your edits.
1. New branch should be very specific to only one problem. It should be really short living. 
1. Commit often.
1. Branch often. Merge after completion of the task for this branch.
1. Branch only from **master** or from **develop**.

### General conventions
 * Python coding style should follow [PEP-8 (General style guide)](http://www.python.org/dev/peps/pep-0008/)  and [PEP-257 (Docstrings)](http://www.python.org/dev/peps/pep-0257/)
 * VKW, VRT, WKT, SRS, are always written with capital letters (both in variable and method names)
 * a variable that has GDALDataset should always have the full word 'dataset' or 'Dataset' (memDataset, rawVRTDatset, srcDataset)
 * source and destination are prefixed as 'src' and 'dst' (srcDataset, srcRasterXSize)
 * variable name should be identical to names of GDAL methods/attributes (with low-case first letter) rasterXSize
 * when a variable points to a string with name it should contain 'name' or 'Name'. Use 'fileName' or '!FileName' for filenames.   (Though 'filename' as input to GDAL may actually also be a URL)
 * when a variable points to a GDALDriver it should contain 'driver' or 'Driver'
 * each band shall have a metadata variable 'time' which is a Python Datetime object. It is the responsibility of the mappers to add this.
 * never ever use {} as default value for a parameter to the function or class attribute!
 * band numbers should be called 'bandNo' or e.g. 'dstBandNo' when prefixed
 * GDAL bands should be called 'band' or e.g. 'dstBand'  when prefixed (GDAL is actually in-consequent here: gdal.Dataset.!GetRasterBand returns a 'Band'-object; hence 'Band' is the name of the class and the Python datatype)
 * Reasons to create a private method are: this piece of code is executed several time OR this piece of code is logically separate and large and for transparancy it should be moved away. Otherwise private methods are not needed and the code should be included into the calling function and comments about the operation should be added.
 * We should agree on the order in which the methods (and parameters) are defined in a module. Alphabetically? Grouped "thematically"?
 * Keys of dictionaries are always in !CamelCase. It is not possible to mix with !ClassName because keys are always in quotes. If a key refers to a VRT tag name the name should be identical. Examples: !BandName, !LongName, !DataType, !ScaleRatio, LUT, NODATA, !SourceFilename, etc
 * When longitude and latitude are input to (or output from) a function, they should be given in this order: (lon, lat). These variables should always be named 'lon' and 'lat' (i.e. never 'long').
 * Single quotes should be used consistently instead of double quotes (except for cases where quotes are required)
 * GNU v3 licence should be inserted in all files. Mappers should have a standard header like this:
<pre><code>
# Name:         mapper_asar.py
# Purpose:      Mapper for Envisat/ASAR data
# Authors:      Asuka Yamakava, Anton Korosov
# Licence:      This file is part of NANSAT. You can redistribute it or modify
#               under the terms of GNU General Public License, v.3
#               http://www.gnu.org/licenses/gpl-3.0.html
#
# Additional mapper/format specific links and information...
</code></pre>

 * Docstrings should be given in the Numpy style.
 * Available headers are 'Parameters', 'Returns','Other parameters', 'Modifies', 'Crates', 'Raises', 'See also', 'Notes', 'References' and 'Examples'. see : https://github.com/numpy/numpy/blob/master/doc/HOWTO_DOCUMENT.rst.txt
 * Use '|' to start new line.
<pre><code>
def some_function(start = 0, stop, step = 1):
    '''Return evenly spaced values within a given interval.
    
    | Values are generated within the half-open interval ''[start, stop)''
      (in other words, the interval including 'start' but excluding 'stop').
    | For integer arguments the function is equivalent to the Python built-in
      'range <http://docs.python.org/lib/built-in-funcs.html>'_ function,
      but returns a ndarray rather than a list.
    
    Parameters
    ----------
    start : number, optional
        Start of interval.  The interval includes this value.  The default
        start value is 0.
    stop : number
        End of interval.  The interval does not include this value.
    step : number, optional
        Spacing between values.  For any output 'out', this is the distance
        between two adjacent values, ''out[i+1] - out[i]''.  The default
        step size is 1.  If 'step' is specified, 'start' must also be given.
    dtype : dtype
        The type of the output array.  If 'dtype' is not given, infer the data
        type from the other input arguments.
    
    Returns
    -------
    out : ndarray
        Array of evenly spaced values.
    
        For floating point arguments, the length of the result is
        ''ceil((stop - start)/step)''.  Because of floating point overflow,
        this rule may result in the last element of 'out' being greater
        than 'stop'.

    Modifies
    -------
    self.vrt : VRT Dataset
        RasterXSize and RasterYSaize are changed in the the current
        VRT dataset
    
    See Also
    --------
    linspace : Evenly spaced numbers with careful handling of endpoints.
    ogrid: Arrays of evenly spaced numbers in N-dimensions
    mgrid: Grid-shaped arrays of evenly spaced numbers in N-dimensions
    
    Examples
    --------
    >>> np.arange(3)
    array([0, 1, 2])
'''
</code></pre>

### Unit-tests

In general:
* Every function must be accompanied with a test suite;
* Tests should be both positive (testing that the function work as expected) and negative (testing that the function doesn't work in unforseen conditions);
* If a function has optional arguments, separate tests for all options should be created

#### Testing core nansat functionality

* Tests for `Nansat`, `Domain`, etc should be added to `nansat/tests/test_<module_name>.py` file;
* These tests should be added as functions of classes inheriting from `unittest.TestCase` (e.g. `DomainTest`);
* Tests sharing similar set-up may inherit from the same class which has a `setUp` function;
* The core tests are run at [Travis CI](https://travis-ci.org/nansencenter/nansat) (continuous integration) which integrates with [Coveralls](https://coveralls.io/r/nansencenter/nansat) for providing test coverage

#### End to end testing

Products read by Nansat mappers are tested in modules within the `end2end_tests` folder in the repository root. These tests should have access to all the kinds of data read by nansat. Since this is a very large amount of data, and since we cannot share every data product openly, these tests are not presently executed at Travis CI. Every developer should add new end-to-end tests and execute them when new mappers or workflows are added. Unavailable test data will lead to fewer tests being executed, i.e. they won't fail because of missing data. If possible, datasets used in new tests should be made available to the Nansen Center such that we can run the full test suite.

##### Testing all mappers

General tests checking that the mappers don't violate the functionality of nansat and checks that some specific metadata is added, are collected in the `end2end_tests.mapper_tests` module. 

##### Testing specific data products or workflows

In typical scientific workflows, a data product is opened with Nansat and some operations are performed, e.g. adding new derived bands and exporting the results to a netcdf, or creating figures. To make sure that new versions of nansat do not harm these workflows with bugs or sudden interface changes, we collect tests for typical workflows in separate modules within the `end2end_tests` package, e.g. `test_sar`, `test_radarsat2`, etc. We encourage users and developers to add such tests to avoid such potential problems.