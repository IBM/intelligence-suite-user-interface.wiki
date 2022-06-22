# Overview
1. [Process](#Process)
1. [Creating a data template](#Creating-a-data-template)
1. [Example walkthrough](#Example-walkthrough)
1. [Special case: multiple queries with dependencies](#Special-case-multiple-queries-with-dependencies)

## Prerequisite Steps
Before getting started, we need to setup GraphQL. Please follow steps mentioned [here](https://github.ibm.com/SC-Shared-Services/planning/wiki/Tutorial-GraphQL-Introspection#steps)

# Process
In order to change the output of the data coming back from an Infohub query, the following steps are conducted:
1. Update the infohub query in the widget definition to use graphql aliasing. If a widget definition includes multiple queries, they should all be included in `queries[0].fields` **unless** there is a dependency between them. If a dependency exists between them, see [this section](https://github.com/IBM/intelligence-suite-user-interface/wiki/UI-Tutorial:-Using-transformations-within-a-widget-definition#Special-case-multiple-queries-with-dependencies).  For more information on graphql aliasing, see [this link](https://dev.to/malroun1/gatsby-tip-on-running-multiple-queries-graphql-aliases-3l55).
![Get ouput from query](https://media.github.ibm.com/user/110770/files/3921e500-67bb-11eb-94af-771c2a5f4782)

2. A data template must be created. This will tell uihub *how* the data should be changed. Test out your template [here](https://selecttransform.github.io/playground/), replacing data with the data that comes back from your infohub query and template with the template you're trying out. You may have to use Chrome to access the link. Note your data template must be of the following form:
```
{
  "errors": ...,
  "totalCount": ...
   "pageInfo": ...
   "results: ...
}
```
![Test out template](https://media.github.ibm.com/user/110770/files/46d76a80-67bb-11eb-965b-81aed82a7114)

3. A new attribute must be added to the widget definition. The widget definition will need a `transformation` attribute of the following form where <TEMPLATE> is the template created in Step 2:
```
        {
            "name": "transformation",
            "values": [
                "<TEMPLATE>"
            ],
            "metaInformation": "widgetOption"
        }
```
![Update/ add transformation property](https://media.github.ibm.com/user/110770/files/5060d280-67bb-11eb-8d4a-bc3d9626b49d)

4. Any data mapping must be updated depending on the query and transformation. See "Example walkthrough" section for more details.
![Update data mapping if needed](https://media.github.ibm.com/user/110770/files/5bb3fe00-67bb-11eb-9db3-dc1513322ed8)

5. Once the widget definition's query[0].fields and transformation attribute have been updated, the UIhub logic will, when processing the widget, check for the `transformation` attribute. If it is there, it will apply the transformation to the data coming back from infohub before displaying the result.

# Creating a data template

We are using the [select transform npm library](https://selecttransform.github.io/site/transform.html) in order to customize the output from infohub queries. In order to make a transformation, you will need to provide a data template. This template is applied to the data coming back from infohub in order to create transformed data output. You can test out your templates here: https://selecttransform.github.io/playground/.

# Example walkthrough

**Situation: The value for the "Days" column should be calculated by `{{now}} - expirationDate` and display days between `now` and `expirationDate` for ICT_INVENTORY_EXPIRED widget.**

Query currently used for this widget:
```
      {
        "name": "queries[0].fields",
        "values": [
          "query InventoryExpired($tenantId: String, $cursorId: String,$now: String, $productNameExpr: BooleanExp!, $categoryExpr: BooleanExp!, $locationCityExpr: BooleanExp!, $locationNameExpr: BooleanExp!, $locationGroupNameExpr: BooleanExp!,  $productSkuExpr: BooleanExp!) { businessObjects(simpleFilter: {tenantId: $tenantId, type: InventoryLot}, advancedFilter: {AND: [{LESS_EQUALS: [{SELECT: \"expirationDate\", type: STRING}, {type: STRING, VALUE: $now}]}, {EQUALS: [{SELECT: \"class\", type: STRING}, {type: STRING, VALUE: \"NEW\"}]}, {EQUALS: [{SELECT: \"segment\", type: STRING}, {type: STRING, VALUE: \"UNSEGMENTED\"}]}, {EQUALS: [{SELECT: \"inventoryParentType\", type: STRING}, {type: STRING, VALUE: \"ONHAND\"}]} $productNameExpr $categoryExpr $locationCityExpr $locationNameExpr $locationGroupNameExpr $productSkuExpr]}, cursorParams: {after: $cursorId, first: 10}, hint: {viewId: \"inventorylotflow\"}) { totalCount pageInfo { hasNextPage endCursor } edges { cursor object { ... on InventoryLot { id location { id locationName } product { id name } quantity quantityUnits expirationDate } } } } }"
        ],
```

current data mapping (does not include the `days` column yet):

<details>  
  <summary>current data mapping (click to expand)</summary>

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

**Step 1: Update the query field  to use graphql aliasing.**

The new query will look like (note the `expiringInventory: businessObjects`):
```
        {
            "name": "queries[0].fields",
            "values": [
                "query ExpiringInventory($tenantId: String $cursorId: String $now: String $locationGroupFilter: BooleanExp! $categoryFilter: BooleanExp!) { **expiringInventory: **businessObjects( advancedFilter: { AND: [ { LESS_EQUALS: [ { SELECT: \"approachingExpirationDate\", type: STRING } { type: STRING, VALUE: $now } ] } { EQUALS: [{ SELECT: \"class\", type: STRING }, { type: STRING, VALUE: \"NEW\" }] } { EQUALS: [ { SELECT: \"segment\", type: STRING } { type: STRING, VALUE: \"UNSEGMENTED\" } ] } { EQUALS: [ { SELECT: \"inventoryParentType\", type: STRING } { type: STRING, VALUE: \"ONHAND\" } ] } { GREATER_THAN: [{ SELECT: \"quantity\", type: STRING }, { type: STRING, VALUE: \"0\" }] } $locationGroupFilter $categoryFilter ] } cursorParams: { after: $cursorId first: 10 sort: [ { fieldPath: \"expirationDate\", order: ASC } { fieldPath: \"product.partNumber\", order: ASC }, { fieldPath: \"location.locationIdentifier\", order: ASC } ] } hint: { viewId: \"inventorylotflow\" } simpleFilter: { tenantId: $tenantId, type: InventoryLot } ) { totalCount pageInfo { hasNextPage endCursor } edges { cursor object { id ... on InventoryLot { product { partNumber name productType } location { locationIdentifier locationName locationType } quantity quantityUnits expirationDate class } } } } }"
            ],
```

**Step 2: Create the template that will be applied to the output data. We will test it out on selectTransform's [playground](https://selecttransform.github.io/playground/) first.** 

This is some sample data that comes back from our infohub query:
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

We find that this template will give us the transformed data we want. Note the value of `days`.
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

The attribute in this case will look like this:

<details>  
  <summary>Example transformation attribute (click to expand)</summary>

```
        {
            "name": "transformation",
            "values": [
                "{ \"errors\": \"{{#? this.errors}}\",  \"totalCount\": 220, \"pageInfo\": \"{{ this.data.expiringInventory.pageInfo}}\",  \"results\": { \"{{#each this.data.expiringInventory.edges}}\": { \"cursor\": \"{{ this.cursor}}\",   \"class\": \"{{ this.object.class}}\", \"expirationDate\": \"{{#? this.object.expirationDate}}\", \"id\": \"{{ this.object.id}}\", \"location\": \"{{ this.object.location}}\", \"product\": \"{{ this.object.product}}\", \"quantity\": \"{{ this.object.quantity}}\", \"quantityUnits\": \"{{ this.object.quantityUnits}}\", \"days\": \"{{Math.floor((new Date((Date.now() - new Date(this.object.expirationDate)))) /(60*60*1000 * 24)) }}\" } } }"
            ],
```
</details>

This will give us a transformed response that looks like:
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
Note that we know have the `days` attribute that we can display in the table.

**Step 4: Now we want to update the dataMapping so that we show the `days` column.**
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

Once the widget definition has updated, you should see your new column with the correct data:
![new column with data](https://media.github.ibm.com/user/110770/files/162d3000-3ef2-11eb-9b67-7ce30fcc3089)


# Widget type specifications
* DATA TABLE WIDGETS: for header values, use {{ totalCount }} instead of {{ metadata.totalCount}} in order for the header to show up properly
* SUMMARY (metrics-v2) WIDGETS: When making transformation, know that the “name” should match the items ’s item[X].name

**IMPORTANT NOTE ABOUT SELECT-TRANSFORM in general**:
selectTransform will NOT include any numeric value 0 in the transformed output, so if we want to show those in a table/summary, we need to make sure it's converted toString in the template like so:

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

# Special case multiple queries with dependencies

Let's say you have a query that is dependent on another query. For example, Query1 provides a `locationId` that you want to pass as a param into Query2. You can use multiple transformations to do this. In this case, you would have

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

Your transformation will then be an array of 2 transformations like so:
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