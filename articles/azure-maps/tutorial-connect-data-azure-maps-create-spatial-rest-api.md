---
title: 'Tutorial: Part 2 - Create a Spatial REST API'
titleSuffix: Microsoft Azure Maps
description: Part two of a multipart tutorial on how to host spatial data in Azure and integrate it with Microsoft Azure Maps applications.
author: rbrundritt
ms.author: v-rbrundritt
ms.date: 12/17/2026
ms.topic: tutorial
ms.service: azure-maps
ms.subservice: web-sdk
ms.custom: mvc, devx-track-js, devx-track-dotnets, devx-track-python
zone_pivot_groups: azure-maps-database-options
---

# Tutorial: Part 2 - Create a Spatial REST API

Now that your database is populated and verified, create the Azure Functions project, install only the driver for your chosen database, configure your connection settings, and implement the spatial query functionality.

## Initialize the Project

# [Python](#tab/python)

Initialize a Python v2 Azure Functions project locally using Azure Functions Core Tools:

```bash
mkdir geospatial-api && cd geospatial-api
func init --worker-runtime python --model V2
func new --name spatial_query --template "HTTP trigger" --authlevel "anonymous"
```

Configure `local.settings.json` with CORS enabled for local browser testing:

```json
{
  "IsEncrypted": false,
  "Values": {
    "AzureWebJobsStorage": "UseDevelopmentStorage=true",
    "FUNCTIONS_WORKER_RUNTIME": "python",
    "DB_CONNECTION_STRING": "<YOUR_DATABASE_CONNECTION_STRING_OR_ENDPOINT>",
    "COSMOS_KEY": "<ONLY_NEEDED_IF_USING_COSMOS_DB>"
  },
  "Host": {
    "CORS": "*"
  }
}
```

**Install Dependencies**

Update `requirements.txt` so it includes `azure-functions`, `shapely`, and **only the driver for the database you set up in Step 1**:

```text
azure-functions
shapely

# Uncomment ONLY the database driver you are using:
# pyodbc          # For Azure SQL Database
# azure-cosmos    # For Azure Cosmos DB
# psycopg2-binary # For Azure Database for PostgreSQL
```

Install the packages:

```bash
pip install -r requirements.txt
```

# [C#](#tab/csharp)

Initialize a C# isolated worker project targeting `net10.0` and add the ASP.NET Core HTTP extension. Add the ASP.NET Core HTTP extension package so you can use standard ASP.NET Core `HttpRequest` and `IActionResult` types:

```bash
mkdir geospatial-api-csharp && cd geospatial-api-csharp
func init --worker-runtime dotnet-isolated --target-framework net10.0
func new --name SpatialQueryFunction --template "HTTP trigger" --authlevel "anonymous"
dotnet add package Microsoft.Azure.Functions.Worker.Extensions.Http.AspNetCore
```

Configure `local.settings.json` with CORS enabled for local browser testing:

```json
{
  "IsEncrypted": false,
  "Values": {
    "AzureWebJobsStorage": "UseDevelopmentStorage=true",
    "FUNCTIONS_WORKER_RUNTIME": "dotnet-isolated",
    "DB_CONNECTION_STRING": "<YOUR_DATABASE_CONNECTION_STRING_OR_ENDPOINT>",
    "COSMOS_KEY": "<ONLY_NEEDED_IF_USING_COSMOS_DB>"
  },
  "Host": {
    "CORS": "*"
  }
}
```

Create a shared request/response DTO file `Models/SpatialModels.cs` used across all three database options:

```csharp
using System.Text.Json.Nodes;
using System.Text.Json.Serialization;

namespace GeospatialApi.Models;

public sealed class SpatialQueryRequest
{
    [JsonPropertyName("queryType")]
    public string QueryType { get; set; } = "property";

    [JsonPropertyName("filters")]
    public Dictionary<string, string>? Filters { get; set; }

    [JsonPropertyName("geometry")]
    public JsonObject? Geometry { get; set; }

    [JsonPropertyName("bufferMeters")]
    public double BufferMeters { get; set; }
}

public sealed class GeoJsonFeatureCollection
{
    [JsonPropertyName("type")]
    public string Type { get; init; } = "FeatureCollection";

    [JsonPropertyName("features")]
    public List<GeoJsonFeature> Features { get; init; } = [];
}

public sealed class GeoJsonFeature
{
    [JsonPropertyName("type")]
    public string Type { get; init; } = "Feature";

    [JsonPropertyName("geometry")]
    public JsonNode? Geometry { get; init; }

    [JsonPropertyName("properties")]
    public Dictionary<string, object?> Properties { get; init; } = [];
}
```

