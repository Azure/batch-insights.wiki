If the Batch Explorer built in charts don't fit your need to can query application insights yourself. Here is a few example on how to do so.


## Go to the query page of application insights
Browse to your application insights app in the [Azure portal](https://ms.portal.azure.com/#blade/HubsExtension/Resources/resourceType/microsoft.insights%2Fcomponents) then clicking on the `Analytics` button

## Query examples


### Basic list all metrics for a pool
```kusto
customMetrics
| where timestamp >= ago(10m)
| where cloud_RoleName == "<pool-id>"
```

### Basic list of all metrics for a node
```kusto
customMetrics
| where timestamp >= ago(10m)
| where cloud_RoleName == "<pool-id>"
| where cloud_RoleInstance == "<node-id>"
```


### List a specific metric
```kusto
customMetrics
| where timestamp >= ago(10m)
| where name == "Memory used"
| where cloud_RoleName == "<pool-id>"
```

### Get memory used during the last day aggregated over 5 minutes

This query shows a line for each one of the nodes.
```kusto
customMetrics
| where timestamp >= ago(1d)
| where cloud_RoleName == "insights-ubuntu-2018-dev"
| where name == "Memory used"
| extend mb = value / 1000000000
| summarize avg(mb) by bin(timestamp, 5min), cloud_RoleInstance
| render timechart 
```