# Overview
1. [Create a transformation within a widget definition](https://github.com/IBM/intelligence-suite-user-interface/wiki/UI-Tutorial:-How-to-use-transformations-within-a-widget-definition-to-customize-a-card#create-a-transformation-within-a-widget-definition)
1. [Create a data template](https://github.com/IBM/intelligence-suite-user-interface/wiki/UI-Tutorial:-How-to-use-transformations-within-a-widget-definition-to-customize-a-card#creating-a-data-template)
1. [Example 1: Calculating a value](https://github.com/IBM/intelligence-suite-user-interface/wiki/UI-Tutorial:-How-to-use-transformations-within-a-widget-definition-to-customize-a-card#example-1-calculating-a-value)
1. [Example 2: Summary metric card](https://github.com/IBM/intelligence-suite-user-interface/wiki/UI-Tutorial:-How-to-use-transformations-within-a-widget-definition-to-customize-a-card#example-2-summary-metric-card)
1. [Example 3: Grid details card](https://github.com/IBM/intelligence-suite-user-interface/wiki/UI-Tutorial:-How-to-use-transformations-within-a-widget-definition-to-customize-a-card#example-3-grid-details-card)
1. [Widget type specifications](https://github.com/IBM/intelligence-suite-user-interface/wiki/UI-Tutorial:-How-to-use-transformations-within-a-widget-definition-to-customize-a-card#widget-type-specifications)
1. [Special case: multiple queries with dependencies](https://github.com/IBM/intelligence-suite-user-interface/wiki/UI-Tutorial:-How-to-use-transformations-within-a-widget-definition-to-customize-a-card#special-case-multiple-queries-with-dependencies)


## Prerequisite steps


Before getting started, [setup a GraphQL](https://github.ibm.com/SC-Shared-Services/planning/wiki/Tutorial-GraphQL-Introspection#steps). Reference the steps mentioned through this link.


# Create a transformation within a widget definition


To change the output of the data from an Infohub query, the following steps are conducted:
Update the infohub query in the widget definition to use graphql aliasing. If a widget definition includes multiple queries, they are included in queries[0].fields unless a dependency exists between them. If a dependency exists between them, see [UI tutorial: Using transformations within a widget definition](https://github.com/IBM/intelligence-suite-user-interface/wiki/UI-Tutorial:-Using-transformations-within-a-widget-definition#Special-case-multiple-queries-with-dependencies). For more information about graphql aliasing, see [Gatsby tip on running multiple queries graphQL aliases](https://dev.to/malroun1/gatsby-tip-on-running-multiple-queries-graphql-aliases-3l55).

A data template must be created. This template tells uihub how to change the data. Test out your template [in the selectTransform playground](https://selecttransform.github.io/playground/), replacing data with the data that comes back from your infohub query and template with the template you're trying out. Use Chrome to access the link if this process does not work. Your data template must resemble the following form:

```
{
  "errors": ...,
  "totalCount": ...
   "pageInfo": ...
   "results: ...
}

```

A new attribute must be added to the widget definition. The widget definition needs a transformation attribute, reference the image for a visual explanation, where the template is created in Step 2.

```
        {
            "name": "transformation",
            "values": [
                "<TEMPLATE>"
            ],
            "metaInformation": "widgetOption"
        }
```

Depending on the query and transformation, update any data mapping. See "Example walkthrough" section for more details. 

When the widget definition's query[0].fields and transformation attribute are updated and processing, the UIhub logic checks for the transformation attribute. If it is there, it applies the transformation to the data that comes back from infohub before it displays the result.


# Creating a data template


You are using the [select transform npm library](https://selecttransform.github.io/site/transform.html) to customize the output from infohub queries. To make a transformation, you need to provide a data template. This template is applied to the data that comes back from infohub to create transformed data output. Here you can [test out your templates](https://selecttransform.github.io/playground/).


# Example 1: Calculating a value


Scenario example: The value for the "Days" column needs to be calculated by `{{now}}-expirationDate` to display Days between now and expirationDate for ICT_INVENTORY_EXPIRED widget.


Part A. Calculate the value for "Days"  in the ICT_Inventory_Expired widget.

Part B. Part B. Present a situation where you would do the following commands: 
* Define a query.
* Transformation.
* Columns visible.

**Part A: Calculate the value for "Days" in the ICT_Inventory_Expired widget**


Query currently used for this widget:

```
      {
        "name": "queries[0].fields",
        "values": [
          "query InventoryExpired($tenantId: String, $cursorId: String,$now: String, $productNameExpr: BooleanExp!, $categoryExpr: BooleanExp!, $locationCityExpr: BooleanExp!, $locationNameExpr: BooleanExp!, $locationGroupNameExpr: BooleanExp!,  $productSkuExpr: BooleanExp!) { businessObjects(simpleFilter: {tenantId: $tenantId, type: InventoryLot}, advancedFilter: {AND: [{LESS_EQUALS: [{SELECT: \"expirationDate\", type: STRING}, {type: STRING, VALUE: $now}]}, {EQUALS: [{SELECT: \"class\", type: STRING}, {type: STRING, VALUE: \"NEW\"}]}, {EQUALS: [{SELECT: \"segment\", type: STRING}, {type: STRING, VALUE: \"UNSEGMENTED\"}]}, {EQUALS: [{SELECT: \"inventoryParentType\", type: STRING}, {type: STRING, VALUE: \"ONHAND\"}]} $productNameExpr $categoryExpr $locationCityExpr $locationNameExpr $locationGroupNameExpr $productSkuExpr]}, cursorParams: {after: $cursorId, first: 10}, hint: {viewId: \"inventorylotflow\"}) { totalCount pageInfo { hasNextPage endCursor } edges { cursor object { ... on InventoryLot { id location { id locationName } product { id name } quantity quantityUnits expirationDate } } } } }"
        ],
```


Current data mapping (does not include the Days column yet).

<details>  
  <summary>Current data mapping. (Click to expand.)</summary>

```

      {
        "name": "columns[0].dataMapping",
        "values": [
          "location.locationName"
        ],
        "metaInformation": "tableColumn"
      },
      {
        "name": "columns[0].label",
        "values": [
          "Node"
        ],
        "metaInformation": "tableColumn"
      },
      {
        "name": "columns[1].dataMapping",
        "values": [
          "product.name"
        ],
        "metaInformation": "tableColumn"
      },
      {
        "name": "columns[1].label",
        "values": [
          "SKU"
        ],
        "metaInformation": "tableColumn"
      },
      {
        "name": "columns[2].dataMapping",
        "values": [
          "quantity"
        ],
        "metaInformation": "tableColumn"
      },
      {
        "name": "columns[2].label",
        "values": [
          "Qty"
        ],
        "metaInformation": "tableColumn"
      },
      {
        "name": "columns[3].dataMapping",
        "values": [
          "quantityUnits"
        ],
        "metaInformation": "tableColumn"
      },
      {
        "name": "columns[3].label",
        "values": [
          "Unit"
        ],
        "metaInformation": "tableColumn"
      },
      {
        "name": "columns[4].dataMapping",
        "values": [
          "expirationDate"
        ],
        "metaInformation": "tableColumn"
      },
      {
        "name": "columns[4].label",
        "values": [
          "Exp Date"
        ],
        "metaInformation": "tableColumn"
      }

```

</details>


**Step 1: Update the query field to use graphql aliasing.**


The new query looks like (note the expiringInventory: businessObjects):

```
        {
            "name": "queries[0].fields",
            "values": [
                "query ExpiringInventory($tenantId: String $cursorId: String $now: String $locationGroupFilter: BooleanExp! $categoryFilter: BooleanExp!) { **expiringInventory: **businessObjects( advancedFilter: { AND: [ { LESS_EQUALS: [ { SELECT: \"approachingExpirationDate\", type: STRING } { type: STRING, VALUE: $now } ] } { EQUALS: [{ SELECT: \"class\", type: STRING }, { type: STRING, VALUE: \"NEW\" }] } { EQUALS: [ { SELECT: \"segment\", type: STRING } { type: STRING, VALUE: \"UNSEGMENTED\" } ] } { EQUALS: [ { SELECT: \"inventoryParentType\", type: STRING } { type: STRING, VALUE: \"ONHAND\" } ] } { GREATER_THAN: [{ SELECT: \"quantity\", type: STRING }, { type: STRING, VALUE: \"0\" }] } $locationGroupFilter $categoryFilter ] } cursorParams: { after: $cursorId first: 10 sort: [ { fieldPath: \"expirationDate\", order: ASC } { fieldPath: \"product.partNumber\", order: ASC }, { fieldPath: \"location.locationIdentifier\", order: ASC } ] } hint: { viewId: \"inventorylotflow\" } simpleFilter: { tenantId: $tenantId, type: InventoryLot } ) { totalCount pageInfo { hasNextPage endCursor } edges { cursor object { id ... on InventoryLot { product { partNumber name productType } location { locationIdentifier locationName locationType } quantity quantityUnits expirationDate class } } } } }"
            ],
```


**Step 2: Create the template that is applied to the output data.** It is tested on selectTransform's [playground](https://selecttransform.github.io/playground/) first.


This sample data is an example of what comes back from the infohub query:

```
var data = {
  "data": {
    "expiringInventory": {
            "totalCount": 100,
      "edges": [
        {
         "cursor": "test",
          "object": {
        		"id": "testId",
        		"expirationDate": "2017-03-17 0:00",
                "quantity": 100,
                "quantityUnits": "EACH",
            "class": "test",
                        "location": { 
              "locationIdentifier": "Torono",
              "locationName": "Toronto"
            },
            "product": {
              "name": "Test Product",
              "partNumber": "Test Part Number"
            },
        	}
        },
         {
         "cursor": "test",
          "object": {
        		"id": "testId",
				"class": "NEW",
            "location": { 
              "locationIdentifier": "Torono",
              "locationName": "Toronto"
            },
            "product": {
              "name": "Test Product",
              "partNumber": "Test Part Number"
            },
        		"expirationDate": "2010-05-17 0:00",
                "quantity": 1,
                "quantityUnits": "EACH"
        	}
         }
        ],
      "pageInfo": {
       	"hasNextPage": true,
        "endCursor": "test"
      } 
    }
  }
};
```

This template gives the transformed data that is wanted. Note the Days value.

```
var template = {
                
      "errors": "{{#? this.errors}}",
      "totalCount": "{{ this.data.expiringInventory.totalCount}}",
      "pageInfo": "{{this.data.expiringInventory.pageInfo}}",
                                     
           "results": {
             "{{#each this.data.expiringInventory.edges}}": { 
              		"cursor": "{{this.cursor}}",
               "object": {
                 "class": "{{this.object.class}}",
                 "expirationDate": "{{this.object.expirationDate}}",
                 "id": "{{this.object.id}}",
"location": "{{this.object.location}}",
                 "product": "{{this.object.product}}",
"quantity": "{{this.object.quantity}}",
                 "quantityUnits": "{{ this.object.quantityUnits}}",
                               		"days": "{{Math.floor((new Date((Date.now() - new Date(this.object.expirationDate)))) /(60*60*1000 * 24)) }}" 
               }
              	}
           }
};
```

**Step 3: Add the transformation attribute to the widget definition.**


The attribute in this case looks like this:

<details>  
  <summary>Example transformation attribute. (Click to expand.)</summary>

```
        {
            "name": "transformation",
            "values": [
                "{ \"errors\": \"{{#? this.errors}}\",  \"totalCount\": 220, \"pageInfo\": \"{{ this.data.expiringInventory.pageInfo}}\",  \"results\": { \"{{#each this.data.expiringInventory.edges}}\": { \"cursor\": \"{{ this.cursor}}\",   \"class\": \"{{ this.object.class}}\", \"expirationDate\": \"{{#? this.object.expirationDate}}\", \"id\": \"{{ this.object.id}}\", \"location\": \"{{ this.object.location}}\", \"product\": \"{{ this.object.product}}\", \"quantity\": \"{{ this.object.quantity}}\", \"quantityUnits\": \"{{ this.object.quantityUnits}}\", \"days\": \"{{Math.floor((new Date((Date.now() - new Date(this.object.expirationDate)))) /(60*60*1000 * 24)) }}\" } } }"
            ],
```
</details>


A transformed response is made:

```
{
  "data": {
    "errors": [],
    "totalCount": 100,
    "pageInfo": {
      "hasNextPage": true,
      "endCursor": "test"
    },
    "results": [
      {
        "cursor": "test",
        "object": {
          "class": "test",
          "expirationDate": "2017-03-17 0:00",
          "id": "testId",
          "location": {
            "locationIdentifier": "Torono",
            "locationName": "Toronto"
          },
          "product": {
            "name": "Test Product",
            "partNumber": "Test Part Number"
          },
          "quantity": 100,
          "quantityUnits": "EACH",
          "days": 1369
        }
      },
      {
        "cursor": "test",
        "object": {
          "class": "NEW",
          "expirationDate": "2010-05-17 0:00",
          "id": "testId",
          "location": {
            "locationIdentifier": "Torono",
            "locationName": "Toronto"
          },
          "product": {
            "name": "Test Product",
            "partNumber": "Test Part Number"
          },
          "quantity": 1,
          "quantityUnits": "EACH",
          "days": 3865
        }
      }
    ]
  }
}
```

The Days attribute is available and can be displayed in the table.


**Step 4: Update the dataMapping to show the Days column.**

```
        {
            "name": "columns[5].dataMapping",
            "values": [
                "days"
            ],
            "metaInformation": "tableColumn",
            "sensitive": false,
            "readonly": true,
            "required": true
        },
        {
            "name": "columns[5].label",
            "values": [
                "Expiration date"
            ],
            "metaInformation": "tableColumn",
            "sensitive": false,
            "readonly": true,
            "required": true
        },
```


When the widget definition is updated, you can see your new column with the correct data: 

![](https://github.com/IBM/intelligence-suite-user-interface/blob/main/images/tutorial_useTransformations1.png)

Part B. Present a situation where you would do the following commands: 
* Define a query.
* Transformation.
* Columns visible. 

Scenario example: If you want to have a data table widget on your page that shows all the expired inventory for your tenant, you will first need: 
* A query to get the data to display.
* A transformation applied to the data to make it show the way you want it to.

Once you provide a query and transformation, you need to determine which attributes from the query you want to show in the data table. 
* For example, if "product.partNumber" is one of the values you want to show you select it. 

# Example 2: Summary metric card

Present a situation where you would do the following commands: 
* Define a query
* Transformation
* Values visible. 

Scenario example: If you want to have a summary metric widget on your page that shows  pastDueDeliveries count for your tenant, you will first need: 
* A query to get the data to display.# Widget type specifications
* A transformation is applied to the data to show it how you want it to.

Once you provide a query and transformation, you need to determine which attributes from the query you want to show in the summary metric widget. 

* For example, if "pastDueDeliveries.totalCount" is one of the values you want to show in the summary metric widget.

Query currently used for the widget - customerTotalShipmentMetrics:

QUERY:
```
{
      "name": "queries[0].fields",
      "values": [
        "query customerTotalShipmentMetrics($tenantId: String!, $organizationId: String!, $now: String!, $lastMonthFromToday: String!) { InTransit: businessObjects( advancedFilter: { AND: [ {EQUALS: [{SELECT: \"buyer.id\", type: STRING}, {VALUE: $organizationId, type: STRING}]}, {EQUALS: [{SELECT: \"shipmentType\", type: STRING}, {type: STRING, VALUE: \"OUTBOUND\"}]}, {EQUALS: [{SELECT: \"statusByDate\", type: STRING}, {VALUE: \"IN_TRANSIT\", type: STRING}]} ]}, cursorParams: {first: 0}, hint: {viewId: \"graph\"}, simpleFilter: {tenantId: $tenantId, type: Shipment}) { totalCount } PastDueDeliveries: businessObjects(advancedFilter: { AND: [{EQUALS: [{SELECT: \"buyer.id\", type: STRING}, {VALUE: $organizationId, type: STRING}]}, {EQUALS: [{SELECT: \"orderType\", type: STRING}, {type: STRING, VALUE: \"OUTBOUND\"}]}, {NOT: [{EQUALS: [{SELECT: \"shipmentStatusByDate\", type: STRING}, {type: STRING, VALUE: \"DELIVERED\"}]}]}, {LESS_THAN: [{SELECT: \"plannedDeliveryDate\", type: STRING}, {VALUE: $now, type: STRING}]}]}, cursorParams: {first: 0}, hint: {viewId: \"graph\"}, simpleFilter: {tenantId: $tenantId, type: Order}) { totalCount } LateEstimatedDeliveries: businessObjects(advancedFilter: {AND: [{EQUALS: [{SELECT: \"buyer.id\", type: STRING}, {VALUE: $organizationId, type: STRING}]}, {EQUALS: [{SELECT: \"shipmentType\", type: STRING}, {type: STRING, VALUE: \"OUTBOUND\"}]}, {NOT: [{EQUALS: [{SELECT: \"statusByDate\", type: STRING}, {VALUE: \"DELIVERED\", type: STRING}]}]}, {GREATER_THAN: [{SELECT: \"estimatedDeliveryDelay\", type: FLOAT}, {VALUE: \"0\", type: FLOAT}]}]}, cursorParams: {first: 0}, hint: {viewId: \"graph\"}, simpleFilter: {tenantId: $tenantId, type: Shipment}) { totalCount } LatePredictedDeliveries: businessObjects(advancedFilter: {AND: [{EQUALS: [{SELECT: \"buyer.id\", type: STRING}, {VALUE: $organizationId, type: STRING}]}, {EQUALS: [{SELECT: \"shipmentType\", type: STRING}, {type: STRING, VALUE: \"OUTBOUND\"}]}, {NOT: [{EQUALS: [{SELECT: \"statusByDate\", type: STRING}, {VALUE: \"DELIVERED\", type: STRING}]}]}, {GREATER_THAN: [{SELECT: \"predictedDeliveryDelay\", type: FLOAT}, {VALUE: \"0\", type: FLOAT}]}]}, cursorParams: {first: 0}, hint: {viewId: \"graph\"}, simpleFilter: {tenantId: $tenantId, type: Shipment}) { totalCount } LateDeliveriesThirtyDays: businessObjects(advancedFilter: {AND: [{EQUALS: [{SELECT: \"buyer.id\", type: STRING}, {VALUE: $organizationId, type: STRING}]}, {EQUALS: [{SELECT: \"shipmentType\", type: STRING}, {type: STRING, VALUE: \"OUTBOUND\"}]}, {EQUALS: [{SELECT: \"statusByDate\", type: STRING}, {VALUE: \"DELIVERED\", type: STRING}]}, {GREATER_THAN: [{SELECT: \"actualDeliveryDelay\", type: FLOAT}, {VALUE: \"0\", type: FLOAT}]}, {GREATER_THAN: [{SELECT: \"actualTimeOfArrival\", type: STRING}, {VALUE: $lastMonthFromToday, type: STRING}]}, {LESS_EQUALS: [{SELECT: \"actualTimeOfArrival\", type: STRING}, {VALUE: $now, type: STRING}]}]}, cursorParams: {first: 0}, hint: {viewId: \"graph\"}, simpleFilter: {tenantId: $tenantId, type: Shipment}) { totalCount } } "
      ],
      "metaInformation": "infohub.fields"
    },
```
This sample output  is an example of what comes back from the infohub query:
```
{
  "data": {
    "InTransit": {
      "totalCount": 0,
      "__typename": "BusinessObjectsCursor"
    },
    "PastDueDeliveries": {
      "totalCount": 22
      "__typename": "BusinessObjectsCursor"
    },
    "LateEstimatedDeliveries": {
      "totalCount": 0,
      "__typename": "BusinessObjectsCursor"
    },
    "LatePredictedDeliveries": {
      "totalCount": 0,
      "__typename": "BusinessObjectsCursor"
    },
    "LateDeliveriesThirtyDays": {
      "totalCount": 0,
      "__typename": "BusinessObjectsCursor"
    }
  },
  "loading": false,
  "networkStatus": 7
}
```
Summary (metrics-v2) widgets: When you make a transformation, the “name” matches the items item[X] name.
This template gives the transformed data that is wanted. Note the pastDueDeliveries.

```
var template = {
	"errors": "{{#? this.errors}}",
	"pageInfo": {},
	"totalCount": "{{this.data.totalCount}}",
	"results": [
		{
			"totalShipments": "{{ this.data.totalShipments.totalCount }}"
		},
		{
			"inTransitShipments": "{{ this.data.InTransit.totalCount }}"
		},
		{
			"pastDueDeliveries": "{{ this.data.PastDueDeliveries.totalCount }}"
		},
		{
			"lateEstimatedDeliveries": "{{ this.data.LateEstimatedDeliveries.totalCount }}"
		},
		{
			"latePredictedDeliveries": "{{ this.data.LatePredictedDeliveries.totalCount }}"
		},
		{
			"lateDeliveriesPastMonth": "{{ this.data.LateDeliveriesThirtyDays.totalCount }}"
		}
	]
}
```

A transformed response is made:
```
{
	"pageInfo": {},
	"totalCount": "{{this.data.totalCount}}",
	"results": [
		{
			"totalShipments": "{{ this.data.totalShipments.totalCount }}"
		},
		{
			"inTransitShipments": 0
		},
		{
			"pastDueDeliveries": 22
		},
		{	
			"lateEstimatedDeliveries": 0
		},
		{
			"latePredictedDeliveries": 0
		},
		{
			"lateDeliveriesPastMonth": 0
		}
	]
}
```

The pastDueDeliveries attribute is available and can be displayed in the summary metric widget.


# Example 3: Grid details card

Scenario example: If you want to have a grid details widget on your page that shows  quantity, orderType, requestedDelliveryDate, etc. data for your tenant, you will first need: 
	•	A query to get the data to display.
	•	A transformation needs to be applied to the data to make it appear the way you want it to.

Once you provide a query and transformation, you need to determine which attributes from the query you want to show on the grid details widget. 
	•	For example, if " quantity" is one of the values you want to show in the grid details widget.

Query currently used for the widget - OrderDetailAccordion:

```

{
      "name": "queries[0].fields",
      "values": [
        "query OrderDetailAccordion($tenantId: String, $orderId: String) {orderDetails: businessObjects(hint: {viewId: "graph"}simpleFilter: {tenantId: $tenantId, type: Order}advancedFilter: {AND: [{EQUALS: [{SELECT: "orderType", type: STRING}, {VALUE: "INBOUND", type: STRING}]}, {EQUALS: [{SELECT: "id", type: STRING}, {VALUE: $orderId, type: STRING}]}]}) {edges {object {... on Order {orderIdentifierbuyer {idnameorganizationIdentifier}vendor {idnameorganizationIdentifier}shipFromInstructionLocation {locationNamelocationIdentifier}shipToLocation {locationNamelocationIdentifier}orderTypeorderStatusdeliveryStatusByDateshipmentStatusByDatecreatedDaterequestedShipDateplannedShipDatelineCountrequestedDeliveryDatequantityplannedDeliveryDelayestimatedDeliveryDelayquantityUnitstotalValueactualDeliveredDelayorderValueCurrencyrequestedShipDatesourceLinktotalShippedQuantityactualShipDelay}}}}}
"
      ],
      "metaInformation": "infohub.fields"
    },

This sample output  is an example of what comes back from the infohub query:

{
  "data": {
    "orderDetails": {
      "edges": [
        {
          "object": {
            "orderIdentifier": "123",
            "buyer": {
              "id": "abc",
              "name": "LightTree",
              "organizationIdentifier": "LightTree",
              "__typename": "Organization"
            },
            "vendor": {
              "id": "xyz
              "name": "Hardy Industries",
              "organizationIdentifier": "Hardy",
              "__typename": "Organization"
            },
            "shipFromInstructionLocation": {
              "locationName": "Hardy Industries - Salina",
              "locationIdentifier": "Hardy - Salina",
              "__typename": "Location"
            },
            "shipToLocation": {
              "locationName": "LightTree Plant 1 Birmingham",
              "locationIdentifier": "LT-1",
              "__typename": "Location"
            },
            "orderType": "INBOUND",
            "orderStatus": "Placed",
            "deliveryStatusByDate": "NOT_DELIVERED",
            "shipmentStatusByDate": "NOT_SHIPPED",
            "createdDate": "2021-07-15T00:00:00.000Z",
            "requestedShipDate": "2021-07-22T00:00:00.000Z",
            "plannedShipDate": "2021-07-24T00:00:00.000Z",
            "lineCount": 1,
            "requestedDeliveryDate": "2021-07-26T00:00:00.000Z",
            "quantity": 44,
            "plannedDeliveryDelay": null,
            "estimatedDeliveryDelay": null,
            "quantityUnits": "EA",
            "totalValue": 1056,
            "actualDeliveredDelay": null,
            "orderValueCurrency": "USD",
            "sourceLink": "http://lighttree.com/1000567460",
            "totalShippedQuantity": null,
            "actualShipDelay": null,
            "__typename": "Order"
          },
          "__typename": "BusinessObjectEdge"
        }
      ],
      "__typename": "BusinessObjectsCursor"
    }
  },
  "loading": false,
  "networkStatus": 7
}

```

Grid Details widgets: When you make a transformation, the “name” matches the items item[X] name.
This template gives the transformed data which is expected. Note the quantity.

```

var template = {
   "errors":"{{#? this.errors}}",
   "results":{
      "{{#each data.orderDetails.edges}}":{
         "orderIdentifier":"{{this.object.orderIdentifier}}",
         "lineCount":"{{this.object.lineCount}}",
         "quantityUnits":"{{this.object.quantityUnits}}",
         "shipToLocation":"{{this.object.shipToLocation.locationName}}",
         "estimatedDeliveryDelay":"{{this.object.estimatedDeliveryDelay}}",
         "requestedDeliveryDate":"{{this.object.requestedDeliveryDate}}",
         "orderType":"{{this.object.orderType}}",
         "deliveryStatusByDate":"{{this.object.deliveryStatusByDate}}",
         "totalValue":"{{this.object.totalValue}}",
         "createdDate":"{{this.object.createdDate}}",
         "actualDeliveredDelay":"{{this.object.actualDeliveredDelay}}",
         "orderValueCurrency":"{{this.object.orderValueCurrency}}",
         "requestedShipDate":"{{this.object.requestedShipDate}}",
         "sourceLink":"{{this.object.sourceLink }}",
         "quantity":"{{this.object.quantity }}",
         "totalShippedQuantity":"{{this.object.totalShippedQuantity}}",
         "actualShipDelay":"{{this.object.actualShipDelay}}",
         "shipmentStatusByDate":"{{this.object.shipmentStatusByDate}}",
         "plannedDeliveryDelay":"{{this.object.plannedDeliveryDelay}}",
         "shipFromLocation":"{{this.object.shipFromInstructionLocation.locationName}}",
         "customerId":"{{#? this.object.buyer.id }}",
         "customerTemplateLink":"DEFAULT_CUSTOMER_DETAIL_LAYOUT_TEMPLATE",
         "supplierTemplateLink":"DEFAULT_SUPPLIER_DETAIL_LAYOUT_TEMPLATE",
         "supplierId":"{{#? this.object.vendor.id}}",
         "Customer":[
            {
               "{{#if (this.object.buyer.organizationIdentifier && this.object.buyer.name)}}":"{{this.object.buyer.organizationIdentifier}}, {{this.object.buyer.name}}"
            },
            {
               "{{#elseif this.object.buyer.organizationIdentifier}}":"{{this.object.buyer.organizationIdentifier}}"
            },
            {
               "{{#elseif this.buyer.name}}":"{{this.object.buyer.name}}"
            },
            {
               "{{#else}}":"--"
            }
         ],
         "Supplier":[
            {
               "{{#if (this.object.vendor.organizationIdentifier && this.object.vendor.name)}}":"{{this.object.vendor.organizationIdentifier}}, {{this.object.vendor.name}}"
            },
            {
               "{{#elseif this.object.vendor.organizationIdentifier}}":"{{this.object.vendor.organizationIdentifier}}"
            },
            {
               "{{#elseif this.object.vendor.name}}":"{{this.object.vendor.name}}"
            },
            {
               "{{#else}}":"--"
            }
         ],
         "Supplier":[
            {
               "{{#if (this.object.vendor.organizationIdentifier && this.object.vendor.name)}}":"{{this.object.vendor.organizationIdentifier}}, {{this.object.vendor.name}}"
            },
            {
               "{{#elseif this.object.vendor.organizationIdentifier}}":"{{this.object.vendor.organizationIdentifier}}"
            },
            {
               "{{#elseif this.object.vendor.name}}":"{{this.object.vendor.name}}"
            },
            {
               "{{#else}}":"--"
            }
         ]
      }
   }
}

```


A transformed response is made:

```

{
	"results": [
		{
			"orderIdentifier": "123",
			"lineCount": 1,
			"quantityUnits": "EA",
			"shipToLocation": "LightTree Plant 1 Birmingham",
			"estimatedDeliveryDelay": null,
			"requestedDeliveryDate": "2021-07-26T00:00:00.000Z",
			"orderType": "INBOUND",
			"deliveryStatusByDate": "NOT_DELIVERED",
			"totalValue": 1056,
			"createdDate": "2021-07-15T00:00:00.000Z",
			"actualDeliveredDelay": null,
			"orderValueCurrency": "USD",
			"requestedShipDate": "2021-07-22T00:00:00.000Z",
			"sourceLink": "http://lighttree.com/1000567460",
			"quantity": 44,
			"totalShippedQuantity": null,
			"actualShipDelay": null,
			"shipmentStatusByDate": "NOT_SHIPPED",
			"plannedDeliveryDelay": null,
			"shipFromLocation": "Hardy Industries - Salina",
			"customerId": "abc",
			"customerTemplateLink": "DEFAULT_CUSTOMER_DETAIL_LAYOUT_TEMPLATE",
			"supplierTemplateLink": "DEFAULT_SUPPLIER_DETAIL_LAYOUT_TEMPLATE",
			"supplierId": "xyz
			"Customer": "LightTree, LightTree",
			"Supplier": "Hardy, Hardy Industries"
		}
	]
}

```

The quantity attribute is available and can be displayed in the grid details widget.


# Widget type specifications

Data table widgets: For header values, use {{ totalCount }} instead of {{ metadata.totalCount}} in order for the header to show up properly.

Summary (metrics-v2) widgets: When you make a transformation, the “name” matches the items item[X] name.


IMPORTANT NOTE ABOUT SELECT-TRANSFORM in general: selectTransform does not include any numeric value 0 in the transformed output. If you want to show those values in a table or a summary, convert toString in the template:

```
var template = {
  pageInfo: {},
  results: [
    { 
     numValues: ["{{totalQuantityAvailable.aggregationResults[0].values[0].numValue.**toString**()}}" ]
    }
    ]
}
```


# Special case: Multiple queries with dependencies


This example is a special case if you have a query that depends on another query. For example, Query1 provides a locationId that you want to pass as a "param" into Query2. You can use multiple transformations to accomplish this goal. In this case, use the following information:

```
{
  "name": "queries[0].fields",
  "values": [
    "query query1($tenantId: String, $locationName: String) { query1Alias:businessObjects( hint: { viewId: \"locationflow\" } simpleFilter: { tenantId: $tenantId, type: Location } cursorParams: { first: 1 } advancedFilter: { OR: [ { EQUALS: [ { SELECT: \"locationName\", type: STRING } { type: STRING, VALUE: $locationName } ] } { EQUALS: [{ SELECT: \"city\", type: STRING }, { type: STRING, VALUE: $locationName }] } ] } ) { totalCount pageInfo { hasNextPage endCursor } edges { object { id ... on Location { locationName city } } } } }"
  ],
  "metaInformation": "infohub.fields"
},


{
  "name": "queries[1].fields",
  "values": [
    "query query2($locationId: String = \"undefined\", $cursorId: String, $tenantId: String) { query2Alias:businessObjects( hint: { viewId: \"inventoryflow\" } simpleFilter: { tenantId: $tenantId, type: Inventory } cursorParams: { after: $cursorId, first: 25 } advancedFilter: { AND: [ { EQUALS: [{ SELECT: \"class\", type: STRING }, { type: STRING, VALUE: \"NEW\" }] } { EQUALS: [ { SELECT: \"segment\", type: STRING } { type: STRING, VALUE: \"UNSEGMENTED\" } ] } { EQUALS: [ { SELECT: \"inventoryParentType\", type: STRING } { type: STRING, VALUE: \"ONHAND\" } ] } { EQUALS: [ { SELECT: \"location.id\", type: STRING } { type: STRING, VALUE: $locationId } ] } ] } ) { totalCount pageInfo { hasNextPage endCursor } edges { cursor object { id ... on Inventory { quantity quantityUnits segment class inventoryParentType location { id locationName city } product { id name partNumber } } } } } }"
  ],
  "metaInformation": "infohub.fields"
},
{
  "name": "queries[1].variables.locationId",
  "values": ["{{ locationId }}"],
  "metaInformation": "infohub.variable"
},
```


Your transformation is an array of two transformations:

```
{
  "name": "transformation",
  "values": [
    "[ 
{ \"errors\": \"{{#? this.errors}}\", \"pageInfo\": \"{{this.data.query1Alias.pageInfo}}\", \"locationId\": \"{{this.data.query1Alias.edges[0].object.id}}\", \"results\": { \"{{#each this.data.query1Alias.edges}}\": { \"id\": \"{{this.object.id}}\", \"locationName\": \"{{this.object.locationName}}\", \"city\": \"{{this.object.city}}\" } } }, 
{ \"errors\": \"{{#? this.errors}}\", \"pageInfo\": \"{{this.data.query2Alias.pageInfo}}\", \"totalCount\": \"{{this.data.query2Alias.totalCount}}\", \"results\": { \"{{#each this.data.query2Alias.edges}}\": { \"cursor\": \"{{this.cursor}}\", \"id\": \"{{this.object.id}}\", \"quantity\": \"{{this.object.quantity}}\", \"quantityUnits\": \"{{this.object.quantityUnits}}\", \"segment\": \"{{this.object.segment}}\", \"class\": \"{{this.object.class}}\", \"inventoryParentType\": \"{{this.object.inventoryParentType}}\", \"location\": \"{{this.object.location}}\", \"product\": \"{{this.object.product}}\" } } } ]"
  ],
  "metaInformation": "widgetOption"
}
```


***


# Related Topics

* [Recommended: Loading data by using CSV files](https://github.com/IBM/intelligence-suite/wiki/Loading-data-by-using-CSV-files) It is recommended that you use a flat file simple canonical CSV format for your data loads, so that your data is easy to build, consume, and initially load. CSV files are the recommended method because they can be used to efficiently set up demo data, daily data integration, and automated data loads for production data.

* [Exploring the data model](https://github.com/IBM/intelligence-suite/wiki/Exploring-the-data-model) The data model demonstrates the relationships between the data objects used by the Intelligence Suite. The data that you load is used to populate the Control Tower dashboards and details pages.

* [Data Import 101 Tutorial](https://github.com/IBM/intelligence-suite/wiki/Tutorial-Data-Import-101)

    Learn to import bulk data by creating import rules and by uploading object files to IBM Cloud Object Storage.

* [Data Import 102 Tutorial](https://github.com/IBM/intelligence-suite-data-platform/wiki/Tutorial-Data-Import-102)

    Learn to import bulk CSV data by creating import rules with transform and by uploading CSV object files to IBM Cloud Object Storage.