> [!TIP]
> The preceding code contains simple classes for GeoJson data. The following libraries provide more robust GeoJson serialization capabilities and classes that many other spatial libraries use.
> 
> * [Microsoft.Spatial] - A part of the `Azure.Core` library that provides GeoJSON serialization within the .NET SDK of multiple Azure services.
> * [GeoJSON.NET] - Open source project 

---

::: zone pivot="sql-database"

## Implement the Spatial Query Functionality with Azure SQL Database

In this section, connect the database to the Azure Function and implement the spatial querying functionality. Each implementation supports `property`, `intersects`, and `buffer_intersects` (using distance functions that work across `Point`, `LineString`, and `Polygon` inputs, returning `0` distance when overlapping).

# [Python](#tab/python)

Update the code in the `function_app.py` with the following:

```python
import os
import json
import pyodbc
import azure.functions as func
from shapely.geometry import shape, mapping
from shapely import wkt

app = func.FunctionApp(http_auth_level=func.AuthLevel.ANONYMOUS)

ALLOWED_COLUMNS = {"category", "status", "name"}

def get_db_connection():
    conn_str = os.environ["DB_CONNECTION_STRING"]
    return pyodbc.connect(conn_str)

@app.route(route="spatial-query", methods=["POST"])
def spatial_query(req: func.HttpRequest) -> func.HttpResponse:
    try:
        body = req.get_json()
        query_type = body.get("queryType", "property")
        filters = body.get("filters", {})
        geojson_geom = body.get("geometry")
        buffer_meters = float(body.get("bufferMeters", 0))

        where_clauses = ["1=1"]
        params = []

        # 1. Property Filters (Limited allowed columns to prevent SQL injection)
        for col, val in filters.items():
            if col in ALLOWED_COLUMNS and val is not None and val != "":
                where_clauses.append(f"{col} = ?")
                params.append(val)

        # 2 & 3. Spatial Filters
        if query_type in ("intersects", "buffer_intersects"):
            if not geojson_geom:
                return func.HttpResponse("Missing 'geometry' for spatial query.", status_code=400)

            geom_wkt = shape(geojson_geom).wkt

            if query_type == "intersects":
                where_clauses.append("geog.STIntersects(geography::STGeomFromText(?, 4326)) = 1")
                params.append(geom_wkt)
            elif query_type == "buffer_intersects":
                # Works across Point, LineString, and Polygon inputs; returns 0 when intersecting
                where_clauses.append("geog.STDistance(geography::STGeomFromText(?, 4326)) <= ?")
                params.extend([geom_wkt, buffer_meters])

        sql = f"""
            SELECT id, name, category, status, geog.STAsText() AS wkt
            FROM Locations
            WHERE {' AND '.join(where_clauses)}
        """

        features = []
        with get_db_connection() as conn:
            cursor = conn.cursor()
            cursor.execute(sql, params)
            for row in cursor.fetchall():
                geom_obj = mapping(wkt.loads(row.wkt))
                features.append({
                    "type": "Feature",
                    "geometry": geom_obj,
                    "properties": {
                        "id": row.id,
                        "name": row.name,
                        "category": row.category,
                        "status": row.status
                    }
                })

        return func.HttpResponse(
            json.dumps({"type": "FeatureCollection", "features": features}),
            mimetype="application/json",
            status_code=200
        )
    except Exception as e:
        return func.HttpResponse(json.dumps({"error": str(e)}), status_code=500, mimetype="application/json")
```

# [C#](#tab/csharp)

Install the SQL client and NetTopologySuite (for GeoJSON / WKT conversion):

