Occassionally, the DTS Team will receive requests from citizens requesting existing bike facilities in the City of Austin. The DTS team can create an export shapefile of the CTN with the following parameters:

* Save the shapefile in: ...\ATD_GIS\CTN\CTN_Exports_Layers\Export Shapefiles
* Save the file as bikeFacilities_MMDDYYYY
* Data exports can include existing facilities, as well as Adopted Plan Recommended Facilities, which would use the following query:
```
BICYCLE_FACILITY IS NOT NULL AND REC_BICYCLE_AAANETWORK = 'CouncilAdopted' OR REC_BICYCLE_AAANETWORK = 
'CouncilAdoptedAltAlignment'

```
    
Since the CTN compiles data about every aspect of the City of Austin's on- and off-street transportation network, it can be difficult to find the the data request among its many fields. For this reason, only the following fields should be included with data requests about the City's bike map:

* FULL_STREET_NAME
* BICYCLE_FACILITY   