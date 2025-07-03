In Geoportal Server 3.0.1 we introduced the STAC Collections panel. This panel can be used to create, update, and delete STAC Collections. The Collections panel is shown below:

![image](https://github.com/user-attachments/assets/73f9f7f3-e06e-413f-b45e-c4c053a8217a)

The panel includes a basic list of defined collections with the ability to create a new collection, update existing collections, or delete collections.

Functions in the list view:
* New - create a new collection. See below.
* Delete - Delete the selected collections. **Beware!**
* ![image](https://github.com/user-attachments/assets/bfe12f76-effc-4c5a-ab02-0d3fa98ce1d1) - Zoom to the selected collection and show its details in the details panel below the list.

Functions in the details view:
* Zoom - zoom to the collection spatial extent
* Update - access the collection editing panel (see below)


After selecting `New` or `Update`, the following view is activated for creating a new Collection or updating an existing Collection:

![image](https://github.com/user-attachments/assets/d51b1797-130d-457a-9335-47b59a6e6e70)

Functions in the new/update panel:
* Geometry - The geometry of the Collection can be created or updated using the geometry toolbar. Updating an existing geometry is possible by dragging the handles to size/move/rotate the geometry, and/or clicking the geometry to edit the vertices.
* Add Asset - Collections may have assets (just like Items). A special use of the assets is to store a custom/local coordinate reference system (CRS) that the Collection supports. Other assets may be files or external links associated with the Collection. TO add an Asset, first fill in the key. After this, click `Add Asset+` to reveal the Asset details: Asset key (already set), Title (a more readable name for the Asset), HREF (a link to a file or website), and optionally `esri:wkt`. When registering local/custom CRS for a Collection, put an Esri well-known-text (WKT) representation of the CRS in the `esri:wkt` field of the asset. The asset key becomes the 'identifier' of the CRS when referring to it in a STAC Item. This is only needed/used if `canStacGeomTransform` is true in `app-config.xml`.
* Remove Asset - Use this function to remove the selected Asset from the Collection.
* Cancel - leave the new/update panel without modifying the Collection information
* Update Collection - save the updates and return to the list view.