```bash
dotnet add package Microsoft.Data.SqlClient
dotnet add package NetTopologySuite
dotnet add package NetTopologySuite.IO.GeoJSON
```

Update the `Program.cs` file:

```csharp
using Microsoft.Azure.Functions.Worker;
using Microsoft.Azure.Functions.Worker.Builder;
using Microsoft.Extensions.DependencyInjection;
using Microsoft.Extensions.Hosting;

var builder = FunctionsApplication.CreateBuilder(args);
builder.ConfigureFunctionsWebApplication();
builder.Services.AddApplicationInsightsTelemetryWorkerService();
builder.Services.ConfigureFunctionsApplicationInsights();

builder.Build().Run();
```

Create a file called `SpatialQueryFunction.cs` and add the following code to connect to and query the database.

```csharp
using System.Text.Json;
using GeospatialApi.Models;
using Microsoft.AspNetCore.Http;
using Microsoft.AspNetCore.Mvc;
using Microsoft.Azure.Functions.Worker;
using Microsoft.Data.SqlClient;
using NetTopologySuite.Geometries;
using NetTopologySuite.IO;

namespace GeospatialApi;

public sealed class SpatialQueryFunction
{
    private static readonly HashSet<string> AllowedColumns = ["category", "status", "name"];
    private readonly string _connectionString;

    public SpatialQueryFunction()
    {
        _connectionString = Environment.GetEnvironmentVariable("DB_CONNECTION_STRING")
            ?? throw new InvalidOperationException("DB_CONNECTION_STRING is not set.");
    }

    [Function("SpatialQuery")]
    public async Task<IActionResult> Run(
        [HttpTrigger(AuthorizationLevel.Anonymous, "post", Route = "spatial-query")] HttpRequest req)
    {
        try
        {
            var body = await JsonSerializer.DeserializeAsync<SpatialQueryRequest>(req.Body, cancellationToken: req.HttpContext.RequestAborted);
            if (body is null)
            {
                return new BadRequestObjectResult(new { error = "Invalid JSON payload." });
            }

            var whereClauses = new List<string> { "1=1" };
            var parameters = new List<SqlParameter>();
            var paramIndex = 0;

            if (body.Filters is not null)
            {
                foreach (var (col, val) in body.Filters)
                {
                    if (AllowedColumns.Contains(col) && !string.IsNullOrWhiteSpace(val))
                    {
                        var pName = $"@p{paramIndex++}";
                        whereClauses.Add($"{col} = {pName}");
                        parameters.Add(new SqlParameter(pName, val));
                    }
                }
            }

            if (body.QueryType is "intersects" or "buffer_intersects")
            {
                if (body.Geometry is null)
                {
                    return new BadRequestObjectResult(new { error = "Missing 'geometry' for spatial query." });
                }

                var geoJsonReader = new GeoJsonReader();
                var ntsGeom = geoJsonReader.Read<Geometry>(body.Geometry.ToJsonString());
                var wktWriter = new WKTWriter();
                var geomWkt = wktWriter.Write(ntsGeom);

                var wktParam = $"@geomWkt{paramIndex++}";
                parameters.Add(new SqlParameter(wktParam, geomWkt));

                if (body.QueryType == "intersects")
                {
                    whereClauses.Add($"geog.STIntersects(geography::STGeomFromText({wktParam}, 4326)) = 1");
                }
                else
                {
                    var distParam = $"@distMeters{paramIndex++}";
                    parameters.Add(new SqlParameter(distParam, body.BufferMeters));
                    whereClauses.Add($"geog.STDistance(geography::STGeomFromText({wktParam}, 4326)) <= {distParam}");
                }
            }

            var sql = $"""
                SELECT id, name, category, status, geog.STAsText() AS wkt
                FROM Locations
                WHERE {string.Join(" AND ", whereClauses)}
                """;

            var features = new List<GeoJsonFeature>();
            var wktReader = new WKTReader();
            var geoJsonWriter = new GeoJsonWriter();

            await using var conn = new SqlConnection(_connectionString);
            await conn.OpenAsync(req.HttpContext.RequestAborted);

            await using var cmd = new SqlCommand(sql, conn);
            cmd.Parameters.AddRange(parameters.ToArray());

            await using var reader = await cmd.ExecuteReaderAsync(req.HttpContext.RequestAborted);
            while (await reader.ReadAsync(req.HttpContext.RequestAborted))
            {
                var rowWkt = reader.GetString(4);
                var rowGeom = wktReader.Read(rowWkt);
                var geomJson = JsonSerializer.Deserialize<JsonElement>(geoJsonWriter.Write(rowGeom));

                features.Add(new GeoJsonFeature
                {
                    Geometry = JsonNode.Parse(geomJson.GetRawText()),
                    Properties = new Dictionary<string, object?>
                    {
                        ["id"] = reader.GetInt32(0),
                        ["name"] = reader.GetString(1),
                        ["category"] = reader.GetString(2),
                        ["status"] = reader.GetString(3)
                    }
                });
            }

            return new OkObjectResult(new GeoJsonFeatureCollection { Features = features });
        }
        catch (Exception ex)
        {
            return new ObjectResult(new { error = ex.Message }) { StatusCode = StatusCodes.Status500InternalServerError };
        }
    }
}
```

