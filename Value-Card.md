# Overview
1. [What is a Value Card?](https://github.com/IBM/intelligence-suite-user-interface/wiki/Value-card#what-is-a-value-card?)
1. [My cards - Create new card](https://github.com/IBM/intelligence-suite-user-interface/wiki/Value-card#my-cards---create-new-card)
1. [Samples - create value card from sample](https://github.com/IBM/intelligence-suite-user-interface/wiki/Value-card#samples---create-value-card-from-sample)
1. [Required value card properties](https://github.com/IBM/intelligence-suite-user-interface/wiki/Value-card#Required-Value-card-properties)
1. [Value card property: Queries](https://github.com/IBM/intelligence-suite-user-interface/wiki/Value-card#value-card-property-queries)
1. [Value card property: Values](https://github.com/IBM/intelligence-suite-user-interface/wiki/Value-card#value-card-property-values)

# What is a Value Card?

A value card displays data in one or multiple columns/rows (depending on the card's height and width) without a table setup. It can be used when the user wants to highlight certain counts and take the user to a detail page to see more information .
![](https://media.github.ibm.com/user/110770/files/5eb37c80-27ad-11ed-879f-0930e1e293bd)
![Screen Shot 2022-08-30 at 9 35 18 AM](https://user-images.githubusercontent.com/6119806/187451168-11af3ba0-bca1-412c-bce7-98cf63205721.png)


# My cards - create new card

From the my cards tab, click "Create new card". On the next page, under "Properties", select "Value card" from the list of available card types. 

![](https://media.github.ibm.com/user/110770/files/d503af00-27ac-11ed-995e-3343d64c6a8d)
![](https://media.github.ibm.com/user/110770/files/d59c4580-27ac-11ed-876a-810b704bf84b)

# Samples - create value card from sample

From the Samples tab, press the "Copy" button on the right for any card that has a card type of "Value". 

![](https://media.github.ibm.com/user/110770/files/d59c4580-27ac-11ed-99a9-d40f32fae42a)

# Required Value card properties

The required properties for the creation of a Value card are:

- Card name - same as any other card (the name that appears in the card library)
- Query
- Values
- Dimensions - same as any other card (width/height)

# Value card property: Queries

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

![Screen Shot 2022-08-29 at 3 20 35 PM](https://user-images.githubusercontent.com/6119806/187281551-a6cac8c8-1524-4efe-bacf-60d6f07c6927.png)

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

![Screen Shot 2022-08-29 at 3 22 16 PM](https://user-images.githubusercontent.com/6119806/187281552-eb7e7554-f76d-4b6e-84e8-354055b9ebe9.png)

# Value card property: Values

The values of the Value card property determines what gets displayed on the widget. For example, in the following screenshot, "openSalesOrderCount" is the number behind the "131 Orders".

![Screen Shot 2022-08-29 at 3 24 03 PM](https://user-images.githubusercontent.com/6119806/187281814-fb3d1793-dfce-4b57-9af7-17912c38e205.png)

# Related Topics

* [Recommended: Loading data by using CSV files](https://github.com/IBM/intelligence-suite/wiki/Loading-data-by-using-CSV-files) It is recommended that you use a flat file simple canonical CSV format for your data loads, so that your data is easy to build, consume, and initially load. CSV files are the recommended method because they can be used to efficiently set up demo data, daily data integration, and automated data loads for production data.

* [Exploring the data model](https://github.com/IBM/intelligence-suite/wiki/Exploring-the-data-model) The data model demonstrates the relationships between the data objects used by the Intelligence Suite. The data that you load is used to populate the Control Tower dashboards and details pages.

* [Data Import 101 Tutorial](https://github.com/IBM/intelligence-suite/wiki/Tutorial-Data-Import-101)

    Learn to import bulk data by creating import rules and by uploading object files to IBM Cloud Object Storage.

* [Data Import 102 Tutorial](https://github.com/IBM/intelligence-suite-data-platform/wiki/Tutorial-Data-Import-102)

    Learn to import bulk CSV data by creating import rules with transform and by uploading CSV object files to IBM Cloud Object Storage.
