This page is a work in progress. 

# Overview

1. [Use case](#use-case-standard-work-queue)
1. [Work items tabs page widgets with overrides](#work-items-tabs-page-widgets-with-overrides)
1. [Work item resolutions page widgets with overrides](#work-item-resolutions-page-widgets-with-overrides)

# Use case: Standard work queue

In this case, a "standard" work queue refers to a work queue that *is* based on a business object (i.e. "Inventory", "Shipment", etc.). A standard work queue may not always have work items associated to every row of the table on the tabs page. Instead, some rows may only have business object information until a work item is created through an action on that row (for example, through user assignment or status change). The information needed for the work item lives within the businessObject field. For this type of work queue, if we have a change that we want to make to a specific work queue then we can use subscription overrides so all users of a tenant will see those changes to that specific work queue. Because all work queues use the same layout templates and widget definitions, we need to prepend the logicalName of the work queue to all our subscription override properties. For more information on subscription overrides in general, please refer to [Override method](https://github.com/IBM/intelligence-suite-user-interface/wiki/Customizing-widgets#override-method).

To start with, we need to know what our work queue definition looks like for this work queue. For our example, let's say our work queue definition (details can be fetched with this infohub query) is:

<details>
<summary>Infohub query </summary>


```

query WorkQueueDefinition($tenantId: String, $workQueueId: String, $sortBy: String = "priority", $sortOrder: SortOrder = DESC) {
  workQueues: businessObjects(simpleFilter: {type: WorkQueueDefinition, tenantId: $tenantId}, advancedFilter: {EQUALS: [{SELECT: "id", type: STRING}, {VALUE: $workQueueId, type: STRING}]}, hint: {viewId: "graph"}, cursorParams: {first: 50, sort: {fieldPath: $sortBy, order: $sortOrder}}) {
    totalCount
    pageInfo {
      hasNextPage
      endCursor
    }
    edges {
      cursor
      object {
        ... on WorkQueueDefinition {
          id
          logicalName
          name
          priority
          description
          simpleFilter
          advancedFilter
          hint
          primaryBusinessObjectTypes
          defaultFieldsForSelect
          defaultCursorParams
        }
      }
    }
  }
}

```

variables:

```

{
 "tenantId": "<TENANT_ID>",
 "workQueueId": "<WORK_QUEUE_ID>",
  "sortOrder": "DESC"
}

````

</details>


<details>
<summary> response </summary>

```
{
  "data": {
    "workQueues": {
      "totalCount": 1,
      "pageInfo": {
        "hasNextPage": false,
        "endCursor": "MjI4MDY4ODM="
      },
      "edges": [
        {
          "cursor": "MjI4MDY4ODM=",
          "object": {
            "id": "d4c364f3-6ad0-4a19-b96f-e31fba636f53",
            "logicalName": "inventoryApproachingOutOfStockCopy1",
            "name": "Inventory approaching out of stock - copy",
            "priority": 100,
            "description": "Inventory with a minimal amount of remaining stock.",
            "simpleFilter": "{\"type\":\"Inventory\"}",
            "advancedFilter": "{\"AND\":[{\"GREATER_THAN\":[{\"SELECT\":\"quantityBelowLowerThreshold\",\"type\":\"FLOAT\"},{\"VALUE\":\"0\",\"type\":\"FLOAT\"}]},{\"GREATER_THAN\":[{\"SELECT\":\"quantity\",\"type\":\"FLOAT\"},{\"VALUE\":\"0\",\"type\":\"FLOAT\"}]},{\"EQUALS\":[{\"SELECT\":\"inventoryType\",\"type\":\"STRING\"},{\"VALUE\":\"PRODUCT\",\"type\":\"STRING\"}]}]}",
            "hint": "{\"viewId\":\"graph\"}",
            "primaryBusinessObjectTypes": [
              "Inventory"
            ],
            "defaultFieldsForSelect": [
              "Inventory.product.partNumber",
              "Inventory.product.name",
              "WorkItem.status",
              "WorkItem.userAssigned",
              "Inventory.location.locationIdentifier",
              "Inventory.location.locationName",
              "Inventory.quantity",
              "Inventory.quantityUnits",
              "Inventory.quantityBelowLowerThreshold",
              "Inventory.quantityLowerThreshold",
              "Inventory.product.category.name",
              "Inventory.plannerCode",
              "Inventory.product.plannerCode",
              "WorkItem.updateReceived"
            ],
            "defaultCursorParams": "{\"first\":20,\"sort\":[{\"fieldPath\":\"quantityBelowLowerThreshold\",\"order\":\"DESC\"}]}"
          }
        }
      ]
    }
  }
}
```

</details>

**IMPORTANT NOTE**: Any properties in the _tenant-specific_ subscription will override any ones with a matching name in the _all-tenants_ version. So, if you are making a change, please consult the all-tenants subscription first to see if you need to make a merge. If you are only changing one work queue and not another, you do not need to copy the other work queues. This is because the same subscription file will hold overrides for all work queues - they are distinguished by a preceding logicalName. For example, an entry in the subscriptionConfig could be


```
{
  "name": "inventoryApproachingOutOfStockCopy1.columns[0].cell.label",
  "value": "{{ Test }}"
},
```


which means that the inventoryApproachingOutOfStockCopy1 work queue has an override for the property `columns[0].cell.label` on this widget definition. 


The following diagram shows the order in which overrides are applied. The subscription overrides from all-tenants are automatically included for specific tenants. However, since tenant-specific overrides take precedence, if there are any properties with the same name, then the tenant-specific value will be used. 

![Subscription override order of application](https://github.com/IBM/intelligence-suite-user-interface/blob/main/images/overridingWorkQueueWidgets1.png)


***

# Work items tabs page widgets with overrides

For example, some work queues may not have an associated business object, just work items, so we need to make changes in order to work with our generalized work queues layout templates (`OPEN_WORK_ITEMS_LAYOUT_TEMPLATE` for the open tab on the tabs page, `CLOSED_WORK_ITEMS_LAYOUT_TEMPLATE` for the closed tab,  and `WORK_ITEM_DETAILS_LAYOUT_TEMPLATE` for the resolutions page). 

## Overriding the open tab on work queue items tabs page

The widget definition for the open tab is `OPEN_WORK_QUEUE_ITEMS_V2` so a subscription for `OPEN_WORK_QUEUE_ITEMS_subscription.json` is needed for our tenantId. 


**STEP 1: CREATE TENANT-SPECIFIC SUBSCRIPTION FOR WIDGET IF NONE ALREADY EXISTS**

TO GET ALL SUBSCRIPTIONS: `GET {{API_URL}}/api/v1/wms/subscriptions?tenantId=<MY_TENANT_ID>`

TO CREATE A NEW ONE: `POST _/api/v1/wms/subscriptions/subscribe_`

the body will be:

```

{
  "widgetDefinitionId": "OPEN_WORK_QUEUE_ITEMS_V2",
  "state": "ACTIVE",
  "tenantId":"<TENANT_ID>",
  "subscriptionConfig": [
...any configs for other work queues that was in the all-tenants subscription config that we want to override
...and our configurations, outlined below
]

```

If we want to, we can create a subscription now with no overrides for the current definition now, and take note of the subscription id created.  Then, we can later make a PUT call to _/api/v1/wms/subscriptions/<SUBSCRIPTION_ID>_. 

In the case where you want to change a value of a column **without** overriding a transformation, you can access all "regular" (non-work item) fields with the business object type in front of the attribute. For example, if I want to access the first global identifier and the work queue is of type "Product", I can add the following to my subscriptionConfig:

     {
            "name": "inventoryApproachingOutOfStockCopy1.columns[1].cell.label",
            "value": "{{ Inventory.globalIdentifiers[0].value }}"
        },


**STEP 2: TRANSFORMATION**

The defaultFieldsForSelect are the columns we want to show in each of our tabs so we will need to ensure they are included in our transformation properly. You can use the shelfLifeRisk.transformation as a basis and make changes for your particular work queue. For our defaultFieldsForSelect in this example, we are interested in showing these columns:

```

              "WorkItem.additionalInfo[name=Product ID].value",
              "WorkItem.additionalInfo[name=Event Count].value",
              "WorkItem.additionalInfo[name=Rule].value",
              "WorkItem.userAssigned",
              "WorkItem.status"

```

For more information on transformations, please see [Widget Transformation property](https://github.com/IBM/intelligence-suite-user-interface/wiki/UI-Tutorial%3A-How-to-use-transformations-within-a-widget-definition-to-customize-a-card). Remember that we always should include `errors`, `pageInfo` and `totalCount` even if they are not directly being used. For work items, we also include `workItemId` and `workQueueId` so that our linking to the resolutions page works correctly (they are passed as url params for that page). 


So our transformation will look like:

<details>
<summary> transformation: </summary>

```
    {
      "name": "dataQualityProductMasterMissing.transformation",
      "value": "[{ \"errors\": \"{{ #? this.errors }}\", \"pageInfo\": \"{{ this.data.workItemsOpens.pageInfo }}\", \"totalCount\": \"{{ this.data.workItemsOpens.totalCount }}\", \"workItemsIds\": \"{{ this.data.workItemsOpens.edges.map(edge => edge.object.id) }}\", \"results\": { \"{{ #each this.data.workItemsOpens.edges }}\": { \"productId\": \"{{this.object.additionalInfo?.find(element => element.name === 'Product ID')?.value || '' }}\", \"eventCount\": \"{{this.object.additionalInfo?.find(element => element.name === 'Event Count')?.value || '' }}\", \"firstEvent\": \"{{ new Date(this.object.additionalInfo?.find(element => element.name === 'First event')?.value).toLocaleString('en-GB', {month: 'long', day: 'numeric', year: 'numeric'}) || '' }}\", \"latestEvent\": \"{{ new Date(this.object.additionalInfo?.find(element => element.name === 'Latest event')?.value).toLocaleString('en-GB', {month: 'long', day: 'numeric', year: 'numeric'}) || '' }}\", \"recommendedResolution\": \"{{this.object.additionalInfo?.find(element => element.name === 'Recommended Resolution')?.value || '' }}\",  \"workItemId\": \"{{this.object.id}}\", \"additionalInfo\": \"{{this.object.additionalInfo}}\", \"userAssigned\": \"{{this.object.userAssigned}}\", \"status\": \"{{this.object.status}}\", \"workQueueId\": \"{{this.object.sourceId}}\"} } }, { \"errors\": \"{{ #? $root.prevResults.errors }}\", \"pageInfo\": \"{{ $root.prevResults.pageInfo }}\", \"totalCount\": \"{{ $root.prevResults.totalCount }}\", \"results\": \"{{ $root.prevResults.results.map(prevRes => ({...prevRes, status: this.data.workItemsStatuses.edges.find(edge => edge.object.id === prevRes.workItemId)?.object?.status, userAssigned: this.data.workItemsStatuses.edges.find(edge => edge.object.id === prevRes.workItemId)?.object?.userAssigned })) }}\"}]"
    },
```

</details>

**Important note**: For any attribute that is overwritten to enable sorting on, there needs to be confirmation that the attribute is actually sortable in infohub by running the query with that attribute as sortBy first. If there is an error or if the items are not sorted accordingly afterward, then Infohub should be consulted to see if sorting can be enabled on that particular column.


**STEP 3: COLUMNS**