---

::: zone-end

::: zone pivot="cosmos-db"

## Implement the Spatial Query Functionality with Azure Cosmos DB

In this section, connect the database to the Azure Function and implement the spatial querying functionality. Each implementation supports `property`, `intersects`, and `buffer_intersects` (using distance functions that work across `Point`, `LineString`, and `Polygon` inputs, returning `0` distance when overlapping).

# [Python](#tab/python)

Update the code in the `function_app.py` with the following:

```python
import os
import json
import azure.functions as func
from azure.cosmos import CosmosClient

app = func.FunctionApp(http_auth_level=func.AuthLevel.ANONYMOUS)

ALLOWED_PROPS = {"category", "status", "name"}

def get_container():
    client = CosmosClient(os.environ["DB_CONNECTION_STRING"], credential=os.environ["COSMOS_KEY"])
    db = client.get_database_client("GeospatialDB")
    return db.get_container_client("Locations")

@app.route(route="spatial-query", methods=["POST"])
def spatial_query(req: func.HttpRequest) -> func.HttpResponse:
    try:
        body = req.get_json()
        query_type = body.get("queryType", "property")
        filters = body.get("filters", {})
        geojson_geom = body.get("geometry")
        buffer_meters = float(body.get("bufferMeters", 0))

        where_clauses = ["1=1"]
        parameters = []

        # 1. Property Filters
        idx = 0
        for prop, val in filters.items():
            if prop in ALLOWED_PROPS and val is not None and val != "":
                param_name = f"@p{idx}"
                where_clauses.append(f"c.{prop} = {param_name}")
                parameters.append({"name": param_name, "value": val})
                idx += 1

        # 2 & 3. Spatial Filters
        if query_type in ("intersects", "buffer_intersects"):
            if not geojson_geom:
                return func.HttpResponse("Missing 'geometry' for spatial query.", status_code=400)

            parameters.append({"name": "@geom", "value": geojson_geom})

            if query_type == "intersects":
                where_clauses.append("ST_INTERSECTS(c.location, @geom)")
            elif query_type == "buffer_intersects":
                # Works across Point, LineString, and Polygon GeoJSON inputs; 0 when overlapping
                where_clauses.append("ST_DISTANCE(c.location, @geom) <= @dist")
                parameters.append({"name": "@dist", "value": buffer_meters})

        query = f"SELECT c.id, c.name, c.category, c.status, c.location FROM c WHERE {' AND '.join(where_clauses)}"

        container = get_container()
        items = list(container.query_items(
            query=query,
            parameters=parameters,
            enable_cross_partition_query=True
        ))

        features = []
        for item in items:
            features.append({
                "type": "Feature",
                "geometry": item["location"],
                "properties": {
                    "id": item["id"],
                    "name": item["name"],
                    "category": item["category"],
                    "status": item["status"]
                }
            })

        return func.HttpResponse(
            json.dumps({"type": "FeatureCollection", "features": features}),
            mimetype="application/json",
            status_code=200
        )
    except Exception as e:
        return func.HttpResponse(json.dumps({"error": str(e)}), status_code=500, mimetype="application/json")
```

