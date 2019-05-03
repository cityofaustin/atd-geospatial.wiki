## Field Edits
Updating the CTN to reflect existing Active Transportation facilities and Urban Trails affect several fields in the CTN. The selection of fields below should be visible during performing these edits. Fields in **bold** need to be edited when updating the CTN, while the others may serve for reference:
* SEGMENT_ID
* NETWORK_ID
* FULL_STREET_ NAME
* PREFIX_DIRECTION
* PREFIX_TYPE
* STREET_NAME
* STREET_TYPE
* SUFFIX_DIRECTION
* ORIENTATION
* **MODIFICATION**
* **LINE_TYPE**
* **BUILT_STATUS**
* **FACILITY_TYPE**
* **BICYCLE_FACILITY**
* ONE_WAY
* **CROSS_SECTION_DETAIL**
* **CROSS_SECTION_GENERAL**
* STREET_LEVEL
* BIKE_ROUTE_NAME
* **BIKE_LEVEL_OF_COMFORT**
* REC_BICYCLE_FACILITY
* REC_BICYCLE_AAANETWORK
* REC_BIKE_PRIORITY
* REC_URBAN_TRAIL_PRIORITY
* CREATED_BY
* CREATED_DATE
* MODIFIED_BY
* MODIFIED_DATE
* **URBAN_TRAIL_NETWORK_ID**
* **URBAN_TRAILS_DATA_SOURCE**
* URBAN_TRAIL_TYPE
* LOCATION

[] highlight those that have domains

[] explain each domain value, and when to select it

[] not all conditions described will be applicable in every scenario, and some may need clarification from staff, or field inspection

[] mark which fields require manual entry

[] sketch out relationship between fields

[] bike facility may be used to fill in the detailed cross section, for example


## Geometry Edits
Geometric edits happen when new off-street facilities are added, and they will need to connect to the on-street segments for proper networking.
[] off-street crossings:
these connect trails end-to-end across streets (and, ideally across ramps if they go along high-volume, high-speed roads)
off-street crossings generally carry the level of comfort, which will may be lower than the level of comfort of the off-street facility, depending on several factors
[] off-street connectors:
these connect off-street segments end-to-end with on-street segments
off-street connectors may carry the level of comfort of the off-street facility if there is no street crossing
## Urban Trails
[] urban trails geometries may vary from what is in the ctn
it is necessary to align ctn geometry to UT geometry
[] sometimes urban trails are more segmented than the CTN. this may be due to their need to track different surface types for maintenance, etc. to maintain parity between the networks, whenever an existing urban trail is segmented, the CTN must be split. once the split happens, both new segments will carry the original network_id, as this will be needed for joins that use the network_id, and each new segment will carry a matching urban_trail_network_id
[] typically trail - paved is the bike facility that goes on an urban trail. however, note that bridges are bike facilities as well, and whenever an urban trail includes a bridge, the bridge must be accounted for. bike_facility trail - paved is usually assigned to either off-street connectors or off-street crossings depending on which geometry carries the level of comfort.
[] because the definition of an urban trail has been evolving since the UTMP adoption of 2014, the bike_facility may sometimes be trail - unpaved
[] not all segments from the urban trails dataset imported into the ctn will carry a high comfort paved rating. as previously mentioned, whenever a trail crosses a street, the crossing will be a lower comfort level. typically the comfort level assigned to crossings is medium, but there are trails that cross roads with lower than medium level of comforts. in these cases, it would be more accurate to record the level of crossing as lower than medium, although rules for assigning these values remain to be developed. it is possible that it may vary intersection by intersection. however, it is an important task, as it is not true that a street crossing is as comfortable as being on the off-street trail itself, and to record its level of comfort accurately may help guide planning decisions regarding intersection improvements.
[] it is not only crossings and connectors that may be lower than high paved level of comfort. if an urban trail is not offset from a high-speed high-volume road, it may be inappropriate to assign high paved, and it may be better to assign helpful sidewalk level of comfort to it. the off-set distance is not a set measurement (although there could be a minimum threshold for high-paved) and may depend on other attributes of the parallel road.