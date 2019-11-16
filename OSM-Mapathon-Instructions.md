# Tagging bicycle facilities #

### Bike Lane ###
![](https://github.com/cityofaustin/atd-geospatial/blob/master/wiki-images/osm-mapathon/Bike%20Lane.PNG)

|  Description   | OSM Tag |
| -------------- |  ------ |
| A portion of the roadway that has been designated by striping, signage, and pavement markings for the preferential or exclusive use by bicyclists. A bike lane has no physical barrier (bollards, medians, raised curbs, etc.,) that restrict the encroachment of motorized traffic. Bike lanes are traditionally located on the right-hand side of the street, but can be located on the left-hand side of the street in specific situations. Bike lanes typically run in the same direction as traffic. See Bike Lane - Contraflow below for other configurations. | cycleway = lane (both sides) OR<br/>cycleway:[right/left] = lane (one side)<br/> |

### Bike Lane - Buffered ###

![](https://github.com/cityofaustin/atd-geospatial/blob/master/wiki-images/osm-mapathon/Bike%20Lane%20-%20Buffered.PNG)

|  Description   | OSM Tag |
| -------------- |  ------ |
| Similar in every way to a bike lane, but are typically wider, and are separated from traffic by two wide stripes, as opposed to the single stripe of conventional bike lanes.| cycleway = buffered_lane <br/>(both sides)  OR<br/>cycleway:[right/left] = lane AND cycleway:[right/left]:buffer = yes (one side) |

### Bike Lane - Climbing ###

![](https://github.com/cityofaustin/atd-geospatial/blob/master/wiki-images/osm-mapathon/Bike%20Lane%20-%20Climbing.PNG)

|  Description   | OSM Tag |
| -------------- |  ------ |
 | Climbing Bike Lanes are installed on steep roads going up hill in order to allow cyclists to climb the hill at their own pace, and without traffic interference. In most cases where climbing bike lanes exist, only a sharrow is used in the down-hill direction. In cases where climbing bike lanes and sharrows are present, mark the bicycle facility as a climbing lane (see South Lamar between Barton Springs and Treadwell for an example).| cycleway:[right/left] = lane (one side)<br/> |


| Bike Facility                 |  Description           | OSM Tag |
| ----------------------------- | ------------------------------------- |  ---------- |
| Bike Lane - Painted           | Painted Bike Lanes are usually found at intersections, and the paint is meant to highlight the location of cyclists on the road. | y | cycleway = lane (both sides) OR<br/>cycleway:[right/left] = lane (one side)<br/> |


| Bike Facility                 |  Description           | OSM Tag |
| ----------------------------- | ------------------------------------- |  ---------- |
| Bike Lane - Contraflow        | Contraflow bike lanes are installed on low-traffic corridors necessary for the connectivity of a particular bicycle route (see N Lamar Service Rd between 5th and 3rd for an example) | y | cycleway:[right/left] = lane (one side)<br/> |


| Bike Facility                 |  Description           | OSM Tag |
| ----------------------------- | ------------------------------------- |  ---------- |
| Bike Lane - Protected One-Way | An exclusive facility that combines the user experience of a separated path with the on-street infrastructure of a conventional bike lane. A protected bicycle lane is physically separated from motor vehicle traffic and distinct from the sidewalk. Protected bicycle lanes  may be at street level, at sidewalk level, or at an intermediate height. | y | cycleway:[left/right] = track (one side)                     |


| Bike Facility                 |  Description           | OSM Tag |
| ----------------------------- | ------------------------------------- |  ---------- |
| Bike Lane - Protected Two-Way | An exclusive facility that combines the user experience of a separated path with the on-street infrastructure of a conventional bike lane. A protected bicycle lane is physically separated from motor vehicle traffic and distinct from the sidewalk. Protected bicycle lanes may be at street level, at sidewalk level, or at an intermediate height. | y | Tag street<br/>cycleway = track (both sides) |


| Bike Facility                 |  Description           | OSM Tag |
| ----------------------------- | ------------------------------------- |  ---------- |
| Trail - Paved                 | Paths physically separated from motorized vehicular traffic by an open space or barrier and are located either within the road right-of-way, or accommodated in another way, such as parkland. Paved Trails are shared by multiple users, and may also be known as Urban Trails or Shared Use Path, depending on jurisdiction. | y | highway = cycleway |


| Bike Facility                 |  Description           | OSM Tag |
| ----------------------------- | ------------------------------------- |  ---------- |
| Trail - Unpaved               | Crushed granite trails that are typically ADA-accessible     | y | highway = cycleway surface = dirt |


| Bike Facility                 |  Description           | OSM Tag |
| ----------------------------- | ------------------------------------- |  ---------- |
| Neighborhood Bikeway          | The following are the recommended speed and volume targets (2014): Speeds: the 85th percentile speed should be managed to be at 25 mph or less, with 20 mph as the preferred speed. Volumes: motor vehicle volumes should be managed to be under 1500 vehicles per day, with up to 3000 vehicles per day allowed in limited sections of the corridor. Additionally, quiet streets must have signage and sharrows. _Check with Active Transportation to see if definition has been updated recently._ |      |         |


| Bike Facility                 |  Description           | OSM Tag |
| ----------------------------- | ------------------------------------- |  ---------- |
| Sharrows                      | Street markings placed in the travel lane to indicate where people should preferably cycle. | y | cycleway = shared_lane <br/>(both sides)<br/>OR<br/>cycleway:[right/left] = shared_lane (one side) |