# [C#](#tab/csharp)

Install the Cosmos DB SDK:

```bash
dotnet add package Microsoft.Azure.Cosmos
```

Update the `Program.cs` file:

```csharp
using Microsoft.Azure.Cosmos;
using Microsoft.Azure.Functions.Worker;
using Microsoft.Azure.Functions.Worker.Builder;
using Microsoft.Extensions.DependencyInjection;
using Microsoft.Extensions.Hosting;

var builder = FunctionsApplication.CreateBuilder(args);
builder.ConfigureFunctionsWebApplication();

builder.Services.AddSingleton(_ =>
{
    var endpoint = Environment.GetEnvironmentVariable("DB_CONNECTION_STRING")
        ?? throw new InvalidOperationException("DB_CONNECTION_STRING is not set.");
    var key = Environment.GetEnvironmentVariable("COSMOS_KEY")
        ?? throw new InvalidOperationException("COSMOS_KEY is not set.");
    return new CosmosClient(endpoint, key);
});

builder.Services.AddApplicationInsightsTelemetryWorkerService();
builder.Services.ConfigureFunctionsApplicationInsights();

builder.Build().Run();
```

Create a file called `SpatialQueryFunction.cs` and add the following code to connect to and query the database.

```csharp
using System.Text.Json;
using System.Text.Json.Nodes;
using GeospatialApi.Models;
using Microsoft.AspNetCore.Http;
using Microsoft.AspNetCore.Mvc;
using Microsoft.Azure.Cosmos;
using Microsoft.Azure.Functions.Worker;

namespace GeospatialApi;

public sealed class SpatialQueryFunction(CosmosClient cosmosClient)
{
    private static readonly HashSet<string> AllowedProps = ["category", "status", "name"];
    private readonly Container _container = cosmosClient.GetContainer("GeospatialDB", "Locations");

    [Function("SpatialQuery")]
    public async Task<IActionResult> Run(
        [HttpTrigger(AuthorizationLevel.Anonymous, "post", Route = "spatial-query")] HttpRequest req)
    {
        try
        {
            var body = await JsonSerializer.DeserializeAsync<SpatialQueryRequest>(req.Body, cancellationToken: req.HttpContext.RequestAborted);
            if (body is null)
            {
                return new BadRequestObjectResult(new { error = "Invalid JSON payload." });
            }

            var whereClauses = new List<string> { "1=1" };
            var queryDefParams = new List<(string Name, object Value)>();
            var paramIndex = 0;

            if (body.Filters is not null)
            {
                foreach (var (prop, val) in body.Filters)
                {
                    if (AllowedProps.Contains(prop) && !string.IsNullOrWhiteSpace(val))
                    {
                        var pName = $"@p{paramIndex++}";
                        whereClauses.Add($"c.{prop} = {pName}");
                        queryDefParams.Add((pName, val));
                    }
                }
            }

            if (body.QueryType is "intersects" or "buffer_intersects")
            {
                if (body.Geometry is null)
                {
                    return new BadRequestObjectResult(new { error = "Missing 'geometry' for spatial query." });
                }

                // Deserialize GeoJSON geometry into a dictionary so Cosmos SDK parameterizes it cleanly
                var geomDict = JsonSerializer.Deserialize<Dictionary<string, object?>>(body.Geometry.ToJsonString())!;
                whereClauses.Add(body.QueryType == "intersects"
                    ? "ST_INTERSECTS(c.location, @geom)"
                    : "ST_DISTANCE(c.location, @geom) <= @dist");

                queryDefParams.Add(("@geom", geomDict));
                if (body.QueryType == "buffer_intersects")
                {
                    queryDefParams.Add(("@dist", body.BufferMeters));
                }
            }

            var sql = $"SELECT c.id, c.name, c.category, c.status, c.location FROM c WHERE {string.Join(" AND ", whereClauses)}";
            var queryDef = new QueryDefinition(sql);
            foreach (var (name, value) in queryDefParams)
            {
                queryDef.WithParameter(name, value);
            }

            var features = new List<GeoJsonFeature>();
            using var iterator = _container.GetItemQueryIterator<JsonElement>(
                queryDef,
                requestOptions: new QueryRequestOptions { MaxConcurrency = -1 });

            while (iterator.HasMoreResults)
            {
                var page = await iterator.ReadNextAsync(req.HttpContext.RequestAborted);
                foreach (var item in page)
                {
                    features.Add(new GeoJsonFeature
                    {
                        Geometry = JsonNode.Parse(item.GetProperty("location").GetRawText()),
                        Properties = new Dictionary<string, object?>
                        {
                            ["id"] = item.GetProperty("id").GetString(),
                            ["name"] = item.GetProperty("name").GetString(),
                            ["category"] = item.GetProperty("category").GetString(),
                            ["status"] = item.GetProperty("status").GetString()
                        }
                    });
                }
            }

            return new OkObjectResult(new GeoJsonFeatureCollection { Features = features });
        }
        catch (Exception ex)
        {
            return new ObjectResult(new { error = ex.Message }) { StatusCode = StatusCodes.Status500InternalServerError };
        }
    }
}
```

