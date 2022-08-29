# Overview

1. [Use case](#use-case-standard-work-queue)
1. [Work items tabs page cards with overrides](#work-items-tabs-page-cards-with-overrides)
1. [Work item resolutions page cards with overrides](#work-item-resolutions-page-cards-with-overrides)
1. [Use case: Hiding a card from the resolutions page](#use-case-hiding-a-card-from-the-resolutions-page)
1. [Use case: Changing the layout template shown under "Additional Details"](#use-case-changing-the-layout-template-shown-under-additional-details)
1. [Use case: Changing the labels on the work item header card](#use-case-changing-the-labels-on-the-work-item-header-card)

# Use case: Standard work queue

In this case, a "standard" work queue refers to a work queue that *is* based on a business object (i.e. "Inventory", "Shipment", etc.). A standard work queue may not always have work items associated to every row of the table on the tabs page. Instead, some rows may only have business object information until a work item is created through an action on that row (for example, through user assignment or status change). The information needed for the work item lives within the businessObject field. For this type of work queue, if we have a change that we want to make to a specific work queue then we can use subscription overrides so all users of a tenant will see those changes to that specific work queue. Because all work queues use the same layout templates and widget definitions, we need to prepend the logicalName of the work queue to all our subscription override properties. For more information on subscription overrides in general, please refer to [Override method](https://github.com/IBM/intelligence-suite-user-interface/wiki/Customizing-cards#override-method).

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


which means that the inventoryApproachingOutOfStockCopy1 work queue has an override for the property `columns[0].cell.label` on this card's widget definition. 


The following diagram shows the order in which overrides are applied. The subscription overrides from all-tenants are automatically included for specific tenants. However, since tenant-specific overrides take precedence, if there are any properties with the same name, then the tenant-specific value will be used. 

![Subscription override order of application](https://github.com/IBM/intelligence-suite-user-interface/blob/main/images/overridingWorkQueueWidgets1.png)


***

# Work items tabs page cards with overrides

For example, some work queues may not have an associated business object, just work items, so we need to make changes in order to work with our generalized work queues layout templates (`OPEN_WORK_ITEMS_LAYOUT_TEMPLATE` for the open tab on the tabs page, `CLOSED_WORK_ITEMS_LAYOUT_TEMPLATE` for the closed tab,  and `WORK_ITEM_DETAILS_LAYOUT_TEMPLATE` for the resolutions page). 

## Overriding the open tab on work queue items tabs page

The widget definition for the open tab is `OPEN_WORK_QUEUE_ITEMS_V2` so a subscription for `OPEN_WORK_QUEUE_ITEMS_subscription.json` is needed for our tenantId. 


**STEP 1: CREATE TENANT-SPECIFIC SUBSCRIPTION FOR CARD IF NONE ALREADY EXISTS**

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

```

     {
            "name": "inventoryApproachingOutOfStockCopy1.columns[1].cell.label",
            "value": "{{ Inventory.globalIdentifiers[0].value }}"
      },
```


**Important note**: For any attribute that is overwritten to enable sorting on, there needs to be confirmation that the attribute is actually sortable in infohub by running the query with that attribute as sortBy first. If there is an error or if the items are not sorted accordingly afterward, then Infohub should be consulted to see if sorting can be enabled on that particular column.


**STEP 2: COLUMNS**

Because this work queue is based on a business object, the column headers and values are based off of the work queue's defaultFieldsForSelect and the data comes from the business object data. Any part of the table can be overwritten just as with any other widget definition. For example, the first column's name can be overwritten like so:

<details>
<summary> First column </summary>

```
{
  "name": "inventoryApproachingOutOfStockCopy1.columns[0].header.label",
  "value": "Test"
}

```

</details>


Note: If I wanted to hide a column entirely, I could set the hidden property to true like so:

```

{
  "name": "inventoryApproachingOutOfStockCopy1.columns[4].hidden",
  "value": "true"
}

```

Then it will no longer show up as a column.

These changes will need to be made for each tab's widget definition's subscriptions - Open and Closed. The id of the widget definitions for each tab are as follows currently:

* Open - OPEN_WORK_QUEUE_ITEMS_V2
* Closed - CLOSED_WORK_QUEUE_ITEMS_V2

If you ever need to confirm, simply look at the url to grab the layout template id. Look up the template with a GET request to `/api/v1/wms/layout_templates/<layout_template_id>`. Under widgets, you can see the widgetDefinitionId of each card on the page. 

***

# Work item resolutions page cards with overrides

## Overriding the work item resolutions page

Similarly, the work item resolution page can be customized with subscription overrides by adding tenant-level subscriptions to any card that needs customizing. There are a few use cases that are common which will be described below:


### Use case: Hiding a card from the resolutions page

To hide a card on this page, a subscription config that sets the widget's "enabled" property to false is needed. For example, if the research assistant card needs to be hidden, the following subscription will suffice:

```

{
  "id": "RESEARCH_ASSISTANT_subscription",
  "tenantId": "<TENANT_ID>",
  "widgetDefinitionId": "RESEARCH_ASSISTANT",
  "offeringId": "SCO",
  "state": "ACTIVE",
  "subscriptionConfig": [
    {
      "name": "inventoryApproachingOutOfStockCopy1.enabled",
      "value": "false"
    }
  ]
}

```

Because this is the only card within that accordion section, disabling the research assistant will hide the entire accordion section.

### Use case: Changing the layout template shown under "Additional Details"

The layout template rendered under the "Additional Details" section of the Work Item Resolution page is by default the detail page of the associated business object of that work queue. For example, a work queue of type Inventory would render the Inventory detail page there. To change this to a different page, the following steps can be done:

1. Get layout template id of page to be shown there
2. Override the WORK_ITEM_ADDITIONAL_DETAILS_IFRAME widget property for your tenant id with the iframe path being the layout template id and the iframe query params being whatever params the layout template may need. 


# Example

For a tenant id, the additional details iframe will load the SEVERE_WEATHER_DETAILS_LAYOUT_TEMPLATE instead of the default one for the business object. 

```

POST {{API_URL}}/api/v1/wms/subscriptions/subscribe

{
    "tenantId": "<TENANT_ID>",
    "widgetDefinitionId": "WORK_ITEM_ADDITIONAL_DETAILS_IFRAME",
    "state": "ACTIVE",
    "subscriptionConfig": [
        {
            "name": "emergencyMaterialPlanning.iframe.path",
            "value": "/template/SEVERE_WEATHER_DETAILS_LAYOUT_TEMPLATE"
        },
        {
            "name": "emergencyMaterialPlanning.iframe.queryParams",
            "value": "weatherId={{ businessObjectId }}&disabledLayoutFeatures=ivAssistantEnabled,timestampEnabled"
        }
    ]
}

```

### Use case: Changing the labels on the work item header card

To change a label on the work item header widget, a few subscription overrides need to be added and the path for what attributes should be shown should be understood. For example, if the product Id label should be changed to "Test" (so that it shows Test then the product id in the header at the top of the page), then we need to change the `WORK_ITEM_DETAILS_BUSINESS_OBJECT_PROCESSOR` 's transformation like so, making sure to include any other attributes with certain labels that we want to include and the defaultFieldsForSelect in `WORK_ITEM_HEADER`.

**WORK_ITEM_HEADER override**

```
        {
            "name": "inventoryApproachingOutOfStockCopy1.defaultFieldsForSelect",
            "value": "[\"test\", \"productName\", \"status\", \"userAssigned\", \"locationID\", \"locationName\", \"quantity\", \"quantityUnits\"]"
        }

```


**WORK_ITEM_DETAILS_BUSINESS_OBJECT_PROCESSOR override**

Note that we do not need to explicitly include "quantity" and "quantityUnits" for the value to appear correctly because those paths are identical to the label (Inventory.quantity, Inventory.quantityUnits). For values like "locationID", there is no Inventory.locationID so we must include it in this transformation for the mapping to work:

```
              {
            "name": "inventoryApproachingOutOfStockCopy1.transformation",
            "value": "{\"errors\":\"{{#? this.errors}}\", \"pageInfo\":\"{{this.data.businessObjectItem.pageInfo}}\", \"totalCount\":\"{{this.data.businessObjectItem.totalCount}}\", \"results\":{\"{{#each this.data.businessObjectItem.edges}}\": { \"{{ #merge }}\": [ \"{{this.object}}\", {\"test\": \"{{this.object.product.partNumber}}\", \"locationID\": \"{{this.object.location.locationIdentifier}}\", \"locationName\": \"{{this.object.location.locationName}}\",\"productName\": \"{{this.object.product.name}}\"}]}}}"
        }

```

![](https://github.com/IBM/intelligence-suite-user-interface/blob/main/images/overriding_work_queues_standard1.png)


# Related Topics

* [Recommended: Loading data by using CSV files](https://github.com/IBM/intelligence-suite/wiki/Loading-data-by-using-CSV-files) It is recommended that you use a flat file simple canonical CSV format for your data loads, so that your data is easy to build, consume, and initially load. CSV files are the recommended method because they can be used to efficiently set up demo data, daily data integration, and automated data loads for production data.

* [Exploring the data model](https://github.com/IBM/intelligence-suite/wiki/Exploring-the-data-model) The data model demonstrates the relationships between the data objects used by the Intelligence Suite. The data that you load is used to populate the Control Tower dashboards and details pages.

* [Data Import 101 Tutorial](https://github.com/IBM/intelligence-suite/wiki/Tutorial-Data-Import-101)

    Learn to import bulk data by creating import rules and by uploading object files to IBM Cloud Object Storage.

* [Data Import 102 Tutorial](https://github.com/IBM/intelligence-suite-data-platform/wiki/Tutorial-Data-Import-102)

    Learn to import bulk CSV data by creating import rules with transform and by uploading CSV object files to IBM Cloud Object Storage.