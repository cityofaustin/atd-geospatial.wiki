## Field Edits
Updating the CTN to reflect existing Active Transportation facilities and Urban Trails affect several fields in the CTN. Because the CTN contains 112 fields, it is recommended that only he selection of fields below should be visible while making this type of edit. Fields in **bold** need to be edited when updating the CTN, while the others may serve for reference:

* SEGMENT_ID: Unique segment id from Street Segment feature, NULL if modified

* NETWORK_ID: Unique id based on segment id or object id if feature was modified

* FULL_STREET_ NAME: From Street Segment feature

* PREFIX_DIRECTION: From Street Segment feature  

    | Domain | Domain Description |
    | ------ | ------------------ |	
    | E | East |
    | N | North |
    | S | South |
    | W | West |

* PREFIX_TYPE: From Street Segment feature

* STREET_NAME: : From Street Segment feature

* STREET_TYPE: : From Street Segment feature

* SUFFIX_DIRECTION: From Street Segment feature

    | Domain | Domain Description |
    | ------ | ------------------ |	
    | EB | Eastbound |
    | NB | Northbound |
    | SB | Southbound |
    | WB | Westbound |

* ORIENTATION: Orientation of segment, from  E to W or N to S

    | Domain | Domain Description |
    | ------ | ------------------ |	
    | NS | North to South |
    | EW | East to West |

* **MODIFICATION:** Type of modification made to feature

	| Domain | Domain Description |
    | ------ | ------------------ |	
    | Added | New feature |
    | Attribute | Attribute change |
    | Geography | Re-alignments |
    | Split | Splitting lines |
	| None | None |
	
* **LINE_TYPE:** Location of the line in the network

	| Domain | Domain Description |
    | ------ | ------------------ |	
    | On-Street | Roadways |
    | Off-Street | Trails, transit |
    | Off-Street Connector | Connects off-street facilities with on-street facilities |
    | Street Crossing | Shows off-street facilities' continuity across streets |
	
* **BUILT_STATUS:** Current status of Urban Trails. _This field needs to be renamed URBAN_TRAIL_BUILT_STATUS, moved to the Urban Trails section, and the domains need to match those of the Urban Trails dataset._

	| Domain | Domain Description |
    | ------ | ------------------ |	
    | Existing | Existing Urban Trail |
    | Funded | Funded Urban Trail |
    | Proposed | Proposed Urban Trail |
	
* **FACILITY_TYPE:** Type of facility by mode. _This field's domains may need updating. Purpose may need to be revisited. Transit value may be added to LINE_TYPE and Urban Trail facility type may be tracked through URBAN_TRAIL_NETWORK_ID IS NOT NULL query, etc._

	| Domain | Domain Description |
    | ------ | ------------------ |	
    | Roadway | Roadway |
    | Transit | Transit |
    | Urban Trail | Urban Trail |
	
