# Version 4.1.0

## Highlights
- **DCAT-US 3.0 support** with profile-driven mapping.
- **STAC editing enhancements**: item/collection editors, validation, bulk delete.
- **Security hardening** of the `/elastic` proxy and search endpoints.

## DCAT-US 3.0
- New DCAT-US 3.0 profile served alongside the unchanged DCAT-US 1.1 (`/dcat.json`).
- Endpoints: `/dcat3.json` (cached; 202 while the first build runs), `/dcat3/catalog.json`, `/dcat3/dataset[/{id}]`, `/dcat3/datasetSeries[/{id}]`, `/dcat3/dataService/{id}`, `/dcat3/rebuild` (authenticated).
- `profile=us|world` selects the field mapping; mappings and defaults are in `service/config/dcat3.json`.
- Settings are in `app-dcat3.xml` and `gpt_dcat3*` environment variables.

## STAC
- **Items**: new Add/Edit editor with geometry tools, assets, extra properties, Item Id validation and a background **Delete All Items** button.
- **Collections**: richer editor (extensions, license, keywords, summaries, providers, contacts),
- **`stac-items.json`**: add an entry under `featurePropPath.properties` only when the index field name differs from the property name.

## Security / Hardening
- `/elastic` proxy restricted to `/elastic/_search`; other paths, scroll and script queries are blocked.
- Query string and `/_search` body are validated for allowed parameters and paths.

## Configuration
- **`app-config.js` removed**; application configuration is consolidated in `config.properties`.



# Version 4.0.0

## 🚀 Platform Upgrades
- Upgraded to **JDK 25** for improved performance and latest language features  
- Migrated to **Spring Framework 6.x**  
- Upgraded to **Apache Tomcat 11**  
- Integrated **Spring Authorization Server** for modern authentication and security 


## 🚀 Enhancements

- Ensure publishing to Geoportal targets the **correct index name** (#260)  
- Switched Geoportal broker authentication to **client_credentials token flow** (#261) 

## 📌 Summary
This release focuses on **modern platform upgrades** and strengthens **authentication architecture** by integrating **Spring Authorization Server**, enabling more secure, standards-based access control.
delivering improved performance and a richer user experience.



# Version 3.1.0

Geoportal Server 3.1.0 includes various enhancements:
* OpenSearch 3.x support
* STAC updates and added support for [Model Context Protocol](https://github.com/Esri/geoportal-server-catalog/wiki/Model-Context-Protocol)!
* Security
* Bug fixes

## STAC API enhancements
*   MCP API Support
    *   Added support for MCP‑based STAC APIs to improve query extensibility and integration.

*   STAC Filter Extension *(Issue #684)*
    *   Implemented the STAC Filter Extension, enabling advanced filtering on STAC item properties using standardized filter expressions.

*   STAC Query Extension *(Issue #691)*
    *   Added support for the STAC Query Extension, allowing structured queries on item fields such as properties, datetime, and assets.    
    
*   View Stac Items Within Collection (Collections Tab) *(Issue #677)*
    *  Enabled viewing of STAC Items directly within a Collection from the Collection tab.
 *   The collection endpoint returns all collections when no limit parameter is specified.
  

## STAC Item Configuration Improvements

*   Simplified STAC Item Configuration
    *   Removed the requirement for identical `stac-item.json` and `stac-items.json` files.
    *   Only `stac-items.json` is now required for configuration.

*   Automatic Property Inclusion
    *   All stored STAC Item properties are now automatically included in item responses.
    *   No explicit configuration of individual properties is required in `stac-items.json`.

*   Dynamic STAC Extensions Resolution
    *   `stac_extensions` for STAC Items are now dynamically derived based on item properties present at runtime.
    *   Eliminates the need for hard‑coding STAC extensions in configuration.

*   Collection Default Properties in Item Responses *(Issue #680)*
    *   STAC Items now inherit and include default properties defined at the Collection level when not explicitly set on the Item.

## Security

*   Geoportal API Token Support
    *   Added support for API token‑based authentication for Geoportal APIs, improving security and automation use cases.
   
## Bug Fixes and minor enhancements
   * #716, #704, #710,#672, #676, #686, #697, #707 #712
