# DCAT-US 3.0 Catalog

Geoportal Server can publish its records as a [DCAT-US 3.0](https://resources.data.gov/resources/dcat-us3/) catalog (based on [W3C DCAT 3](https://www.w3.org/TR/vocab-dcat-3/)). Use it to harvest your catalog into data.gov or any other DCAT-aware consumer.

DCAT-US 3.0 is served alongside the older DCAT-US 1.1 endpoint (`/dcat.json`). Both can be used at the same time.

## What you get

| Resource | DCAT type | Source in Geoportal |
|---|---|---|
| Catalog | `dcat:Catalog` | Catalog-wide settings |
| Dataset | `dcat:Dataset` | Each metadata item |
| Dataset series | `dcat:DatasetSeries` | Each collection |
| Data service | `dcat:DataService` | Item links whose type is a service (MapServer, WMS, …) |
| Distribution | `dcat:Distribution` | Item links, file downloads, thumbnails, and the item's JSON/HTML/XML representations |

Only public records (and approved/reviewed records, if approval is enabled) are published by default.

## Endpoints

All endpoints are relative to your Geoportal URL, e.g. `http://host/geoportal`.

| Path | Description |
|---|---|
| `/dcat3.json` | The complete catalog (cached). |
| `/dcat3/catalog.json` | Catalog header only. |
| `/dcat3/dataset/{id}` | A single dataset. |
| `/dcat3/dataset` | Paged list of datasets. |
| `/dcat3/datasetSeries` | All dataset series (collections). |
| `/dcat3/datasetSeries/{id}` | A single dataset series. |
| `/dcat3/dataService/{id}` | Data services for an item. |
| `/dcat3/rebuild` | Rebuilds the cached catalog. Requires an administrator or write access. |

### Getting the full catalog

`/dcat3.json` is built in the background and stored in a cache.

- If no cache exists yet, the first request returns HTTP `202` with a placeholder and starts a build. Retry after a while.
- Large catalogs are streamed, so memory use stays constant.
- A rebuild can be scheduled (see `gpt_dcat3RunAt` below) or triggered manually through `/dcat3/rebuild`.

### Paging datasets

`/dcat3/dataset` supports two styles:

- **Deep paging:** `limit`, `searchAfter`, `searchBefore`. The response includes `next` and `previous` links.
- **Offset paging with filter:** `from`, `size`, `sort`, `esdsl`.

### Dataset series members

Add `includeSeriesMember=true` (or `members=true` on a single series) to include `first`, `last` and `seriesMember`.

`seriesMember` and `last` are only returned when the collection's member count is within the configured limit (`gpt_dcat3MaxSeriesMemberCnt`, default 1000). Otherwise they are omitted rather than returned as a partial list. `first` is always returned.

### Profiles

Every endpoint accepts an optional `profile` parameter: `us` or `world` (case-insensitive). It selects the field mapping used. If omitted, the default profile is used. Any other value returns HTTP `400`.

Example: `/dcat3/dataset?profile=world&limit=50`

## Where the values come from

| DCAT-US 3.0 property | Geoportal field |
|---|---|
| `title` | `title` |
| `description` | `description` |
| `issued` / `modified` | `sys_created_dt` / `sys_modified_dt` |
| `publisher` | `publisher_s`, then `contact_organizations_s` |
| `contactPoint` | `contact_people_s` |
| `keyword` | `keywords_s` |
| `theme` | `itemType_s` |
| `creator` | `sys_owner_s` |
| `provenance` | `credits_s` |
| `rights` | `rights_s` |
| `accessLevel` | `sys_access_s` |
| `inSeries` | `src_collections_s` |
| `spatial` | `envelope_geo` |
| `temporal` | `timeperiod_nst.begin_dt` / `end_dt` |
| `spatialResolutionInMeters` | `spatialRes_dist_d` |
| Distribution links | `resources_nst[].url_s` / `url_type_s`, `fileid`, `thumbnail_s` |

### Publisher and contact point

If a record has no publisher or contact value, the catalog-wide default is used.

- **Datasets:** the record's own fields, then the catalog default.
- **Dataset series:** the first entry of the collection's **Contacts** (organization, name, first email), then the catalog default. Contacts are edited in the Collections panel; only the first contact is used.
- **Data services:** always the same publisher and contact as the dataset they serve.

## Configuration

The two main configuration files are:

| File | Purpose |
|---|---|
| `config/app-dcat3.xml` | Declares the DCAT-US 3.0 beans and their default settings (base URL, publisher, contact point, cache folder, schedule, and so on). It is imported from `app-context.xml`. |
| `service/config/dcat3.json` | Defines the profiles (`us`, `world`): the mapping from DCAT properties to index fields and the property order in the output. See [Customizing field mappings](#customizing-field-mappings). |

Each setting in `app-dcat3.xml` can be overridden with the environment variables below.

| Variable | Default | Purpose |
|---|---|---|
| `gpt_dcat3BaseUrl` | `http://localhost:8080/geoportal` | Base URL used to build links and ids. |
| `gpt_dcat3RunAt` | empty (disabled) | Schedule for rebuilding the cache. |
| `gpt_dcat3CacheFolder` | `<USER_HOME>/dcat3/cache` | Cache location. |
| `gpt_dcat3CatalogTitle` | `Geoportal Catalog` | Catalog title. |
| `gpt_dcat3CatalogDescription` | generated text | Catalog description. |
| `gpt_dcat3CatalogIdentifier` | empty | Catalog identifier (falls back to the catalog id). |
| `gpt_dcat3Homepage` | empty | Homepage (falls back to base URL). |
| `gpt_dcat3Language` | `en` | Catalog language. |
| `gpt_dcat3PublisherName` / `gpt_dcat3PublisherId` | `Your Publisher` / empty | Default publisher. |
| `gpt_dcat3ContactName` / `gpt_dcat3ContactEmail` | `Your contact point` / `email@your.org` | Default contact point. |
| `gpt_dcat3License` | public domain label | Default license. |
| `gpt_dcat3Rights` | empty | Default rights statement. |
| `gpt_dcat3AccessLevel` | `public` | Default access level. |
| `gpt_dcat3AccrualPeriodicity` | empty | Default update frequency. |
| `gpt_dcat3BureauCode` / `gpt_dcat3ProgramCode` | `010:04` / `010:000` | Federal bureau and program codes. |
| `gpt_dcat3PageSize` | `100` | Records read from the index per request. |
| `gpt_dcat3IncludeDatasetSeries` | `true` | Include dataset series in `/dcat3.json`. |
| `gpt_dcat3IncludeDataServices` | `true` | Include data services. |
| `gpt_dcat3MaxSeriesMemberCnt` | `1000` | Series member limit. Raise with care on very large collections. |
| `gpt_dcat3PublicRecordsOnly` | `true` | Publish only public (and approved) records. |
| `gpt_dcat3PrettyPrint` | `true` | Indent the JSON output. |
| `gpt_dcat3MappingConfigPath` | `service/config/dcat3.json` | Field mapping file. |

> **Before publishing to data.gov**, set real values for `gpt_dcat3PublisherName`, `gpt_dcat3ContactEmail`, `gpt_dcat3BureauCode` and `gpt_dcat3ProgramCode`.

### Customizing field mappings

The file `service/config/dcat3.json` defines the profiles (`us`, `world`). Each profile has:

- **`sourceFieldMappings`:** maps a DCAT property (e.g. `dataset.creator`) to an index field (e.g. `sys_owner_s`). A value can be a comma-separated list of fields; the first non-empty one is used.
- **`classProperty`:** the order in which properties are written for each DCAT class. Unlisted properties follow afterwards.

`defaultProfile` sets the profile used when a request has no `profile` parameter.

### Securing the endpoints

In `config.properties`, the read endpoints (`/dcat3.json`, `/dcat3/catalog.json`, `/dcat3/dataset/**`, `/dcat3/datasetSeries/**`, `/dcat3/dataService/**`) are `permitAll`. `/dcat3/rebuild` requires `SCOPE_api.write`, `SCOPE_write` or `ROLE_ADMIN`.

## Quick start

1. Set the publisher, contact, bureau and program variables listed above.
2. Optionally set `gpt_dcat3BaseUrl` to your public URL and `gpt_dcat3RunAt` to a schedule.
3. Open `/dcat3.json`. If you get HTTP `202`, wait for the build and retry.
4. Register the `/dcat3.json` URL with your harvester (e.g. data.gov).
