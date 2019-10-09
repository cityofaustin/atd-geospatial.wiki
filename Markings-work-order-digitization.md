# Markings work order digitization

## Contents

* [Version editing](Markings-work-order-digitization#version-editing)
* [Resources needed](Markings-work-order-digitization#resources-needed)
* [Creating an issue in GitHub](Markings-work-order-digitization#Creating-an-issue-in-GitHub)
  * [When submitting a ticket](Markings-work-order-digitization#When-submitting-a-ticket)
  * [Finishing the ticket](Markings-work-order-digitization#Finishing-the-ticket)
* [Digitizing the work order](Markings-work-order-digitization#Digitizing-the-work-order)
  * [Creating new features](Markings-work-order-digitization#Creating-new-features)
  * [Modifying existing features](Markings-work-order-digitization#Modifying-existing-features)
  * [Finishing work order in Data Tracker](Markings-work-order-digitization#Finishing-work-order-in-Data-Tracker)
* [Things to look out for](Markings-work-order-digitization#Things-to-look-out-for)
  * [Geocoding](Markings-work-order-digitization#Geocoding)
  * [Attribute Assistant](Markings-work-order-digitization#Attribute-Assistant)

## Version Editing
* The version ATD_ADMIN.ATD_Markings has been created, and it is under this version that individuals will work in separate versions while digitizing markings.
* All attribution (except markings_ID) will now happen in ATD_ADMIN.AD_Markings
   * 	Edits are then reconciled and posted to ATD_ADMIN.ATD_Markings
   * 	Edits are then reconciled and posted to _DEFAULT_

### Changes to Attribute Assistant ID Generation ###

Since the edits now happen in a version, the rules of Attribute Assistant related to ID Generation cannot run   `on-create` anymore, and it has been changed to run on `manual`. Once edits are posted to _DEFAULT_, the editor will need to enter an edit session, select all records recently created and run Attribute Assistant manually. This ensures that new features get assigned an ID correctly, regardless of which version the edits happen in. 

## Resources needed

* Access to markings_long_line, markings_short_line, markings_specialty_line, and markings_specialty_point in GISMAINT
* Attribute Assistant add-in: <https://solutions.arcgis.com/shared/help/attribute-assistant/>
  * Need to be given read/write access to DynamicValue and GenerateId in GISMAINT before Attribute Assistant will work correctly
* Street view add-in: File Path G:\ATD\ATD_GIS\03_RESOURCES\Tools_Scripts\StreetView_browser
* City of Austin ArcGIS Online account
* Nearmap toolbar add-in and Nearmap imagery
* Markings_Digitizing_Assets_ATTRIBUTE_ASSISTANT_MAINT.mxd (Need ArcGIS v10.5 as of the time of writing this), which can be found in G:\ATD\ATD_GIS\DATA_COLLECTION\Markings_Digitizing_Assets
* [[Markings data dictionary]] to answer any questions about what a field is used for.

Access the Data Tracker website here: <http://transportation.austintexas.io/data-tracker/#home/work-orders-markings/markings/>
That link will take you to the main page for Markings work orders which defaults to the "Need To Be Issued" tab. All of the GIS work to be done is under the "GIS QA" tab on that same row which is highlighted with a red box in the following image.

[[/images/toGISQA.png|Screen shot of data tracker showing how to get to the GIS QA tab]]

You will see the following showing the work orders in the GIS QA status:

[[/images/atGISQA.png]]

If there are 6 or more work orders, it will give a count of the work orders under the search by keyword box and to the left of the word export. In the case of 6 work orders, it would display "Showing 1-6 of 6". The default is for 100 records to be shown per page.

## Creating an issue in GitHub

In GitHub there is an Epic that has been created to house all of the markings work orders. It can be found [here](https://github.com/cityofaustin/atd-geospatial/issues/19).

### When submitting a ticket

```markdown
Update: Markings work orders mm/dd/2019

XX total work orders currently in GIS QA
```

I use the date I start working on that set of work orders to fill in the mm/dd. The tags for the work orders are generally Impact: 3-Minor, Service: Geo, Type: Data, and Workgroup: SMB.

### Finishing the ticket

```markdown
Worked on XX work order(s)
Created/updated XX markings short line features
Created/updated XX markings specialty line features
Created/updated XX markings specialty point features

Comments: *add any comments about what was done, any issues that occurred or anything like that.*
```

There are times where you will have worked on more work orders than you started with and that is okay. Filling in the values for short line, specialty line, and specialty point features is done by sorting by the MODIFIED_DATE field and then selecting everything that was modified since you started on that set of work orders and grabbing the number of records selected.

## Digitizing a work order

Open a work order in GIS QA and look at the Jobs done for that work order. As can be seen by the following image, the work done for this work order contained long line, short line, and specialty markings features.

[[/images/MWO.png|Screenshot of a work order in Data Tracker]]

For this work order, the specifications and materials used for short line and specialty marking points can be seen here:

[[/images/sl_specs.png]]  
[[/images/smPt_specs.png]]

In this case there is 1 crosswalk being placed (with 9 bars) and 2 turn arrows.

These specifications and materials are what dictate what gets updated as sometimes only one direction will have work done while the other three directions of an intersection have nothing done to them. The directions are generally listed in the Intersection Leg fields, though sometimes they are reversed because it was entered as direction of travel instead of direction from the intersection (e.g., it says East but is actually the Eastbound direction of travel which is West from the intersection).

In the .mxd, first make sure the Geocoding toolbar is turned on and that it is set to Geocode/COA_Composite_Locator. If you do not have the Geocoder available in the dropdown, you will need to add a server connection under GIS Servers. Click Add ArcGIS Server, Use GIS services, and put `http://coaagssomprd.coacd.org/arcgis/rest/services` into Server URL. If you do not have the COA_Composite_Locator selected and instead use the ArcGIS World Locating Service, you will use ArcGIS Online service credits (0.04 per geocode). In the geocoding toolbar type in the address or intersection given, which in this case is Pleasant Valley Dr & Teri Rd. It will take you to the address or intersection and generally does not need the directional typed in.

[[/images/intersection.png]]

### Creating new features

While there are no new features in the example work order, the 3 main edited features have templates setup in the .mxd to aid in drawing them quicker.

[[/images/CreateFeatures.png]]

When placing new features, the following fields need to have data added to them:

| Field name | Type |
|------------|------|
| BARS | Only used for Continental Crosswalks. Entered as a number. |
| MARKING_TEXT_NOTE | Used for how many "teeth" in a Yield bar. Entered as "n TEETH"
| CBD | Yes or No |
| SIGNAL_INTERSECTION | Yes or No. Sometimes this does not get triggered correctly. |
| OTHER_AREA | Yes or No |
| SCHOOL | Yes or No |
| LOCATION_STATUS | Domain dropdown (setting as Active) |
| MATERIAL | Domain dropdown (almost everything except for Curbs is Preformed Thermoplastic) |
| COLOR | Domain dropdown (make sure it is the correct color) |
| DIRECTION | Cardinal direction feature is from intersection |
| INSTALL_DATE | Date that it was installed; pulled from work order |

Sometimes the features are visible in the nearmap imagery and can be easily digitized. Other times, there is a long stretch of work done after the latest nearmap imagery and you can either guess at the location of the features or georeference the plans if there are enough new features to make it worthwhile.

The four Yes or No fields are unique in that three of the fields (CBD, SIGNAL_INTERSECTION, and SCHOOL) control what goes into the fourth field (OTHER_AREA). If any of CBD, SIGNAL_INTERSECTION, or SCHOOL are set to Yes, then OTHER_AREA would be set to No. If all of CBD, SIGNAL_INTERSECTION, or SCHOOL are set to No, then OTHER_AREA would be set to Yes.

### Modifying existing features

In the case of this work order, there is a crosswalk changing from a traverse (which is a grey line) to a continental crosswalk (which is close to orchid in color). In this case, it is as simple as selecting the feature and in the attributes window highlighting the subtype, clicking the `[...]` button, and selecting the appropriate type (being Continental here).

[[/images/Choose_symbol_class.png]]

The following are fields to check to make sure they are up to date:

| Field name | Type |
|------------|------|
| LOCATION_STATUS | Domain dropdown (usually setting to Active) |
| COLOR | Domain dropdown (make sure it is the correct color) |
| DIRECTION | Cardinal direction feature is from intersection |
| INSTALL_DATE | Date that it was installed; pulled from work order |

For markings_short_line, in addition to the fields listed above, the following are fields that should be checked for completeness:

| Field name | Type |
|------------|------|
| BARS | Used for Continental Crosswalks. Entered as a number only |
| MARKING_TEXT_NOTE | Used for how many "teeth" in a Yield bar. Entered as "n TEETH"
| CBD | Yes or No |
| SIGNAL_INTERSECTION | Yes or No |
| OTHER_AREA | Yes or No |
| SCHOOL | Yes or No |

For the SCHOOL field, the initial calculation for a "Yes" value was done at a set distance from schools or if it was located along a Safe Routes to Schools path. With that initial caluclation, sometimes only the crosswalk was edited and other short line features, such as a stop bar, do not have that set to "Yes". If the feature should have a "Yes" for SCHOOL, then the SCHOOL_ZONE_ID and SCHOOL_NAME fields need to be completed otherwise they should be left blank.

### Finishing work order in Data Tracker

Before moving on, do not forget to __save your edits__. Found it best to save before finishing the work order because if the save messes up you are able to easily go back and redo the work. After all points and lines have been created or updated, the last step is to add the street segments that work was completed on to the work order. This is easier if it is just short line or specialty markings, but it can be harder if long line is involved. In that case, you at times have to measure striping to see how far they may have gone doing long line features. Remember that a double yellow consists of 2 parallel stripes. The place you add is the Edit GIS button. When you click that it brings you to the following screen:

[[/images/EditGIS.png]]

You will enter the street segments work was completed on under Street Segment IDs. With the way this form in knack works, you can only enter one value at a time. You can select the street segments and copy the values from ArcGIS to paste into the form. One thing to note is that if the segment has been entered into a previous work order it will show up when you paste it in. If it has not been added previously, you will need to select the grey + button and then paste the segment ID into the text box that shows up. The following screenshot shows the example's street segments:

[[/images/Street_Segment_ID.png]]

After each segment has been entered, the final step is to click the GIS Q/A Complete drop down, select Yes, and then press the Submit button. This will finalize the GIS portion of the Markings work order and will move it to the next phase of Final Review which is done by the Markings Team. When you press Submit, it will take you back to the main page for that work order. You will be able to confirm it is in Final Review on the page as the color and text of the status will have changed to a green color and say "FINAL REVIEW".

## Things to look out for

### Geocoding

One of the best things to do when there is an issue trying to geocode an address or intersection is to look at the attached plans. Generally there will be a way of identifying where the work was done, be it a line drawing from CAD or a marked up aerial image. But, there are times when there is no plan attached to the work order and you only have what comments may exist or the work that was actually completed.

Sometimes when entering an address specified in the work order the geocoder will say that the address was not found or will take you to a random location along the street segment. One example of this is 903 Trinity St, which was used for a work order in the past. Since there is no 903 Trinity St the geocoder ends up saying it found the address of 74 Trinity St which is south of Cesar Chavez St. This is easier to find the correct location because of the grid layout downtown, but can pose an issue in some neighborhoods. In those cases, it is necessary to pay attention to the block number of the street segments to correctly identify the location. One thing to remember is that all address numbers count up in every direction from the intersection of Town Lake and Congress St.

Another issue that comes up is when a road is incorrectly named in the work order. An example would be a work order that said work was done on 46th St when it was really on 45th St. Sometimes there will be comments in the work order saying it was done on this street instead of that one, but sometimes the work being done needs to be taken into context to correctly identify the street work was completed on.

Lastly, there will be times when an intersection is given, but does not exist. An example would be W Cesar Chavez St and S 1st St. On [google maps](https://goo.gl/maps/WfMszexqhN792b4a7), it shows S 1st St connecting with W Cesar Chavez St, but in TRANSPORTATION.street_segments both Guadalupe St and Lavaca St continue south of W Cesar Chavez St until they come together at the bridge. At that point it becomes S 1st St. Because of this, the geocoder fails to find the intersection and you have to manually locate it. Again, it is easy to find this intersection as it is well known where those segments are, but can pose a problem with something like Cameron Rd and Pleasant Rd are given as an intersection as it is not as commonly known.

### Attribute Assistant

In some cases Attribute Assistant will pull an intersection ID from an intersection point that is in no way connected to the road segment that feature is placed on. This is because the Intersection ID is pulled from the nearest neighbor. In that case, it is important to pay attention to the Thiessen polygon feature that was created from the intersection points to show the closest location. (Description of the tool can be found [here](https://desktop.arcgis.com/en/arcmap/10.5/tools/analysis-toolbox/create-thiessen-polygons.htm).) A visual showing a location where this could happen is shown below:

[[/images/thiessen_intersections.png]]

In this example image, If any feature were to be placed along the E Stassney Ln segments of 3261182, 3261193, 3261198, or 3261201, it would have an Intersection ID that is not from either intersection along E Stassney Ln and is instead off of Battle Bend Blvd which is located to the north.

Another issue with Attribute Assistant is that it does not automatically fill in Yes or No in the OTHER_AREA or SCHOOL fields even though it is set to calculate those values. Never got around to looking into it, but you will need to assign Yes or No to those two fields. An explanation of what the different fields are for can be found on the [[Data dictionary|Markings data dictionary]]
