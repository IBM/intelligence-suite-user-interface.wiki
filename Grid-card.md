# Overview
1. [What is a Grid Card?](https://github.com/IBM/intelligence-suite-user-interface/wiki/Grid-card#what-is-a-grid-card?)
1. [My cards - Create new card](https://github.com/IBM/intelligence-suite-user-interface/wiki/Grid-card#my-cards---create-new-card)
1. [Samples - create grid card from sample](https://github.com/IBM/intelligence-suite-user-interface/wiki/Grid-card#samples---create-grid-card-from-sample)
1. [Required grid card properties](https://github.com/IBM/intelligence-suite-user-interface/wiki/Grid-card#Required-Grid-card-properties)
1. [Grid card property: Queries](https://github.com/IBM/intelligence-suite-user-interface/wiki/Grid-card#Grid-card-property-queries)
1. [Grid card property: Values](https://github.com/IBM/intelligence-suite-user-interface/wiki/Grid-card#Grid-card-property-values)

# What is a Grid Card?

A Grid card displays different points of data in a grid format. It can be used when the user wants to highlight certain pieces of data.
![](https://github.com/IBM/intelligence-suite-user-interface/blob/main/images/grid_card_overview1.png)


# My cards - create new card

From the my cards tab, click "Create new card". On the next page, under "Properties", select "Grid card" from the list of available card types. 
![](https://github.com/IBM/intelligence-suite-user-interface/blob/main/images/grid_card_createnew1.png)

![](https://github.com/IBM/intelligence-suite-user-interface/blob/main/images/grid_card_createNew2.png)

# Samples - create grid card from sample

From the Samples tab, press the "Copy" button on the right for any card that has a card type of "Grid". 

![](https://github.com/IBM/intelligence-suite-user-interface/blob/main/images/grid_card_sample1.png)


# Required Grid card properties

The required properties for the creation of a Grid card are:

- Card name - same as any other card (the name that appears in the card library)
- Query
- Values
- Dimensions - same as any other card (width/height)

# Grid card property: Queries

**QUERY**

For a Grid card, any attribute coming back from a query can be displayed. 

Example query:

<details>

```
query OrderDetail($tenantId: String, $orderId: String) {
  orderDetails: businessObjects(
    hint: {viewId: "graph"}
    simpleFilter: {tenantId: $tenantId, type: Order}
    advancedFilter: {AND: [{EQUALS: [{SELECT: "orderType", type: STRING}, {VALUE: "INBOUND", type: STRING}]}, {EQUALS: [{SELECT: "id", type: STRING}, {VALUE: $orderId, type: STRING}]}]}
  ) {
    edges {
      object {
        ... on Order {
          orderIdentifier
          buyer {
            id
            name
            organizationIdentifier
          }
          vendor {
            id
            name
            organizationIdentifier
          }
          shipFromInstructionLocation {
            locationName
            locationIdentifier
          }
          shipToLocation {
            locationName
            locationIdentifier
          }
          orderType
          orderStatus
          deliveryStatusByDate
          shipmentStatusByDate
          createdDate
          requestedShipDate
          plannedShipDate
          lineCount
          requestedDeliveryDate
          quantity
          plannedDeliveryDelay
          estimatedDeliveryDelay
          quantityUnits
          totalValue
          actualDeliveredDelay
          orderValueCurrency
          requestedShipDate
          sourceLink
          totalShippedQuantity
          actualShipDelay
        }
      }
    }
  }
}


```

</details>

Example query variables:

<details>

```

{
  "tenantId": "{{ tenantId }}",
  "orderId": "fa15029f-9ef8-432f-93de-1e48fd8bcda3"
}

```

</details>

![](https://github.com/IBM/intelligence-suite-user-interface/blob/main/images/grid_card_queries1.png)


**TRANSFORMATION**

 The attribute to be shown must match what comes back from data. This attribute will be chosen in the "Values" section. Any calculation can be done on the data coming back at this point. In the following example, we are doing some checks to modify what is shown under the "Customer" and "Supplier" fields. 

Example transformation:

<details>

```

{
	"errors": "{{#? this.errors}}",
	"results": {
		"{{#each data.orderDetails.edges}}": {
			"orderIdentifier": "{{this.object.orderIdentifier}}",
			"lineCount": "{{this.object.lineCount}}",
			"quantityUnits": "{{this.object.quantityUnits}}",
			"shipToLocation": "{{this.object.shipToLocation.locationName}}",
			"estimatedDeliveryDelay": "{{this.object.estimatedDeliveryDelay}}",
			"requestedDeliveryDate": "{{this.object.requestedDeliveryDate}}",
			"orderType": "{{this.object.orderType}}",
			"deliveryStatusByDate": "{{this.object.deliveryStatusByDate}}",
			"totalValue": "{{this.object.totalValue}}",
			"createdDate": "{{this.object.createdDate}}",
			"actualDeliveredDelay": "{{this.object.actualDeliveredDelay}}",
			"orderValueCurrency": "{{this.object.orderValueCurrency}}",
			"requestedShipDate": "{{this.object.requestedShipDate}}",
			"sourceLink": "{{this.object.sourceLink }}",
			"quantity": "{{this.object.quantity }}",
			"totalShippedQuantity": "{{this.object.totalShippedQuantity}}",
			"actualShipDelay": "{{this.object.actualShipDelay}}",
			"shipmentStatusByDate": "{{this.object.shipmentStatusByDate}}",
			"plannedDeliveryDelay": "{{this.object.plannedDeliveryDelay}}",
			"shipFromLocation": "{{this.object.shipFromInstructionLocation.locationName}}",
			"customerId": "{{#? this.object.buyer.id }}",
			"customerTemplateLink": "DEFAULT_CUSTOMER_DETAIL_LAYOUT_TEMPLATE",
			"supplierTemplateLink": "DEFAULT_SUPPLIER_DETAIL_LAYOUT_TEMPLATE",
			"supplierId": "{{#? this.object.vendor.id}}",
			"Customer": [
				{
					"{{#if (this.object.buyer.organizationIdentifier && this.object.buyer.name)}}": "{{this.object.buyer.organizationIdentifier}}, {{this.object.buyer.name}}"
				},
				{
					"{{#elseif this.object.buyer.organizationIdentifier}}": "{{this.object.buyer.organizationIdentifier}}"
				},
				{
					"{{#elseif this.buyer.name}}": "{{this.object.buyer.name}}"
				},
				{
					"{{#else}}": "--"
				}
			],
			"Supplier": [
				{
					"{{#if (this.object.vendor.organizationIdentifier && this.object.vendor.name)}}": "{{this.object.vendor.organizationIdentifier}}, {{this.object.vendor.name}}"
				},
				{
					"{{#elseif this.object.vendor.organizationIdentifier}}": "{{this.object.vendor.organizationIdentifier}}"
				},
				{
					"{{#elseif this.object.vendor.name}}": "{{this.object.vendor.name}}"
				},
				{
					"{{#else}}": "--"
				}
			]
		}
	}
}

```

</details> 
![](https://github.com/IBM/intelligence-suite-user-interface/blob/main/images/grid_card_transformation1.png)


# Grid card property: Values

The values of the Grid card property determines what gets displayed on the widget. In this example, we have chosen to only show a subset of the values we are getting back from the transformation (for example, we don't include "Supplier"). 
![](https://github.com/IBM/intelligence-suite-user-interface/blob/main/images/grid_card_values1.png)


# Related Topics

* [Recommended: Loading data by using CSV files](https://github.com/IBM/intelligence-suite/wiki/Loading-data-by-using-CSV-files) It is recommended that you use a flat file simple canonical CSV format for your data loads, so that your data is easy to build, consume, and initially load. CSV files are the recommended method because they can be used to efficiently set up demo data, daily data integration, and automated data loads for production data.

* [Exploring the data model](https://github.com/IBM/intelligence-suite/wiki/Exploring-the-data-model) The data model demonstrates the relationships between the data objects used by the Intelligence Suite. The data that you load is used to populate the Control Tower dashboards and details pages.

* [Data Import 101 Tutorial](https://github.com/IBM/intelligence-suite/wiki/Tutorial-Data-Import-101)

    Learn to import bulk data by creating import rules and by uploading object files to IBM Cloud Object Storage.

* [Data Import 102 Tutorial](https://github.com/IBM/intelligence-suite-data-platform/wiki/Tutorial-Data-Import-102)

    Learn to import bulk CSV data by creating import rules with transform and by uploading CSV object files to IBM Cloud Object Storage.
