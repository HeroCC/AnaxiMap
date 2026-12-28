# Anaxi Tile Downloader
Downloads and stitches images downloaded from Map Tile servers.

## Installing
We recommend installing AnaxiMap via the use of `uv tool`, which makes a new unique virtual environment for us.

To [install uv](https://docs.astral.sh/uv/getting-started/installation/) on MacOS:
```shell
brew install uv
```

Then, install AnaxiMap:
```shell
uv tool install git+https://github.com/HeroCC/AnaxiMap.git
anaxi --help
```

## Usage
After installing, you can run the program with `anaxi`. It will prompt you for your bounding Lat and Long coordinates, zoom, and tile server URL.

For best results, the larger the area you select with your lat & long, the smaller you should have your zoom. If your zoom is too big, downloading will take longer, your resulting stitched file will be larger, and the tile server may throttle / restrict your usage. See this [OpenStreetMap Wiki page](https://wiki.openstreetmap.org/wiki/Zoom_levels) for scaling and examples, and [this tool](https://tools.geofabrik.de/calc "estimates file-size for bounds") to generate a bounding box.

The program will tell you the coords it rounded to (make a note of these for geolocation, they are the top right and bottom left of the generated image), and start downloading the tiles to the `tiles/` folder.

After downloading all tiles, you will be asked if you'd like to stitch together the images. Type "y" to continue, or anything else to exit. The tiles will be stitched together, and saved to a file named with the pattern `Map_XMIN-XMAX_YMIN-YMAX.(.png|.jpg)`.

## Example
The following example will download and stitch tiles within an area of the MIT campus in Cambridge, Massachusetts.

### Command line format
```
$ # Command-line format
$ anaxi -h
Starting Anaxi Tile Downloader...

usage: anaxi [-h] [--tilesDir TILESDIR] [--stitchFormat STITCHFORMAT]
               [--noStitch] [--forceDownload] [--printSourcesAndExit]
               [--dryRun]
               latStart lonStart latEnd lonEnd zoom tileServer

Download and stitch tile images from GIS / TMS Tile Servers

positional arguments:
  latStart              Starting Latitude Coordinate
  lonStart              Starting Longitude Coordinate
  latEnd                Ending Latitude Coordinate
  lonEnd                Ending Longitude Coordinate
  zoom                  Level of Zoom / Detail (more zoom + large area = huge
                        image)
  tileServer            URL (or ID) of the Tile Server to download from

optional arguments:
  -h, --help            show this help message and exit
  --tilesDir TILESDIR   Where to save tiles / Map
  --stitchFormat STITCHFORMAT
                        Format to save stitched Map as
  --noStitch            Don't stitch tiles together
  --forceDownload       Skip checking if files are already downloaded
  --printSourcesAndExit Print known tile sources and exit
  --dryRun              Print download area, expected number of tiles and exit

$ anaxi 42.363531 -71.096362 42.354185 -71.069741 17 https://tile.openstreetmap.org/%zoom%/%xTile%/%yTile%.png
```

### Interactive Format
```
$ anaxi
Starting Anaxi Tile Downloader...
Enter Starting Latitude: 42.363531
Enter Starting Longitude: -71.096362
Enter Ending Latitude: 42.354185
Enter Ending Longitude: -71.069741
Zoom / Level of Detail (usually 0-18, larger = more data & detail): 16
Would you like to stitch images together? (Y/n) y
Format to save as [Blank for suggested, or .jpg, .png, .tiff, etc]:
Tile Server URL: https://tile.openstreetmap.org/%zoom%/%xTile%/%yTile%.png
Starting at North-West corner: [42.366661663732735, -71.0980224609375]
Ending at South-East corner: [42.34636533160188, -71.0595703125]
Downloading X tiles 19825 through 19831
Downloading Y tiles 24238 through 24242
Downloading a total of 35 tiles
Downloading https://tile.openstreetmap.org/16/19825/24238.png to 16_19825_24238.png
Downloading https://tile.openstreetmap.org/16/19826/24238.png to 16_19826_24238.png
Downloading https://tile.openstreetmap.org/16/19827/24238.png to 16_19827_24238.png
...
Download Complete!
Stitching images...
Changing tile width to 256
Changing tile height to 256
Stitching 16_19829_24242.png
Stitching 16_19830_24242.png
Stitching 16_19831_24242.png
...
Format to save as [Blank for suggested, or .jpg, .png, .tiff, etc]:
Saving to Map_16_19825-19831_24238-24242.png...
Stitched image saved to tiles/Map_16_19825-19831_24238-24242.png
```

## Potential Servers
Run `anaxi --printSourcesAndExit` to list the built-in tile URLs and their IDs. Pass an ID or a URL template as the tile server.

Check the provider's download and attribution terms before stitching an area. For example, the [OpenStreetMap standard tile policy](https://operations.osmfoundation.org/policies/tiles/) prohibits bulk downloading and offline prefetching.

Use `%zoom%`, `%xTile%`, and `%yTile%` for the corresponding fields in a Web Mercator raster tile URL. Follow the provider's coordinate order. Most XYZ services use zoom/x/y, while Esri and NASA GIBS use zoom/y/x.

The previews show Web Mercator tiles at zoom 15, x 9913, y 12120 and zoom 10, x 310, y 378. Transparent overlays may appear empty where no features are mapped. Zoom limits shown below come from the built-in presets.

### Base tile servers

| ID | Built-in source | What it shows | Tile 15/9913/12120 | Tile 10/310/378 |
| --- | --- | --- | --- | --- |
| 0 | Google Maps | Road map. [Google attribution policy](https://developers.google.com/maps/documentation/tile/policies) | ![Google Maps tile](https://mt.google.com/vt/lyrs=m&x=9913&y=12120&z=15) | ![Google Maps tile](https://mt.google.com/vt/lyrs=m&x=310&y=378&z=10) |
| 1 | Google Satellite | Satellite imagery. [Google attribution policy](https://developers.google.com/maps/documentation/tile/policies) | ![Google Satellite tile](https://mt.google.com/vt/lyrs=s&x=9913&y=12120&z=15) | ![Google Satellite tile](https://mt.google.com/vt/lyrs=s&x=310&y=378&z=10) |
| 2 | Google Terrain | Terrain imagery. [Google attribution policy](https://developers.google.com/maps/documentation/tile/policies) | ![Google Terrain tile](https://mt.google.com/vt/lyrs=t&x=9913&y=12120&z=15) | ![Google Terrain tile](https://mt.google.com/vt/lyrs=t&x=310&y=378&z=10) |
| 3 | Google Terrain Hybrid | Terrain with labels. [Google attribution policy](https://developers.google.com/maps/documentation/tile/policies) | ![Google Terrain Hybrid tile](https://mt.google.com/vt/lyrs=p&x=9913&y=12120&z=15) | ![Google Terrain Hybrid tile](https://mt.google.com/vt/lyrs=p&x=310&y=378&z=10) |
| 4 | Google Satellite Hybrid | Satellite imagery with labels. [Google attribution policy](https://developers.google.com/maps/documentation/tile/policies) | ![Google Satellite Hybrid tile](https://mt.google.com/vt/lyrs=y&x=9913&y=12120&z=15) | ![Google Satellite Hybrid tile](https://mt.google.com/vt/lyrs=y&x=310&y=378&z=10) |
| 5 | US National Map Imagery | U.S. aerial imagery. [USGS terms](https://www.usgs.gov/faqs/what-are-terms-uselicensing-map-services-and-data-national-map) | ![US National Map Imagery tile](https://basemap.nationalmap.gov/arcgis/rest/services/USGSImageryOnly/MapServer/tile/15/12120/9913) | ![US National Map Imagery tile](https://basemap.nationalmap.gov/arcgis/rest/services/USGSImageryOnly/MapServer/tile/10/378/310) |
| 13 | Esri Gray (dark) | Dark gray canvas. [Esri and data-provider attribution](https://developers.arcgis.com/documentation/mapping-apis-and-services/deployment/basemap-attribution/) | ![Esri Gray (dark) tile](https://services.arcgisonline.com/ArcGIS/rest/services/Canvas/World_Dark_Gray_Base/MapServer/tile/15/12120/9913) | ![Esri Gray (dark) tile](https://services.arcgisonline.com/ArcGIS/rest/services/Canvas/World_Dark_Gray_Base/MapServer/tile/10/378/310) |
| 14 | Esri Gray (light) | Light gray canvas. [Esri and data-provider attribution](https://developers.arcgis.com/documentation/mapping-apis-and-services/deployment/basemap-attribution/) | ![Esri Gray (light) tile](https://services.arcgisonline.com/ArcGIS/rest/services/Canvas/World_Light_Gray_Base/MapServer/tile/15/12120/9913) | ![Esri Gray (light) tile](https://services.arcgisonline.com/ArcGIS/rest/services/Canvas/World_Light_Gray_Base/MapServer/tile/10/378/310) |
| 15 | Esri National Geographic | National Geographic-style map. [Esri and data-provider attribution](https://developers.arcgis.com/documentation/mapping-apis-and-services/deployment/basemap-attribution/) | Unavailable at zoom 15 (preset maximum 12). | ![Esri National Geographic tile](https://services.arcgisonline.com/ArcGIS/rest/services/NatGeo_World_Map/MapServer/tile/10/378/310) |
| 16 | Esri Ocean | Shaded ocean bathymetry. [Esri and data-provider attribution](https://developers.arcgis.com/documentation/mapping-apis-and-services/deployment/basemap-attribution/) | Unavailable at zoom 15 (preset maximum 10). | ![Esri Ocean tile](https://services.arcgisonline.com/ArcGIS/rest/services/Ocean/World_Ocean_Base/MapServer/tile/10/378/310) |
| 17 | Esri Satellite | Satellite imagery. [Esri and data-provider attribution](https://developers.arcgis.com/documentation/mapping-apis-and-services/deployment/basemap-attribution/) | ![Esri Satellite tile](https://server.arcgisonline.com/ArcGIS/rest/services/World_Imagery/MapServer/tile/15/12120/9913) | ![Esri Satellite tile](https://server.arcgisonline.com/ArcGIS/rest/services/World_Imagery/MapServer/tile/10/378/310) |
| 18 | Esri Standard | Street map. [Esri and data-provider attribution](https://developers.arcgis.com/documentation/mapping-apis-and-services/deployment/basemap-attribution/) | ![Esri Standard tile](https://server.arcgisonline.com/ArcGIS/rest/services/World_Street_Map/MapServer/tile/15/12120/9913) | ![Esri Standard tile](https://server.arcgisonline.com/ArcGIS/rest/services/World_Street_Map/MapServer/tile/10/378/310) |
| 19 | Esri Terrain | Terrain and land relief. [Esri and data-provider attribution](https://developers.arcgis.com/documentation/mapping-apis-and-services/deployment/basemap-attribution/) | Unavailable at zoom 15 (preset maximum 13). | ![Esri Terrain tile](https://server.arcgisonline.com/ArcGIS/rest/services/World_Terrain_Base/MapServer/tile/10/378/310) |
| 21 | Esri Topo World | Topographic map. [Esri and data-provider attribution](https://developers.arcgis.com/documentation/mapping-apis-and-services/deployment/basemap-attribution/) | ![Esri Topo World tile](https://services.arcgisonline.com/ArcGIS/rest/services/World_Topo_Map/MapServer/tile/15/12120/9913) | ![Esri Topo World tile](https://services.arcgisonline.com/ArcGIS/rest/services/World_Topo_Map/MapServer/tile/10/378/310) |
| 22 | OpenStreetMap Standard | OpenStreetMap standard map. [© OpenStreetMap contributors](https://www.openstreetmap.org/copyright) | ![OpenStreetMap Standard tile](https://tile.openstreetmap.org/15/9913/12120.png) | ![OpenStreetMap Standard tile](https://tile.openstreetmap.org/10/310/378.png) |
| 23 | OpenStreetMap H.O.T. | Humanitarian OpenStreetMap style. [© OpenStreetMap contributors](https://www.openstreetmap.org/copyright) | ![OpenStreetMap H.O.T. tile](https://a.tile.openstreetmap.fr/hot/15/9913/12120.png) | ![OpenStreetMap H.O.T. tile](https://a.tile.openstreetmap.fr/hot/10/310/378.png) |
| 25 | OpenTopoMap | Topographic map. [OpenTopoMap attribution and terms](https://opentopomap.org/about#verwendung) | ![OpenTopoMap tile](https://tile.opentopomap.org/15/9913/12120.png) | ![OpenTopoMap tile](https://tile.opentopomap.org/10/310/378.png) |
| 26 | CartoDb Dark Matter | Dark map. [CARTO and OpenStreetMap attribution](https://carto.com/attribution/) | ![CartoDb Dark Matter tile](https://basemaps.cartocdn.com/dark_all/15/9913/12120.png) | ![CartoDb Dark Matter tile](https://basemaps.cartocdn.com/dark_all/10/310/378.png) |
| 27 | CartoDb Positron | Light map. [CARTO and OpenStreetMap attribution](https://carto.com/attribution/) | ![CartoDb Positron tile](https://basemaps.cartocdn.com/light_all/15/9913/12120.png) | ![CartoDb Positron tile](https://basemaps.cartocdn.com/light_all/10/310/378.png) |
| 29 | EMODnet Bathymetry | Depth and land relief, with detailed European coverage. [EMODnet terms and attribution](https://emodnet.ec.europa.eu/en/terms-use-emodnet-online-services-data-and-data-products) | ![EMODnet Bathymetry tile](https://tiles.emodnet-bathymetry.eu/latest/mean_atlas_land/web_mercator/15/9913/12120.png) | ![EMODnet Bathymetry tile](https://tiles.emodnet-bathymetry.eu/latest/mean_atlas_land/web_mercator/10/310/378.png) |
| 31 | NASA GIBS Sea Surface Temperature | GHRSST MUR sea surface temperature; latest available date. [NASA GIBS acknowledgment](https://nasa-gibs.github.io/gibs-api-docs/) | Unavailable at zoom 15 (preset maximum 7). | Unavailable at zoom 10 (preset maximum 7). |

### Overlays

| ID | Built-in source | What it shows | Tile 15/9913/12120 | Tile 10/310/378 |
| --- | --- | --- | --- | --- |
| 12 | Esri Boundaries Places | Boundaries and place labels. [Esri and data-provider attribution](https://developers.arcgis.com/documentation/mapping-apis-and-services/deployment/basemap-attribution/) | ![Esri Boundaries Places tile](https://server.arcgisonline.com/ArcGIS/rest/services/Reference/World_Boundaries_and_Places/MapServer/tile/15/12120/9913) | ![Esri Boundaries Places tile](https://server.arcgisonline.com/ArcGIS/rest/services/Reference/World_Boundaries_and_Places/MapServer/tile/10/378/310) |
| 20 | Esri Transportation | Roads and transportation features. [Esri and data-provider attribution](https://developers.arcgis.com/documentation/mapping-apis-and-services/deployment/basemap-attribution/) | ![Esri Transportation tile](https://server.arcgisonline.com/ArcGIS/rest/services/Reference/World_Transportation/MapServer/tile/15/12120/9913) | ![Esri Transportation tile](https://server.arcgisonline.com/ArcGIS/rest/services/Reference/World_Transportation/MapServer/tile/10/378/310) |
| 28 | Esri Ocean Reference | Ocean labels and selected depth values. [Esri and data-provider attribution](https://developers.arcgis.com/documentation/mapping-apis-and-services/deployment/basemap-attribution/) | Unavailable at zoom 15 (preset maximum 10). | ![Esri Ocean Reference tile](https://server.arcgisonline.com/ArcGIS/rest/services/Ocean/World_Ocean_Reference/MapServer/tile/10/378/310) |
| 30 | OpenSeaMap Seamarks | Buoys, beacons, lights, and other navigation aids. [OpenSeaMap and OpenStreetMap licensing](https://wiki.openstreetmap.org/wiki/OpenSeaMap) | ![OpenSeaMap Seamarks tile](https://tiles.openseamap.org/seamark/15/9913/12120.png) | ![OpenSeaMap Seamarks tile](https://tiles.openseamap.org/seamark/10/310/378.png) |

NASA GIBS also serves Aqua MODIS chlorophyll-a imagery at zooms 0–7. A dated template is `https://gibs.earthdata.nasa.gov/wmts/epsg3857/best/MODIS_Aqua_L2_Chlorophyll_A/default/2025-08-01/GoogleMapsCompatible_Level7/%zoom%/%yTile%/%xTile%.png`. Coverage varies by date and cloud cover.

For overlays, download the base and overlay with the same bounds and zoom and different `--name` values. Save the overlay as PNG and combine the stitched outputs in a GIS or image editor. Use rendered tiles for research context.

### Bathymetry and navigation data

| Resource | What it provides | Tile 15/9913/12120 | Tile 10/310/378 |
| --- | --- | --- | --- |
| [GEBCO global grid](https://www.gebco.net/data-products/gridded-bathymetry-data) | Gridded bathymetry data for numerical depths; previews use the GEBCO WMS. [GEBCO terms and attribution](https://www.gebco.net/data-products/gridded-bathymetry/terms-of-use) | ![GEBCO zoom 15 preview](https://wms.gebco.net/mapserv?service=WMS&version=1.1.1&request=GetMap&layers=GEBCO_LATEST&styles=&srs=EPSG:4326&width=256&height=256&format=image/png&bbox=-71.09252930,42.35042512,-71.08154297,42.35854392) | ![GEBCO zoom 10 preview](https://wms.gebco.net/mapserv?service=WMS&version=1.1.1&request=GetMap&layers=GEBCO_LATEST&styles=&srs=EPSG:4326&width=256&height=256&format=image/png&bbox=-71.01562500,42.29356419,-70.66406250,42.55308029) |
| [EMODnet Bathymetry](https://emodnet.ec.europa.eu/en/bathymetry) | A digital terrain model for numerical depths; its rendered tile service is listed above. [EMODnet terms and attribution](https://emodnet.ec.europa.eu/en/terms-use-emodnet-online-services-data-and-data-products) | ![EMODnet zoom 15 tile](https://tiles.emodnet-bathymetry.eu/latest/mean_atlas_land/web_mercator/15/9913/12120.png) | ![EMODnet zoom 10 tile](https://tiles.emodnet-bathymetry.eu/latest/mean_atlas_land/web_mercator/10/310/378.png) |
| [NOAA electronic navigational charts](https://nauticalcharts.noaa.gov/charts/noaa-enc.html) | Official U.S. electronic navigational charts; previews use the NOAA Chart Display Service. [NOAA ENC user agreement](https://charts.noaa.gov/ENCs/ENC_Agreement.shtml) | ![NOAA zoom 15 chart](https://encdirect.noaa.gov/arcgis/rest/services/MarineChart_Services/NOAACharts/MapServer/tile/15/12120/9913) | ![NOAA zoom 10 chart](https://encdirect.noaa.gov/arcgis/rest/services/MarineChart_Services/NOAACharts/MapServer/tile/10/378/310) |


### Other sources

Stamen Terrain, Toner, Toner Lite, and Watercolor moved to [Stadia Maps](https://docs.stadiamaps.com/guides/migrating-from-stamen-map-tiles/). For Anaxi, use a Stadia API key. For example, use `https://tiles.stadiamaps.com/tiles/stamen_terrain/%zoom%/%xTile%/%yTile%.png?api_key=YOUR_KEY`. For the other styles, use `stamen_toner`, `stamen_toner_lite`, or `stamen_watercolor` (JPEG). Enter the keyed URL at the interactive prompt to keep it out of the command recorded in the stitched map's `.info` file.

* [Seascape](https://github.com/openwatersio/seascape) — global bathymetry as Terrarium-encoded raster DEM and vector tiles for MapLibre / Mapbox GL. These require styling or decoding to display as a map.
* [USGS National Map services](https://apps.nationalmap.gov/services/)
* [Index of many TMS Servers](https://qms.nextgis.com/)
* [MapTiler Cloud](https://cloud.maptiler.com/maps/) (free account for non-commercial use)
* https://wiki.openstreetmap.org/wiki/Tile_servers
* https://wiki.openstreetmap.org/wiki/Slippy_map_tilenames#Tile_servers
* https://www.trailnotes.org/FetchMap/TileServeSource.html

## See Also
* [Bounding Box generator / size estimator](https://tools.geofabrik.de/calc/)
* [Alternate bounding box generator](https://boundingbox.klokantech.com/)
* [USGS National Map Viewer](https://apps.nationalmap.gov/viewer/)
* [QGis: FOSS geographical information system](https://github.com/qgis/QGIS)
* [Official Google Maps Tile API](https://developers.google.com/maps/documentation/tile/#map_tiles)
* [Alternative Map Tile Downloader](https://wiki.openstreetmap.org/wiki/GDAL2Tiles)
* [Samples of tiles from various sources](https://allmapsoft.com/tilesample.html)
* [Unoficcial Google Maps Tile URL Schema](https://stackoverflow.com/a/33023651/1709894)
* [TMS](https://wiki.openstreetmap.org/wiki/TMS) and [Slippy](https://wiki.openstreetmap.org/wiki/Slippy_map_tilenames) standards
* https://wiki.osgeo.org/wiki/MapSlicer
* https://github.com/nst/gmap_tiles

