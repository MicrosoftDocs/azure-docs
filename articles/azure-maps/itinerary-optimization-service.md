---
title: Create multi-itinerary optimization service 
titleSuffix: Microsoft Azure Maps
description: Learn how to use Azure Maps and NVIDIA cuOpt to build a multi-itinerary optimization service.
author: diberry
ms.author: diberry
ms.date: 05/20/2024
ms.topic: how-to
ms.service: azure-maps
ms.subservice: routing
---

# Create multi-itinerary optimization service

​​​This guide explains how to use [Azure Maps] and [NVIDIA cuOpt] to create an itinerary optimization service. This service automates the process of building itineraries for multiple agents and mixed fleets, utilizing the NVIDIA cuOpt route optimization engine to optimize routes across multiple destinations.​​

This is a two-step process that requires a cost matrix for the travel time and a solver to optimize the problem and generate an outcome. A cost matrix represents the cost of traveling between every two sets of locations in the problem, which includes the travel time cost and other costs of travel.

:::image type="content" source="media/multi-itinerary-optimization-service/itinerary-optimization-workflow.png" alt-text="A screenshot showing the Itinerary optimization workflow.":::

This article describes how to:

- Get started with NVIDIA cuOpt on Azure Marketplace.
- Use Azure Maps Route Matrix API to get the travel cost.
- How to map the problem to cuOpt API calls.
- How to use the cuOpt response.
- Call Azure Maps Route Directions API for routing.

Refer to the [Multi Itinerary Optimization] code sample for a quick start.

## Prerequisites

- An [Azure Maps account]
- A [subscription key] or other form of [Authentication with Azure Maps]

## Service support

This service can support the following features and constraints.

| Route Optimization capabilities  | Supported?  |
|----------------------------------|-------------|
| Truck and automobiles            | Yes         |
| Multi-itinerary                  | Yes         |
| Multi driver                     | Yes         |
| Multi day                        | Yes         |
| Mixed fleet                      | Yes         |
| Vehicle time window              | Yes         |
| Time limits                      | Yes         |
| Priority                         | Yes         |
| Agent breaks                     | Yes         |
| Pickup deliveries                | Yes         |
| Cost per vehicle                 | Yes         |
| Min and max vehicles             | Yes         |

For the full list of supported capabilities, see [cuOpt Supported Features].

## Get started with NVIDIA cuOpt on Azure Marketplace

NVIDIA cuOpt uses GPU accelerated logistics solver and optimizations to calculate complex vehicle routing problems with a wide range of constraints. For more information, see the [List of cuOpt supported features].

cuOpt is included with NVIDIA AI Enterprise. Visit [Azure Marketplace] to get started.

## Get the travel cost

Itinerary optimization requires a square matrix of a travel metric, such as time or distance cost, that is passed to the cuOpt solver. A cost matrix represents the travel cost between every pair of locations in the problem set, enabling efficient route planning and optimization.

The Azure Maps [Route Matrix] API calculates travel metrics, such as time and distance, from each origin to every destination. These origins and destinations form the column and row headers of a cost matrix, where each cell represents the routing cost between a specific origin-destination pair.

For example, a restaurant has two drivers who need to deliver food to four locations. To solve this scenario, use the Route Matrix API to calculate travel times between all relevant points. This example assumes that both drivers start and end at the restaurant. If the start or end locations differ from the depot, those locations must be explicitly included in the cost matrix.

Number of origins = Number of destinations = 1 (restaurant, also referred to as the _depot_) + 4 (delivery locations) = 5

Matrix size = 5 origins x 5 destinations = 25

> [!NOTE]
> Azure Maps Route Matrix can support up to 50,000 matrix cells for asynchronous requests and 2,500 matrix cells for synchronous requests, which approximate to square matrices of 223x223 and 50x50, respectively. You can use it to plan the itinerary for up to 223 locations including depots and deliveries.

The Route Matrix POST request:

```html
https://atlas.microsoft.com/route/matrix?api-version=2025-01-01&routeType=shortest&subscription-key={Your-Azure-Maps-Subscription-key}
```

