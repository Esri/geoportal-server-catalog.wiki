## Introduction

Our STAC API implementation has been enhanced with support for the [Filter Extension](https://github.com/stac-api-extensions/filter?tab=readme-ov-file). This extension gives greater flexibility in finding STAC items using a more sophisticated query using the Open Geospatial Consortium CQL2 Text or JSON language.

## Preparing for Filter Support

To get the best result for searches using the Filter Extension:
- [Know your STAC item properties](#know-your-stac-item-properties), what data type are they, which should be searchable, etc.
- [Setup field mapping](#setup-field-mapping) in `app-context.xml` in `geoportal/WEB-INF/classes/config`.
- [Update configuration files](#update-stac-configuration-files) `stac-item.json`, `stac-items.json`, and `stac-queryables.json` in `geoportal/WEB-INF/classes/service/config`.
- [Reference STAC extensions](#reference-stac-extensions) used in your STAC item properties in the `extensions` list in the various configuration files.
- [Publish some items and test](#publish-items-and-test) the configured queryables using CQL Text/JSON queries.

## Know your STAC item properties

STAC item properties may be of different data types, such as text, long, double, boolean, date. Also understand the different prefixes (like `eo` or `pc`) you have in your STAC items. These typically (not necessarily) point to the extension being used to define the properties.

## Setup Field Mapping

**Starting with version 4.1.0:**

Field mapping is only required for **_cat, _dt,** or when the source field name differs from the property name.
Changes to field mappings require re-indexing.
For data indexed before 4.1.0, the previous configuration continues to work, where all fields are explicitly mapped using source.
```
        <beans:value>eo:platform=src_harvested_dataset_s</beans:value> 
	<beans:value>LocationHierarchy=properties.location_hierarchy_cat</beans:value>
	<beans:value>AcquisitionDate=properties.AcquisitionDate_dt</beans:value>              
        <beans:value>status=sys_approval_status_s</beans:value>	
```


**Before 4.1.0:** The section below applies to Geoportal versions prior to 4.1.0.
Unless you modify `WEB-INF/classes/config/elastic-mappings-7.json` directly before creating the index, you'll have to tell Geoportal Server what data type your fields are. Typically, it is not possible to change the data type or mapping of a field that already has data in the index. Geoportal Server can use the dynamic templates to make the index treat the data in the right data type. 

Predefined dynamic templates include:

- _txt = free text field
- _s = keyword field
- _b = boolean field
- _i = integer field
- _l = long field
- _f = float field
- _d = double field
- _dt = date field: e.g. 2025-01-16T11:35:56.732Z
- _cat = hierarchical category field: e.g. continent > country > state/province > county/municipality > city > neighborhood ...

For oriented imagery, you may have the following mapping of a few of the image attributes. Each of these fields has double values. The mapped field is stored in the `properties` of the JSON.

```
<beans:value>CameraHeading=properties.CameraHeading_d</beans:value>
<beans:value>CameraPitch=properties.CameraPitch_d</beans:value>
<beans:value>CameraRoll=properties.CameraRoll_d</beans:value>
```


## Update STAC configuration files

When Geoportal Server outputs STAC responses, it uses a series of template files to populate the response. Update the template files `stac-items.json`, and `stac-queryables.json` in `geoportal/WEB-INF/classes/service/config` with the fields and extensions you're using. 

Starting 4.1.0, fields needed to be added in properties, only if source is different than property name. For example, in `stac-items.json` you may find a section like below:

```
  ...
   "properties": {
      "updated": "$._source.sys_modified_dt",
      "datetime": "$._source.sys_modified_dt",
      "eo:platform": "$._source.properties.src_harvested_dataset_s",
      "eo:epsg": 4326,
      "AcquisitionDate": "$._source.properties.AcquisitionDate_dt"
    }

```

This indicates that the STAC item has properties like `AcquisitionDate` that in this example is mapped to `$._source.properties.AcquisitionDate_dt`.

## Reference STAC Extensions

In the configuration files, update the reference to the extensions to match the content in your STAC. For example:

```
  "stac_extensions": [
    "https://stac-extensions.github.io/eo/v2.0.0/schema.json",
    "https://stac-extensions.github.io/pointcloud/v2.0.0/schema.json",
    "https://stac-extensions.github.io/video/v1.0.0/schema.json"
  ],
```

## Publish Items and Test

Follow the Filter Extension page for CQL2 syntax and construct your tests. 

An example:
```
curl --location 'http://localhost:8081/geoportal/stac/search' \
--header 'Content-Type: application/json' \
--data '{
    "filter": {
        "op": "and",
        "args": [
            {
                "op": "=",
                "args": [
                    { "property": "OrientedImageryType"},
                    { "literal": "Horizontal"}
                ]
            },
            {
                "op": "<",
                "args": [
                    { "property": "CameraHeading"},
                    { "literal": 179}
                ]
            }
        ]
    }
}'
```



