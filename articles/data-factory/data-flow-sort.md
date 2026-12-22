---
title: Sort transformation in mapping data flow
description: Learn about the Mapping Data Sort Transformation in Azure Data Factory and Synapse Analytics pipelines.
titleSuffix: Azure Data Factory & Azure Synapse
author: dcstwh
ms.author: weetok
ms.reviewer: daperlov
ms.subservice: data-flows
ms.topic: reference
ms.custom: synapse
ms.date: 12/10/2026
ai-usage: ai-assisted
---

# Sort transformation in mapping data flow

[!INCLUDE[appliesto-adf-asa-md](includes/appliesto-adf-asa-md.md)]

[!INCLUDE[data-flow-preamble](includes/data-flow-preamble.md)]

> [!TIP]
> In Microsoft Fabric, the **Sort** transformation is available in [mapping data flow (MDF) transforms in Dataflow Gen2](/fabric/data-factory/dataflow-gen2-mapping-data-flows-transforms).

The sort transformation allows you to sort the incoming rows on the current data stream. You can choose individual columns and sort them in ascending or descending order.

> [!NOTE]
> Mapping data flows are executed on spark clusters that distribute data across multiple nodes and partitions. If you choose to repartition your data in a subsequent transformation, you could lose your sorting due to reshuffling of data. The best way to maintain sort order in your data flow is to set single partition in the Optimize tab on the transformation and keep the Sort transformation as close to the Sink as possible.

## Configuration

:::image type="content" source="media/data-flow/sort.png" alt-text="Sort settings":::

**Case insensitive:** Whether or not you wish to ignore case when sorting string or text fields

**Sort Only Within Partitions:** As data flows are run on spark, each data stream is divided into partitions. This setting sorts data only within the incoming partitions rather than sorting the entire data stream. 

**Sort conditions:** Choose which columns you're sorting by and in which order the sort happens. The order determines sorting priority. Choose whether or not nulls appear at the beginning or end of the data stream.

### Computed columns

To modify or extract a column value before applying the sort, hover over the column and select "computed column". In the expression builder, create an expression for the sort operation instead of using a column value.

## Data flow script

### Syntax

```
<incomingStream>
    sort(
        desc(<sortColumn1>, { true | false }),
        asc(<sortColumn2>, { true | false }),
        ...
    ) ~> <sortTransformationName<>
```

### Example

:::image type="content" source="media/data-flow/sort.png" alt-text="Sort settings":::

The data flow script for the above sort configuration is in the code snippet below.

```
BasketballStats sort(desc(PTS, true),
    asc(Age, true)) ~> Sort1
```

## Related content

After sorting, you might want to use the [Aggregate Transformation](data-flow-aggregate.md)