```json
{
  "type": "FeatureCollection",
  "features": [
    {
      "type": "Feature",
      "geometry": {
        "type": "MultiPoint",
        "coordinates": [
            [4.85106, 52.36006], //restaurant or depot 
            [4.85056, 52.36187], //delivery location 1 
            [4.85003, 52.36241], //delivery location 2 
            [4.42937, 52.50931], //delivery location 3 
            [4.42940, 52.50843]  //delivery location 4 
        ]
      },
      "properties": {
        "pointType": "origins"
      }
    },
    {
      "type": "Feature",
      "geometry": {
        "type": "MultiPoint",
        "coordinates": [
            [4.85106, 52.36006], //restaurant or depot 
            [4.85056, 52.36187], //delivery location 1 
            [4.85003, 52.36241], //delivery location 2 
            [4.42937, 52.50931], //delivery location 3 
            [4.42940, 52.50843]  //delivery location 4 
        ]
      },
      "properties": {
        "pointType": "destinations"
      }
    }
  ]
}
```

The Route Matrix response returns a 5x5 multi-dimensional array where each row represents the origins and columns represent the destinations. Use the field `travelTimeInSeconds` to get the time cost for each location pair. The time unit should be consistent across the solution. Once the preprocessing stage is complete, the order, depot, fleet info and the cost matrix, are sent over and imported to the cuOpt Server via API calls.

The following JSON sample shows what is returned in the body of the HTTP response of the cost matrix sample:

```json
cost_matrix_data = [
    [ 0, 10,  8,  6, 10], 
    [10,  0, 12,  8,  6], 
    [ 8, 16,  0,  8,  4], 
    [ 2,  8,  6,  0,  8], 
    [ 6,  6, 10, 12,  0], 
] 
```

> [!NOTE]
> The cost of going from a location to itself is typically 0, and the cost of going from location A to location B is not necessarily equal to going from location B to location A.

## Map the problem to cuOpt API calls

This section describes how to build request data for cuOpt calls. For more examples, see [cuOpt best practices].

