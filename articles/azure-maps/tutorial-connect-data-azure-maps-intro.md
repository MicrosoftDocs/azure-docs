---
title: 'Tutorial: Connect your data to Azure Maps - Introduction'
titleSuffix: Microsoft Azure Maps
description: Tutorial on how to host spatial data in Azure and integrate it with Microsoft Azure Maps applications.
author: rbrundritt
ms.author: v-rbrundritt
ms.date: 12/14/2026
ms.topic: tutorial
ms.service: azure-maps
ms.subservice: web-sdk
ms.custom: mvc, devx-track-js, devx-track-dotnet
---

# Tutorial: Connect your data to Azure Maps - Introduction

This tutorial guides you through building a serverless geospatial REST API using **Azure Functions**, connecting it to your choice of spatial database (**Azure SQL Database**, **Azure Cosmos DB**, or **Azure Database for PostgreSQL**), and visualizing the results in an interactive web application powered by the **Azure Maps Web SDK** and **Azure Maps REST APIs**. When complete you can perform the following spatial query functions against your data with this REST API:

* **Find nearby** - Pass in a point and distance to perform a radial search.
* **Find within a polygon** - Pass in a polygon or other geometry and find all shapes that intersect. Often used in combination with drawing tools on a map.
* **Find along route** - Pass in a line path and search within a specified distance of it. 
* **Filter by property** - In addition to being able to make spatial queries, also be able to filter the results by property values.

In this tutorial, you learn how to:

> [!div class="checklist"]
>
> * Host different types of spatial data in Azure.
> * Geocode large datasets of addresses efficiently.
> * Get your spatial data into Azure.
> * Create a Spatial REST API using an Azure Function to allow querying this data.
> * Connect this Spatial REST API to Azure Maps.

This tutorial is a multipart tutorial:

* Introduction
* [Part 1 - Setup a spatial database]
* [Part 2 - Create a spatial REST API]
* [Part 3 - Integrate with Azure Maps]

> [!NOTE]
> This tutorial creates a simple solution to show key concepts around integrating Azure-hosted spatial data with Azure Maps. For production-grade solutions, follow the [Azure application architecture fundamentals].

## Prerequisites

If you don't have an Azure subscription, create a free account before you begin.

* An Azure Maps account
* [Visual Studio Code] is recommended for this tutorial, but you can use any suitable integrated development environment (IDE).
* An [Azure Maps account]
* A [subscription key]

> [!IMPORTANT]
> This tutorial uses shared key authentication with Azure Maps for simplicity during development. For production use, use a more [secure authentication method for Azure Maps].

## Simple solution for static and semi-static data

Before continuing with this tutorial, review your data to determine if it's fairly static and a few megabytes in size or smaller. If it is, hosting the data as a static file with your web application or in blob storage and directly loading it into the Azure Maps Web SDK is a much simpler option. The Azure Maps Web SDK can load hundreds of thousands of shape geometries and supports importing different types of spatial data file formats. GeoJSON is the native spatial data type used within the Azure Maps Web SDK and you can load it directly into a data source as shown in the [Create a data source] documentation. The [Spatial IO module] for the Azure Maps Web SDK adds support for several OGC-compliant services as well as the following spatial data formats: 

* Keyhole Markup Language (KML).
* Compressed KML (KMZ).
* GPS Exchange Format (GPX).
* Geographic Really Simple Syndication (GeoRSS).
* Geography Markup Language (GML).
* Geographic JavaScript Object Notation (GeoJSON).
* Well-Known Text (WKT).
* Comma-Separated Values (CSV) when columns include spatial information.

Also see these [Spatial IO module samples].

If you work with ESRI Shapefiles, check out these [Azure Maps Web SDK Shapefile samples].

> [!TIP]
> If you choose this path, consider converting your data to GeoJSON format if it isn't already. This format allows the Azure Maps Web SDK to load the data without doing any data conversion and doesn't require loading any additional helper modules. If the file is a few megabytes in size or smaller, the server most likely automatically gzip compresses it, reducing its size for faster downloading.

## Spatial data storage solutions in Azure

This tutorial focuses on data stored in Azure SQL Database, Azure Cosmos DB, or Azure Database for PostgreSQL. However, you can store spatial data in Azure using relational databases, NoSQL and document stores, analytics, and file-storage services. You can easily extend this tutorial to integrate with these solutions. Here's a list of the most common solutions, grouped by type:

