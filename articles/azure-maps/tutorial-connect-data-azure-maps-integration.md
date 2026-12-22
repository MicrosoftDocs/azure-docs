---
title: 'Tutorial: Part 3 - Integration with Azure Maps'
titleSuffix: Microsoft Azure Maps
description: Part three of a multipart tutorial on how to host spatial data in Azure and integrate it with Microsoft Azure Maps applications.
author: rbrundritt
ms.author: v-rbrundritt
ms.date: 12/17/2026
ms.topic: tutorial
ms.service: azure-maps
ms.subservice: web-sdk
ms.custom: mvc, devx-track-js, devx-track-dotnet
---

# Tutorial: Part 3 - Integration with Azure Maps

In this part of the tutorial, you create a web app that demonstrates the following capabilities with the REST API that you created and displays the results on the Azure Maps Web SDK.

* **Property Search:** Filter locations by `category` and `status`.
* **Polygon Intersect:** Intersect a bounding polygon over downtown Seattle with optional property filters.
* **Find Nearby (Geocode + Buffer Intersect):** Geocode an address by using the Azure Maps Geocoding REST API and query your Azure Function with a distance radius in meters.
* **Find Along Route (Routing + Buffer Intersect):** Geocode start and end locations, call the Azure Maps Route Directions REST API to build a `LineString`, and query your Azure Function for features intersecting or within a buffer distance of the route.

> [!IMPORTANT]
> This tutorial uses shared key authentication with Azure Maps for simplicity during development. For production use, use a more [secure authentication method for Azure Maps]. 

## Create the web app

