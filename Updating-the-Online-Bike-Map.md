## Bike Map Basics 

As Austin's bicycle network is updated over time, it is necessary to reflect these changes in the City of Austin's online  bike map. Instructions for how to update the data can be found [here.](https://github.com/cityofaustin/atd-geospatial/wiki/Active-Transportattion-and-Urban-Trails-edits-to-the-CTN) This document contains instructions on how to bring these updates onto the online bike map.

### Bike Map Components
* The map application is saved in ArcGIS Online as: [Austin Bike Map - Web Version](http://austin.maps.arcgis.com/apps/webappviewer/index.html?id=c7fecf32a2d946fabdf062285d58d40c)

* The webmap is saved in ArcGIS Online as: [Austin Bike Map](http://austin.maps.arcgis.com/home/webmap/viewer.html?webmap=49e34792847a4826832e98d459567357)

* The  Feature Service is saved in ArcGIS Online as: [Austin_Bike_Map](http://services.arcgis.com/0L95CJ0VTaxqcmED/arcgis/rest/services/Austin_Bike_Map/FeatureServer)

* The map that overrides the Feature Service is saved here: `...\ATD_GIS\Active_Transportation\BikeMap_OnlineVersion_Publish_2`

* The Bike Map Vector Tile Basemap is saved in ArcGIS Online as: [Bike Map Background](https://basemaps.arcgis.com/arcgis/rest/services/World_Basemap_v2/VectorTileServer)

* The Bike Map Vector Tile Basemap is edited through the [ArcGIS Vector Tile Style Editor](https://developers.arcgis.com/vector-tile-style-editor/c6ab9333d1f147328e9e2b3a13d9f91b/layers#zoom=14&center=-10877167.193448478%2c3540615.521654179%2c102100) (to learn about how to this Basemap was created, click [here](https://austingis.bloomfire.com/posts/3389392-creating-custom-vector-tile-basemaps-online-bike-map)).

### Symbolization

The  bike map is symbolized through the [BIKE_LEVEL_OF_COMFORT field in the Comprehensive Transportation Network (CTN)](https://github.com/cityofaustin/atd-geospatial/wiki/CTN-Data-Dictionary). Due to  limitations in ArcGIS Online, the CTN needs to be exported twice with different parameters in order to match the symbology found in the  printed bike map. This will be further explained in the section below.



![](https://github.com/cityofaustin/atd-geospatial/blob/alan-deanda-bike-map-online-wiki-screenshots/bike_map.png)





 

## Updating the Map: 

1. In ArcMap, open the following mxd:

    - ...\ATD_GIS\Active_Transportation\BikeMap_OnlineVersion_Publish_2

2. From the ArcCatalog sidebar, navigate to ATD_GIS\Active_Transportation\CTN_AGOL_BikeMap_Exports.gdb\ and click on the CTN Bike Map toolbox and double-click on CTN Online Bike Map Exporter:

    - 
 ![](https://github.com/cityofaustin/atd-geospatial/blob/alan-deanda-bike-map-online-wiki-screenshots/tool_location.png)

3. This  tool allows us to extract from the CTN the only data that is pertinent  to the online bike map, which makes it faster to load and easier to use across all devices. The parameters on the tool are to be set as follows:

    - **CTN:** This is the source feature class. Make it sure it always points to 

   - - Database Connections\MAINT.sde\ATD_ADMIN.comp_transportation_network

   - **Field Selector:** This selects which fields will be included in the export. The following are the only fields to be set to Visible by default:

     - FULL_STREET_NAME
     - BIKE_LEVEL_OF_COMFORT

   - **Today's Date:** Enter today's date in YYYYMMDD format

   - **SQL Expression:**  As mentioned above, due to symbology limitations of ArcGIS Online, it  is not possible to match the symbology of the printed map in a single  feature, so the online bike map uses 2 layers to draw the map: one  contains all on-street infrastructure as well as the top of all trails,  and the second contains the background color for High Comfort Paved and  Unpaved Trails. The tool automatically creates two separate layers using  the following SQL:

     - Tops: `BIKE_LEVEL_OF_COMFORT IS NOT NULL`
     - Background: `(BIKE_LEVEL_OF_COMFORT = 'HP') OR (BIKE_LEVEL_OF_COMFORT = 'HU')`

   - **Bike Map Export:** Make sure that the export location for is set to: 

    - **Front:**

        - ATD_GIS\Active_Transportation\CTN_AGOL_BikeMap_Exports.gdb\BikeMap_Export_%Today's Date%

     - **Back:**

        - ATD\ATD_GIS\Active_Transportation\CTN_AGOL_BikeMap_Exports.gdb\BikeMap_Export_%Today's Date%_greenbacks

4. Once  both top and background layers are saved, overwrite the feature service.

    - You will need to overwrite the feature service using the correct AGOL account.

5. After overriding the service, open the [online bike map](https://arcg.is/1aTOuz) to ensure the updates are on it.