**Relational databases (native spatial types)**

* **Azure SQL Database, Azure SQL Managed Instance, and SQL Server on Azure VMs** - All three use the SQL Server spatial engine. It has two types: geometry for planar (flat-earth) data and geography for geodetic (round-earth) data. Both handle `Point`, `LineString`, `Polygon`, `MultiPoint`, `MultiLineString`, `MultiPolygon`, and `GeometryCollection`, and support spatial indexes. This support applies to every tier, including Hyperscale. See [Spatial data in SQL Server] for more information.
* **Azure Database for PostgreSQL (Flexible Server) with PostGIS** - One of the most capable options for heavy GIS work. You must add PostGIS to the server's allow list before you can install it. Related extensions such as `pgRouting` are also available. You can think of `pgRouting` as an extension for PostGIS that handles routing and network analysis. PostGIS also supports responding with results in vector tile format, which is a very efficient way of loading and rendering large geospatial datasets on an interactive map. See [Spatial Workflows in Azure Database for PostgreSQL - Flexible Server] and [PostGIS documentation] for more information.
* **Azure Database for MySQL (Flexible Server)** - The MySQL engine has its own spatial data types, functions, and spatial indexes. See [Spatial Data Types in MySQL] for more information.

**NoSQL and document stores**

* **Azure Cosmos DB for NoSQL** - It offers two spatial types, geometry and geography, and it indexes and queries data stored as GeoJSON. One limit to know: geography data can only be indexed and queried in the WGS-84 CRS. The same query language also works in Cosmos DB in Fabric. See [Index and query GeoJSON location data in Azure Cosmos DB for NoSQL] for more information.
* **Azure DocumentDB** - You can store and query geospatial data in it by using MongoDB-style geo queries and 2dsphere indexes. See [Support for Geospatial Queries] for more information.
* **Azure Managed Redis** - The built-in Redis `GEO` commands (`GEOADD`, `GEOSEARCH`) handle simple point and radius lookups. This feature is useful for caching or real-time "nearby" lookups, not for full GIS. See [Unlocking the Power of Spatial Data: Azure Cache for Redis Geospatial Indexing] for more information.

**Analytics and big-data stores**

* **Azure Data Explorer (Kusto) and Fabric Eventhouse / Real-Time Intelligence**  - These services have geo functions for `H3`, `S2`, `geohash`, polygons, and more. They work in every service built on the Kusto engine, including Fabric Real-Time Analytics, Azure Data Explorer, and Azure Monitor. Fabric Maps can also display spatial data straight from KQL tables, functions, and materialized views. See [Kusto - Geospatial visualizations] for more information.
* **Azure Databricks** - It now has native `GEOMETRY` and `GEOGRAPHY` types and `ST_` functions in Databricks SQL and Runtime 17.1 and later.  See [H3 geospatial functions] and [ST geospatial functions] for more information.
* **Fabric Data Warehouse** - Spatial support here is limited. You can use spatial functions on values in queries, but you can't use these types as table column types. There are no spatial indexes or aggregate functions. You store the data as WKT or WKB and convert it when you query. See the blog [Spatial queries in Fabric Data Warehouse] for more information.

**File, object, and raster storage**

* **Azure Blob Storage / Data Lake Storage Gen2** - Use this storage for file-based formats: GeoParquet, GeoJSON, PMTile, Shapefiles, Cloud-Optimized GeoTIFFs, and Zarr. It's the usual home for raster and imagery data, queried by using Spark, Databricks, or Fabric. 
* **[Microsoft Planetary Computer Pro] (GeoCatalog)** - This service is a geospatial data management service built on Azure. It's designed for imagery, raster, and Earth-observation data. GeoCatalogs use the open SpatioTemporal Asset Catalog (STAC) standard and can handle workloads from gigabytes up to tens of petabytes.

**Related services that process spatial data but don't really store it**

* **Azure Stream Analytics** runs geospatial functions on streaming data, such as geofencing on IoT telemetry. See [Introduction to Stream Analytics geospatial functions] for more information.

**Open standard solutions for spatial services**

Creating spatial REST APIs that align with open standards is a great option if you plan to share access to your data with others or integrate with geospatial tools such as [QGIS].
 
