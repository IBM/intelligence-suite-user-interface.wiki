# Overview
1. [What is a Table Card?](https://github.com/IBM/intelligence-suite-user-interface/wiki/Table-card#what-is-a-Table-card?)
1. [My cards - Create new card](https://github.com/IBM/intelligence-suite-user-interface/wiki/Table-card#my-cards---create-new-card)
1. [Samples - create Table card from sample](https://github.com/IBM/intelligence-suite-user-interface/wiki/Table-card#samples---create-Table-card-from-sample)
1. [Required Table card properties](https://github.com/IBM/intelligence-suite-user-interface/wiki/Table-card#Required-Table-card-properties)
1. [Table card property: Queries](https://github.com/IBM/intelligence-suite-user-interface/wiki/Table-card#Table-card-property-queries)
1. [Table card property: Columns](https://github.com/IBM/intelligence-suite-user-interface/wiki/Table-card#Table-card-property-columns)

# What is a Table Card?

A table card displays a large amount of data in a table format. It can be used when the user wants to display a large set of data's attributes in one place and can potentially link out to detail pages. 

![Screen Shot 2022-08-30 at 9 40 22 AM](https://user-images.githubusercontent.com/6119806/187452731-28280e69-cc31-4fa6-8e8d-0b6a510b2b7d.png)



# My cards - create new card

From the my cards tab, click "Create new card". On the next page, under "Properties", select "Table card" from the list of available card types. 

![](https://media.github.ibm.com/user/110770/files/d503af00-27ac-11ed-995e-3343d64c6a8d)
![Screen Shot 2022-08-30 at 9 40 35 AM](https://user-images.githubusercontent.com/6119806/187452784-7c41704f-9c01-491b-8ea1-e611455d14d8.png)


# Samples - create table card from sample

From the Samples tab, press the "Copy" button on the right for any card that has a card type of "Table". 

![Screen Shot 2022-08-30 at 9 40 45 AM](https://user-images.githubusercontent.com/6119806/187452825-92595fdf-e4ce-4321-b68f-f3a68ad637d5.png)



# Required Table card properties

The required properties for the creation of a Table card are:

- Card name - same as any other card (the name that appears in the card library)
- Query
- Columns
- Dimensions - same as any other card (width/height)

# Table card property: Queries

**QUERY**

For a Table card, any attribute coming back from a query can be displayed. 

Example query:

<details>

```
query supplyInventoryApproachingOutOfStock($tenantId: String, $locationFilter: BooleanExp = {CONSTANT_VALUE: true}, $categoryFilter: BooleanExp = {CONSTANT_VALUE: true}) {
  supplyInventoryApproachingOutOfStock: businessObjects(
    hint: {viewId: "graph"}
    simpleFilter: {type: Inventory, tenantId: $tenantId}
    advancedFilter: {AND: [{GREATER_THAN: [{SELECT: "quantityBelowLowerThreshold", type: FLOAT}, {VALUE: "0.0", type: FLOAT}]}, {GREATER_THAN: [{SELECT: "quantity", type: INT}, {type: INT, VALUE: "0"}]}, {EQUALS: [{SELECT: "inventoryType", type: STRING}, {VALUE: "ITEM", type: STRING}]}, $locationFilter, $categoryFilter]}
    cursorParams: {sort: {fieldPath: "quantityBelowLowerThreshold", order: DESC}, first: 8}
  ) {
    totalCount
    edges {
      cursor
      object {
        ... on Inventory {
          id
          inventoryParentType
          quantityBelowLowerThreshold
          quantity
          product {
            id
            partNumber
            name
            category {
              id
              name
            }
          }
          location {
            id
            locationName
            locationIdentifier
          }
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
  "locationFilter": "{\"EQUALS_ANY\": [{\"SELECT\": \"location.id\", \"type\": \"STRING\"},{\"VALUES\": {{ supply.appliedFilters.Location.ids }}, \"type\": \"STRING\"}]}",
  "categoryFilter": "{\"EQUALS_ANY\": [{\"SELECT\": \"product.category.id\", \"type\": \"STRING\"},{\"VALUES\": {{ supply.appliedFilters.Category.ids }}, \"type\": \"STRING\"}]}"
}

```

</details>

![Screen Shot 2022-08-30 at 9 41 07 AM](https://user-images.githubusercontent.com/6119806/187452933-a47e58e0-2deb-42f0-9cd6-d6605b597805.png)



**TRANSFORMATION**

 The attribute to be shown must match what comes back from data. This attribute will be chosen in the "Columns" section. Any calculation can be done on the data coming back at this point. 

Example transformation:

<details>

```

{
	"errors": "{{#? this.errors}}",
	"pageInfo": "{{this.data.supplyInventoryApproachingOutOfStock.pageInfo}}",
	"totalCount": "{{this.data.supplyInventoryApproachingOutOfStock.totalCount}}",
	"results": {
		"{{#each this.data.supplyInventoryApproachingOutOfStock.edges}}": {
			"cursor": "{{this.cursor}}",
			"inventoryParentType": "{{this.object.inventoryParentType}}",
			"id": "{{this.object.id}}",
			"productId": "{{this.object.product.id}}",
			"partNumber": "{{this.object.product.partNumber}}",
			"partName": "{{this.object.product.name}}",
			"quantity": "{{this.object.quantity}}",
			"locationId": "{{this.object.location.id}}",
			"locationName": "{{this.object.location.locationName}}",
			"locationIdentifier": "{{this.object.location.locationIdentifier}}"
		}
	}
}

```

</details> 

![Screen Shot 2022-08-30 at 9 41 17 AM](https://user-images.githubusercontent.com/6119806/187452970-34169265-24dc-4028-8d3a-b6c96330b9e9.png)



# Table card property: Columns

The columns of the Table card property determines what gets displayed on the widget.  

![Screen Shot 2022-08-30 at 9 41 26 AM](https://user-images.githubusercontent.com/6119806/187453026-153635a9-6de7-4e0a-8068-ec10490a0a5a.png)


# Related Topics

* [Recommended: Loading data by using CSV files](https://github.com/IBM/intelligence-suite/wiki/Loading-data-by-using-CSV-files) It is recommended that you use a flat file simple canonical CSV format for your data loads, so that your data is easy to build, consume, and initially load. CSV files are the recommended method because they can be used to efficiently set up demo data, daily data integration, and automated data loads for production data.

* [Exploring the data model](https://github.com/IBM/intelligence-suite/wiki/Exploring-the-data-model) The data model demonstrates the relationships between the data objects used by the Intelligence Suite. The data that you load is used to populate the Control Tower dashboards and details pages.

* [Data Import 101 Tutorial](https://github.com/IBM/intelligence-suite/wiki/Tutorial-Data-Import-101)

    Learn to import bulk data by creating import rules and by uploading object files to IBM Cloud Object Storage.

* [Data Import 102 Tutorial](https://github.com/IBM/intelligence-suite-data-platform/wiki/Tutorial-Data-Import-102)

    Learn to import bulk CSV data by creating import rules with transform and by uploading CSV object files to IBM Cloud Object Storage.