Create an `index.html` file and use the **Azure Maps Web SDK** to demonstrate the functionality of the spatial REST API.

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Azure Geospatial REST API Explorer</title>
  <link rel="stylesheet" href="https://atlas.microsoft.com/sdk/javascript/mapcontrol/3/atlas.min.css" type="text/css" />
  <script src="https://atlas.microsoft.com/sdk/javascript/mapcontrol/3/atlas.min.js"></script>
  <style>
    body { margin: 0; padding: 0; font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif; display: flex; height: 100vh; }
    #sidebar { width: 360px; background: #f8f9fa; border-right: 1px solid #ddd; padding: 16px; overflow-y: auto; box-sizing: border-box; }
    #myMap { flex: 1; height: 100%; }
    h2 { margin-top: 0; font-size: 1.2rem; color: #0078d4; }
    .card { background: #fff; border: 1px solid #e1e4e8; border-radius: 6px; padding: 12px; margin-bottom: 14px; }
    .card h3 { margin: 0 0 8px 0; font-size: 0.95rem; color: #333; }
    label { display: block; font-size: 0.8rem; font-weight: 600; margin-top: 8px; color: #555; }
    input, select, button { width: 100%; padding: 8px; margin-top: 4px; box-sizing: border-box; border: 1px solid #ccc; border-radius: 4px; font-size: 0.85rem; }
    button { background: #0078d4; color: white; border: none; font-weight: 600; cursor: pointer; margin-top: 10px; }
    button:hover { background: #005a9e; }
    #statusLog { font-size: 0.8rem; color: #333; background: #eef6fc; padding: 8px; border-radius: 4px; margin-top: 8px; }
  </style>
</head>
<body>
  <div id="sidebar">
    <h2>Geospatial API Explorer</h2>

    <div class="card">
      <h3>Global Property Filters (Optional)</h3>
      <label>Category</label>
      <select id="filterCategory">
        <option value="">-- Any Category --</option>
        <option value="cafe">Cafe</option>
        <option value="restaurant">Restaurant</option>
        <option value="park">Park</option>
      </select>
      <label>Status</label>
      <select id="filterStatus">
        <option value="">-- Any Status --</option>
        <option value="open">Open</option>
        <option value="closed">Closed</option>
      </select>
      <button onclick="runPropertySearch()">1. Search by Property Only</button>
    </div>

    <div class="card">
      <h3>2. Polygon Intersects</h3>
      <p style="font-size:0.8rem; color:#666; margin:0;">Tests intersection against a Downtown Seattle bounding polygon + active filters.</p>
      <button onclick="runPolygonIntersects()">Run Polygon Intersects</button>
    </div>

    <div class="card">
      <h3>3a. Find Nearby (Geocode + Distance)</h3>
      <label>Address or Place</label>
      <input type="text" id="nearbyAddress" value="400 Broad St, Seattle, WA" />
      <label>Max Distance (Meters)</label>
      <input type="number" id="nearbyRadius" value="1500" />
      <button onclick="runFindNearby()">Geocode & Distance Search</button>
    </div>

    <div class="card">
      <h3>3b. Find Along Route</h3>
      <label>Start Address</label>
      <input type="text" id="routeStart" value="Pike Place Market, Seattle, WA" />
      <label>End Address</label>
      <input type="text" id="routeEnd" value="Space Needle, Seattle, WA" />
      <label>Corridor Distance (Meters)</label>
      <input type="number" id="routeRadius" value="300" />
      <button onclick="runFindAlongRoute()">Calculate Route & Search</button>
    </div>

    <div id="statusLog">Ready. Configure your Azure Maps key and run a query.</div>
  </div>

  <div id="myMap"></div>

  <script>
    const AZURE_MAPS_KEY = "<YOUR_AZURE_MAPS_SUBSCRIPTION_KEY>";
    const FUNCTION_API_URL = "http://localhost:7071/api/spatial-query";

    let map, searchGeometrySource, resultsSource, popup;

    map = new atlas.Map("myMap", {
      center: [-122.340, 47.612],
      zoom: 13,
      style: "road",
      authOptions: {
        authType: "subscriptionKey",
        subscriptionKey: AZURE_MAPS_KEY
      }
    });

    map.events.add("ready", () => {
      searchGeometrySource = new atlas.source.DataSource();
      map.sources.add(searchGeometrySource);

      map.layers.add([
        new atlas.layer.PolygonLayer(searchGeometrySource, null, {
          fillColor: "rgba(0, 120, 212, 0.15)"
        }),
        new atlas.layer.LineLayer(searchGeometrySource, null, {
          strokeColor: "#0078d4",
          strokeWidth: 4
        })
      ]);

      resultsSource = new atlas.source.DataSource();
      map.sources.add(resultsSource);

      const symbolLayer = new atlas.layer.SymbolLayer(resultsSource, null, {
        iconOptions: { image: "pin-red", allowOverlap: true },
        textOptions: { textField: ["get", "name"], offset: [0, 1.2], size: 12 }
      });

      const resultPolygonLayer = new atlas.layer.PolygonLayer(resultsSource, null, {
        fillColor: "rgba(40, 167, 69, 0.4)"
      });

      map.layers.add([resultPolygonLayer, symbolLayer]);

      popup = new atlas.Popup();
      map.events.add("click", symbolLayer, (e) => {
        if (e.shapes && e.shapes.length > 0) {
          const props = e.shapes[0].getProperties();
          popup.setOptions({
            content: `<div style="padding:8px;"><strong>${props.name}</strong><br/>Category: ${props.category}<br/>Status: ${props.status}</div>`,
            position: e.shapes[0].getCoordinates()
          });
          popup.open(map);
        }
      });
    });

    function getActiveFilters() {
      const filters = {};
      const cat = document.getElementById("filterCategory").value;
      const status = document.getElementById("filterStatus").value;
      if (cat) filters.category = cat;
      if (status) filters.status = status;
      return filters;
    }

    function logStatus(msg) {
      document.getElementById("statusLog").innerText = msg;
    }

    async function querySpatialApi(payload) {
      logStatus("Querying spatial database...");
      const res = await fetch(FUNCTION_API_URL, {
        method: "POST",
        headers: { "Content-Type": "application/json" },
        body: JSON.stringify(payload)
      });
      if (!res.ok) throw new Error(await res.text());
      const featureCollection = await res.json();

      resultsSource.clear();
      resultsSource.add(featureCollection);
      logStatus(`Found ${featureCollection.features.length} matching feature(s).`);
    }

    async function geocodeAddress(address) {
      const url = `https://atlas.microsoft.com/geocode?api-version=2026-01-01&query=${encodeURIComponent(address)}&subscription-key=${AZURE_MAPS_KEY}`;
      const res = await fetch(url);
      const data = await res.json();
      if (!data.features || data.features.length === 0) {
        throw new Error(`Could not geocode: ${address}`);
      }
      return data.features[0].geometry.coordinates;
    }

    async function runPropertySearch() {
      try {
        searchGeometrySource.clear();
        await querySpatialApi({
          queryType: "property",
          filters: getActiveFilters()
        });
      } catch (err) { logStatus("Error: " + err.message); }
    }

    async function runPolygonIntersects() {
      try {
        const searchPolygon = {
          type: "Polygon",
          coordinates: [[
            [-122.345, 47.604],
            [-122.330, 47.604],
            [-122.330, 47.612],
            [-122.345, 47.612],
            [-122.345, 47.604]
          ]]
        };
        searchGeometrySource.clear();
        searchGeometrySource.add(new atlas.data.Feature(searchPolygon));

        await querySpatialApi({
          queryType: "intersects",
          filters: getActiveFilters(),
          geometry: searchPolygon
        });
      } catch (err) { logStatus("Error: " + err.message); }
    }

    async function runFindNearby() {
      try {
        const address = document.getElementById("nearbyAddress").value;
        const radius = parseFloat(document.getElementById("nearbyRadius").value);

        logStatus("Geocoding address...");
        const coords = await geocodeAddress(address);
        const pointGeom = { type: "Point", coordinates: coords };

        searchGeometrySource.clear();
        searchGeometrySource.add(new atlas.data.Feature(pointGeom));
        map.setCamera({ center: coords, zoom: 14 });

        await querySpatialApi({
          queryType: "buffer_intersects",
          filters: getActiveFilters(),
          geometry: pointGeom,
          bufferMeters: radius
        });
      } catch (err) { logStatus("Error: " + err.message); }
    }

    async function runFindAlongRoute() {
      try {
        const startAddr = document.getElementById("routeStart").value;
        const endAddr = document.getElementById("routeEnd").value;
        const radius = parseFloat(document.getElementById("routeRadius").value);

        logStatus("Geocoding start and end locations...");
        const [startCoords, endCoords] = await Promise.all([
          geocodeAddress(startAddr),
          geocodeAddress(endAddr)
        ]);

        const routeUrl = `https://atlas.microsoft.com/route/directions?api-version=2025-01-01&subscription-key=${AZURE_MAPS_KEY}`;
        const routeBody = {
          type: "FeatureCollection",
          features: [
            {
              type: "Feature",
              geometry: { type: "Point", coordinates: startCoords },
              properties: { pointType: "waypoint", pointIndex: 0 }
            },
            {
              type: "Feature",
              geometry: { type: "Point", coordinates: endCoords },
              properties: { pointType: "waypoint", pointIndex: 1 }
            }
          ]
        };

        logStatus("Calculating route...");
        const routeRes = await fetch(routeUrl, {
          method: "POST",
          headers: { "Content-Type": "application/json" },
          body: JSON.stringify(routeBody)
        });

        if (!routeRes.ok) {
          throw new Error(`Route request failed (${routeRes.status}): ${await routeRes.text()}`);
        }

        const routeData = await routeRes.json();

        // Extract the route geometry (LineString or MultiLineString) from the GeoJSON FeatureCollection
        const routeFeature = (routeData.features || []).find(
          f => f.geometry && (f.geometry.type === "LineString" || f.geometry.type === "MultiLineString")
        );

        if (!routeFeature) {
          throw new Error("No route geometry returned by Azure Maps.");
        }

        const routeGeometry = routeFeature.geometry;
        const allCoords =
          routeGeometry.type === "LineString"
            ? routeGeometry.coordinates
            : routeGeometry.coordinates.flat();

        searchGeometrySource.clear();
        searchGeometrySource.add(new atlas.data.Feature(routeGeometry));
        map.setCamera({
          bounds: atlas.data.BoundingBox.fromPositions(allCoords),
          padding: 60
        });

        await querySpatialApi({
          queryType: "buffer_intersects",
          filters: getActiveFilters(),
          geometry: routeGeometry,
          bufferMeters: radius
        });
      } catch (err) {
        logStatus("Error: " + err.message);
      }
    }
  </script>
</body>
</html>
```

When you load the `index.html` page, you see a map with a set of controls on the left side to query the spatial REST API that you created earlier. You see the results on the map as shown in the following screenshot.

![Screenshot of the index.html page providing tools to query the spatial REST API.](media/tutorial-connect-data-azure-maps/geospatial-explorer-screenshot.jpg)

## Deploy to Azure

After you verify the end-to-end flow locally, follow these steps to deploy your serverless geospatial API to Azure and harden it for production workloads.

### 1. Deploy the app

```bash
az login

az group create --name rg-geospatial-api --location westus2
az storage account create --name stgeospatialapi001 --location westus2 --resource-group rg-geospatial-api --sku Standard_LRS

az functionapp create \
  --resource-group rg-geospatial-api \
  --consumption-plan-location westus2 \
  --runtime python \
  --runtime-version 3.11 \
  --functions-version 4 \
  --name func-geospatial-api-001 \
  --storage-account stgeospatialapi001 \
  --os-type Linux

az functionapp config appsettings set \
  --name func-geospatial-api-001 \
  --resource-group rg-geospatial-api \
  --settings DB_CONNECTION_STRING="<YOUR_PRODUCTION_CONNECTION_STRING>"

func azure functionapp publish func-geospatial-api-001
```

### 2. Configure CORS, Auth, and Managed Identities

1. **Restrict CORS:** Replace `"*"` with your deployed web app origin.

   ```bash
   az functionapp cors add \
     --name func-geospatial-api-001 \
     --resource-group rg-geospatial-api \
     --allowed-origins "https://<YOUR_STATIC_WEB_APP>.azurestaticapps.net"
   ```
2. **Use Microsoft Entra ID for Azure Maps:** Prefer token-based authentication (`authType: "anonymous"` with `getToken`) over embedding a static `subscriptionKey` in client-side code.
3. **Use Managed Identities for Database Access:** Enable a system-assigned managed identity on your Function App and grant read access in Azure SQL, Cosmos DB RBAC, or PostgreSQL Entra roles instead of storing secrets in connection strings.

## 3. Host `index.html` as an Azure Static Website

When you host `index.html` by using **Azure Storage static website hosting**, you put your single-page Azure Maps client directly in a `$web` blob container with HTTPS serving and low overhead. Use the following steps to create and deploy the website.

1. Set `FUNCTION_API_URL` to your deployed Azure Function endpoint instead of `http://localhost:7071/api/spatial-query`.
2. Set your Azure Maps authentication configuration. For production, prefer Entra ID and token-based authentication over a hardcoded subscription key.
3. Create a storage account and enable static website hosting.
    ```bash
    RESOURCE_GROUP="rg-geospatial-api"
    LOCATION="westus2"
    STORAGE_ACCOUNT="stgeospatialweb001" # Must be globally unique, lowercase, 3-24 chars

    az storage account create \
      --name "$STORAGE_ACCOUNT" \
      --resource-group "$RESOURCE_GROUP" \
      --location "$LOCATION" \
      --sku Standard_LRS \
      --kind StorageV2

    az storage blob service-properties update \
      --account-name "$STORAGE_ACCOUNT" \
      --static-website \
      --index-document index.html \
      --404-document index.html
    ```
4. Upload `index.html` to `$web`.
    ```bash
    az storage blob upload \
      --account-name "$STORAGE_ACCOUNT" \
      --container-name '$web' \
      --name index.html \
      --file ./web-app/index.html \
      --content-type "text/html" \
      --overwrite
    ```
5. Retrieve the website URL and configure Function CORS.
    ```bash
    WEB_ENDPOINT=$(az storage account show \
      --name "$STORAGE_ACCOUNT" \
      --resource-group "$RESOURCE_GROUP" \
      --query "primaryEndpoints.web" \
      --output tsv)

    echo "Static website URL: $WEB_ENDPOINT"

    # Trim trailing slash before adding to CORS
    ORIGIN="${WEB_ENDPOINT%/}"

    az functionapp cors add \
      --name func-geospatial-api-001 \
      --resource-group "$RESOURCE_GROUP" \
      --allowed-origins "$ORIGIN"
    ```

## Troubleshoot common geospatial pitfalls

The following list describes common issues encountered when working with geospatial data.

* **Coordinate order (`[Longitude, Latitude]`)**
  * **GeoJSON & WKT** use **`[longitude, latitude]`** (`[-122.3405, 47.6097]` / `POINT(-122.3405 47.6097)`).
* **Polygon ring closure and orientation**
  * Polygon rings must repeat the starting coordinate at the end to close.
  * In **Azure SQL `geography`**, polygon ring orientation determines which side of the globe is considered inside versus outside. Validate geometries with `STIsValid()` / `MakeValid()` (SQL Server) or `ST_IsValid()` / `ST_MakeValid()` (PostGIS).
* **Spatial index verification** - Ensure the spatial index is enabled and being used to ensure optimal spatial query performance.
  * **PostgreSQL:** Confirm a GiST index exists on `geog` and use index-friendly functions like `ST_Intersects` and `ST_DWithin`.
  * **Azure SQL:** Confirm the spatial index exists on `Locations(geog)` and uses `geography` methods (`STIntersects`, `STDistance`).
  * **Cosmos DB:** Confirm `/location/*` has a spatial index in the container's indexing policy and `enable_cross_partition_query=True` is set when querying across partitions.

## Spatial query performance tips

* **Use direct distance predicates:** `STDistance` (SQL Server), `ST_DISTANCE` (Cosmos DB), and `ST_DWithin` (PostGIS) avoid constructing intermediate buffer polygons and work for `Point`, `LineString`, and `Polygon` inputs.
* **Simplify long route geometries:** Simplify high-vertex route `LineString` geometries before sending them to the database when calculating corridors over long distances. The Azure Maps Web SDK provides the `atlas.math.simplify` function that [uses the Douglas-Peucker algorithm for simplifying an array of positions].
* **Cap result sizes:** Limit returned rows (`TOP` / `LIMIT`) and simplify large output polygons so GeoJSON responses stay lightweight in the browser.
* **Leverage vector tiles:** If you want to visualize large datasets on the map, consider returning data as vector tiles. The Azure Maps Web SDK supports vector tiles with the [VectorTileSource class] and can support billions of complex shapes. PostgreSQL with [PostGIS support responses in Vector Tile format].

## Further improvement ideas

The following list describes recommended improvements to expand the functionality and increase security of this solution.

* Update with a [secure authentication method for Azure Maps].
* Add support for filter operators in the request payload to allow for more comparison types such as less than and greater than comparisons.
* Create a catalog of data sources and modify the REST API to take in a data source name and have the service connect and query it, thus allowing a single REST API to serve multiple data sets.

## Next steps

Continue your learning with the following articles:

> [!div class="nextstepaction"]
> [How to use the Azure Maps Web SDK](how-to-use-map-control.md)

> [!div class="nextstepaction"]
> [Best practices for Search](how-to-use-best-practices-for-search.md)

> [!div class="nextstepaction"]
> [Best practices for Routing](how-to-use-best-practices-for-routing.md)


[secure authentication method for Azure Maps]: azure-maps-authentication.md

[use the Douglas-Peucker algorithm for simplifying an array of positions]: /javascript/api/azure-maps-control/atlas.math#azure-maps-control-atlas-math-simplify
[VectorTileSource class]: create-data-source-web-sdk.md#vector-tile-source

[PostGIS support responses in Vector Tile format]: https://postgis.net/docs/ST_AsMVT.html