The **Open Geospatial Consortium (OGC)** is an open standards body focused on geospatial. The OGC defines several standards for exposing spatial data as a REST API, such as a [Web Feature Service (WFS)], [Web Mapping Service (WMS)], and [Web Map Tile Service (WMTS)]. The Azure Maps Web SDK supports all three of these through its [Spatial IO module].

Here are some useful open-source tools for creating OGC-compliant spatial services in Azure:

* [GeoServer] - Open-source server for sharing geospatial data.
	* Tutorial on setting up [GeoServer in Azure].
* [QGIS Server] - A server solution that you use to deploy and host geospatial projects created in the [QGIS] Desktop app to a server.

### Choose the right solution for you

Often the best starting point is to see where the data is currently hosted and if leveraging that data store is an option for your application. If the data isn't hosted yet, or you need to find a better place to host it, consider the following options:

* **PostgreSQL + PostGIS:** offers the richest GIS feature set.
* **Azure SQL:** if you're already on SQL Server.
* **Cosmos DB:** globally distributed apps that work with GeoJSON documents. Azure Maps natively supports GeoJSON.
* **Data Explorer / Eventhouse:** high-volume location telemetry.
* **Databricks or Fabric Spark over GeoParquet in Data Lake:** large-scale analytics.
* **Planetary Computer Pro:** satellite imagery and raster catalogs.

In this tutorial, keep things simple and focus on vector data (point, line, polygon geometries/geography objects) in SQL, PostgreSQL, and Cosmos DB. 

## Architecture overview

The following diagram provides a high-level overview of the architecture of the solution you're creating in this tutorial.

![Diagram of the high-level architecture for integrating a spatial database with Azure Maps.](media/tutorial-connect-data-azure-maps/high-level-architecture.png)

* **Database Layer (Pick One):** Provision your spatial database, import sample data, configure spatial indexes, and verify queries before writing application code:
   * **Azure SQL Database:** Native `geography` data type (`SRID 4326`), imported via **CSV with WKT**, queried using `STIntersects` and `STDistance`.
   * **Azure Cosmos DB (NoSQL):** Native GeoJSON storage, imported via **GeoJSON**, queried using `ST_INTERSECTS` and `ST_DISTANCE`.
   * **Azure Database for PostgreSQL (PostGIS):** Native `geography` type (`SRID 4326`), imported via **CSV with WKT**, queried using `ST_Intersects` and `ST_DWithin`.
* **Backend (Azure Function):** A single HTTP-triggered endpoint (`POST /api/spatial-query`) that accepts GeoJSON geometries, buffer distances, and attribute filters, returning a standard GeoJSON `FeatureCollection`.
* **Frontend (Azure Static Website):** Uses the Azure Maps Web SDK to display an interactive map. It calls Azure Maps REST services to geocode addresses and calculate routes, then sends spatial queries to your Azure Function.

## API request and response contract

Regardless of which database you choose, your Azure Function exposes a unified JSON contract at `POST /api/spatial-query`.

### Request payload structure

The following example shows the structure of the request payload used with the API you're creating.

```json
{
  "queryType": "buffer_intersects",
  "filters": {
    "category": "cafe",
    "status": "open"
  },
  "geometry": {
    "type": "Point",
    "coordinates": [-122.3321, 47.6062]
  },
  "bufferMeters": 1000
}
```

* `queryType`: The type of query to perform. Can be `"property"`, `"intersects"`, or `"buffer_intersects"`.
* `filters`: Optional key-value dictionary for exact-match property filtering.
* `geometry`: Standard GeoJSON geometry (`Point`, `LineString`, or `Polygon` in `[longitude, latitude]` order). Required for `intersects` and `buffer_intersects`.
* `bufferMeters`: Distance in meters. Required for `buffer_intersects`. Note that distance checks (`STDistance`, `ST_DISTANCE`, `ST_DWithin`) work across general geometries (`Point`, `LineString`, `Polygon`) and return `0` meters when geometries intersect or overlap.

**Common spatial query scenarios**

The following table lists the most common spatial query scenarios and the type of API request to use for this REST service to fulfill them. 

| Spatial Query Scenario | Query Type | Details |
| ------------------- | -------- | -------- |
| Find Nearby (radial search) | `"buffer_intersects"` | Pass in a `Point` geometry with a buffer distance. This query finds all results that are within the specified distance of the point. |
| Find along route | `"buffer_intersects"` | Pass in a `LineString` or `MultiLineString` geometry for a route path with a buffer distance. This query finds all results that are within the specified distance of the route path. The Azure Maps Route Directions API can return a GeoJSON `MultiLineString` geometry that represents the route path that you can directly pass into this REST API request.  |
| Find in polygon | `"intersects"` | Pass in a `Polygon` or `MultiPolygon` geometry and this service returns all results that are within it. |