1. [Set Cost Matrix](#set-cost-matrix)
1. [Set Fleet Data](#set-fleet-data)
1. [Set Task Data](#set-task-data)
1. [Set Solver Config (optional)](#set-solver-config-optional)

### Set Cost Matrix

Parse the Azure Maps Route Matrix API response to get the travel time between locations to construct the cost matrix. In the following example, "0" represents the key that represents a specific vehicle type.  

```json
"data": {" cost_matrix_data ": {
    "data": {
    "0": [
        [0, 5, 4, 3, 5],
        [5, 0, 6, 4, 3],
        [4, 8, 0, 4, 2],
        [1, 4, 3, 0, 4],
        [3, 3, 5, 6, 0]
    ]
    }}}
```

Multiple cost matrices can optionally be provided depending on the types of vehicles. Some vehicles can travel faster while others might incur more costs when traveling through certain areas. This can be modeled using more cost matrices one for each vehicle type. The next example has two matrices, "0" represents first vehicle, which could be a car and "1" represents second vehicle, which could be a truck. Note, if your fleet has vehicles with similar profiles you need to specify the cost matrix only once.

```json
"data": {" cost_matrix_data ": {
    "data": {
    "0": [
        [0, 5, 4, 3, 5],
        [5, 0, 6, 4, 3],
        [4, 8, 0, 4, 2],
        [1, 4, 3, 0, 4],
        [3, 3, 5, 6, 0]
    ],
    "1": [
        [0, 4, 2, 3, 3],
        [2, 0, 6, 5, 3],
        [3, 8, 0, 3, 2],
        [1, 5, 3, 0, 4],
        [3, 4, 5, 7, 0]
    ],
    }}}
```

### Set Fleet Data

Fleet data could describe the fleet description such as the number of vehicles, their start/end location, and vehicle capacity that are used by the solver to determine which vehicles are available to carry out the task within the constraints.

```json
{
     "fleet_data": {
        "vehicle_locations": [
            [0,1], [0,1]
        ],
        "capacities": [[2,3]],
"vehicle_time_windows": [
        [0, 80],
        [1, 40]
    ],
"vehicle_break_time_windows":[
        [
            [20, 25],
            [20, 25]
        ]
    ],
"vehicle_break_durations": [[1, 1, 1, 1, 1]]
        }
    }
```

- **Vehicle locations**: In the above example, fleet data indicates two vehicles, one array for each vehicle. Both vehicles start at location 0 and end trip at location 1. In the context of a cost matrix description of the environment, these vehicle locations correspond to row (or column) indices in the cost matrix.
- **Capacities**: The capacity array indicates the vehicle capacity; the first vehicle has a capacity of two and second vehicle has a capacity of three. Capacity could represent various things, for example package weight, service skills and their amounts transported by each vehicle. In the next section, you'll create a task JSON that will require a demand dimension for each task location and the count of demand dimension will correspond to the number of capacity dimensions in the fleet data. ​​​For example, if a truck is delivering goods, the capacity would be how much weight in total each vehicle can carry, and the demand would be the weight of each order. Make sure the same unit is used for both (such as pounds or kilograms).​
- **Vehicle time windows**: Time windows specify the operating time of the vehicle to complete the tasks. This could be the agent's shift start and end time. Raw data can include Universal Time Stamp (UTC) date/time format or string format that must be converted to floating value. (Example: 9:00 am - 6:00 pm converted to minutes in a 24-hour period starting at 12:00 am, would be [540, 1080]). All time/cost units provided to the cuOpt solver should be in the same unit.
- **Vehicle breaks**: Vehicle break windows and duration can also be specified. This could represent the agent's lunch break, or other breaks as needed. The break window format would be same as the vehicle time window format. All time/cost units provided to the cuOpt solver should be in the same unit.

### Set task data

Tasks define the objective that must be fulfilled within the constraints. In the context of the last mile delivery this could include the delivery locations, demand quantity at each location, delivery window and dwell time for each location.

```json
"task_data": {
        "task_locations": [1, 2, 3, 4], 
        "demand": [[3, 4, 4, 3]], 
        "task_time_windows": [[8, 17], [8, 17], [8, 17], [17, 20]], 
        "service_times": [0, 0, 0, 0]
}
```

- **Task location**: In the above example, task_locations indicate the delivery location located at positions 1, 2, 3 and 4. These locations correspond to row (or column) indices in the cost matrix.
- **Demand**: The demand array indicates the demand quantity at each location; the first location has a demand of 3, second and third location has 4 and the last location has 3. The count of demand dimensions should correspond to the number of capacity dimensions for each vehicle.
- **Task time window**: Time window constraints specify when a task should be completed. Each task is assigned a start and end time window, and the task must be completed within that. Raw data can include Universal Time Stamp (UTC) date/time format or string format that must be converted to floating value. (Example: 9:00 am - 6:00 pm converted to minutes in a 24-hour period starting at 12:00 am, would be [540, 1080]). All time/cost units provided to the cuOpt solver should be in the same unit.
- **Service times**: This represents the duration required to complete the tasks. The service_times array specifies the time duration for each task location. All time/cost units provided to the cuOpt solver should be in the same unit.

### Set Solver config (optional)

You can optionally specify solver configuration to allot a maximum time to find a solution. This depends on the use case, and setting a higher time limit returns better results.

```json
        "solver_config": {
         "time_limit": 1
        }
```

> [!NOTE]
> You may have additional constraints depending on the problem, such as order priorities or vehicle cost, see cuOpt supported features. Other features would be preprocessed similarly to the features covered in the examples.

## How to use the cuOpt response

The cuOpt solver returns the optimized stop for each vehicle and the travel itinerary. Parse the response and convert each location to a coordinate point before calling the Azure Maps Route Directions API to get the routes. These optimized routes include the route path and driving directions for each agent.

Sample request data

```json
{
"requestBody": {
"data": {"cost_matrix_data": {"data": {"1": [[0, 5, 4, 3, 5], [5, 0, 6, 4, 3], [4, 8, 0, 4, 2], [1, 4, 3, 0, 4], [3, 3, 5, 6, 0]]}},
"fleet_data": {
        "vehicle_locations": [[0, 0], [0, 0]], 
        "vehicle_ids": ["Car-A", "Car-B"], 
        "vehicle_types": [1, 1], 
        "capacities": [[75, 75]], 
        "vehicle_time_windows": [[8, 18], [8, 17]], 
        "vehicle_break_time_windows": [[[12, 14], [12, 14]]], 
        "vehicle_break_durations": [[0, 0]]
}, 
"task_data": {
        "task_locations": [1, 2, 3, 4], 
        "demand": [[30, 40, 40, 30]], 
        "task_time_windows": [[8, 17], [8, 17], [8, 17], [17, 15]], 
        "service_times": [0, 0, 0, 0]
},
"solver_config": {
         "time_limit": 1
        }},
    "client_version": ""
    }
}
```

Sample response

```json
  "reqId": "4bdc2610-d821-48dc-b53f-57698015bb2e",
  "status": "fulfilled",
  "percentComplete": 100,
  "response": {
    "response": {
      "solver_response": {
        "status": 0,
        "num_vehicles": 2,
        "solution_cost": 19.0,
        "vehicle_data": {
          "Car-A": {
            "task_id": [
              "Depot",
              "Break",
              "0",
              "2",
              "Depot"
            ],
            "arrival_stamp": [
              8.0,
              13.0,
              13.0,
              17.0,
              18.0
            ],
            "route": [
              0,
              1,
              1,
              3,
              0
            ],
            "type": [
              "Depot",
              "Break",
              "Delivery",
              "Delivery",
              "Depot"
            ]
          },
          "Car-B": {
            "task_id": [
              "Depot",
              "Break",
              "1",
              "3",
              "Depot"
            ],
            "arrival_stamp": [
              8.0,
              12.0,
              12.0,
              14.0,
              17.0
            ],
            "route": [
              0,
              2,
              2,
              4,
              0
            ],
            "type": [
              "Depot",
              "Break",
              "Delivery",
              "Delivery",
              "Depot"
            ]
          }
        },
        "msg": ""
      }
    }
  }
}
```

## Call Azure Maps Route Directions API for routing

After the locations in the cuOpt response are mapped to the corresponding coordinates, the cuOpt service can be used with the Azure Maps [Route Directions] API and Web SDK to create a web app that displays the assigned itineraries and optimized routes on the map. You can color code the route path for individual vehicles based on the assigned stops and display it on the Azure Maps base data.

:::image type="content" source="media/multi-itinerary-optimization-service/multi-itinerary-route.png" alt-text="A screenshot showing the multi-itinerary route on a map.":::

## Next steps

> [!div class="nextstepaction"]
> [Azure Maps code samples]

> [!div class="nextstepaction"]
> [Azure Maps Route Directions API]

> [!div class="nextstepaction"]
> [Azure Maps Route Matrix API]

[Authentication with Azure Maps]: azure-maps-authentication.md
[Azure Maps account]: quick-demo-map-app.md#create-an-azure-maps-account
[Azure Maps code samples]: https://samples.azuremaps.com/
[Azure Maps Route Directions API]: /rest/api/maps/route/post-route-directions
[Azure Maps Route Matrix API]: /rest/api/maps/route/post-route-matrix
[Azure Maps]: /azure/azure-maps/
[Azure Marketplace]: https://azuremarketplace.microsoft.com/en-us/marketplace/apps/nvidia.nvidia-ai-enterprise?tab=Overview
[cuOpt best practices]: https://docs.nvidia.com/cuopt/user-guide/latest/cuopt-server/examples/index.html
[cuOpt Supported Features]: https://docs.nvidia.com/cuopt/user-guide/index.html
[List of cuOpt supported features]: https://docs.nvidia.com/cuopt/user-guide/index.html
[Multi Itinerary Optimization]: https://samples.azuremaps.com/rest-services/mio
[NVIDIA cuOpt]: https://www.nvidia.com/en-us/ai-data-science/products/cuopt/
[Route Directions]: /rest/api/maps/route/post-route-directions
[Route Matrix]: /rest/api/maps/route/post-route-matrix
[subscription key]: quick-demo-map-app.md#get-the-subscription-key-for-your-account