---

::: zone-end

::: zone pivot="postgresql-postgis"

## Implement the Spatial Query Functionality for Azure Database for PostgreSQL

In this section, connect the database to the Azure Function and implement the spatial querying functionality. Each implementation supports `property`, `intersects`, and `buffer_intersects` (using distance functions that work across `Point`, `LineString`, and `Polygon` inputs, returning `0` distance when overlapping).

# [Python](#tab/python)

Update the code in the `function_app.py` with the following:

```python
import os
import json
import psycopg2
import azure.functions as func

app = func.FunctionApp(http_auth_level=func.AuthLevel.ANONYMOUS)

ALLOWED_COLUMNS = {"category", "status", "name"}

def get_db_connection():
    return psycopg2.connect(os.environ["DB_CONNECTION_STRING"])

@app.route(route="spatial-query", methods=["POST"])
def spatial_query(req: func.HttpRequest) -> func.HttpResponse:
    try:
        body = req.get_json()
        query_type = body.get("queryType", "property")
        filters = body.get("filters", {})
        geojson_geom = body.get("geometry")
        buffer_meters = float(body.get("bufferMeters", 0))

        where_clauses = ["TRUE"]
        params = []

        # 1. Property Filters
        for col, val in filters.items():
            if col in ALLOWED_COLUMNS and val is not None and val != "":
                where_clauses.append(f"{col} = %s")
                params.append(val)

        # 2 & 3. Spatial Filters
        if query_type in ("intersects", "buffer_intersects"):
            if not geojson_geom:
                return func.HttpResponse("Missing 'geometry' for spatial query.", status_code=400)

            geom_str = json.dumps(geojson_geom)

            if query_type == "intersects":
                where_clauses.append("ST_Intersects(geog, ST_SetSRID(ST_GeomFromGeoJSON(%s), 4326)::geography)")
                params.append(geom_str)
            elif query_type == "buffer_intersects":
                # Uses GiST spatial index and works for Point, LineString, and Polygon inputs
                where_clauses.append(
                    "ST_DWithin(geog, ST_SetSRID(ST_GeomFromGeoJSON(%s), 4326)::geography, %s)"
                )
                params.extend([geom_str, buffer_meters])

        sql = f"""
            SELECT id, name, category, status, ST_AsGeoJSON(geog)::json AS geometry
            FROM locations
            WHERE {' AND '.join(where_clauses)}
        """

        features = []
        with get_db_connection() as conn:
            with conn.cursor() as cur:
                cur.execute(sql, params)
                for row in cur.fetchall():
                    features.append({
                        "type": "Feature",
                        "geometry": row[4],
                        "properties": {
                            "id": row[0],
                            "name": row[1],
                            "category": row[2],
                            "status": row[3]
                        }
                    })

        return func.HttpResponse(
            json.dumps({"type": "FeatureCollection", "features": features}),
            mimetype="application/json",
            status_code=200
        )
    except Exception as e:
        return func.HttpResponse(json.dumps({"error": str(e)}), status_code=500, mimetype="application/json")
```

