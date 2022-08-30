# Overview
1. [What is a Grid Card?](https://github.com/IBM/intelligence-suite-user-interface/wiki/Grid-card#what-is-a-grid-card?)
1. [My cards - Create new card](https://github.com/IBM/intelligence-suite-user-interface/wiki/Grid-card#my-cards---create-new-card)
1. [Samples - create grid card from sample](https://github.com/IBM/intelligence-suite-user-interface/wiki/Grid-card#samples---create-value-card-from-sample)
1. [Required grid card properties](https://github.com/IBM/intelligence-suite-user-interface/wiki/Grid-card#Required-Grid-card-properties)
1. [Grid card property: Queries](https://github.com/IBM/intelligence-suite-user-interface/wiki/Grid-card#Grid-card-property-queries)
1. [Grid card property: Values](https://github.com/IBM/intelligence-suite-user-interface/wiki/Grid-card#Grid-card-property-values)

# What is a Grid Card?

A Grid card displays data in multiple columns without a table setup. It can be used when the user wants to highlight certain counts and take the user to a detail page to see more information .

![Screen Shot 2022-08-30 at 9 05 24 AM](https://user-images.githubusercontent.com/6119806/187444262-138db787-7890-404a-bcb1-95362620550d.png)


# My cards - create new card

From the my cards tab, click "Create new card". On the next page, under "Properties", select "Grid card" from the list of available card types. 

![](https://media.github.ibm.com/user/110770/files/d503af00-27ac-11ed-995e-3343d64c6a8d)

![Screen Shot 2022-08-30 at 9 06 14 AM](https://user-images.githubusercontent.com/6119806/187444407-4bf2493f-492d-4a78-9c1a-8f748e3aa4d6.png)

# Samples - create grid card from sample

From the Samples tab, press the "Copy" button on the right for any card that has a card type of "Grid". 

![Screen Shot 2022-08-30 at 9 07 32 AM](https://user-images.githubusercontent.com/6119806/187444674-0c8214fd-ab54-4a76-8d0e-8db113453f9c.png)


# Required Grid card properties

The required properties for the creation of a Grid card are:

- Card name - same as any other card (the name that appears in the card library)
- Query
- Values
- Dimensions - same as any other card (width/height)

# Grid card property: Queries

**QUERY**

For a Grid card, any attribute coming back from a query can be displayed. However, "totalCount" is commonly the number to be displayed. 

Example query:

<details>

```
query OrderDetailAccordion($tenantId: String, $orderId: String) {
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

![Screen Shot 2022-08-30 at 9 11 29 AM](https://user-images.githubusercontent.com/6119806/187445725-7abc8e15-706c-478a-bab6-d71aca6e504c.png)


**TRANSFORMATION**

The transformation can be simple for this type of card. The attribute to be shown must match what comes back from data. This attribute will be chosen in the "Values" section. Any calculation can be done on the data coming back at this point. In the following example, 100 is added to the value coming back from the query.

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

![Screen Shot 2022-08-30 at 9 11 38 AM](https://user-images.githubusercontent.com/6119806/187445767-69300524-79fe-48cb-8c05-588d6501852d.png)


# Grid card property: Values

The values of the Grid card property determines what gets displayed on the widget. For example, in the following screenshot, "openSalesOrderCount" is the number behind the "131 Orders".

![Screen Shot 2022-08-30 at 9 12 02 AM](https://user-images.githubusercontent.com/6119806/187445789-206c2531-54c2-4242-8fed-b1bd92bd8f6b.png)



