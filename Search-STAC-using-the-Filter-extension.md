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
## Setup Field Mapping
## Update STAC configuration files
## Reference STAC Extensions
## Publish Items and Test 
