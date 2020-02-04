## Data Conversion

While the projects database is being built, it might be necessary to bring over SRTS point project data onto ATSD's database, which currently only accepts line geometry. The point data needs to be 1:Many joined to the projects csv, resulting in points being duplicated to match the number of projects that are happening in that area.

### Data needed
* FGDB containing:
    * Point FC from SRTS
    * Projects CSV from ATSD

### Steps
- [ ] Search for Make Query Table and add both datasets as inputs
- [ ] Create SQL Query `pointsFC.CLUSTER_ID = projectsTable.SRTS_ID`
- [ ] Leave remaining settings on default
- [ ] The table created is essentially a layer. Export data to a FGDB
- [ ] QA point data. Make sure points have been duplicated as needed
- [ ] Create 3 foot buffers around the points. __Don't dissolve.__
- [ ] Search for Polygons to Line tool. Uncheck the `Identify and store polygon neighboring information.`
- [ ] QA newly created line FC
- [ ] Deliver data

### Reference docs
* [ESRI: How to use Make Query Table](https://support.esri.com/en/technical-article/000010848)
* [LinkedIn Article: Make Query Table Use Case](https://www.linkedin.com/pulse/arcmap-102-one-many-join-canton-hall)