### Response payload structure

The endpoint always returns a GeoJSON `FeatureCollection` so the Azure Maps Web SDK can render it directly without client-side transformation:

```json
{
  "type": "FeatureCollection",
  "features": [
    {
      "type": "Feature",
      "geometry": { "type": "Point", "coordinates": [-122.335, 47.608] },
      "properties": { "id": 1, "name": "Pike Place Roasters", "category": "cafe", "status": "open" }
    }
  ]
}
```

## Next steps

In the next part of this tutorial, you learn how to set up a spatial database and add your data.

> [!div class="nextstepaction"]
> [Part 1 - Setup a spatial database]


[Part 1 - Setup a spatial database]: tutorial-connect-data-azure-maps-setup-spatial-database.md
[Part 2 - Create a spatial REST API]: tutorial-connect-data-azure-maps-create-spatial-rest-api.md
[Part 3 - Integrate with Azure Maps]: tutorial-connect-data-azure-maps-integration.md

[Azure application architecture fundamentals]: /azure/architecture/guide/

[Azure Maps account]: quick-demo-map-app.md#create-an-azure-maps-account
[subscription key]: quick-demo-map-app.md#get-the-subscription-key-for-your-account
[secure authentication method for Azure Maps]: azure-maps-authentication.md
[Visual Studio Code]: https://code.visualstudio.com

[Spatial data in SQL Server]: /sql/relational-databases/spatial/spatial-data-sql-server
[Spatial Workflows in Azure Database for PostgreSQL - Flexible Server]: https://techcommunity.microsoft.com/blog/adforpostgresql/spatial-workflows-in-azure-database-for-postgresql---flexible-server/4135221
[PostGIS documentation]: https://www.postgis.net/
[Spatial Data Types in MySQL]: https://dev.mysql.com/doc/refman/8.4/en/spatial-types.html

[Index and query GeoJSON location data in Azure Cosmos DB for NoSQL]: /azure/cosmos-db/how-to-geospatial-index-query
[Support for Geospatial Queries]: /azure/documentdb/geospatial-support
[Unlocking the Power of Spatial Data: Azure Cache for Redis Geospatial Indexing]: https://techcommunity.microsoft.com/blog/educatordeveloperblog/unlocking-the-power-of-spatial-data-azure-cache-for-redis-geospatial-indexing/3960979

[Kusto - Geospatial visualizations]: /kusto/query/geospatial-visualizations
[H3 geospatial functions]: /azure/databricks/sql/language-manual/sql-ref-h3-geospatial-functions
[ST geospatial functions]: /azure/databricks/sql/language-manual/sql-ref-st-geospatial-functions
[Spatial queries in Fabric Data Warehouse]: https://community.fabric.microsoft.com/blog/fbc_fabricupdatesblogs/spatial-queries-in-fabric-data-warehouse/5172899

[Introduction to Stream Analytics geospatial functions]: /azure/stream-analytics/stream-analytics-geospatial-functions

[QGIS]: https://www.qgis.org/
[Web Feature Service (WFS)]: https://www.ogc.org/standards/wfs/
[Web Mapping Service (WMS)]: https://www.ogc.org/standards/wms/
[Web Map Tile Service (WMTS)]: https://www.ogc.org/standards/wmts/

[GeoServer]: https://geoserver.org/
[GeoServer in Azure]: https://github.com/dbartles/AzureHostedGeoserverCloudApp
[QGIS Server]: https://docs.qgis.org/3.44/en/docs/server_manual/getting_started.html

[Create a data source]: create-data-source-web-sdk.md
[Spatial IO module]: how-to-use-spatial-io-module.md
[Spatial IO module samples]: https://samples.azuremaps.com/?category=spatial-io-module&search=spatial%20io
[Azure Maps Web SDK Shapefile samples]: https://samples.azuremaps.com/?search=shapefile

[Apache Sedona]: https://sedona.apache.org/1.9.1/setup/fabric/

[Microsoft Planetary Computer Pro]: https://azure.microsoft.com/products/planetary-computer-pro
