bike rack data collection:

first phase was by active transportation

second phase is by parking enforcement, and it involves marking the general location of bike racks within the central city
the locations will be recorded while parking enforcement is out on beats
the format of the location will depend on whether staff has tablets or not.
if they do have tablets, they'll let me know and i'll train them on how to collect simple point features
if they don't have tablets, they'll record the locations on paper, and they'll be digitized ahead of the third phase.

prior to third phase, staff will be trained on how to digitize points and collect data.

third phase will be by parking enforcement, and it will involve detailed inspections of each bike rack per location.
the data will be collected onto a feature service in AGOL that will already include the bike racks gathered in phase 1
staff will either edit existing data or add new points and fill in every attribute on site.
the feature service will include a photo field

once all the data has been collected, maintenance and installations work orders can be sent.
at this point, edit permissions to the data will change, and staff will only be able to edit attributes of existing data
(as all bike racks in the central city will be mapped by this point (if PE starts installing/maintaining bike racks ahead of a full data collection, then they may only work on bike racks that have already been collected)).

work orders can come from:
active transportation
new bike racks
parking enforcement
maintenance of existing bike racks

work orders will be signed off by:
sophia benner, if active trans
david smith, if parking enforcement

it is likely work orders will go out before a data tracker knack app is developed - if this is the case, work orders will be sent out in paper, and, in place of filling in an ATD_WORK_ORDER_ID field on which to base the relationships between the asset, the work order id can go in a comment field.