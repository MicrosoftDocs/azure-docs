---
title: Rank transformation in mapping data flow 
description: Learn how to use a mapping data flow rank transformation to generate a ranking column in Azure Data Factory or Synapse Analytics pipelines.
titleSuffix: Azure Data Factory & Azure Synapse
author: dcstwh
ms.author: weetok
ms.reviewer: makromer
ms.subservice: data-flows
ms.topic: how-to
ms.custom: synapse
ms.date: 12/10/2026
ai-usage: ai-assisted
---

# Rank transformation in mapping data flow 

[!INCLUDE[appliesto-adf-asa-md](includes/appliesto-adf-asa-md.md)]

[!INCLUDE[data-flow-preamble](includes/data-flow-preamble.md)]

> [!TIP]
> In Microsoft Fabric, the **Rank** transformation is available in [mapping data flow (MDF) transforms in Dataflow Gen2](/fabric/data-factory/dataflow-gen2-mapping-data-flows-transforms).

Use the rank transformation to generate an ordered ranking based upon sort conditions specified by the user. 

> [!VIDEO https://learn-video.azurefd.net/vod/player?id=c6c8f590-1cba-4cf9-ada3-58e44516804a]

## Configuration

:::image type="content" source="media/data-flow/rank-configuration.png" alt-text="Rank settings":::

**Case insensitive:** If a sort column is of type string, case is factored into the ranking. 

**Dense:** If enabled, the rank column is dense ranked. Each rank count will be a consecutive number and rank values won't be skipped after a tie.

**Rank column:** The name of the rank column generated. This column is of type long.

**Sort conditions:** Choose which columns you're sorting by and in which order the sort happens. The order determines sorting priority.

The configuration takes incoming basketball data and creates a rank column called 'pointsRanking'. The row with the highest value of the column *PTS* has a *pointsRanking* value of 1.

## Data flow script

### Syntax

```
<incomingStream>
    rank(
        desc(<sortColumn1>),
        asc(<sortColumn2>),
        ...,
        caseInsensitive: { true | false }
        dense: { true | false }
        output(<rankColumn> as long)
    ) ~> <sortTransformationName<>
```

### Example

:::image type="content" source="media/data-flow/rank-configuration.png" alt-text="Rank settings":::

The data flow script for the rank configuration is in the following code snippet.

```
PruneColumns
    rank(
        desc(PTS, true),
        caseInsensitive: false,
        output(pointsRanking as long),
        dense: false
    ) ~> RankByPoints
```

## Related content

Filter rows based upon the rank values using the [filter transformation](data-flow-filter.md).
