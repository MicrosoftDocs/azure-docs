---
title: 'Tutorial: Step 1 - Choose and Configure Your Spatial Database'
titleSuffix: Microsoft Azure Maps
description: Step one of a multipart tutorial on how to host spatial data in Azure and integrate it with Microsoft Azure Maps applications.
author: rbrundritt
ms.author: v-rbrundritt
ms.date: 12/17/2026
ms.topic: tutorial
ms.service: azure-maps
ms.subservice: web-sdk
ms.custom: mvc, devx-track-js, devx-track-dotnet
zone_pivot_groups: azure-maps-database-options
---

# Tutorial: Step 1 - Choose and configure your spatial database

When you set up your database first, you can import data, verify spatial indexes, and test intersection and distance logic directly before writing the Azure Function.

::: zone pivot="sql-database"

## Azure SQL database

Azure SQL supports the `geography` data type (ellipsoidal earth model in meters, `SRID 4326`) by default. **CSV with Well-Known Text (WKT)** is the easiest way to import spatial tables into SQL Server.

### 1. Prepare sample data

Create a file named `locations.csv`.

```csv
id,name,category,status,wkt
1,Pike Place Roasters,cafe,open,POINT(-122.3405 47.6097)
2,Space Needle Bistro,restaurant,open,POINT(-122.3493 47.6205)
3,Waterfront Park,park,open,POLYGON((-122.3420 47.6050, -122.3390 47.6050, -122.3390 47.6080, -122.3420 47.6080, -122.3420 47.6050))
4,Downtown Espresso,cafe,closed,POINT(-122.3321 47.6062)
```

> [!NOTE]
> For SQL Server `geography` polygons, ring orientation matters—exterior rings must follow the left-hand rule or counter-clockwise order.

### 2. Prepare database and import sample data

Run this T-SQL script in Azure Data Studio or SSMS to create a staging table, load the CSV, convert WKT to `geography`, build a spatial index, and run a quick check.

```sql
-- 1. Create target table with geography column
CREATE TABLE Locations (
    id INT PRIMARY KEY,
    name NVARCHAR(100),
    category NVARCHAR(50),
    status NVARCHAR(50),
    geog GEOGRAPHY
);

-- 2. Staging table for CSV import
CREATE TABLE LocationsStaging (
    id INT,
    name NVARCHAR(100),
    category NVARCHAR(50),
    status NVARCHAR(50),
    wkt NVARCHAR(MAX)
);

-- 3. Load CSV data (or bulk insert from Azure Blob Storage / Import Wizard)
INSERT INTO LocationsStaging VALUES
(1, 'Pike Place Roasters', 'cafe', 'open', 'POINT(-122.3405 47.6097)'),
(2, 'Space Needle Bistro', 'restaurant', 'open', 'POINT(-122.3493 47.6205)'),
(3, 'Waterfront Park', 'park', 'open', 'POLYGON((-122.3420 47.6050, -122.3390 47.6050, -122.3390 47.6080, -122.3420 47.6080, -122.3420 47.6050))'),
(4, 'Downtown Espresso', 'cafe', 'closed', 'POINT(-122.3321 47.6062)');

-- 4. Convert WKT to SRID 4326 Geography and move to production table
INSERT INTO Locations (id, name, category, status, geog)
SELECT id, name, category, status, geography::STGeomFromText(wkt, 4326)
FROM LocationsStaging;

DROP TABLE LocationsStaging;

-- 5. Create Spatial Index
CREATE SPATIAL INDEX SIX_Locations_Geog ON Locations(geog);

-- 6. Verify distance query (works across Point, LineString, and Polygon geometries; 0 when intersecting)
SELECT name, geog.STDistance(geography::STGeomFromText('POINT(-122.3405 47.6097)', 4326)) AS meters
FROM Locations
WHERE geog.STDistance(geography::STGeomFromText('POINT(-122.3405 47.6097)', 4326)) <= 1000;
```

::: zone-end

::: zone pivot="cosmos-db"

## Azure Cosmos DB (NoSQL API)

Azure Cosmos DB natively stores and indexes **GeoJSON** objects inside JSON documents. Therefore, **GeoJSON** is the most natural format to import.

### 1. Prepare sample data

Create a JSON array of documents (`locations.json`). Notice that the geometry is stored under a `location` property as standard GeoJSON.

```json
[
  {
    "id": "1",
    "name": "Pike Place Roasters",
    "category": "cafe",
    "status": "open",
    "location": { "type": "Point", "coordinates": [-122.3405, 47.6097] }
  },
  {
    "id": "2",
    "name": "Space Needle Bistro",
    "category": "restaurant",
    "status": "open",
    "location": { "type": "Point", "coordinates": [-122.3493, 47.6205] }
  },
  {
    "id": "3",
    "name": "Waterfront Park",
    "category": "park",
    "status": "open",
    "location": {
      "type": "Polygon",
      "coordinates": [[
        [-122.3420, 47.6050],
        [-122.3390, 47.6050],
        [-122.3390, 47.6080],
        [-122.3420, 47.6080],
        [-122.3420, 47.6050]
      ]]
    }
  },
  {
    "id": "4",
    "name": "Downtown Espresso",
    "category": "cafe",
    "status": "closed",
    "location": { "type": "Point", "coordinates": [-122.3321, 47.6062] }
  }
]
```