* **BICYCLE_FACILITY:** Type of bicycle facility. _Will include a 3rd column with either a screenshot or a link to examples of each facility type._

	| Domain | Domain Description | Visual Description |
    | ------ | ------------------ | ------------------ |
    | Bike Lane | A portion of the roadway that has been designated by striping, signage, and pavement markings for the preferential or exclusive use by bicyclists. A bike lane has no physical barrier (bollards, medians, raised curbs, etc) that restrict the encroachment of motorized traffic. Bike lanes are traditionally located on the right-hand side of the street, but can be located on the left-hand side of the street in specific situations. Bike lanes typically run in the same direction as traffic. See Bike Lane - Contraflow below for other configurations. | | |
    | Bike Lane - Buffered | Similar in every way to a bike lane, but are typically wider, and are separated from traffic by two wide stripes, as opposed to the single stripe of conventional bike lanes. | |
    | Bike Lane - Climbing | Climbing Bike Lanes are installed on steep roads going up hill in order to allow cyclists to climb the hill at their own pace, and without traffic intereference. In most cases where climbing bike lanes exist, only a sharrow is used in the down-hill direction. In cases where climbing bike lanes and sharrows are present, mark the bicycle facility as a climbing lane (see South Lamar between Barton Springs and Treadwell for an example). | |
	| Bike Lane - Painted | Painted Bike Lanes are usually found at intersections, and the paint is meant to highlight the location of cyclists on the road. | |
	| Bike Lane - Contraflow | Contraflow bike lanes are installed on low-traffic corridors necessary for the connectivity of a particular bicycle route (see N Lamar Service Rd between 5th and 3rd for an example) | |
	| Bike Lane - Protected One-Way | An exclusive facility that combines the user experience of a separated path with the on-street infrastructure of a conventional bike lane. A protected bicycle lane is physically separated from motor vehicle traffic and distinct from the sidewalk. Protected bicycle lanes  may be at street level, at sidewalk level, or at an intermediate height.  | |
	| Bike Lane - Protected Two-Way |An exclusive facility that combines the user experience of a separated path with the on-street infrastructure of a conventional bike lane. A protected bicycle lane is physically separated from motor vehicle traffic and distinct from the sidewalk. Protected bicycle lanes may be at street level, at sidewalk level, or at an intermediate height.   | |
	| Bike Lane - Removed | Bike lanes that have been removed. _check with Active Transportation for more detailed description._ | |
	| Bike Lane - Suggested | Bike lanes that have been suggested by citizens. _check with Active Transportation for more detailed description._ | |
	| Bike Lane - wParking | Bike Lanes where parking is allowed (see Lost Creek Boulevard) | |
	| Neighborhood Bikeway | The following are the recommended speed and volume targets (2014): Speeds: the 85th percentile speed should be managed to be at 25 mph or less, with 20 mph as the preferred speed. Volumes: motor vehicle volumes should be managed to be under 1500 vehicles per day, with up to 3000 vehicles per day allowed in limited sections of the corridor. Additionally, quiet streets must have signage and sharrows. _Check with Active Transportation to see if definition has been updated recently._ | |
	| Sharrows | Street markings placed in the travel lane to indicate where people should preferably cycle. | |
	| Wide Shoulder | A shoulder can accommodate bicyclists if it is adequate in width (~10 ft min) | |
	| Wide Curb Lane | A wide curb lane is 14'+ outside lane, typically along TXDOT highway projects. | |
	| Trail - Paved | Paths physically separated from motorized vehicular traffic by an open space or barrier and are located either within the road right-of-way, or accomodated in another way, such as parkland. Paved Trails are shared by multiple users, and may also be known as Urban Trails or Shared Use Path, depending on jurisdiction. | |
	| Trail - Unpaved | Crushed granite trails that are typically ADA-accessible | |
	| Bridge | Bridges connect facilities across natural barriers, such as creeks. Bridges are only attributed as such when they connect off-street facilities, such as paved and unpaved trails. It is not necessary to designate roadway bridges, such as the Ann Richards Bridge. | |

* ONE_WAY: Direction of Travel

	| Domain | Domain Description |
    | ------ | ------------------ |	
    | N | None |
    | FT | To-from (order in which segment was digitized) | |
    | TF | From-to (order in which segment was digitized) | |
	| B | Bidirectional | |
	
* **CROSS_SECTION_DETAIL:** This is a detailed cross section denoting road elements including auto lanes, center turn lanes, bike lanes, medians, shoulders and any other area that may occur between face of curbs or edge of pavements. Anytime a transition occurs either by pavement marker or physical barrier, a new item should be noted and separated with a “-“. Examples detailed cross sections are shown below:

	4 Lane divided with a median: T-T-MED-T-T

	3 Lane section with Bike Lanes: BL-T-CTL-T-BL

	2 Lane undivided: T-CL-T

	Unmarked Road: UNMARKED

	2 lane one-way road: OW-T-T

	The following designations should be used as a comprehensive library of “tags” for this attribute:

	* BL = Bike Lane
	* BBL = Buffered Bike Lane
	* PBL = Protected Bike Lane (behind raised curb or another physical separator)
	* CTO = One-way Cycletrack
	* CTT = Two-way Cycletrack
	* CL = Center Line
	* CTL = Center Turn Lane
	* MED = Median (can be curbed or open ditch)
	* OW = One Way road (should be used to denote one-way roads at beginning of description)
	* P = Parking
	* S = Shoulder
	* UNMARKED = No pavement markings

* **CROSS_SECTION_GENERAL:** This is a generalized classification of a roadway that describes a few things: number of lanes, if a segment is divided or undivided (center turn lanes will be an odd number undivided), if a facility is one-way. In addition, if a road is a 2-lane undivided or 3-lane undivided, special designation should be given for highways (-H) and gravel road types (-G). Highways can be defined as TxDOT or County Facilities (FM, RM, CR, SH, etc. designations) or 50 mph and up. This will be used for capacity determination in future stages of the CIP process. Possible Entries are: 2U, 2U-H, 2U-G, 3U, 3U-H, 4D, 4U, 5U, 6D, 7U, 2O, 3O, 4O (any of these designations can include “-OP” for on-street parking).

	T-T-MED-T-T = 4D (4 travel lanes with a raised median)
	
	BL-T-T-MED-T-T-BL = 4D (4 travel lanes with a raised median) and Existing Bicycle Facility says Bike Lane
	
	BBL-T-CTL-T-BBL = 3U (2 travel lanes with a center turn lane) and Existing Bicycle Facility say Buffered Bike Lane
	
	T-T-CTL-T-T = 5U (4 travel lanes with a center turn lane)
	
	T-T-CL-T-T = 4U (4 travel lanes) CL = Centerline

