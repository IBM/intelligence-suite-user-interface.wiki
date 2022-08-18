Each tab of Data Explorer is now a user layout, which allows for user level extensibility. An admin user can still update widgets on a per-tenant level as they would on any other page. Data explorer widgets are extensible on a per-tenant basis at the layout template/ widget definition level. Just like any other page, the widgets that the user sees are from the all-tenants id _unless_ there is a widget of the same widgetDefinitionId with the tenantId specific to that user. This wiki will explain how to extend on both levels. 

# Overview
1. [Understanding Data explorer setup](#part-1-understanding-data-explorer-setup)
1. [Making tenant level changes to widgets](#part-2-making-tenant-level-changes-to-widgets)
1. [Make user level changes to widgets via layout overrides](#part-3-make-user-level-changes-to-widgets-via-layout-overrides)
1. [Make tenant level changes to tabs](#part-4-make-tenant-level-changes-to-tabs)
1. [Make user level changes to a tab](#part-5-make-user-level-changes-to-a-tab)
1. [How to add another tab](#part-6-how-to-add-another-tab)

# Part 1: Understanding Data explorer setup

Data explorer has 8 layout templates (which become 8 user layouts on initial load) of type "Explorer" - 1 for each tab that represents the 8 different object types.

| Business Object | Layout template id | widgets on layout template | referenced filter id
| ------------- | ------------- |  ------------- | ------------- |
| OrderLine | EXPLORER_ORDER_LINE_LAYOUT_TEMPLATE |  EXPLORER_ORDER_LINE_TABLE | ORDER_LINE_FILTER
| DemandPlan | EXPLORER_DEMAND_PLAN_LAYOUT_TEMPLATE  |  EXPLORER_DEMAND_PLAN_TABLE | DEMAND_PLAN_FILTER
| Order | EXPLORER_ORDER_LAYOUT_TEMPLATE |  EXPLORER_ORDER_TABLE | ORDER_FILTER
| Shipment | EXPLORER_SHIPMENT_LAYOUT_TEMPLATE |  EXPLORER_SHIPMENT_TABLE  | SHIPMENT_FILTER
| Inventory | EXPLORER_INVENTORY_LAYOUT_TEMPLATE |  EXPLORER_INVENTORY_TABLE | INVENTORY_FILTER
| SupplyPlan | EXPLORER_SUPPLY_PLAN_LAYOUT_TEMPLATE |   EXPLORER_SUPPLY_PLAN_TABLE | SUPPLY_PLAN_FILTER
| Product | EXPLORER_PRODUCT_LAYOUT_TEMPLATE |  EXPLORER_PRODUCT_TABLE | PRODUCT_FILTER
| Organization | EXPLORER_ORGANIZATION_LAYOUT_TEMPLATE |  EXPLORER_ORGANIZATION_TABLE | ORGANIZATION_FILTER


# Part 2: Making tenant level changes to widgets

If I am an admin user and want to make tenant level changes to the table widgets or filter widgets listed above, I could do this in two different ways. 

## Approach 1: Make tenant-level changes via widget subscription overrides

**When to use:**
- when you want to make a change to a widget without branching off completely from the current widget definition

**What can be changed:**
- any visual widget property can be overwritten (column name, column value, etc.)
- transformation can be overwritten
- query can be overwritten

**What cannot be changed:**
- adding another query (queries[1].fields)
- using customTemplate on a column (i.e. columns[0].cell.customTemplate) 

**How to use:**
- see [this wiki page](https://github.ibm.com/SC-Shared-Services/planning-UIHub/wiki/How-to-use-subscription-overrides-to-make-tenant-level-customizations#make-customizations-to-any-widget-on-a-tenant-level) 

## Approach 2: Make tenant level changes via widget definition with tenant id

**When to use:**
- when you want to make extensive changes to a widget and want to branch off completely

**What can be changed:**
- all properties can be changed

**How to use:**
- simply create a new widget definition with the same widget definition id and your tenant id as the tenantid. This will cause this widget definition to come back instead of all-tenants


# Part 3: Make user level changes to widgets via layout overrides

Because each tab is now a user layout, we can have user level changes to widgets via layout overrides. 

**When to use:**
- when you want to make extensive changes to a widget on a user level

**What can be changed:**
- any visual widget property can be overwritten (column name, column value, etc.)
- transformation can be overwritten
- query can be overwritten

**What cannot be changed:**
- adding another query (queries[1].fields)
- using customTemplate on a column (i.e. columns[0].cell.customTemplate) 
- adding an additional column (appending an entirely new column)

**How to use:**
- to get the layout id for the tab, look at the network traffic. If you are on the OrderLine tab, you will see a GET call to `api/v1/wms/layouts/default/for_template?templateId=EXPLORER_ORDER_LINE_LAYOUT_TEMPLATE&createIfNotExists=true`. The response in that request will have an id - that id is the layout id for that tab's layout template. 
- then, make a PUT request to /api/v1/wms/layouts/<layout_id> with the changes you want included under `widgets`

**Example code - changing the second column name:**
<details>

```
  {
  "templateId": "EXPLORER_DEMAND_PLAN_LAYOUT_TEMPLATE",
  "offeringId": "SCO",
  "state": "ACTIVE",
  "sequence": 0,
  "tenantId": "a5de4a1b-d963-4158-9776-2c56786a7e2a",
  "type": "Explorer",
  "createdDate": "2020-11-12T05:33:18.986Z",
  "creator": "samsmith@ibm.com",
  "lastModifiedDate": "2020-11-12T05:33:18.986Z",
  "lastModifiedBy": "samsmith@ibm.com",
  "widgets": [
        {
            "offeringId": "SCO",
            "tenantId": "<my tenantId>",
            "id": "<widget id from layout>",
            "layoutId": "EXPLORER_DEMAND_PLAN_LAYOUT_TEMPLATE",
            "sequence": 0.0,
            "widgetDefinitionId": "EXPLORER_DEMAND_PLAN_TABLE",
            "name": "Late inbound shipments (estimated)",
            "creator": "samsmith@ibm.com",
            "createdDate": "2021-12-13T16:35:47.851Z",
            "parentWidgetId": "",
            "widgetProperties": {
                 "columns[2].header.label": "LAYOUT OVERRIDE 2"
            },
            "displayProperties": {
                "chartType": "data_table",
                "fullBodyWidget": "true",
                "enabled": "true",
                "section": "layout_body"
            }
        }
  ],
  "defaultLanguage": "en",
  "descriptions": {
    "en": {
      "name": "explorer demand plan",
      "language": "en",
      "description": " explorer demand plan"
    }
  },
  "properties": [
    { "name": "breadcrumbEnabled", "values": ["true"] },
    { "name": "timestampEnabled", "values": ["true"] },
    {
      "name": "ivAssistantEnabled",
      "values": ["false"],
      "metaInformation": "layoutOption"
    }
  ]
}
```

</details>

**Example code - adding another attribute to the query and overwriting the last column to show that value (`updateReceived` in this case):**
<details>

```
{
    "id": "<LAYOUT_ID>",
    "offeringId": "SCO",
    "state": "ACTIVE",
    "sequence": 1.0,
    "tenantId": "<tenant_id>",
    "type": "Explorer",
    "createdDate": "2022-02-21T18:11:20.386Z",
    "creator": "samsmith@ibm.com",
    "lastModifiedDate": "2022-02-21T18:11:20.386Z",
    "lastModifiedBy": "samsmith@ibm.com",
    "widgets": [
        {
            "offeringId": "SCO",
            "tenantId": "<tenant_id>",
            "id": "<widget_id>",
            "layoutId": "<layout_id>",
            "sequence": 0.0,
            "widgetDefinitionId": "EXPLORER_ORDER_LINE_TABLE",
            "name": "Order line explorer",
            "creator": "samsmith@ibm.com",
            "createdDate": "2022-02-21T18:11:20.403Z",
            "parentWidgetId": null,
            "widgetProperties": {
                "queries[0].fields": "query OrderLineSearchResults( $tenantId: String $searchFieldsForString: SearchFieldsForStringInput, $cursorId: String, $pageLength: Int = 20, $sortBy: String = \"orderLineIdentifier\", $sortOrder: SortOrder = DESC, $customerNameFilter: BooleanExp = { CONSTANT_VALUE: true }, $customerIDFilter: BooleanExp = { CONSTANT_VALUE: true }, $supplierNameFilter: BooleanExp = { CONSTANT_VALUE: true }, $supplierIDFilter: BooleanExp = { CONSTANT_VALUE: true }, $shipFromLocationNameFilter: BooleanExp = { CONSTANT_VALUE: true }, $shipFromLocationIDFilter: BooleanExp = { CONSTANT_VALUE: true }, $shipToLocationNameFilter: BooleanExp = { CONSTANT_VALUE: true }, $shipToLocationIDFilter: BooleanExp = { CONSTANT_VALUE: true }, $orderTypeFilter: BooleanExp = { CONSTANT_VALUE: true }, $orderStatusFilter: BooleanExp = { CONSTANT_VALUE: true }, $productCategoryFilter: BooleanExp = { CONSTANT_VALUE: true } ) { orderLineSearchResults:businessObjects( hint: { viewId: \"graph\" } simpleFilter: { type: OrderLine, tenantId: $tenantId, searchFieldsForString: $searchFieldsForString }, advancedFilter: { AND: [ $customerNameFilter $customerIDFilter $supplierNameFilter $supplierIDFilter $shipFromLocationNameFilter $shipFromLocationIDFilter $shipToLocationNameFilter $shipToLocationIDFilter $orderTypeFilter $orderStatusFilter $productCategoryFilter ] }, cursorParams: { first: $pageLength, after: $cursorId, sort: { fieldPath: $sortBy, order: $sortOrder } } ) { totalCount pageInfo { hasNextPage endCursor } edges { cursor object { id ... on OrderLine { updateReceived orderLineNumber order { orderIdentifier orderType buyer { name organizationIdentifier } vendor { name organizationIdentifier } shipToLocation { locationName locationIdentifier } shipFromInstructionLocation { locationName locationIdentifier } }  deliveryStatusByDate shipmentStatusByDate orderLineIdentifier status createdDate requestedShipDate plannedShipDate quantity quantityUnits product { name partNumber category { name } } } } } } }",
                "columns[17].header.label": "Update received",
                "columns[17].cell.label": "{{ updateReceived }}",
                "transformation": "{ \"errors\": \"{{#? this.errors}}\", \"pageInfo\": \"{{this.data.orderLineSearchResults.pageInfo}}\", \"totalCount\": \"{{this.data.orderLineSearchResults.totalCount}}\", \"results\": { \"{{#each this.data.orderLineSearchResults.edges}}\": { \"cursor\": \"{{this.cursor}}\", \"id\": \"{{this.object.id}}\", \"status\": \"{{this.object.status}}\", \"shipmentStatusByDate\": \"{{this.object.shipmentStatusByDate}}\", \"deliveryStatusByDate\": \"{{this.object.deliveryStatusByDate}}\", \"orderLineNumber\": \"{{this.object.orderLineNumber}}\", \"orderLineIdentifier\": \"{{this.object.orderLineIdentifier}}\", \"product\": \"{{this.object.product}}\", \"order\": \"{{this.object.order}}\", \"status\": \"{{this.object.status}}\", \"createdDate\": \"{{this.object.createdDate}}\", \"requestedShipDate\": \"{{this.object.requestedShipDate}}\", \"plannedShipDate\": \"{{this.object.plannedShipDate}}\", \"quantity\": \"{{this.object.quantity}}\", \"quantityUnits\": \"{{this.object.quantityUnits}}\", \"updateReceived\": \"{{this.object.updateReceived}}\" } } }"
            },
            "displayProperties": {
                "colSpan": "4",
                "rowSpan": "22",
                "xPos": "0",
                "yPos": "0",
                "chartType": "data_table",
                "section": "layout_body",
                "enabled": "true",
                "fullBodyWidget": "true"
            }
        }
    ],
    "defaultLanguage": "en",
    "description": {
        "name": "Order lines",
        "language": "en",
        "description": "Search results for order lines"
    },
    "descriptions": null,
    "properties": [
        {
            "name": "breadcrumbEnabled",
            "metaInformation": "layoutOption",
            "values": [
                "true"
            ]
        },
        {
            "name": "breadcrumbList",
            "metaInformation": "layoutOption",
            "values": [
                "{\"label\": \"COMMON.DATA_EXPLORER\", \"routeName\": \"/static/explorer\"}"
            ]
        },
        {
            "name": "ivAssistantEnabled",
            "metaInformation": "layoutOption",
            "values": [
                "true"
            ]
        }
    ],
    "version": 1,
    "templateId": "EXPLORER_ORDER_LINE_LAYOUT_TEMPLATE",
    "default": false
}
```


</details>

# Part 4: Make tenant level changes to tabs

Note: this will blow away any user level changes the user has made. 

**When to use:**
- when you want to make template level changes to a tab on a tenant level (all users on the same tenantId will see it)

**What can be changed:**
- what widgets show up on the tab
- sizing of widgets on the tab
- any other page-level changes

**How to use:**
- Each tab is, at its base, a layout template. So, if an admin user wants to make a change to the layout template, they can simply create a copy of the layout template with their own tenantId. Then, their layout template will come back instead of the one for all-tenants. 


# Part 5: Make user level changes to a tab

**When to use:**
- when you want to make template level changes to a tab on a user level (only for the logged in user)

**What can be changed:**
- what widgets show up on the tab
- sizing of widgets on the tab
- any other page-level changes

**How to use:**
- Each tab is, at its base, a layout template which then becomes a user layout when the user logs in. This user layout can be updated via api only at this time. 
- make a PUT request to /api/v1/wms/layouts/<layout_id> 
- to get the layout id for the tab, look at the network traffic. If you are on the OrderLine tab, you will see a GET call to `api/v1/wms/layouts/default/for_template?templateId=EXPLORER_ORDER_LINE_LAYOUT_TEMPLATE&createIfNotExists=true`. The response in that request will have an id - that id is the layout id for that tab's layout template. 

# Part 6: How to add another tab 

NOT FULLY IMPLEMENTABLE WITHOUT INFOHUB SUPPORT

**Note: this will not add the tab to the search as the search is based on the business object. Updates on infohub side will be needed to support other business objects.**

When to use:

- when you want to add another tab to the data explorer

What can be changed:

- what widgets show up on the tab
- sizing of widgets on the tab
- any other page-level changes

How to use:

- you can create a layout template with type "Explorer". This layout template will then be returned along with the other tabs. You can add whatever you want to this layout template.

Example code (adding Another type tab):

<details>

```

{
  "id": "EXPLORER_ANOTHER_TYPE_LAYOUT_TEMPLATE",
  "offeringId": "SCO",
  "state": "ACTIVE",
  "sequence": 5,
  "tenantId": "<tenant_id>",
  "type": "Explorer",
  "identifier": "EXPLORER_ANOTHER_TYPE_LAYOUT_TEMPLATE",
  "createdDate": "2020-11-09T15:04:40.270Z",
  "creator": "uihub_preload@ibm.com",
  "lastModifiedDate": "2020-11-09T15:04:40.270Z",
  "lastModifiedBy": "uihub_preload@ibm.com",
  "widgets": [
    {
      "id": "EXPLORER_ANOTHER_TYPE_TABLE",
      "layoutId": "EXPLORER_ANOTHER_TYPE_LAYOUT_TEMPLATE",
      "sequence": 0,
      "widgetDefinitionId": "EXPLORER_ANOTHER_TYPE_TABLE",
      "name": "Another type explorer",
      "creator": "uihub_preload@ibm.com",
      "createdDate": "2020-08-26T19:58:22.154Z",
      "parentWidgetId": null,
      "widgetProperties": {},
      "displayProperties": {
        "colSpan": "4",
        "rowSpan": "22",
        "xPos": "0",
        "yPos": "0",
        "chartType": "data_table",
        "section": "layout_body",
        "enabled": "true",
        "fullBodyWidget": "true"
      }
    }
  ],
  "defaultLanguage": "en",
  "descriptions": {
    "en": {
      "name": "Another type",
      "language": "en",
      "description": "Search results for another type"
    }
  },
  "properties": [
    {
      "name": "breadcrumbEnabled",
      "values": ["true"],
      "metaInformation": "layoutOption"
    },
    {
      "name": "breadcrumbList",
      "values": [
        "{\"label\": \"COMMON.DATA_EXPLORER\", \"routeName\": \"/static/explorer\"}"
      ],
      "metaInformation": "layoutOption"
    },
    {
      "name": "ivAssistantEnabled",
      "values": ["true"],
      "metaInformation": "layoutOption"
    }
  ],
  "version": 1
}

```

</details>

***


# Related Topics

* [Recommended: Loading data by using CSV files](https://github.com/IBM/intelligence-suite/wiki/Loading-data-by-using-CSV-files) It is recommended that you use a flat file simple canonical CSV format for your data loads, so that your data is easy to build, consume, and initially load. CSV files are the recommended method because they can be used to efficiently set up demo data, daily data integration, and automated data loads for production data.

* [Exploring the data model](https://github.com/IBM/intelligence-suite/wiki/Exploring-the-data-model) The data model demonstrates the relationships between the data objects used by the Intelligence Suite. The data that you load is used to populate the Control Tower dashboards and details pages.

* [Data Import 101 Tutorial](https://github.com/IBM/intelligence-suite/wiki/Tutorial-Data-Import-101)

    Learn to import bulk data by creating import rules and by uploading object files to IBM Cloud Object Storage.

* [Data Import 102 Tutorial](https://github.com/IBM/intelligence-suite-data-platform/wiki/Tutorial-Data-Import-102)

    Learn to import bulk CSV data by creating import rules with transform and by uploading CSV object files to IBM Cloud Object Storage.