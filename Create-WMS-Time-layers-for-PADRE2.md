## Resources
http://docs.geoserver.org/latest/en/user/tutorials/imagemosaic_timeseries/imagemosaic_timeseries.html

http://docs.geoserver.org/latest/en/user/services/wms/time.html

## HowTo
### Create a directory for images

    mkdir my_wmst
    sudo chgrp tomcat7 my_wmst/

**Important!** The folder must have right access to tomcat7.

### Feed the layer with temporal images
You have to put all your tif or png files in the directory.
They must be named with a pattern mylayer_{time}.tif
The time pattern should be ISO Time, like `mylayer_20161105T181500Z.tif`

If you are using png, you must have 2 other files for each image to build the mosaic.
Them behavior as GeoTiff datastore actually.
- mylayer_20161105T181500Z.pgw
- mylayer_20161105T181500Z.proj

Example
~~~~~~~~~
-rw-rw-r-- 1 florent tomcat7       46 nov.  16 19:07 mpe_20161116T190659Z.pgw
-rw-rw-r-- 1 florent tomcat7 16793870 nov.  16 19:07 mpe_20161116T190659Z.png
-rw-r--r-- 1 florent tomcat7      371 nov.  16 19:07 mpe_20161116T190659Z.prj
-rw-rw-r-- 1 florent tomcat7       46 nov.  16 19:09 mpe_20161116T190913Z.pgw
-rw-rw-r-- 1 florent tomcat7 16793870 nov.  16 19:09 mpe_20161116T190913Z.png
-rw-r--r-- 1 florent tomcat7      371 nov.  16 19:09 mpe_20161116T190913Z.prj
-rw-rw-r-- 1 florent tomcat7       46 nov.  16 19:40 mpe_20161116T194053Z.pgw
~~~~~~~~~~

###Setup mosaic properties.
Add in your folder 2 property files

- indexer.properties

~~~
TimeAttribute=ingestion
ElevationAttribute=elevation
Schema=*the_geom:Polygon,location:String,ingestion:java.util.Date,elevation:Integer
PropertyCollectors=TimestampFileNameExtractorSPI[timeregex](ingestion)
~~~

- timeregex.properties
~~~
regex=[0-9]{8}T[0-9]{6}Z(\?!.\*[0-9]{8}T[0-9]{6}Z.\*)
~~~
This regexp must match your {time} pattern contained in the file name.

### Create layer in geoserver
#### Create datastore
Type Image mosaic plugin.
Set a name and set the path to your image folder, that also contains the property files.

####Publish layer
If your files are correct, you are able to publish the layer.
Activate TIME dimension, with "list of values".

> Geoserver will create a mosaic with all your images, the TIME paramater will be determined from the time in your file name uppon the regex.

**Warning!** The mosaic creation will create `mosaic.*` file  (`.shp, .properties` ..) in the image folder.
The `mosaic.properties` file also refers to `mosaic` layer name.
If you change your layer name, that will break the mosaic behavior.
## Rest commands
###See granules
http://gm-risk.pigeo.fr/geoserver-prod/rest/workspaces/test_time/coveragestores/eumetsat/coverages/eumetsat_time/index/granules.xml

### Remove granules
      curl -v -u admin:geoserver -XDELETE "http://gm-risk.pigeo.fr/geoserver-prod/rest/workspaces/test_time/coveragestores/eumetsat/coverages/eumetsat_time/index/granules.xml"

### Update index
      curl -v -u admin:geoserver -XPOST -H "Content-type: text/plain" -d "file:///home/florent/eumetsat/mosaic/" "http://gm-risk.pigeo.fr/geoserver-prod/rest/workspaces/test_time/co    veragestores/eumetsat/external.imagemosaic"