# [C#](#tab/csharp)

Install Npgsql:

```bash
dotnet add package Npgsql
```

Update the `Program.cs` file:

```csharp
using Microsoft.Azure.Functions.Worker;
using Microsoft.Azure.Functions.Worker.Builder;
using Microsoft.Extensions.DependencyInjection;
using Microsoft.Extensions.Hosting;

var builder = FunctionsApplication.CreateBuilder(args);
builder.ConfigureFunctionsWebApplication();
builder.Services.AddApplicationInsightsTelemetryWorkerService();
builder.Services.ConfigureFunctionsApplicationInsights();

builder.Build().Run();
```

Create a file called `SpatialQueryFunction.cs` and add the following code to connect to and query the database.

```csharp
using System.Text.Json;
using System.Text.Json.Nodes;
using GeospatialApi.Models;
using Microsoft.AspNetCore.Http;
using Microsoft.AspNetCore.Mvc;
using Microsoft.Azure.Functions.Worker;
using Npgsql;

namespace GeospatialApi;

public sealed class SpatialQueryFunction
{
    private static readonly HashSet<string> AllowedColumns = ["category", "status", "name"];
    private readonly string _connectionString;

    public SpatialQueryFunction()
    {
        _connectionString = Environment.GetEnvironmentVariable("DB_CONNECTION_STRING")
            ?? throw new InvalidOperationException("DB_CONNECTION_STRING is not set.");
    }

    [Function("SpatialQuery")]
    public async Task<IActionResult> Run(
        [HttpTrigger(AuthorizationLevel.Anonymous, "post", Route = "spatial-query")] HttpRequest req)
    {
        try
        {
            var body = await JsonSerializer.DeserializeAsync<SpatialQueryRequest>(req.Body, cancellationToken: req.HttpContext.RequestAborted);
            if (body is null)
            {
                return new BadRequestObjectResult(new { error = "Invalid JSON payload." });
            }

            var whereClauses = new List<string> { "TRUE" };
            var parameters = new List<NpgsqlParameter>();
            var paramIndex = 0;

            if (body.Filters is not null)
            {
                foreach (var (col, val) in body.Filters)
                {
                    if (AllowedColumns.Contains(col) && !string.IsNullOrWhiteSpace(val))
                    {
                        var pName = $"@p{paramIndex++}";
                        whereClauses.Add($"{col} = {pName}");
                        parameters.Add(new NpgsqlParameter(pName, val));
                    }
                }
            }

            if (body.QueryType is "intersects" or "buffer_intersects")
            {
                if (body.Geometry is null)
                {
                    return new BadRequestObjectResult(new { error = "Missing 'geometry' for spatial query." });
                }

                var geomJson = body.Geometry.ToJsonString();
                var geomParam = $"@geom{paramIndex++}";
                parameters.Add(new NpgsqlParameter(geomParam, geomJson));

                if (body.QueryType == "intersects")
                {
                    whereClauses.Add($"ST_Intersects(geog, ST_SetSRID(ST_GeomFromGeoJSON({geomParam}), 4326)::geography)");
                }
                else
                {
                    var distParam = $"@dist{paramIndex++}";
                    parameters.Add(new NpgsqlParameter(distParam, body.BufferMeters));
                    whereClauses.Add($"ST_DWithin(geog, ST_SetSRID(ST_GeomFromGeoJSON({geomParam}), 4326)::geography, {distParam})");
                }
            }

            var sql = $"""
                SELECT id, name, category, status, ST_AsGeoJSON(geog)::text AS geometry
                FROM locations
                WHERE {string.Join(" AND ", whereClauses)}
                """;

            var features = new List<GeoJsonFeature>();

            await using var conn = new NpgsqlConnection(_connectionString);
            await conn.OpenAsync(req.HttpContext.RequestAborted);

            await using var cmd = new NpgsqlCommand(sql, conn);
            cmd.Parameters.AddRange(parameters.ToArray());

            await using var reader = await cmd.ExecuteReaderAsync(req.HttpContext.RequestAborted);
            while (await reader.ReadAsync(req.HttpContext.RequestAborted))
            {
                features.Add(new GeoJsonFeature
                {
                    Geometry = JsonNode.Parse(reader.GetString(4)),
                    Properties = new Dictionary<string, object?>
                    {
                        ["id"] = reader.GetInt32(0),
                        ["name"] = reader.GetString(1),
                        ["category"] = reader.GetString(2),
                        ["status"] = reader.GetString(3)
                    }
                });
            }

            return new OkObjectResult(new GeoJsonFeatureCollection { Features = features });
        }
        catch (Exception ex)
        {
            return new ObjectResult(new { error = ex.Message }) { StatusCode = StatusCodes.Status500InternalServerError };
        }
    }
}
```