### 2. Configure spatial index and import data

1. Create a database named `GeospatialDB` and a container named `Locations` with partition key `/category`.
2. In the Azure portal, under **Data Explorer** > **Locations** > **Scale & Settings** > **Indexing Policy**, ensure `/location/*` has a spatial index for `Point`, `LineString`, and `Polygon`.

   ```json
   {
     "indexingMode": "consistent",
     "automatic": true,
     "includedPaths": [{ "path": "/*" }],
     "excludedPaths": [{ "path": "/\"_etag\"/?" }],
     "spatialIndexes": [
       {
         "path": "/location/*",
         "types": ["Point", "LineString", "Polygon"]
       }
     ]
   }
   ```
3. In **Data Explorer** > **Locations** > **Items**, select **Upload Item** and select `locations.json` (or use the Azure Cosmos DB Data Migration Tool).
4. Test a distance query in **Data Explorer**.

   ```sql
   SELECT c.name, ST_DISTANCE(c.location, {"type": "Point", "coordinates": [-122.3405, 47.6097]}) AS meters
   FROM c
   WHERE ST_DISTANCE(c.location, {"type": "Point", "coordinates": [-122.3405, 47.6097]}) <= 1000
   ```

::: zone-end

::: zone pivot="postgresql-postgis"

## Azure Database for PostgreSQL (PostGIS)

PostgreSQL with the **PostGIS** extension is a standard choice for relational geospatial workloads. You can cleanly import **CSV with WKT** by using `psql`'s `\copy` command.

### 1. Prepare sample data

Create a file named `locations.csv`.

```csv
id,name,category,status,wkt
1,Pike Place Roasters,cafe,open,POINT(-122.3405 47.6097)
2,Space Needle Bistro,restaurant,open,POINT(-122.3493 47.6205)
3,Waterfront Park,park,open,POLYGON((-122.3420 47.6050, -122.3390 47.6050, -122.3390 47.6080, -122.3420 47.6080, -122.3420 47.6050))
4,Downtown Espresso,cafe,closed,POINT(-122.3321 47.6062)
```

### 2. Prepare database and import sample data

Connect to your database through `psql` and run the following commands. The following script enables PostGIS, creates a table, imports the sample data into it, and verifies that spatial queries work.

```sql
-- 1. Enable PostGIS extension
CREATE EXTENSION IF NOT EXISTS postgis;

-- 2. Create production table using GEOGRAPHY(Geometry, 4326) for meter-accurate calculations
CREATE TABLE locations (
    id INT PRIMARY KEY,
    name VARCHAR(100),
    category VARCHAR(50),
    status VARCHAR(50),
    geog GEOGRAPHY(Geometry, 4326)
);

-- 3. Import CSV via temporary staging table
CREATE TEMP TABLE locations_staging (
    id INT,
    name VARCHAR(100),
    category VARCHAR(50),
    status VARCHAR(50),
    wkt TEXT
);

\copy locations_staging(id, name, category, status, wkt) FROM 'locations.csv' WITH (FORMAT csv, HEADER true);

INSERT INTO locations (id, name, category, status, geog)
SELECT id, name, category, status, ST_GeogFromText(wkt)
FROM locations_staging;

-- 4. Create GiST Spatial Index
CREATE INDEX idx_locations_geog ON locations USING GIST (geog);

-- 5. Verify ST_DWithin (uses GiST index and works for Point, LineString, and Polygon geometries)
SELECT name, ST_Distance(geog, ST_GeographyFromText('POINT(-122.3405 47.6097)')) AS meters
FROM locations
WHERE ST_DWithin(geog, ST_GeographyFromText('POINT(-122.3405 47.6097)'), 1000);
```

::: zone-end

## Geocode addresses in a spatial database

Going beyond this tutorial, when your source tables contain street addresses rather than precomputed geometries, use **Azure Maps Geocoding APIs** to resolve addresses into `[longitude, latitude]` coordinates and write spatial geometries back to **Azure SQL Database**, **Azure Cosmos DB**, or **Azure Database for PostgreSQL**.

Which endpoint you choose depends on how updates arrive:

* Regular [Geocoding API] - Best for trigger-based or single-record updates where you want an immediate response.
* [Batch Geocoding API] - Best for bulk imports, historical backfills, or high-volume bursts where packing many addresses into fewer HTTP calls reduces round-trips and helps avoid rate limits.

> [!NOTE]
> The [terms of use for Azure Maps] allow storing geocode results in Azure for as long as you have an Azure subscription.

### Option 1: Regular geocoding API

For individual inserts or updates, call the standard synchronous geocoding API endpoint directly. This approach works well for trigger-based update scenarios.

