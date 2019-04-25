## Bike Map Basics: 

It is possible to update the City of Austin's online  bike map as changes in the bicycle network occur. The Comprehensive  Transportation Network (CTN) is a dataset that compiles all attributes  related to the streets of Austin, and it contains the most up-to-date  data on the bicycle network. 

The map application is saved in ArcGIS Online as: [Austin Bike Map - Web Version](http://austin.maps.arcgis.com/apps/webappviewer/index.html?id=c7fecf32a2d946fabdf062285d58d40c)

The webmap is saved in ArcGIS Online as: [Austin Bike Map](http://austin.maps.arcgis.com/home/webmap/viewer.html?webmap=49e34792847a4826832e98d459567357)

The  Feature Service is saved in ArcGIS Online as: [Austin_Bike_Map](http://services.arcgis.com/0L95CJ0VTaxqcmED/arcgis/rest/services/Austin_Bike_Map/FeatureServer)

The  mxd that overrides the Feature Service is saved here:  G:\ATD\ATD_GIS\Active_Transportation\BikeMap_OnlineVersion_Publish_2.mxd

The Bike Map Vector Tile Basemap is saved in ArcGIS Online as: [Bike Map Background](https://basemaps.arcgis.com/arcgis/rest/services/World_Basemap_v2/VectorTileServer)

The Bike Map Vector Tile Basemap is edited through the [ArcGIS Vector Tile Style Editor](https://developers.arcgis.com/vector-tile-style-editor/c6ab9333d1f147328e9e2b3a13d9f91b/layers#zoom=14&center=-10877167.193448478%2c3540615.521654179%2c102100) (to learn about how to this Basemap was created, click [here).](https://austingis.bloomfire.com/posts/3389392-creating-custom-vector-tile-basemaps-online-bike-map)

The  bike map is symbolized through the CTN's BIKE_LEVEL_OF_COMFORT field.  The map is updated for several reasons, including new bicycle facilities  being installed and as a response to public feedback. Due to  limitations in ArcGIS Online, the CTN needs to be exported twice with  different parameters in order to match the symbology found in the  printed bike map. This will be further explained in the section below.



![](https://github.com/cityofaustin/atd-geospatial/blob/alan-deanda-bike-map-online-wiki-screenshots/bike_map.png)





 

## Updating the Map: 

The following is a set of steps to  take to make updates to the public-facing online version of the City of  Austin's bike map. This procedure is  to be performed weekly, or as needed.

1. In ArcMap, open the following mxd:

2. - G:\ATD\ATD_GIS\Active_Transportation\AD_CTN_EDITING.mxd

   - -  Make sure edits in the CTN's BIKE_LEVEL_OF_COMFORT field have been saved.

3. From the ArcCatalog sidebar, navigate to G:\ATD\ATD_GIS\Active_Transportation\CTN_AGOL_BikeMap_Exports.gdb\ and click on the CTN Bike Map toolbox and double-click on CTN Online Bike Map Exporter:

4. - 

     

 ![](https://github.com/cityofaustin/atd-geospatial/blob/alan-deanda-bike-map-online-wiki-screenshots/tool_location.png)

5. This  tool allows us to extract from the CTN the only data that is pertinent  to the online bike map, which makes it faster to load and easier to use  on mobile devices. The parameters on the tool are to be set as follows:

6. - **CTN:** This is the source feature class. Make it sure it always points to 

   - - Database Connections\MAINT.sde\ATD_ADMIN.comp_transportation_network

   - **Field Selector:** This selects which fields will be included in the export. The following are the only fields to be set to Visible by default:

   - - FULL_STREET_NAME
     - BIKE_LEVEL_OF_COMFORT

   - **Today's Date:** Enter today's date in MMDDYYYY format

   - **SQL Expression:**  As mentioned above, due to symbology limitations of ArcGIS Online, it  is not possible to match the symbology of the printed map in a single  feature, so the online bike map uses 2 layers to draw the map: one  contains all on-street infrastructure as well as the top of all trails,  and the second contains the background color for High Comfort Paved and  Unpaved Trails. The tool automatically creates two separate layers using  the following SQL:

   - - Tops: BIKE_LEVEL_OF_COMFORT IS NOT NULL
     - Background: ( BIKE_LEVEL_OF_COMFORT = 'HP' ) OR( BIKE_LEVEL_OF_COMFORT = 'HU' )

   - **Bike Map Export:** Make sure that the export location for is set to: 

   - - **Front:**

     - 1. G:\ATD\ATD_GIS\Active_Transportation\CTN_AGOL_BikeMap_Exports.gdb\BikeMap_Export_%Today's Date%

     - **Back:**

     - 1. G:\ATD\ATD_GIS\Active_Transportation\CTN_AGOL_BikeMap_Exports.gdb\BikeMap_Export_%Today's Date%_greenbacks

7. Once  both top and background layers are saved, notify the ATD ArcGIS Online  Manager so they can switch the old layers for the new.
