Occassionally, the DTS Team will receive requests from citizens requesting existing bike facilities in the City of Austin. The DTS team can create an export shapefile of the CTN with the following parameters:

* Save the shapefile in: G:\ATD\ATD_GIS\CTN_Export_Layers\ExportShapefiles
* Save the file as bikeFacilities_MMDDYYYY
* Data exports can include existing facilities, as well as Adopted Plan Recommended Facilities, which would use the following query:
```
BICYCLE_FACILITY IS NOT NULL AND REC_BICYCLE_AAANETWORK = 'CouncilAdopted' OR REC_BICYCLE_AAANETWORK = 
'CouncilAdoptedAltAlignment'
    
   