```python
import requests

MAPS_KEY = "<YOUR_AZURE_MAPS_SUBSCRIPTION_KEY>"

def geocode_single_address(address: str):
    url = "https://atlas.microsoft.com/geocode"
    params = {
        "api-version": "2026-01-01",
        "query": address,
        "subscription-key": MAPS_KEY,
    }
    resp = requests.get(url, params=params, timeout=10)
    if resp.status_code == 429:
        # Rate-limited: let the trigger/queue retry with backoff
        raise RuntimeError("Azure Maps rate limit hit (HTTP 429)")
    resp.raise_for_status()

    features = resp.json().get("features", [])
    if not features:
        return None  # No match found

    lon, lat = features[0]["geometry"]["coordinates"]
    return {
        "lon": lon,
        "lat": lat,
        "wkt": f"POINT({lon} {lat})",
        "geojson": {"type": "Point", "coordinates": [lon, lat]},
    }
```

> [!NOTE]
> If a bulk upload, CSV import, or upstream sync updates hundreds or thousands of rows at once, a direct trigger that fires the [Geocoding API] for each row quickly spikes requests per second (QPS) and results in HTTP `429 Too Many Requests` from Azure Maps.
> 
> **How to protect trigger-based geocoding from rate limits**
> 
> 1. Put a queue in front of it: Have the insert or change trigger drop a message onto an Azure Storage Queue or Service Bus Queue. Configure the Azure Function's `host.json` to limit concurrency (`batchSize` or `maxConcurrentCalls`). This setup smooths traffic spikes automatically.
> 2. Use exponential backoff and retry: On HTTP `429` or transient `5xx` responses, respect the `Retry-After` header (when present) and let the queue retry after a short delay rather than dropping the update.
> 3. Skip unchanged addresses: Store an `address_hash` so non-address edits (for example, updating `status` from `open` to `closed`) never trigger a geocoding call.
> 4. Mark unmatched rows: Track `geocode_status` (`matched`, `no_match`, `error`) so bad addresses don't get retried forever.

### Option 2: Batch geocoding API

When processing many rows at once, such as an initial table load or a nightly job checking `WHERE geog IS NULL`, switch to the [Batch Geocoding API]. It submits multiple addresses in a single HTTP request, reducing overhead and keeping QPS predictable.

```python
import requests

MAPS_KEY = "<YOUR_AZURE_MAPS_SUBSCRIPTION_KEY>"
BATCH_URL = f"https://atlas.microsoft.com/geocode:batch?api-version=2026-01-01&subscription-key={MAPS_KEY}"

def geocode_batch(records: list[dict]):
    # records: [{"id": "10", "address": "400 Broad St, Seattle, WA"}, ...]
    payload = {"batchItems": [{"query": r["address"]} for r in records]}
    resp = requests.post(BATCH_URL, json=payload, timeout=30)
    resp.raise_for_status()

    results = []
    for record, item in zip(records, resp.json().get("batchItems", [])):
        features = item.get("response", {}).get("features", [])
        if features:
            lon, lat = features[0]["geometry"]["coordinates"]
            results.append({
                "id": record["id"],
                "lon": lon,
                "lat": lat,
                "wkt": f"POINT({lon} {lat})",
                "geojson": {"type": "Point", "coordinates": [lon, lat]},
                "geocodeStatus": "matched",
            })
        else:
            results.append({"id": record["id"], "geocodeStatus": "no_match"})
    return results
```

### Recommended hybrid pattern

| Scenario | Recommended API | Trigger / Execution Pattern | 
|----------|-----------------|-----------------------------|
| **Single user/API insert or address edit** | Regular [Geocoding API] | Synchronous call on write, or Change Feed / event - Queue-triggered Function with throttled concurrency |
| **Sudden burst of updates** | Regular [Geocoding API] (throttled) or [Batch Geocoding API] | Queue absorbs the spike; worker retries on 429 using Retry-After / exponential backoff |
| **Initial load / millions of rows / nightly backfill** | [Batch Geocoding API] | Standalone script, Timer-triggered Function, or Azure Container Apps Job chunking `WHERE geog IS NULL` |

> [!NOTE]
> Database write-back stays the same for both options: SQL Server uses `geography::STGeomFromText(@wkt, 4326)`, Cosmos DB patches the GeoJSON location object, and PostGIS uses `ST_SetSRID(ST_MakePoint(%s, %s), 4326)::geography`.

## Next steps

In the next part of this tutorial, you learn how to create a simple spatial REST API by using an Azure Function and connect it to this database.

> [!div class="nextstepaction"]
> [Part 2 - Create a spatial REST API]


[Part 2 - Create a spatial REST API]: tutorial-connect-data-azure-maps-create-spatial-rest-api.md

[Geocoding API]: /rest/api/maps/search/get-geocoding
[Batch Geocoding API]: /rest/api/maps/search/get-geocoding-batch
[terms of use for Azure Maps]: https://azure.microsoft.com/support/legal/
