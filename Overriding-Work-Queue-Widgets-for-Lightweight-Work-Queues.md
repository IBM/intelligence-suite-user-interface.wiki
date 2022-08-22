# Overview

1. [Use case](#use-case---#lightweight-work-queue)
1. [Work items tabs page widgets with overrides](#my-cards---create-new-card)
1. [Work item resolutions page widgets with overrides](#work-queue-resolutions-page-widgets-with-subscription-overrides)
1. [About Columns section](https://github.com/IBM/intelligence-suite-user-interface/wiki/Card-builder#about-columns-section)
1. [Samples - create card from sample](https://github.com/IBM/intelligence-suite-user-interface/wiki/Card-builder#samples---create-card-from-sample)

# Use case: Lightweight work queue

In this case, a "lightweight" work queue refers to a work queue that is *not* based on a business object (i.e. "Inventory", "Shipment", etc.). A lightweight work queue will always have work items associated to every row of the table on the tabs page. The information needed for the work item lives within the additionalInfo field. For this type of work queue, if we have a change that we want to make to a specific work queue then we can use subscription overrides so all users of a tenant will see those changes to that specific work queue. Because all work queues use the same layout templates and widget definitions, we need to prepend the logicalName of the work queue to all our subscription override properties. For more information on subscription overrides in general, please refer to [Override method](https://github.com/IBM/intelligence-suite-user-interface/wiki/Customizing-widgets#override-method).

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
        "endCursor": "MTc5MjczNjg="
      },
      "edges": [
        {
          "cursor": "MTc5MjczNjg=",
          "object": {
            "id": "<id>",
            "logicalName": "dataQualityProductMasterMissing",
            "name": "Data Quality : Product Master Data missing",
            "priority": 40,
            "description": "Data compliance for events with Product master data missing.",
            "simpleFilter": null,
            "advancedFilter": null,
            "hint": "{\"viewId\":\"graph\"}",
            "primaryBusinessObjectTypes": [
              "InventoryLot"
            ],
            "defaultFieldsForSelect": [
              "WorkItem.additionalInfo[name=Product ID].value",
              "WorkItem.additionalInfo[name=Event Count].value",
              "WorkItem.additionalInfo[name=Rule].value",
              "WorkItem.userAssigned",
              "WorkItem.status"
            ],
            "defaultCursorParams": "{\"sort\":[{\"fieldPath\":\"additionalInfo[name=Product].value\",\"order\":\"ASC\"}],\"first\":20}"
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
  "name": "shelfLifeRisk.columns[0].cell.label",
  "value": "{{ additionalInfo[name='Product'].value }}"
},
```


which means that the shelfLifeRisk work queue has an override for the property `columns[0].cell.label` on this widget definition. 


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
            "name": "missingProductDefinition.columns[1].cell.label",
            "value": "{{ Product.globalIdentifiers[0].value }}"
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

**Important note**:  for any attribute that I am going to enable sorting on (in this case, Product ID and Event Count), I need the name to be in this format \"additionalInfo[name='Product ID'].value\". This is because, Infohub will not know what "Product ID" is but can sort on that piece of additionalInfo (if the work queue is enabled for it).  As always, please make sure an attribute is actually sortable in infohub by running the query with that attribute as sortBy first. If you get an error or if the items are not sorted accordingly afterward, then you should consult with infohub first and not enable sorting on that column. 


**STEP 3: COLUMNS**

Because this work queue is not based on a business object, we need to specify the column values in the subscriptionConfig. We will base it off of the defaultFieldsForSelect so in this example we have 5 columns - Product ID, Event Count, Rule, User Assigned and Status. You may see the column headers initially based off of these fields.


For the first column, let's make it show Product ID and link to the resolutions page. If you want to, you can create an entirely new layout template and link it here but in this example, we will use the generalized work item details layout template. Note that I do not necessarily have to change the header label as the first column is already "Product id" in this case but I want to capitalize "ID" so I've changed it. 

<details>
<summary> First column </summary>

```
{
  "name": "dataQualityProductMasterMissing.columns[0].header.label",
  "value": "Product ID"
},
{
  "name": "dataQualityProductMasterMissing.columns[0].cell.label",
  "value": "{{ additionalInfo[name='Product ID'].value }}"
},
{
  "name": "dataQualityProductMasterMissing.columns[0].sortable",
  "value": "true"
},
{
  "name": "dataQualityProductMasterMissing.columns[0].cell.customTemplate",
  "value": "linkTpl"
},
{
  "name": "dataQualityProductMasterMissing.columns[0].cell.href.type",
  "value": "LAYOUT_TEMPLATE"
},
{
  "name": "dataQualityProductMasterMissing.columns[0].cell.href.id",
  "value": "WORK_ITEM_DETAILS_LAYOUT_TEMPLATE"
},
{
  "name": "dataQualityProductMasterMissing.columns[0].cell.href.params",
  "value": "workQueueId={{ workQueueId }},workItemId={{ workItemId }}"
},

```

</details>

For the second column, we will show Event Count and make it sortable. Because we are enabling sorting, we need the cell label (the value) to be the path from additionalInfo. 

<details>
<summary> Second column </summary>

```
{
  "name": "dataQualityProductMasterMissing.columns[1].cell.label",
  "value": "{{ additionalInfo[name='Event Count'].value }}"
},
{
  "name": "dataQualityProductMasterMissing.columns[1].sortable",
  "value": "true"
},

```

</details>

For the third column, we are showing Rule which is not sortable. Because we set the attribute name to "rule" in the transformation, we will just refer to that in the cell label.

<details>

<summary> third column </summary>

```
{
  "name": "dataQualityProductMasterMissing.columns[2].cell.label",
  "value": "{{ rule }}"
},

```

</details>

The last two columns are Workitem attributes - Assignee and Status

<details>

<summary> Assignee and status </summary>

```

{
  "name": "dataQualityProductMasterMissing.columns[3].cell.label",
  "value": "{{ userAssigned }}"
},
{
  "name": "dataQualityProductMasterMissing.columns[4].cell.label",
  "value": "{{ status }}"
},

```

</details>

Note: If I wanted to hide a column entirely, I could set the hidden property to true like so:

```

{
  "name": "dataQualityProductMasterMissing.columns[4].hidden",
  "value": "true"
}

```

Then it will no longer show up as a column.

These changes will need to be made for each tab's widget definition's subscriptions - Open and Closed. In the future, we will move to only two tabs. The id of the widget definitions for each tab are as follows currently:

* Open - OPEN_WORK_QUEUE_ITEMS_V2
* Closed - CLOSED_WORK_QUEUE_ITEMS_V2

If you ever need to confirm, simply look at the url to grab the layout template id. Look up the template with a GET request to `/api/v1/wms/layout_templates/<layout_template_id>`. Under widgets, you can see the widgetDefinitionId of each widget on the page. 


***

# Work item resolutions page widgets with overrides

## Overriding the work item resolutions page

Now that we have overwritten the closed tab and it links to the resolutions page, we can navigate there and see that there are some issues with this work queue since it is missing business object information. We can fix these with more subscription overrides. 

**RESOLUTIONS PROCESSOR WIDGET (WORK_ITEM_RESOLUTIONS_PROCESSOR)**

We should always start on resolution page by overriding some attributes of the PROCESSOR widget. This widget makes the call to WorkItem and gets the attributes we need to show. The query is the same as shelf life risk's because we're getting a work item. We also set the same header type and title as shelf life risk. Note that for the transformation, we are setting attributes in camel case (like "productId") because we will not be sorting on these attributes on this page. Also, the header widget that we will fix next expects all attributes in this case. 


<details>

<summary> subscription changes: </summmary>

```
{
                "name": "dataQualityProductMasterMissing.transformation",
                "value": "{ \"errors\": \"{{ #? this.errors }}\", \"pageInfo\": \"{{ this.data.workItem.pageInfo }}\", \"totalCount\": \"{{ this.data.workItem.totalCount }}\",  \"results\": { \"{{ #each this.data.workItem.edges }}\": { \"id\": \"{{this.object.id}}\", \"actionDefinition\": \"{{this.object.actionDefinition }}\", \"workItemId\": \"{{this.object.id}}\", \"additionalInfo\": \"{{this.object.additionalInfo}}\", \"userAssigned\": \"{{this.object.userAssigned}}\", \"status\": \"{{this.object.status}}\", \"productId\": \"{{this.object.additionalInfo?.find(element => element.name === 'Product ID')?.value || '' }}\", \"rule\": \"{{this.object.additionalInfo?.find(element => element.name === 'Rule')?.value || '' }}\", \"eventCount\": \"{{this.object.additionalInfo?.find(element => element.name === 'Event Count')?.value || '' }}\"  } } }"
},

```

</details>

note: Overriding header.type and header.title for resolutions processor widget is no longer needed so it's been removed from this wiki.


**HEADER WIDGET (WORK_ITEM_HEADER)**

Now that that's done we can fix the header widget. We can see the labels but not the values. The header widget's widget definition id is WORK_ITEM_HEADER. For the generalized work item header, we are getting defaultFieldsForSelect dynamically based on the business object type. Because of this, we need to specify it in the subscription override.


The only thing we need to change here is to specify our defaultFieldsForSelect, making sure they match up with the transformation. As mentioned in the previous step, the attributes we are displaying (like Event Count) need to be in camelcase for the header widget (eventCount)

```

{
            "name": "dataQualityProductMasterMissing.defaultFieldsForSelect",
            "value": "[\"WorkItem.productId\", \"WorkItem.eventCount\", \"WorkItem.rule\", \"WorkItem.userAssigned\", \"WorkItem.status\"]"
 },

```


**NOTES WIDGET (WORK_ITEM_DETAILS_NOTES)** 

For the notes widget, the subheader is usually derived from the business object type, so we need the same override that we have for shelf life risk. However, we will make a small adjustment to match our transformation (productId instead of just product). The rest can be the same as shelfLifeRisk.

<details>

<summary> subscription changes: </summary>

```

{
  "name": "dataQualityProductMasterMissing.subheader.label",
  "value": "Product {{ workItemResolution.workItem.productId }}"
},
{
  "name": "dataQualityProductMasterMissing.workItemId",
  "value": "{{ workItemId }}"
}

```

</details>


**ADDITIONAL DETAILS IFRAME WIDGET (WORK_ITEM_ADDITIONAL_DETAILS_IFRAME)**

For the additional details widget, we need to make similar changes to the iframe path and queryparams since the generalized widget creates the path and params based off of businessObject. We change the iframe path to whatever layout template we want to show. The query params may also change depending on what that layout template expects. In this example, we set the query params to each of the attributes from additional info. 



<details>

<summary> additional details iframe subscription changes: </summary>

```

{
  "name": "dataQualityProductMasterMissing.iframe.path",
  "value": "/template/BTS_LAYOUT_TEMPLATE"
},
{
  "name": "dataQualityProductMasterMissing.iframe.queryParams",
  "value": "productId={{workItemResolution.workItem.additionalInfo[1].value}}&eventCount={{workItemResolution.workItem.additionalInfo[2].value}}&eventListHash={{workItemResolution.workItem.additionalInfo[3].value}}&rule={{workItemResolution.workItem.additionalInfo[5].value}}&latestEventDate={{workItemResolution.workItem.additionalInfo[6].value}}&earliestEventDate={{workItemResolution.workItem.additionalInfo[7].value}}&disabledLayoutFeatures=ivAssistantEnabled,timestampEnabled"
}

```

</details>

**RESOLUTIONS WIDGET (WORK_ITEM_RESOLUTION)** 

The resolution widget grabs header information from the businessObject and includes the businessObject in its iframe queryParams. For BTS work queues, we will remove businessObject from the query params and fix the header titile to show the attribute we want (in this case, we'll show productId). 


<details>

<summary> resolution subscription changes: </summary>

```

{
  "name": "dataQualityProductMasterMissing.header.type",
  "value": "text_header"
},
{
  "name": "dataQualityProductMasterMissing.header.title",
  "value": "Resolutions for {{ workItemResolution.workItem.productId }}"
},
{
  "name": "dataQualityProductMasterMissing.iframe.queryParams",
  "value": "actionId={{ workItemDetails.item.id }}&actionDefinitionId={{ workItemDetails.item.id }}&sourceId={{ workQueueId }}&workQueueId={{ workQueueId }}&tenantId={{ tenantId }}&sourceType=WorkQueueDefinition&priority={{ workItemResolution.workItem.priority }}&status={{ workItemResolution.workItem.status }}&workItemId={{ workItemResolution.workItem.id }}&userAssigned={{ userAssigned }}&additionalInfo={{ workItemResolution.workItem.additionalInfo }}"
}

```

</details>


**DISABLING ANY UNNECESSARY WIDGETS** 

research widget, activity log, business object processor
(WORK_ITEM_RESEARCH, WORK_ITEM_ACTIVITY_LOG, WORK_ITEM_DETAILS_BUSINESS_OBJECT_PROCESSOR)


For all widgets that we do not want to show on this page, we need to make the same change we made for shelfLifeRisk and set enabled to false. 

```

{
  "name": "dataQualityProductMasterMissing.enabled",
  "value": "false"
}

```


***


# API calls quick reference

* GET all subscriptions (can grab all-tenants versions from here): `GET {{API_URL}}/api/v1/wms/subscriptions`
* GET tenant subscriptions: `GET {{API_URL}}/api/v1/wms/subscriptions?tenantId=<tenant_id>`
* GET layout template by id: `GET {{API_URL}}/api/v1/wms/layout_templates/<layout_template_id>`
* CREATE tenant level subscription for widget: `POST {{API_URL}}/api/v1/wms/subscriptions/subscribe` with body:

```

{
  "widgetDefinitionId": "<definition_id_of_widget_that_needs_overrides>",
  "state": "ACTIVE",
  "tenantId":"<tenant_id>",
  "subscriptionConfig": [
      ...all-tenants overrides
      ...my overrides
        ]
}

```

* UPDATE tenant level subscription of widget: `PUT {{API_URL}}/api/v1/wms/subscriptions/<subscription_id>` (same body as create above -> NOTE: always save the tenant level subscription somewhere in case it needs to be restored to a previous version)
* DELETE tenant level subscription of widget: `DELETE {{API_URL}}/api/v1/wms/subscriptions/<subscription_id>` (NOTE: always save the tenant level subscription somewhere in case it needs to be restored)

***


# Related Topics

* [Recommended: Loading data by using CSV files](https://github.com/IBM/intelligence-suite/wiki/Loading-data-by-using-CSV-files) It is recommended that you use a flat file simple canonical CSV format for your data loads, so that your data is easy to build, consume, and initially load. CSV files are the recommended method because they can be used to efficiently set up demo data, daily data integration, and automated data loads for production data.

* [Exploring the data model](https://github.com/IBM/intelligence-suite/wiki/Exploring-the-data-model) The data model demonstrates the relationships between the data objects used by the Intelligence Suite. The data that you load is used to populate the Control Tower dashboards and details pages.

* [Data Import 101 Tutorial](https://github.com/IBM/intelligence-suite/wiki/Tutorial-Data-Import-101)

    Learn to import bulk data by creating import rules and by uploading object files to IBM Cloud Object Storage.

* [Data Import 102 Tutorial](https://github.com/IBM/intelligence-suite-data-platform/wiki/Tutorial-Data-Import-102)

    Learn to import bulk CSV data by creating import rules with transform and by uploading CSV object files to IBM Cloud Object Storage.