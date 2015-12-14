#### Nansat lectures materials
 * [Introduction:](https://github.com/nansencenter/nansat-lectures/blob/master/notebooks/09%20Nansat%20introduction.ipynb) - open file, preview content and foot print
 * [Use case 1:](https://github.com/nansencenter/nansat-lectures/blob/master/notebooks/10%20Nansat%20Use%20Case%2001.ipynb) - Prepare a nice figure for publication
 * [Use case 2:](https://github.com/nansencenter/nansat-lectures/blob/master/notebooks/11%20Nansat%20Use%20Case%2002.ipynb) - Combine different data on a map
 * [Use case 3:](https://github.com/nansencenter/nansat-lectures/blob/master/notebooks/12%20Nansat%20Use%20Case%2003.ipynb) - Colocate various data¶
 * [Use case 4:](https://github.com/nansencenter/nansat-lectures/blob/master/notebooks/12b%20Nansat%20Use%20Case%2004.ipynb) - Analyze OC CCI data


Note that example scripts also exist under the cookbook folder.

<pre><code>
# Open an input satellite image with Nansat 
n = Nansat(iFileName)

# List bands and georeference of the object
print n
</code></pre>

<pre><code>
----------------------------------------
/home/antonk/nansat/tutorial/gcps.tif
----------------------------------------
Mapper: mapper_generic
----------------------------------------
Band : 1 L_645
  units: W m-2 m-1 sr-1
  colormap: jet
  short_name: nLw
  dataType: 1
  long_name: Upward spectral radiance
  standard_name: surface_upwelling_spectral_radiance_in_air_emerging_from_sea_water
  SourceFilename: /home/antonk/nansat/tutorial/gcps.tif
  time: 2011-08-15 10:05:00
  minmax: 0.000 500
  SourceBand: 1
  wkv: surface_upwelling_spectral_radiance_in_air_emerging_from_sea_water
  name: L_645
Band : 2 L_555
  units: W m-2 m-1 sr-1
  colormap: jet
  short_name: nLw
  dataType: 1
  long_name: Upward spectral radiance
  standard_name: surface_upwelling_spectral_radiance_in_air_emerging_from_sea_water
  SourceFilename: /home/antonk/nansat/tutorial/gcps.tif
  time: 2011-08-15 10:05:00
  minmax: 0.000 500
  SourceBand: 2
  wkv: surface_upwelling_spectral_radiance_in_air_emerging_from_sea_water
  name: L_555
Band : 3 L_469
  units: W m-2 m-1 sr-1
  colormap: jet
  short_name: nLw
  dataType: 1
  long_name: Upward spectral radiance
  standard_name: surface_upwelling_spectral_radiance_in_air_emerging_from_sea_water
  SourceFilename: /home/antonk/nansat/tutorial/gcps.tif
  time: 2011-08-15 10:05:00
  minmax: 0.000 500
  SourceBand: 3
  wkv: surface_upwelling_spectral_radiance_in_air_emerging_from_sea_water
  name: L_469
----------------------------------------
Domain:[200 x 200]
----------------------------------------
Projection:
GEOGCS["WGS 84",
    DATUM["WGS_1984",
        SPHEROID["WGS 84",6378137,298.257223563],
        TOWGS84[0,0,0,0,0,0,0]],
    PRIMEM["Greenwich",0],
    UNIT["degree",0.0174532925199433]]
----------------------------------------
Corners (lon, lat):
	 ( 28.25,  71.54)  ( 30.87,  71.17)
	 ( 27.14,  70.72)  ( 29.68,  70.35)
</code></pre>

<pre><code>
# Write picture with map of the file location
n.write_map(oFileName + 'map.png')
</code></pre>

![Satellite image footrpint](http://nansencenter.github.io/nansat/images/tutor_map.png)

<pre><code>
# Write indexed picture with data from the first band
n.write_figure(oFileName + 'rgb.png', clim='hist')
</code></pre>

![Indexed image](http://nansencenter.github.io/nansat/images/tutor_.png)

<pre><code>
# Reproject input image onto map of Norwegian Coast
# 1. Create domain describing the desired map
# 2. Transform the original satellite image
# 3. Write the transfromed image into RGB picture
dLatlong = Domain("+proj=latlong +datum=WGS84 +ellps=WGS84 +no_defs",
                  "-te 27 70.2 31 71.5 -ts 2000 2000")
n.reproject(dLatlong)
n.write_figure(oFileName + 'pro.png', bands=[1,2,3], clim=[0, 100])
</code></pre>

![Indexed image](http://nansencenter.github.io/nansat/images/tutor_pro.png)

<pre><code>
# Export projected satelite image into NetCDF format
n.export(oFileName + '.nc')

# Collect values from interactively drawn transect
# 1. draw transect interactively
# 2. plot the values
values, lonlat, pixlinCoord =n.get_transect()
plt.plot(lonlat['shape0']['longitude'], values['1:L_645']['shape0'], '.-')
plt.show()
</code></pre>

![Draw transect](http://nansencenter.github.io/nansat/images/transect_imshow.png)
![Plot values from transect](http://nansencenter.github.io/nansat/images/transect_plot.png)