# Overview
1. [What is a Filter Card?](https://github.com/IBM/intelligence-suite-user-interface/wiki/Filter-card#what-is-a-filter-card?)
1. [My cards - Create new card](https://github.com/IBM/intelligence-suite-user-interface/wiki/Filter-card#my-cards---create-new-card)
1. [Samples - create filter card from sample](https://github.com/IBM/intelligence-suite-user-interface/wiki/Filter-card#samples---create-filter-card-from-sample)
1. [Required filter card properties](https://github.com/IBM/intelligence-suite-user-interface/wiki/Filter-card#Required-Filter-card-properties)
1. [Filter card property: Queries](https://github.com/IBM/intelligence-suite-user-interface/wiki/Filter-card#filter-card-property-queries)
1. [Filter card property: Values](https://github.com/IBM/intelligence-suite-user-interface/wiki/Filter-card#filter-card-property-values)

# What is a Filter Card?

A value card displays data in one or multiple columns/rows (depending on the card's height and width) without a table setup. It can be used when the user wants to highlight certain counts and take the user to a detail page to see more information .
![](https://github.com/IBM/intelligence-suite-user-interface/blob/main/images/value_card_overview1.png)
![](https://github.com/IBM/intelligence-suite-user-interface/blob/main/images/value_card_overview2.png)

# My cards - create new card

From the my cards tab, click "Create new card". On the next page, under "Properties", select "Value card" from the list of available card types. 

![](https://github.com/IBM/intelligence-suite-user-interface/blob/main/images/value_card_createNew1.png)
![](https://github.com/IBM/intelligence-suite-user-interface/blob/main/images/value_card_createNew2.png)

# Samples - create filter card from sample

From the Samples tab, press the "Copy" button on the right for any card that has a card type of "Value". 
![](https://github.com/IBM/intelligence-suite-user-interface/blob/main/images/value_card_fromSample1.png)

# Required Filter card properties

The required properties for the creation of a Value card are:

- Card name - same as any other card (the name that appears in the card library)
- Query
- Values
- Dimensions - same as any other card (width/height)

# Filter card property: Queries

**QUERY**

For a value card, any attribute coming back from a query can be displayed. However, "totalCount" is commonly the number to be displayed. 

Example query:

<details>

```
query dashboardMetrics($tenantId: String, $customerFilter: BooleanExp = {CONSTANT_VALUE: true}, $supplierFilter: BooleanExp = {CONSTANT_VALUE: true}, $originFilter: BooleanExp = {CONSTANT_VALUE: true}, $destinationFilter: BooleanExp = {CONSTANT_VALUE: true}) {
  openSalesOrder: businessObjects(
    advancedFilter: {AND: [{EQUALS: [{SELECT: "shipmentStatusByDate", type: STRING}, {type: STRING, VALUE: "NOT_SHIPPED"}]}, {EQUALS: [{SELECT: "orderType", type: STRING}, {type: STRING, VALUE: "OUTBOUND"}]}, $customerFilter, $supplierFilter, $originFilter, $destinationFilter]}
    cursorParams: {first: 0}
    hint: {viewId: "graph"}
    simpleFilter: {tenantId: $tenantId, type: Order}
  ) {
    totalCount
  }
}


```

</details>

Example query variables:

<details>

```

{
  "tenantId": "{{ tenantId }}",
  "customerFilter": "{ \"EQUALS_ANY\": [ {\"SELECT\": \"buyer.id\", \"type\": \"STRING\" }, { \"VALUES\": {{ inventory.appliedFilters.Customer.ids }}, \"type\": \"STRING\" } ] }",
  "supplierFilter": "{ \"EQUALS_ANY\": [ {\"SELECT\": \"vendor.id\", \"type\": \"STRING\" }, { \"VALUES\": {{ inventory.appliedFilters.Supplier.ids }}, \"type\": \"STRING\" } ] }",
  "originFilter": "{ \"EQUALS_ANY\": [ {\"SELECT\": \"shipFromLocation.id\", \"type\": \"STRING\" }, { \"VALUES\": {{ inventory.appliedFilters.Origin.ids }}, \"type\": \"STRING\" } ] }",
  "destinationFilter": "{ \"EQUALS_ANY\": [ {\"SELECT\": \"shipToLocation.id\", \"type\": \"STRING\" }, { \"VALUES\": {{ inventory.appliedFilters.Destination.ids }}, \"type\": \"STRING\" } ] }"
}

```

</details>

![](https://github.com/IBM/intelligence-suite-user-interface/blob/main/images/value_card_queries.png)

**TRANSFORMATION**

The transformation can be simple for this type of card. The attribute to be shown must match what comes back from data. This attribute will be chosen in the "Values" section. Any calculation can be done on the data coming back at this point. In the following example, 100 is added to the value coming back from the query.

Example transformation:

<details>

```

{
	"errors": "{{#? this.errors}}",
	"pageInfo": "{}",
	"totalCount": [
		"{{this.data.openSalesOrder.totalCount}}"
	],
	"results": [
		{
			"openSalesOrdersCount": "{{this.data.openSalesOrder.totalCount + 100}}"
		}
	]
}

```

</details> 

![](https://github.com/IBM/intelligence-suite-user-interface/blob/main/images/value_card_transformation1.png)

# Filter card property: Values

The values of the Value card property determines what gets displayed on the card. For example, in the following screenshot, "openSalesOrderCount" is the number behind the "131 Orders".

![](https://github.com/IBM/intelligence-suite-user-interface/blob/main/images/value_card_values1.png)