---

::: zone-end

## Run and test locally

To run the code locally, use **Azure Functions Core Tools** (`func`) inside your project folder. Ensure **Azurite** (the local Azure Storage emulator) is running if you set `"AzureWebJobsStorage": "UseDevelopmentStorage=true"` in `local.settings.json`.

# [Python](#tab/python)

1. **Create and activate a virtual environment** inside your project folder (`geospatial-api`), then install the dependencies for your chosen database.
   ```bash
   python -m venv .venv
   # Windows (PowerShell):
   .venv\Scripts\Activate.ps1
   # macOS / Linux:
   source .venv/bin/activate

   pip install -r requirements.txt
   ```
2. **Fill in `local.settings.json`** with your database connection string (and `COSMOS_KEY` if using Cosmos DB).
3. **Start the local Functions host** from the project root (the folder containing `function_app.py` and `local.settings.json`).
   ```bash
   func start
   ```
4. **Confirm the endpoint:** Look in the terminal output for.
   `POST http://localhost:7071/api/spatial-query`

# [C#](#tab/csharp)

1. **Restore and build the project** inside your project folder (`geospatial-api-csharp`).
   ```bash
   dotnet restore
   dotnet build
   ```
2. **Fill in `local.settings.json`** with your database connection string (and `COSMOS_KEY` if using Cosmos DB).
3. **Start the local Functions host** from the project root (the folder containing your `.csproj` and `local.settings.json`).
   ```bash
   func start
   ```
   *(Alternatively, you can press **F5** in VS Code or Visual Studio to launch and debug with `func start` automatically.)*
4. **Confirm the endpoint:** Look in the terminal output for.
   `POST http://localhost:7071/api/spatial-query`

---

### Quick Verification After `func start`

Once `func start` is listening on port `7071`, test it with `curl`.

```bash
# 1. Simple Property Search
curl -X POST http://localhost:7071/api/spatial-query \
  -H "Content-Type: application/json" \
  -d '{"queryType":"property","filters":{"status":"open"}}'

# 2. Multiple Property search
curl -X POST http://localhost:7071/api/spatial-query \
  -H "Content-Type: application/json" \
  -d '{"queryType":"property","filters":{"category":"cafe","status":"open"}}'

# 3. Polygon intersects
curl -X POST http://localhost:7071/api/spatial-query \
  -H "Content-Type: application/json" \
  -d '{"queryType":"intersects","geometry":{"type":"Polygon","coordinates":[[[-122.345,47.604],[-122.330,47.604],[-122.330,47.612],[-122.345,47.612],[-122.345,47.604]]]}}'

# 4. Buffer / distance intersects (1000m around Pike Place)
curl -X POST http://localhost:7071/api/spatial-query \
  -H "Content-Type: application/json" \
  -d '{"queryType":"buffer_intersects","geometry":{"type":"Point","coordinates":[-122.3405,47.6097]},"bufferMeters":1000}'
```

## Next steps

In the next part of this tutorial, you learn how to integrate this REST API with the Azure Maps Web SDK.

> [!div class="nextstepaction"]
> [Part 3 - Integrate with Azure Maps]

[Part 3 - Integrate with Azure Maps]: tutorial-connect-data-azure-maps-integration.md

[Microsoft.Spatial]: /dotnet/api/overview/azure/microsoft.azure.core.spatial-readme
[GeoJSON.NET]: https://github.com/GeoJSON-Net/GeoJSON.Net