* STREET_LEVEL: Street type level (currently only using numbers as values) _Need actual definition as to what the levels represent._

	| Domain | Domain Description |
    | ------ | ------------------ |	
    | 0 | Level 0 |
    | 1 | Level 1 |
    | 2 | Level 2 |
    | 3 | Level 3 |
	| 4 | Level 4 |
	| 5 | Level 5 |

* BIKE_ROUTE_NAME: Name of designated bike route
* **BIKE_LEVEL_OF_COMFORT:** Level of Comfort of bike facility. See Reference section for more on Level of Comfort Mapping.

	| Domain | Domain Description | Visual Representation |
    | ------ | ------------------ | --------------------- |	
    | High (H) | High Comfort ratings are most commonly associated with Protected and Buffered Bike Lanes, given the separation from traffic. However, other factors may result in other bike facilities to receive this rating, such as traffic volume, so it is possible that Bike Lanes, and even Shared Lanes receive this rating. | |
    | High Paved (HP) | High Paved Comfort ratings are used on paved trails, typically Urban Trails (paved, 10'-12' wide) | |
    | High Unpaved (HU) | High Unpaved Comfort ratings are used for unpaved trails that are suitable for transportation by users of all ages and abilities. This typically includes crushed granite trails shared with pedestrians (see Lady Bird Lake Trail), but would not include the Barton Creek Greenbelt, as it is more difficult terrain that is only truly accessible on a mountain bike and requires significant skill to traverse. | |
    | Medium (M) | Medium Comfort Ratings are most commonly associated with bike lanes, although other factors may result in other bicycle facilities to receive this rating. In fact, it is not uncommon for roadways without bicycle facilities to be rated M, as their traffic volume, street connectivity and speed limits may lead to a comfortable bicycle ride without needing further improvements. Routes suggested by citizens, for example are often designated as M. | |
	| Low (L) | Low Comfort roads are associated with high traffic volumes and speeds, and little or no bicycle facilities. Roads rated as L are marked because they are key route connections. | |
	| Extremely Low (EL) | Extremely Low Comfort ratings are given to roads not recommended for bicycle travel, and must be used with extreme caution. They are rated because they are often the only connection to other bicycle facilities. | |
	| Rough Trail (RT) | Rough Trail ratings are given to unpaved trails that are not accessible for transportation to users of all ages and abilities, and often require a mountain bike and considerable skill to traverse. They are rated when they provide key connections to on-street facilities. | |
	| Helpful Sidewalk (SS) | Helpful Sidewalk ratings are given to sidewalks that provide a safer connection between bicycle facilities than riding on the road. Helpful sidewalks are typically found along highways, and may sometimes connect to to paved and unpaved trails. | |
	| Minor Trail (TC) | This rating applies to  trails, whether paved or unpaved that is accessible to people of all ages and abilities, but that is not wide enough to accommodate two-way traffic easily. These are often connections from trails to on-street facilities. | |
	
	
* REC_BICYCLE_FACILITY: recommended bicycle facility in 2014 Bike Plan
	
	| Domain | Domain Description |
    | ------ | ------------------ |	
    | Same as BICYCLE_FACILITY above | Same as BICYCLE_FACILITY above |

* REC_BICYCLE_AAANETWORK: All Ages and Abilities Network, as adopted by or proposed to Austin City Council.  
	
	| Domain | Domain Description |
    | ------ | ------------------ |	
    | CouncilAdopted | AAA Facility adopted by Austin City Council |
	| CouncilAdoptedAltAlignment | AAA Facility alternate alignment adopted by Austin City Council |
	| Proposed | AAA Facility proposed to Austin City Council |
	
* REC_BIKE_PRIORITY: Recommended Bicycle Facility in the All Ages & Abilities Network.

	| Domain | Domain Description |
    | ------ | ------------------ |	
    | Y | Yes |
	| N | No |
		
