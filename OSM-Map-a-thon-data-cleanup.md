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
Use the `CROSS_SECTION_GENERAL` and `CROSS_SECTION_DETAIL` fields to fill in the gaps in the `NUMBER_OF_LANES` field.


* **CROSS_SECTION_GENERAL:** This is a generalized classification of a roadway that describes a few things: number of lanes, if a segment is divided or undivided (center turn lanes will be an odd number undivided), if a facility is one-way. In addition, if a road is a 2-lane undivided or 3-lane undivided, special designation should be given for highways (-H) and gravel road types (-G). Highways can be defined as TxDOT or County Facilities (FM, RM, CR, SH, etc. designations) or 50 mph and up. This will be used for capacity determination in future stages of the CIP process. Possible Entries are: 2U, 2U-H, 2U-G, 3U, 3U-H, 4D, 4U, 5U, 6D, 7U, 2O, 3O, 4O (any of these designations can include “-OP” for on-street parking).

	T-T-MED-T-T = 4D (4 travel lanes with a raised median)
	
	BL-T-T-MED-T-T-BL = 4D (4 travel lanes with a raised median) and Existing Bicycle Facility says Bike Lane
	
	BBL-T-CTL-T-BBL = 3U (2 travel lanes with a center turn lane) and Existing Bicycle Facility say Buffered Bike Lane
	
	T-T-CTL-T-T = 5U (4 travel lanes with a center turn lane)
	
	T-T-CL-T-T = 4U (4 travel lanes) CL = Centerline

* **LINE_TYPE:** Location of the line in the network

	| Domain | Domain Description |
    | ------ | ------------------ |	
    | On-Street | Roadways |
    | Off-Street | Trails, transit |
    | Off-Street Connector | Connects off-street facilities with on-street facilities |
    | Street Crossing | Shows off-street facilities' continuity across streets |