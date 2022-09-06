# Overview
1. [What is the transformation property?](https://github.com/IBM/intelligence-suite-user-interface/wiki/About-card-transformation-property#what-is-the-transformation-property)
1. [Use case 1: Show certain data attributes as-is](https://github.com/IBM/intelligence-suite-user-interface/wiki/About-card-transformation-property#use-case-1-show-certain-data-attributes-as-is)
1. [Use case 2: Perform calculations on data attributes](https://github.com/IBM/intelligence-suite-user-interface/wiki/About-card-transformation-property#use-case-2-perform-calculations-on-data-attributes)
1. [Card type specifications](https://github.com/IBM/intelligence-suite-user-interface/wiki/About-card-transformation-property#card-type-specifications)
1. [Special case: multiple queries with dependencies via card builder](https://github.com/IBM/intelligence-suite-user-interface/wiki/About-card-transformation-property#special-case-multiple-queries-with-dependencies-via-card-builder)
1. [Special case: multiple queries with dependencies via API](https://github.com/IBM/intelligence-suite-user-interface/wiki/About-card-transformation-property#special-case-multiple-queries-with-dependencies-via-api)

# What is the transformation property? 

Every card with a query must have a corresponding transformation property. The query grabs the data needed and the transformation is then applied to that query to shape the data in a way the user desires. The property uses the [selectTransform library](https://selecttransform.github.io/site/transform.html) as a basis and resembles the following form:

```

{
  "errors": ...,
  "totalCount": ...
   "pageInfo": ...
   "results: ...
}

```

The user inputs the transformation on the Queries section under "Transform". 

![](https://github.com/IBM/intelligence-suite-user-interface/raw/main/images/card_builder_transform.png)

# Use case 1: Show certain data attributes as-is

The most common use case is to simply show the data attributes coming back from the query. This is done by specifying the attributes needed in the results section of the transformation. Errors, pageInfo and totalCount should always be included in transformation even if they are not being displayed. To display an attribute as-is, simply include it under the results section. By default, id is the only included attribute. 

For example, if a user is creating a table card and includes the following query and variables:

<details>

```

query OutOfStockInventory($tenantId: String, $cursorId: String, $locationFilter: BooleanExp = {CONSTANT_VALUE: true}, $inventoryPlannerCoderFilter: BooleanExp = {CONSTANT_VALUE: true}, $categoryFilter: BooleanExp = {CONSTANT_VALUE: true}, $productStatusFilter: BooleanExp = {CONSTANT_VALUE: true}, $sortBy: String = "product.name", $sortOrder: SortOrder = ASC) {
  OutOfStockInventory: businessObjects(
    advancedFilter: {AND: [{LESS_EQUALS: [{SELECT: "quantity", type: FLOAT}, {VALUE: "0.0", type: FLOAT}]}, {EQUALS: [{SELECT: "inventoryType", type: STRING}, {VALUE: "PRODUCT", type: STRING}]}, $locationFilter, $inventoryPlannerCoderFilter, $categoryFilter, $productStatusFilter]}
    cursorParams: {after: $cursorId, first: 8, sort: {order: $sortOrder, fieldPath: $sortBy}}
    hint: {viewId: "graph"}
    simpleFilter: {tenantId: $tenantId, type: Inventory}
  ) {
    totalCount
    pageInfo {
      hasNextPage
      endCursor
    }
    edges {
      cursor
      object {
        ... on Inventory {
          id
          inventoryType
          plannerCode
          quantityBelowLowerThreshold
          inventoryParentType
          location {
            id
            locationIdentifier
            locationName
            locationType
          }
          product {
            id
            name
            status
            partNumber
            category {
              id
              name
            }
          }
        }
      }
    }
  }
}

```

variables:

```

{
  "tenantId": "{{ tenantId }}",
  "cursorId": "{{ cursorId }}"
}

```

</details>

The default populated transformation will be:

```

{
	"errors": "{{ #? this.errors }}",
	"results": {
		"{{ #each this.data.OutOfStockInventory.edges }}": {
			"id": "{{ object.id }}"
		}
	},
	"pageInfo": "{{ this.data.OutOfStockInventory.pageInfo }}",
	"totalCount": "{{ this.data.OutOfStockInventory.totalCount.toString() }}"
}

```

Note the transformation's `edges` takes the alias of the query (found before businessObjects `OutOfStockInventory: businessObjects`). The only column that could be selected with this transformation is `id` as it is the only attribute under results. To give more options, include them under `id` like so:

```

{
	"errors": "{{ #? this.errors }}",
	"results": {
		"{{ #each this.data.OutOfStockInventory.edges }}": {
			"id": "{{ object.id }}",
			"partNumber": "{{ object.product.partNumber }}",
      "plannerCode": "{{ object.plannerCode }}",
      "myAttribute": "{{object.inventoryType}}"
		}
	},
	"pageInfo": "{{ this.data.OutOfStockInventory.pageInfo }}",
	"totalCount": "{{ this.data.OutOfStockInventory.totalCount.toString() }}"
}

```

Now, the available columns to select will be id, partNumber, plannerCode, myAttribute. The name of the attribute doesn't have to match the value as "myAttribute" demonstrates. However, the value path must match what is in the query result. 

# Use case 2: Perform calculations on data attributes

There may be times when a user wants to perform a calculation on a data attribute before it is displayed. For example, the user might want to calculate the number of days past an expiration date. In that case, the calculation would take today's date and subtract the expiration date on the data attribute. This can be done with the transformation property. 

The query for this example may look like:

<details>

```

query InventoryExpired($tenantId: String, $cursorId: String, $now: String) {
  inventoryExpired:businessObjects(simpleFilter: {tenantId: $tenantId, type: InventoryLot}, advancedFilter:
    {AND: [
      {LESS_EQUALS: [{SELECT: "expirationDate", type: STRING},
        {type: STRING, VALUE: $now}]},
      {EQUALS: [{SELECT: "class", type: STRING},
        {type: STRING, VALUE: "NEW"}]},
      {EQUALS: [{SELECT: "segment", type: STRING},
        {type: STRING, VALUE: "UNSEGMENTED"}]},
      {EQUALS: [{SELECT: "inventoryParentType", type: STRING},
        {type: STRING, VALUE: "ONHAND"}]}
    ]},
    cursorParams: {after: $cursorId, first: 10}, hint: {viewId: "inventorylotflow"}) {
    totalCount
    pageInfo {
      hasNextPage
      endCursor
    }
    edges {
      cursor
      object {
        ... on InventoryLot {
          id
          location {
            id
            locationName
          }
          product {
            id
            name
          }
          quantity
          quantityUnits
          expirationDate
        }
      }
    }
  }
}

```

variables:

```

{
  "tenantId": "{{ tenantId }}",
  "cursorId": "{{ cursorId }}",
  "now": "{{now}}"
}

```

</details>

The transformation may then become:

```

{
	"errors": "{{ #? this.errors }}",
	"results": {
		"{{ #each this.data.inventoryExpired.edges }}": {
			  "id": "{{ object.id }}",
        "class": "{{this.object.class}}",
        "expirationDate": "{{this.object.expirationDate}}",
        "location": "{{this.object.location}}",
        "product": "{{this.object.product}}",
        "quantity": "{{this.object.quantity}}",
        "quantityUnits": "{{ this.object.quantityUnits}}",
        "days": "{{Math.floor((new Date((Date.now() - new Date(this.object.expirationDate)))) /(60*60*1000 * 24)) }}" 
               
		}
	},
	"pageInfo": "{{ this.data.inventoryExpired.pageInfo }}",
	"totalCount": "{{ this.data.inventoryExpired.totalCount.toString() }}"
}

```
Note that the alias of the query matches the transformation (this.data.inventoryExpired). The calculation for "days" is then the value that we will expect. This calculation could be anything, even a simple this.object.expirationDate + 1 if desired. Now, the days column can be selected from available columns and could be displayed like so:

![](https://github.com/IBM/intelligence-suite-user-interface/raw/main/images/tutorial_useTransformations1.png)

# Card type specifications

While every card type has the following setup for transformation:

```

{
  "errors": ...,
  "totalCount": ...
   "pageInfo": ...
   "results: ...
}

```

The `results` section may differ slightly. Data table uses `edges` as shown in prior sections above. Grid cards also use `edges` as shown in prior sections above.

**Card type: Value**

Value cards refer to the attributes directly. For example, if a value card query is:

```

query dashboardMetrics($tenantId: String) {
  openSalesOrder: businessObjects(
    advancedFilter: {AND: [{EQUALS: [{SELECT: "shipmentStatusByDate", type: STRING}, {type: STRING, VALUE: "NOT_SHIPPED"}]}, {EQUALS: [{SELECT: "orderType", type: STRING}, {type: STRING, VALUE: "OUTBOUND"}]}]}
    cursorParams: {first: 0}
    hint: {viewId: "graph"}
    simpleFilter: {tenantId: $tenantId, type: Order}
  ) {
    totalCount
  }
}


```

The transformation may be 

```

{
	"errors": "{{#? this.errors}}",
	"pageInfo": "{}",
	"totalCount": [
		"{{this.data.openSalesOrder.totalCount}}"
	],
	"results": [
		{
			"openSalesOrdersCount": "{{this.data.openSalesOrder.totalCount}}"
		}
	]
}

```

There is only one value to display, so it is simply included as an object under results array. 

# Special case: Multiple queries with dependencies via card builder

This example is a special case if you have a query that depends on another query. To do this via card builder, add a query with transformation (Query 1) and then add a subsequent query with transformation. It is important to note that the last query's transformation determines the output of the data. A user can add up to five queries via card builder.
 
Example query 1:

```

query query1($tenantId: String, $locationName: String) {
  query1Alias: businessObjects(
    hint: {viewId: "graph"}
    simpleFilter: {tenantId: $tenantId, type: Location}
    cursorParams: {first: 1}
    advancedFilter: {
      OR: [
        {EQUALS: [{SELECT: "locationName", type: STRING}, {type: STRING, VALUE: $locationName}]},
        {EQUALS: [{SELECT: "city", type: STRING}, {type: STRING, VALUE: $locationName}]}]
    }
  ) {
    totalCount
    pageInfo {
      hasNextPage
      endCursor
    }
    edges {
      object {
        id
        ... on Location {
          locationName
          city
        }
      }
    }
  }
}


```

variables for query 1:

```

{"tenantId":"{{tenantId }}","locationName":"LightTree Plant 1 Birmingham"}

```

transformation for query 1 - note that locationId is before results because it will passed to Query 2:

```

{
	"errors": "{{ #? this.errors }}",
	"locationId": "{{this.data.query1Alias.edges[0].object.id}}",
	"results": {
		"{{ #each this.data.query1Alias.edges }}": {
			"id": "{{this.object.id}}",
			"locationName": "{{this.object.locationName}}",
			"city": "{{this.object.city}}"
		}
	},
	"pageInfo": "{{ this.data.query1Alias.pageInfo }}",
	"totalCount": "{{ this.data.query1Alias.totalCount.toString() }}"
}

```

Example query 2:

```

query query2($locationId:String, $cursorId: String, $tenantId: String) {
  query2Alias: businessObjects(
    hint: {viewId: "graph"}
    simpleFilter: {tenantId: $tenantId, type: Inventory}
    cursorParams: {after: $cursorId, first: 25}
    advancedFilter: {
      AND: [
        {EQUALS: [{SELECT: "class", type: STRING}, {type: STRING, VALUE: "NEW"}]},
        {EQUALS: [{SELECT: "inventoryParentType", type: STRING}, {type: STRING, VALUE: "ONHAND"}]},
        {EQUALS: [{SELECT: "location.id", type: STRING}, {type: STRING, VALUE: $locationId}]}
      ]}
  ) {
    totalCount
    pageInfo {
      hasNextPage
      endCursor
    }
    edges {
      cursor
      object {
        id
        ... on Inventory {
          quantity
          quantityUnits
          segment
          class
          inventoryParentType
          location {
            id
            locationName
            city
          }
          product {
            id
            name
            partNumber
          }
        }
      }
    }
  }
}

```

variables for query 2:

```

{"tenantId":"{{tenantId}}","locationId":"{{ locationId }}"}

```

transformation for query 2:

```

{
	"errors": "{{ #? this.errors }}",
	"results": {
		"{{ #each this.data.query2Alias.edges }}": {
			"id": "{{ object.id }}",
			"quantity": "{{this.object.quantity}}",
			"quantityUnits": "{{this.object.quantityUnits}}",
			"segment": "{{this.object.segment}}",
			"class": "{{this.object.class}}",
			"inventoryParentType": "{{this.object.inventoryParentType}}",
			"location": "{{this.object.location}}",
			"product": "{{this.object.product}}"
		}
	},
	"pageInfo": "{{ this.data.query2Alias.pageInfo }}",
	"totalCount": "{{ this.data.query2Alias.totalCount.toString() }}"
}

```

# Special case: Multiple queries with dependencies via API 


This example is a special case if you have a query that depends on another query. This can also be done through WMS API calls. For example, Query1 provides a locationId that you want to pass as a "param" into Query2. You can use multiple transformations to accomplish this goal. In this case, use the following information in the widget definition:

```
{
  "name": "queries[0].fields",
  "values": [
    "query query1($tenantId: String, $locationName: String) { query1Alias:businessObjects( hint: { viewId: \"graph\" } simpleFilter: { tenantId: $tenantId, type: Location } cursorParams: { first: 1 } advancedFilter: { OR: [ { EQUALS: [ { SELECT: \"locationName\", type: STRING } { type: STRING, VALUE: $locationName } ] } { EQUALS: [{ SELECT: \"city\", type: STRING }, { type: STRING, VALUE: $locationName }] } ] } ) { totalCount pageInfo { hasNextPage endCursor } edges { object { id ... on Location { locationName city } } } } }"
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