# ArcGIS Fetcher

The ArcGIS fetcher should fetch and store geoJSON data from an [arcgis source](../sources/arcgis) so it can be processed. Because ArcGIS makes data available as a downloadable file (in geoJSON format) all we ned to do is build the correct URL and download it to the [GeoCompare cache](../cache.md)


WORK IN PROGRESS

# Step 2: append ?f=pjson and parse for the `serviceItemId` value. also check `supportedQueryFormats` for `geoJSON`. possibly also save the name and id of this layer and increment the /0 to get more if any
#Step 3: fetch geoJSON data and store in cache folder (or somewhere, probably not memory). repeat and increment the _0 (layer id) at the end until you get a 400 bad request
# https://opendata.arcgis.com/datasets/{serviceItemId}_{layerID}.geojson


# it might be better to turn this into a simple file-fetcher since these are just json files and need no special sauce to access


1. Follow the instructions in the [ArcGIS Data Sources](../ArcGIS-Data-Sources) page to get the `serviceItemId` and `layerId
2. Fill these values into the following URL: https://opendata.arcgis.com/datasets/{serviceitemId}_{layerId}.geojson
3. a GET request to this URL will give you geoJSON data
