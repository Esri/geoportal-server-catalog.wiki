We are excited to bring you Geoportal Server 3.0.1! Here you will find the major updates and enhancements in this release.

**Note!** Geoportal Server 3.0.1 has breaking changes when compared to 2.x. This is why we increased the major release number.

## Highlights

### ArcGIS API for JavaScript 4.x!

The biggest update for Geoportal Server is the move to version 4.x of the ArcGIS API for JavaScript. With 3.x reaching end of life as of July, 2024, it was high time for us to update to 4.x. The search map, preview, and item footprint, and map viewer all now use 4.x. There is one big hold out using 3.x: the metadata editor. To continue supporting custom metadata editors, we decided to keep using the 3.x version there until metadata editing and customization is available in 4.x.

You will find the ArcGIS API for JavaScript version in `/webapp/lib/init.js`.


### Built-in Map Viewer

In addition to ArcGIS API for JavaScript 3.x, ArcGIS Web AppBuilder was also retired as of July 2024. It has served us well for almost 10 years. We decided not to use ArcGIS Experience Builder, but instead include a built-in viewer based on ArcGIS API for JavaScript 4. 

<table>
<tr>
<td valign="top">The new viewer has the search widget included (also ported to 4.x). The viewer supports the following layer types:
<ul>
<li>FeatureLayer</li>
<li>GroupLayer</li>
<li>ImageryLayer</li>
<li>ImageryTileLayer</li>
<li>KMLLayer</li>
<li>MapImageLayer</li>
<li>OGCFeatureLayer</li>
<li>TileLayer</li>
<li> VectorTileLayer</li>
<li>WFSLayer</li>
<li>WMSLayer</li>
<li>WMTSLayer</li>
</ul>
</td>
<td valign="top"><img src="https://github.com/user-attachments/assets/01dd97d2-395c-40b8-8975-2da457ebf844" alt="drawing" width="400"/></td>
</tr>
</table>


### STAC API updates

We continue to work on our implementation of the STAC API and are seeing great potential and adoption of this specification. Geoportal 3.0.1 adds:
* Manage STAC Collections and Items
* Configurable Validation Rules
  * Unique property value
  * Intersect collection geometry
  * Property value must match regular expression
  * Property is mandatory
* Configurable mapping from STAC properties to search index fields
* Reproject STAC Item geometries - this capability uses an ArcGIS Server Geometry Service to perform various operations (project, intersect).

### Collections tab


### More OpenSearch support

### Show/Hide tabs

### Enhanced security

### Updated configuration


