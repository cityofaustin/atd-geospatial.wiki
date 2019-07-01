# Markings Features

## Contents

* [Markings Long Line](Markings-data-dictionary#Markings-Long-Line)  
* [Markings Short Line](Markings-data-dictionary#Markings-Short-Line)  
* [Markings Specialty Line](Markings-data-dictionary#Markings-Specialty-Line)  
* [Markings Specialty Point](Markings-data-dictionary#Markings-Specialty-Point)  

## Markings Long Line

*NOTE: While the feature currently has 1100 records, at this time there are no features being created or updated. The fields are shown here for completeness.*

* **INTERSECTION_ID**: Intersection identifier of where long line is located. Taken from the INTERSECTION_ID field of LOCATION.coa_intersection_points.  
Attribute Assistant info:  
Method: NEAREST_FEATURE, Info: coa_intersection_points|COA_INTERSECTION_POINTS_ID|1000, On Create, On Change (Geometry), Manual Only

* **SEGMENT_ID**: Street segment identifier of where long line is located. Taken from the SEGMENT_ID field of TRANSPORTATION.street_segments  
Attribute Assistant info:  
Method: NEAREST_FEATURE, Info: street_segment|SEGMENT_ID|1000, On Create, On Change (Geometry), Manual Only

* **DESCRIPTION**: Description of asset location

* **COMMENTS**: Comments of asset location

* **LONG_LINE_TYPE** (*D_ATD_LONG_LINE_TYPE*): Type of long line

Domain | Domain Description
-------|-------------------
BIKE LANE | Bike Lane
CENTERLINE | Centerline
EDGE LINE | Edge Line
LANE LINE | Lane Line
TWO WAY LEFT TURN LANE | Two Way Left Turn Lane
TURN BAY | Turn Bay
LANE LINE EXTENSIONS | Lane Line Extensions (Tracks)

* **SUBTYPE** (*D_ATD_MARKING_SUB_TYPE*): Type of crosswalk, either a transverse or continental

Domain | Domain Description
-------|-------------------
CONTINENTAL | Continental
TRANSVERSE | Transverse
LEFT | Left
RIGHT | Right
TEETH | Teeth (Yield)
LINE | Line (Yield)
STALL | Stall (Parking)
STREET | Street (Parking)
STRAIGHT_LT | Straight, Right turn
STRAIGHT_RT | Straight, Left turn
U TURN | U Turn
LEFT TURN RIGHT TURN | Left turn, Right turn

* **MARKING_TEXT_NOTE**: Notes on the display of long line

* **ALTERNATE_ID**: Alternate unique identifier

* **LOCATION_STATUS** (*ASSET_LOCATION_STATUS*): Status of long line asset based on location

Domain | Domain Description
-------|-------------------
ACTIVE | Active
APPROVED | Approved
FUTURE | Future
INAC-DCM | Inactive-Decommissioned
INACTIVE | Inactive
NEVERCON | Never Constructed
REMOVED | Removed
TOBEREMV | To Be Removed
UNDERCON | Under Construction

* **MATERIAL** (*D_ATD_MARKING_MATERIAL*): Material used to create long line is either paint or thermoplastic paint

Domain | Domain Description
-------|-------------------
PAINT | Paint
THERMOPLASTIC | Preformed Thermoplastic
GLASS BEADS | Glass Beads

* **COLOR** (*D_ATD_MARKING_COLOR*): Color of long line asset from the material

Domain | Domain Description
-------|-------------------
White | White
Yellow | Yellow
Red | Red
Blue | Blue
Other | Other
Unknown | Unknown
Green | Green

* **DIRECTION** (*D_ATD_DIRECTION*): Cardinal direction of long line asset relative to closest intersection

Domain | Domain Description
-------|-------------------
N | North
NE | Northeast
NW | Northwest
S | South
SE | Southeast
SW | Southwest
E | East
W | West

* **ASSET_CONDITION** (*D_ATD_CONDITION*): The condition of the long line asset

Domain | Domain Description
-------|-------------------
Excellent | Excellent
Very Good | Very Good
Good | Good
Fair | Fair
Poor | Poor
Very Poor | Very Poor
Unknown | Unknown

* **INSTALL_DATE**: Last installation and maintenance date of the long line asset

* **CREW_ASSIGNED**: The crew assigned to maintain the asset based on location

* **MARKINGS_LONG_LINE_ID**: Primary Key (currently not setup to be automatically created by Attribute Assistant)

## Markings Short Line

* **MARKINGS_SHORT_LINE_ID**: Primary Key (automatically created by Attribute Assistant)  
Attribute Assistant info:  
Method: GENERATE_ID, Info: MARKINGS_SHORT_LINE_SEQ|0|[SEQ]|True, On Create

* **INTERSECTION_ID**: Intersection identifier of where short line is located. Taken from the INTERSECTION_ID field of LOCATION.coa_intersection_points.  
Attribute Assistant info:  
Method: NEAREST_FEATURE, Info: coa_intersection_points|COA_INTERSECTION_POINTS_ID|1000, On Create, On Change (Geometry), Manual Only

* **SEGMENT_ID**: Street segment identifier of where short line is located. Taken from the SEGMENT_ID field of TRANSPORTATION.street_segments  
Attribute Assistant info:  
Method: NEAREST_FEATURE, Info: street_segment|SEGMENT_ID|1000, On Create, On Change (Geometry), Manual Only

* **DESCRIPTION**: Description of asset location

* **COMMENTS**: Comments of asset location

* **SHORT_LINE_TYPE** (*D_ATD_SHORT_LINE_TYPE_new*): Type of short line, either a crosswalk, stop line, yield line, or school zone line

Domain | Domain Description
-------|-------------------
CROSSWALK | Crosswalk
SCHOOL_ZONE_LINE | School Zone Line
STOP_LINE | Stop line
YIELD_LINE | Yield line

* **SUBTYPE** (*D_ATD_MARKING_SUB_TYPE*): Type of crosswalk, either a transverse or continental

Domain | Domain Description
-------|-------------------
CONTINENTAL | Continental
TRANSVERSE | Transverse
LEFT | Left
RIGHT | Right
TEETH | Teeth (Yield)
LINE | Line (Yield)
STALL | Stall (Parking)
STREET | Street (Parking)
STRAIGHT_LT | Straight, Right turn
STRAIGHT_RT | Straight, Left turn
U TURN | U Turn
LEFT TURN RIGHT TURN | Left turn, Right turn

* **BARS**: Number of bars in a continental crosswalk

* **MARKING_TEXT_NOTE**: Notes on the display of short line

* **CBD** (*D_ATD_Yorn*): Yes/No option on whether the location is within the Central Business District.  
Attribute Assistant info:  
Method: FIELD_TRIGGER, Info: Yes|CREW_ASSIGNED|CBD, On Create, On Change (Attribute), On Change (Geometry), Manual Only  
Method: INTERSECTING_BOOLEAN, Info: atd_maintenance_areas|Yes|No, On Create, On Change (Geometry), Manual Only

Domain | Domain Description
-------|-------------------
Y | YES
N | NO

* **SIGNAL_INTERSECTION** (*D_ATD_Yorn*): Yes/No option on whether the location is at a signal intersection.  
Attribute Assistant info:  
Method: FIELD_TRIGGER, Info: Yes|CREW_ASSIGNED|SIGNAL, On Create, On Change (Attribute), On Change (Geometry), Manual Only  
Method: INTERSECTING_BOOLEAN, Info: pavement_markings_int_SIGNALS|Yes|No, On Create, On Change (Geometry), Manual Only

Domain | Domain Description
-------|-------------------
Y | YES
N | NO

* **OTHER_AREA** (*D_ATD_Yorn*): Yes/No option on whether the location is at an area that is not a school , signal intersection, or Central Business District.

Domain | Domain Description
-------|-------------------
Y | YES
N | NO

* **SCHOOL** (*D_ATD_Yorn*): Yes/No option on whether the location is at a school  
Attribute Assistant info:  
Method: NEAREST_FEATURE, Info: street_segment|SEGMENT_ID|1000, On Create, On Change (Geometry), Manual Only

Domain | Domain Description
-------|-------------------
Y | YES
N | NO

* **SCHOOL_ZONE_ID**: Identifying number of the school zone short line is located

* **SCHOOL_NAME**: Name of school short line is located near

* **SCHOOL_DESC**: Description of school short line is located near

* **ALTERNATE_ID**: Alternate unique identifier

* **LOCATION_STATUS** (*ASSET_LOCATION_STATUS*): Status of short line asset based on location

Domain | Domain Description
-------|-------------------
ACTIVE | Active
APPROVED | Approved
FUTURE | Future
INAC-DCM | Inactive - Decommissioned
INACTIVE | Inactive
NEVERCON | Never Constructed
REMOVED | Removed
TOBEREMV | To Be Removed
UNDERCON | Under Construction

* **MATERIAL** (*D_ATD_MARKING_MATERIAL*): Material used to create short line is either paint or thermoplastic paint

Domain | Domain Description
-------|-------------------
PAINT | Paint
THERMOPLASTIC | Preformed Thermoplastic
GLASS BEADS | Glass Beads

* **COLOR** (*D_ATD_MARKING_COLOR*): Color of short line asset from the material

Domain | Domain Description
-------|-------------------
White | White
Yellow | Yellow
Red | Red
Blue | Blue
Other | Other
Unknown | Unknown
Green | Green

* **DIRECTION** (*D_ATD_DIRECTION*): Cardinal direction of short line asset relative to closest intersection

Domain | Domain Description
-------|-------------------
N | North
NE | Northeast
NW | Northwest
S | South
SE | Southeast
SW | Southwest
E | East
W | West

* **ASSET_CONDITION** (*D_ATD_CONDITION*): The condition of the short line asset

Domain | Domain Description
-------|-------------------
Excellent | Excellent
Very Good | Very Good
Good | Good
Fair | Fair
Poor | Poor
Very Poor | Very Poor
Unknown | Unknown

* **INSTALL_DATE**: Last installation and maintenance date of the short line asset

* **CREW_ASSIGNED**: The crew assigned to maintain the asset based on location

## Markings Specialty Line

* **MARKINGS_SPECIALTY_LINE_ID**: Primary Key (automatically created by Attribute Assistant)  
Attribute Assistant info:  
Method: GENERATE_ID, Info: MARKINGS_SPECIALTY_LINE_SEQ|0|[SEQ]|True, On Create

* **INTERSECTION_ID**: Intersection identifier of where specialty line is located. Taken from the INTERSECTION_ID field of LOCATION.coa_intersection_points.  
Attribute Assistant info:  
Method: NEAREST_FEATURE, Info: coa_intersection_points|COA_INTERSECTION_POINTS_ID|1000, On Create, On Change (Geometry), Manual Only

* **SEGMENT_ID**: Street segment identifier of where specialty line is located. Taken from the SEGMENT_ID field of TRANSPORTATION.street_segments  
Attribute Assistant info:  
Method: NEAREST_FEATURE, Info: street_segment|SEGMENT_ID|1000, On Create, On Change (Geometry), Manual Only

* **ALTERNATE_ID**: Alternate unique identifier

* **LOCATION_DESCRIPTION**: Description to help with finding the location of a specialty line based on features visible in the field.

* **LOCATION_STATUS** (*D_ATD_ASSET_LOCATION_STATUS*): Status of specialty line asset based on location.

Domain | Domain Description
-------|-------------------
ACTIVE | Active
APPROVED | Approved
FUTURE | Future
INAC-DCM | Inactive - Decommissioned
INACTIVE | Inactive
NEVERCON | Never Constructed
REMOVED | Removed
TOBEREMV | To Be Removed
UNDERCON | Under Construction

* **DIRECTION** (*D_ATD_DIRECTION*): Cardinal direction of specialty line asset relative to closest intersection

Domain | Domain Description
-------|-------------------
N | North
NE | Northeast
NW | Northwest
S | South
SE | Southeast
SW | Southwest
E | East
W | West

* **SPECIALTY_LINE_TYPE** (*D_ATD_SPECIALITY_LINE_TYPE*): Type of specialty line

Domain | Domain Description
-------|-------------------
CURBS | Curbs
DELINEATORS | Delineators
CONCRETE_DOMES | Concrete domes
RPM_LANE_SEPARATOR | RPM - Lane separator

* **NUMBER_OF_ASSETS**: Number of assets placed along the length of the specialty line

* **MARKING_TEXT_NOTE**: Notes on the display of specialty line

* **MATERIAL** (*D_ATD_MARKING_MATERIAL*): Material used to create specialty line is either paint or thermoplastic paint

Domain | Domain Description
-------|-------------------
PAINT | Paint
THERMOPLASTIC | Preformed Thermoplastic
GLASS BEADS | Glass Beads

* **COLOR** (*D_ATD_MARKING_COLOR*): Color of specialty line asset from the material

Domain | Domain Description
-------|-------------------
White | White
Yellow | Yellow
Red | Red
Blue | Blue
Other | Other
Unknown | Unknown
Green | Green

* **INSTALL_DATE**: Last installation and maintenance date of the specialty line asset

* **ASSET_CONDITION** (*D_ATD_CONDITION*): The condition of the specialty line asset

Domain | Domain Description
-------|-------------------
Excellent | Excellent
Very Good | Very Good
Good | Good
Fair | Fair
Poor | Poor
Very Poor | Very Poor
Unknown | Unknown

* **CREW_ASSIGNED**: The crew assigned to maintain the asset based on location

* **COMMENTS**: Comments of asset location

## Markings Specialty Point

* **MARKINGS_SPECIALTY_POINT_ID**: Primary Key (automatically created by Attribute Assistant)  
Attribute Assistant info:  
Method: GENERATE_ID, Info: MARKINGS_SPECIALTY_POINT_SEQ|0|[SEQ]|True, On Create

* **INTERSECTION_ID**: Intersection identifier of where specialty point is located. Taken from the INTERSECTION_ID field of LOCATION.coa_intersection_points.  
Attribute Assistant info:  
Method: NEAREST_FEATURE, Info: coa_intersection_points|COA_INTERSECTION_POINTS_ID|1000, On Create, On Change (Geometry), Manual Only

* **SEGMENT_ID**: Street segment identifier of where specialty point is located. Taken from the SEGMENT_ID field of TRANSPORTATION.street_segments  
Attribute Assistant info:  
Method: NEAREST_FEATURE, Info: street_segment|SEGMENT_ID|1000, On Create, On Change (Geometry), Manual Only

* **ALTERNATE_ID**: Alternate unique identifier

* **LOCATION_DESCRIPTION**: Description to help with finding the location of a specialty point based on features visible in the field.

* **LOCATION_STATUS** (*D_ATD_ASSET_LOCATION_STATUS*): Status of specialty point asset based on location.

Domain | Domain Description
-------|-------------------
ACTIVE | Active
APPROVED | Approved
FUTURE | Future
INAC-DCM | Inactive - Decommissioned
INACTIVE | Inactive
NEVERCON | Never Constructed
REMOVED | Removed
TOBEREMV | To Be Removed
UNDERCON | Under Construction

* **DIRECTION** (*D_ATD_DIRECTION*): Cardinal direction of specialty point asset relative to closest intersection

Domain | Domain Description
-------|-------------------
N | North
NE | Northeast
NW | Northwest
S | South
SE | Southeast
SW | Southwest
E | East
W | West

* **SPECIALTY_POINT_TYPE** (*D_ATD_SPECIALTY_PNT_TYPE*): Type of specialty point covering the categories of Word, Arrow, Symbol, Parking, Other, or Raised Pavement Markings

Domain | Domain Description
-------|-------------------
1 | Word
2 | Arrow
3 | Symbol
4 | Parking
5 | Other
6 | Raised Pavement Markings

* **SPECIALTY_POINT_SUB_TYPE**: Detailed type of point that fits under one of the SPECIALTY_POINT_TYPE categories

* **MARKING_TEXT_NOTE**:  Notes on the display of specialty point

* **MATERIAL** (*D_ATD_MARKING_MATERIAL*): Material used to create specialty point is either paint or thermoplastic paint

Domain | Domain Description
-------|-------------------
PAINT | Paint
THERMOPLASTIC | Preformed Thermoplastic
GLASS BEADS | Glass Beads

* **COLOR** (*D_ATD_MARKING_COLOR*): Color of specialty point asset from the material

Domain | Domain Description
-------|-------------------
White | White
Yellow | Yellow
Red | Red
Blue | Blue
Other | Other
Unknown | Unknown
Green | Green

* **INSTALL_DATE**: Last installation and maintenance date of the specialty point asset

* **ASSET_CONDITION** (*D_ATD_CONDITION*): The condition of the specialty point asset

Domain | Domain Description
-------|-------------------
Excellent | Excellent
Very Good | Very Good
Good | Good
Fair | Fair
Poor | Poor
Very Poor | Very Poor
Unknown | Unknown

* **CREW_ASSIGNED**: The crew assigned to maintain the asset based on location

* **COMMENTS**: Comments of asset location
