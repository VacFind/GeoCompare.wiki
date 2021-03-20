# ArcGIS Fetcher

The ArcGIS fetcher should fetch and store geoJSON data from an [arcgis source](../sources/arcgis) so it can be processed. Because ArcGIS makes data available as a downloadable file (in geoJSON format) all we ned to do is build the correct URL and download it to the [GeoCompare cache](../cache.md)

1. Follow the instructions in the [ArcGIS Data Sources](../ArcGIS-Data-Sources) page to get the `serviceItemId` and `layerId
2. Fill these values into the following URL: https://opendata.arcgis.com/datasets/{serviceitemId}_{layerId}.geojson
3. a GET request to this URL will give you geoJSON data


This type of Fetcher should really only need to be a generic file fetcher