* REC_URBAN_TRAIL_PRIORITY: Tier recommended in the 2014 Urban Trails Master Plan

	| Domain | Domain Description |
    | ------ | ------------------ |	
    | Tier 1 | Tier 1 Trails... _grab definition from UTMP._ |
	| Tier 2 | Tier 2 Trails... _grab definition from UTMP._ |
* CREATED_BY: Automatically filled audit field

* CREATED_DATE: Automatically filled audit field

* MODIFIED_BY: Automatically filled audit field

* MODIFIED_DATE: Automatically filled audit field

* **URBAN_TRAIL_NETWORK_ID:** ID field imported from the urban.trail.network dataset on MAINT. For more information on this field and how to update it, see Geometry Edits section below.

* **URBAN_TRAILS_DATA_SOURCE:** Source for Urban Trail. _Need to update domain to include all current values in urban.trail.network dataset on MAINT._

	| Domain | Domain Description |
    | ------ | ------------------ |	
    | UTMP | 2014 Urban Trails Master Plan |
	| ASMP | Austin Strategic Mobility Plan |

* URBAN_TRAIL_TYPE: _Need definition from Urban Trails Staff._

* LOCATION: Relative location of Urban Trail.


### NOTE:
Not all conditions described will be applicable in every scenario, and some may need clarification from staff, or field inspection

#### PENDING in this section: 

-[] Sketch out relationship between fields

-[] Bike facility may be used to fill in the detailed cross section


## Geometry Edits
Geometric edits happen when new off-street facilities are added, and they will need to connect to the on-street segments for proper networking.

[] off-street crossings:
these connect trails end-to-end across streets (and, ideally across ramps if they go along high-volume, high-speed roads).
off-street crossings generally carry the level of comfort, which will may be lower than the level of comfort of the off-street facility, depending on several factors

[] off-street connectors:these connect off-street segments end-to-end with on-street segments. 
off-street connectors may carry the level of comfort of the off-street facility if there is no street crossing

## Urban Trails

[] urban trails geometries may vary from what is in the ctn. it is necessary to align ctn geometry to UT geometry.

[] sometimes urban trails are more segmented than the CTN. this may be due to their need to track different surface types for maintenance, etc. to maintain parity between the networks, whenever an existing urban trail is segmented, the CTN must be split. once the split happens, both new segments will carry the original network_id, as this will be needed for joins that use the network_id, and each new segment will carry a matching urban_trail_network_id.

[] typically `Trail - Paved` is the bike facility that goes on an urban trail. However, note that bridges are bike facilities as well, and whenever an urban trail includes a bridge, the bridge must be accounted for. bike_facility `Trail - Paved` is usually assigned to either off-street connectors or off-street crossings depending on which geometry carries the level of comfort.

[] because the definition of an urban trail has been evolving since the UTMP adoption of 2014, the bike_facility may sometimes be `trail - unpaved`

[] not all segments from the urban trails dataset imported into the ctn will carry a high comfort paved rating. as previously mentioned, whenever a trail crosses a street, the crossing will be a lower comfort level. typically the comfort level assigned to crossings is medium, but there are trails that cross roads with lower than medium level of comforts. in these cases, it would be more accurate to record the level of crossing as lower than medium, although rules for assigning these values remain to be developed. it is possible that it may vary intersection by intersection. however, it is an important task, as it is not true that a street crossing is as comfortable as being on the off-street trail itself, and to record its level of comfort accurately may help guide planning decisions regarding intersection improvements.

[] it is not only crossings and connectors that may be lower than high paved level of comfort. if an urban trail is not offset from a high-speed high-volume road, it may be inappropriate to assign high paved, and it may be better to assign helpful sidewalk level of comfort to it. the off-set distance is not a set measurement (although there could be a minimum threshold for high-paved) and may depend on other attributes of the parallel road.

### Reference Documents:

[2014 Bicycle Master Plan Update](https://austintexas.gov/sites/default/files/files/2014_Austin_Bicycle_Master_Plan__Reduced_Size_.pdf)

[2014 Urban Trails Master Plan](https://app.box.com/s/i80p4ee7vytuq67k9pgz)

[4 types of cyclists summary](https://www.portlandoregon.gov/transportation/article/158497)

[Study on 4 types of cyclists](https://www.portlandoregon.gov/transportation/44597?a=237507). 

[Level of Comfort Mapping in Austin Part 1](https://peopleforbikes.org/blog/mapping-comfort-how-psychological-stress-influences-bike-maps/)

[Level of Comfort Mapping in Austin Part 2](https://peopleforbikes.org/blog/mapping-comfort-part-ii-the-new-frontier-in-online-bicycle-maps/)