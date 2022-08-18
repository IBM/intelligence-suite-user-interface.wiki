This wiki will keep a track of all our data explorer page scenarios. This includes all the widgets and corresponding information - Filters, Queries, and widget screenshots.

Our current data explorer page scenarios :

1. [When user first loads up data explorer page](#When-user-first-loads-up-data-explorer-page)
2. [When user conducts a search](#When-user-conducts-a-search)
3. [When selecting Product tab](#When-selecting-Product-tab)
4. [When selecting Inventory tab](#When-selecting-Inventory-tab)
5. [When selecting Shipment tab](#When-selecting-Shipment-tab)
6. [When selecting Order tab](#When-selecting-Order-tab)
7. [When selecting Orderline tab](#When-selecting-Orderline-tab)
8. [When selecting DemandPlan tab](#When-selecting-DemandPlan-tab)
9. [When selecting SupplyPlan tab](#when-selecting-SupplyPlan-tab)
10. [When selecting Organization tab](#When-selecting-Organization-tab)


## When user first loads up data explorer page

<details>  
  
<summary> When user first loads up data explorer page (does NOT use graph for now as suggested by Paul here):</summary>  
 
- GraphQL

```GraphQL

query DataExplorerSearchResults($tenantId: String) {
  countByType: businessObjects(simpleFilter: {tenantId: $tenantId}, advancedFilter: {EXISTS: [{SELECT: "createReceived", type: STRING}]}, aggregationParams: {paginationParams: {first: 20}, dimension: {fieldPath: "type", type: STRING}, reduce: {expression: {fieldPath: "type", operator: COUNT, type: INT}, output: {resultAlias: "TotalObjectsByType", type: INT}}}) {
    totalCount
    aggregationResults {
      dimensionValues {
        name
        value
      }
      values {
        name
        numValue
      }
    }
  }
}

	
```
[DataExplorerSearchResults](https://data.infohub.shared-services-wdc.np.wce.ibm.com/?query=query%20DataExplorerSearchResults(%24tenantId%3A%20String)%20%7B%0A%20%20countByType%3A%20businessObjects(simpleFilter%3A%20%7BtenantId%3A%20%24tenantId%7D%2C%20advancedFilter%3A%20%7BEXISTS%3A%20%5B%7BSELECT%3A%20%22createReceived%22%2C%20type%3A%20STRING%7D%5D%7D%2C%20aggregationParams%3A%20%7BpaginationParams%3A%20%7Bfirst%3A%2020%7D%2C%20dimension%3A%20%7BfieldPath%3A%20%22type%22%2C%20type%3A%20STRING%7D%2C%20reduce%3A%20%7Bexpression%3A%20%7BfieldPath%3A%20%22type%22%2C%20operator%3A%20COUNT%2C%20type%3A%20INT%7D%2C%20output%3A%20%7BresultAlias%3A%20%22TotalObjectsByType%22%2C%20type%3A%20INT%7D%7D%7D)%20%7B%0A%20%20%20%20totalCount%0A%20%20%20%20aggregationResults%20%7B%0A%20%20%20%20%20%20dimensionValues%20%7B%0A%20%20%20%20%20%20%20%20name%0A%20%20%20%20%20%20%20%20value%0A%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20values%20%7B%0A%20%20%20%20%20%20%20%20name%0A%20%20%20%20%20%20%20%20numValue%0A%20%20%20%20%20%20%7D%0A%20%20%20%20%7D%0A%20%20%7D%0A%7D%0A&variables=%7B%0A%20%20%22tenantId%22%3A%20%22006b3ef6-9725-4894-9de5-4cf6713088e6%22%0A%7D)

- Query Params

```javascript
{
  "tenantId": "006b3ef6-9725-4894-9de5-4cf6713088e6"
}
```

- Widget Screenshot  
  /// Placeholder for Screenshot ///

</details>

## When user conducts a search

<details>  
  
<summary> The following are for when the user selects a certain tab. The typeAhead is determined by the results of the searchStrings query. For example, if the user selects an option with an occurrenceFrequenciesByType value of name: 'Product', numValue: 2, then we will look up the fields associated with Product from data-explorer.ts and then construct our typeahead from that. For example, see the next query's typeAhead value.</summary>  
 
- GraphQL

```GraphQL

query DataExplorerSearch($tenantId: String, $searchString: String = "") {
  searchStrings(simpleFilter: {tenantId: $tenantId}, advancedFilter: {AND: [{START_WITH: [{SELECT: "matchingString", type: STRING}, {VALUE: $searchString, type: STRING}]}, {EQUALS: [{SELECT: "type", type: STRING}, {VALUE: "*", type: STRING}]}]}, cursorParams: {first:5, sort: [{fieldPath: "tenantSearchFrequency", order: ASC} {fieldPath: "totalOccurrenceFrequency", order: DESC}]}) {
    pageInfo {
      hasNextPage
      endCursor
    }
    totalCount
    edges {
      object {
        id
        matchedFields
        matchingString
        tenantId
        tenantSearchFrequency
        occurrenceFrequenciesByType { type: name value: numValue }
        totalOccurrenceFrequency
        type
      }
    }
  }
}

```
[DataExplorerSearchResults](https://data.infohub.shared-services-wdc.np.wce.ibm.com/?query=query%20DataExplorerSearch(%24tenantId%3A%20String%2C%20%24searchString%3A%20String)%20%7B%0A%20%20searchStrings(simpleFilter%3A%20%7BtenantId%3A%20%24tenantId%7D%2C%20advancedFilter%3A%20%7BAND%3A%20%5B%7BSTART_WITH%3A%20%5B%7BSELECT%3A%20%22matchingString%22%2C%20type%3A%20STRING%7D%2C%20%7BVALUE%3A%20%24searchString%2C%20type%3A%20STRING%7D%5D%7D%2C%20%7BEQUALS%3A%20%5B%7BSELECT%3A%20%22type%22%2C%20type%3A%20STRING%7D%2C%20%7BVALUE%3A%20%22*%22%2C%20type%3A%20STRING%7D%5D%7D%5D%7D%2C%20cursorParams%3A%20%7Bsort%3A%20%5B%7BfieldPath%3A%20%22tenantSearchFrequency%22%2C%20order%3A%20ASC%7D%5D%7D)%20%7B%0A%20%20%20%20pageInfo%20%7B%0A%20%20%20%20%20%20hasNextPage%0A%20%20%20%20%20%20endCursor%0A%20%20%20%20%7D%0A%20%20%20%20totalCount%0A%20%20%20%20edges%20%7B%0A%20%20%20%20%20%20object%20%7B%0A%20%20%20%20%20%20%20%20id%0A%20%20%20%20%20%20%20%20matchedFields%0A%20%20%20%20%20%20%20%20matchingString%0A%20%20%20%20%20%20%20%20tenantId%0A%20%20%20%20%20%20%20%20tenantSearchFrequency%0A%20%20%20%20%20%20%20%20occurrenceFrequenciesByType%20%7B%0A%20%20%20%20%20%20%20%20%20%20name%0A%20%20%20%20%20%20%20%20%20%20numValue%0A%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%20%20totalOccurrenceFrequency%0A%20%20%20%20%20%20%20%20type%0A%20%20%20%20%20%20%7D%0A%20%20%20%20%7D%0A%20%20%7D%0A%7D&variables=%7B%0A%20%20%22tenantId%22%3A%20%22006b3ef6-9725-4894-9de5-4cf6713088e6%22%2C%0A%20%20%22searchString%22%3A%20%22Alliance%22%0A%7D&operationName=DataExplorerSearch)
- Query Params

```javascript
{
  "tenantId": "006b3ef6-9725-4894-9de5-4cf6713088e6",
  "searchString": "Alliance"
}
```

- Widget Screenshot  
  /// Placeholder for Screenshot ///

</details>

Note: for the following, after a user does a search, `searchFieldsForString` becomes a parameter for the current tab the user is on. searchFieldsForString will always have the searchString field (which is the string the user selected from the search dropdown) AND a fields attribute that changes depending on the object type of the tab.

## When selecting Product tab

<details>  
  
<summary> Product tab's Filter </summary>  
 
- GraphQL

```GraphQL
query ProductFilters($tenantId: String!, $typeAheadFilter: BooleanExp = {CONSTANT_VALUE: true}) {
  PlannerCode: searchStrings(simpleFilter: {type: Product, tenantId: $tenantId}, advancedFilter: {AND: [{EQUALS: [{SELECT: "matchedFields", type: STRING}, {VALUE: "plannerCode", type: STRING}]}, $typeAheadFilter]}, cursorParams: {first: 50, sort: {fieldPath: "matchingString", order: ASC}}) {
    totalCount
    pageInfo {
      hasNextPage
    }
    edges {
      cursor
      object {
        id: matchingString
        name: matchingString
      }
    }
  }
  Category: searchStrings(simpleFilter: {type: Catalog, tenantId: $tenantId}, advancedFilter: {AND: [{EQUALS: [{SELECT: "matchedFields", type: STRING}, {VALUE: "name", type: STRING}]}, $typeAheadFilter]}, cursorParams: {first: 50, sort: {fieldPath: "matchingString", order: ASC}}) {
    totalCount
    pageInfo {
      hasNextPage
    }
    edges {
      cursor
      object {
        id: matchingString
        name: matchingString
      }
    }
  }
  Status: searchStrings(simpleFilter: {type: Product, tenantId: $tenantId}, advancedFilter: {AND: [{EQUALS: [{SELECT: "matchedFields", type: STRING}, {VALUE: "status", type: STRING}]}, $typeAheadFilter]}, cursorParams: {first: 50, sort: {fieldPath: "matchingString", order: ASC}}) {
    totalCount
    pageInfo {
      hasNextPage
    }
    edges {
      cursor
      object {
        id: matchingString
        name: matchingString
      }
    }
  }
  ProductType: searchStrings(simpleFilter: {type: Product, tenantId: $tenantId}, advancedFilter: {AND: [{EQUALS: [{SELECT: "matchedFields", type: STRING}, {VALUE: "productType", type: STRING}]}, $typeAheadFilter]}, cursorParams: {first: 50, sort: {fieldPath: "matchingString", order: ASC}}) {
    totalCount
    pageInfo {
      hasNextPage
    }
    edges {
      cursor
      object {
        id: matchingString
        name: matchingString
      }
    }
  }
}

```
[ProductFilters](https://data.infohub.shared-services-wdc.np.wce.ibm.com/?query=query%20ProductFilters(%24tenantId%3A%20String!%2C%20%24typeAheadFilter%3A%20BooleanExp%20%3D%20%7BCONSTANT_VALUE%3A%20true%7D)%20%7B%0A%20%20PlannerCode%3A%20searchStrings(simpleFilter%3A%20%7Btype%3A%20Product%2C%20tenantId%3A%20%24tenantId%7D%2C%20advancedFilter%3A%20%7BAND%3A%20%5B%7BEQUALS%3A%20%5B%7BSELECT%3A%20%22matchedFields%22%2C%20type%3A%20STRING%7D%2C%20%7BVALUE%3A%20%22plannerCode%22%2C%20type%3A%20STRING%7D%5D%7D%2C%20%24typeAheadFilter%5D%7D%2C%20cursorParams%3A%20%7Bfirst%3A%2050%2C%20sort%3A%20%7BfieldPath%3A%20%22matchingString%22%2C%20order%3A%20ASC%7D%7D)%20%7B%0A%20%20%20%20totalCount%0A%20%20%20%20pageInfo%20%7B%0A%20%20%20%20%20%20hasNextPage%0A%20%20%20%20%7D%0A%20%20%20%20edges%20%7B%0A%20%20%20%20%20%20cursor%0A%20%20%20%20%20%20object%20%7B%0A%20%20%20%20%20%20%20%20id%3A%20matchingString%0A%20%20%20%20%20%20%20%20name%3A%20matchingString%0A%20%20%20%20%20%20%7D%0A%20%20%20%20%7D%0A%20%20%7D%0A%20%20Category%3A%20searchStrings(simpleFilter%3A%20%7Btype%3A%20Catalog%2C%20tenantId%3A%20%24tenantId%7D%2C%20advancedFilter%3A%20%7BAND%3A%20%5B%7BEQUALS%3A%20%5B%7BSELECT%3A%20%22matchedFields%22%2C%20type%3A%20STRING%7D%2C%20%7BVALUE%3A%20%22name%22%2C%20type%3A%20STRING%7D%5D%7D%2C%20%24typeAheadFilter%5D%7D%2C%20cursorParams%3A%20%7Bfirst%3A%2050%2C%20sort%3A%20%7BfieldPath%3A%20%22matchingString%22%2C%20order%3A%20ASC%7D%7D)%20%7B%0A%20%20%20%20totalCount%0A%20%20%20%20pageInfo%20%7B%0A%20%20%20%20%20%20hasNextPage%0A%20%20%20%20%7D%0A%20%20%20%20edges%20%7B%0A%20%20%20%20%20%20cursor%0A%20%20%20%20%20%20object%20%7B%0A%20%20%20%20%20%20%20%20id%3A%20matchingString%0A%20%20%20%20%20%20%20%20name%3A%20matchingString%0A%20%20%20%20%20%20%7D%0A%20%20%20%20%7D%0A%20%20%7D%0A%20%20Status%3A%20searchStrings(simpleFilter%3A%20%7Btype%3A%20Product%2C%20tenantId%3A%20%24tenantId%7D%2C%20advancedFilter%3A%20%7BAND%3A%20%5B%7BEQUALS%3A%20%5B%7BSELECT%3A%20%22matchedFields%22%2C%20type%3A%20STRING%7D%2C%20%7BVALUE%3A%20%22status%22%2C%20type%3A%20STRING%7D%5D%7D%2C%20%24typeAheadFilter%5D%7D%2C%20cursorParams%3A%20%7Bfirst%3A%2050%2C%20sort%3A%20%7BfieldPath%3A%20%22matchingString%22%2C%20order%3A%20ASC%7D%7D)%20%7B%0A%20%20%20%20totalCount%0A%20%20%20%20pageInfo%20%7B%0A%20%20%20%20%20%20hasNextPage%0A%20%20%20%20%7D%0A%20%20%20%20edges%20%7B%0A%20%20%20%20%20%20cursor%0A%20%20%20%20%20%20object%20%7B%0A%20%20%20%20%20%20%20%20id%3A%20matchingString%0A%20%20%20%20%20%20%20%20name%3A%20matchingString%0A%20%20%20%20%20%20%7D%0A%20%20%20%20%7D%0A%20%20%7D%0A%20%20ProductType%3A%20searchStrings(simpleFilter%3A%20%7Btype%3A%20Product%2C%20tenantId%3A%20%24tenantId%7D%2C%20advancedFilter%3A%20%7BAND%3A%20%5B%7BEQUALS%3A%20%5B%7BSELECT%3A%20%22matchedFields%22%2C%20type%3A%20STRING%7D%2C%20%7BVALUE%3A%20%22productType%22%2C%20type%3A%20STRING%7D%5D%7D%2C%20%24typeAheadFilter%5D%7D%2C%20cursorParams%3A%20%7Bfirst%3A%2050%2C%20sort%3A%20%7BfieldPath%3A%20%22matchingString%22%2C%20order%3A%20ASC%7D%7D)%20%7B%0A%20%20%20%20totalCount%0A%20%20%20%20pageInfo%20%7B%0A%20%20%20%20%20%20hasNextPage%0A%20%20%20%20%7D%0A%20%20%20%20edges%20%7B%0A%20%20%20%20%20%20cursor%0A%20%20%20%20%20%20object%20%7B%0A%20%20%20%20%20%20%20%20id%3A%20matchingString%0A%20%20%20%20%20%20%20%20name%3A%20matchingString%0A%20%20%20%20%20%20%7D%0A%20%20%20%20%7D%0A%20%20%7D%0A%7D%0A&variables=%7B%0A%20%20%22tenantId%22%3A%20%22a5de4a1b-d963-4158-9776-2c56786a7e2a%22%2C%0A%20%20%20%22typeAheadFilter%22%3A%20%7B%0A%20%20%20%20%22OR%22%3A%20%5B%0A%20%20%20%20%20%20%7B%0A%20%20%20%20%20%20%20%22EQUALS%22%3A%20%5B%0A%20%20%20%20%20%20%20%20%7B%0A%20%20%20%20%20%20%20%20%20%20%22SELECT%22%3A%20%22matchingString%22%2C%0A%20%20%20%20%20%20%20%20%20%20%22type%22%3A%20%22STRING%22%0A%20%20%20%20%20%20%20%20%7D%2C%0A%20%20%20%20%20%20%20%20%7B%0A%20%20%20%20%20%20%20%20%20%20%22VALUE%22%3A%20%22Mechanicals%22%2C%0A%20%20%20%20%20%20%20%20%20%20%22type%22%3A%20%22STRING%22%0A%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%5D%0A%20%20%20%20%7D%0A%20%20%20%5D%0A%20%20%7D%0A%7D)
- Query Params

```javascript
 {
  "tenantId": "a5de4a1b-d963-4158-9776-2c56786a7e2a",
   "typeAheadFilter": {
    "OR": [
      {
       "EQUALS": [
        {
          "SELECT": "matchingString",
          "type": "STRING"
        },
        {
          "VALUE": "Mechanicals",
          "type": "STRING"
        }
      ]
    }
   ]
  }
}

```

- Widget Screenshot  
  /// Placeholder for Screenshot ///

</details>


<details>  
  
<summary> When selecting Product tab </summary>  
 
- GraphQL

```GraphQL

query ProductSearchResults($tenantId:String,$searchFieldsForString:SearchFieldsForStringInput,$cursorId:String,$pageLength:Int=20,$sortBy:String="id",$sortOrder:SortOrder=DESC,$plannerCodeFilter:BooleanExp={CONSTANT_VALUE:true},$categoryFilter:BooleanExp={CONSTANT_VALUE:true},$statusFilter:BooleanExp={CONSTANT_VALUE:true},$productTypeFilter:BooleanExp={CONSTANT_VALUE:true}){productSearchResults:businessObjects(hint:{viewId:"graph"},simpleFilter:{type:Product,tenantId:$tenantId,searchFieldsForString:$searchFieldsForString},advancedFilter:{AND:[$plannerCodeFilter,$categoryFilter,$statusFilter,$productTypeFilter,{EXISTS:[{SELECT:"createReceived",type:STRING}]}]},cursorParams:{first:$pageLength,after:$cursorId,sort:{fieldPath:$sortBy,order:$sortOrder}}){totalCount pageInfo{hasNextPage endCursor}edges{cursor object{...on Product{createReceived id name partNumber productType category{name}status plannerCode value valueCurrency}}}}}

```
[ProductSearchResults](https://data.infohub.shared-services-wdc.np.wce.ibm.com/?query=query%20ProductSearchResults(%24tenantId%3A%20String%2C%20%24searchFieldsForString%3A%20SearchFieldsForStringInput%2C%20%24cursorId%3A%20String%2C%20%24pageLength%3A%20Int%20%3D%2020%2C%20%24sortBy%3A%20String%20%3D%20%22id%22%2C%20%24sortOrder%3A%20SortOrder%20%3D%20DESC%2C%20%24plannerCodeFilter%3A%20BooleanExp%20%3D%20%7BCONSTANT_VALUE%3A%20true%7D%2C%20%24categoryFilter%3A%20BooleanExp%20%3D%20%7BCONSTANT_VALUE%3A%20true%7D%2C%20%24statusFilter%3A%20BooleanExp%20%3D%20%7BCONSTANT_VALUE%3A%20true%7D%2C%20%24productTypeFilter%3A%20BooleanExp%20%3D%20%7BCONSTANT_VALUE%3A%20true%7D)%20%7B%0A%20%20productSearchResults%3A%20businessObjects(hint%3A%20%7BviewId%3A%20%22graph%22%7D%2C%20simpleFilter%3A%20%7Btype%3A%20Product%2C%20tenantId%3A%20%24tenantId%2C%20searchFieldsForString%3A%20%24searchFieldsForString%7D%2C%20advancedFilter%3A%20%7BAND%3A%20%5B%24plannerCodeFilter%2C%20%24categoryFilter%2C%20%24statusFilter%2C%20%24productTypeFilter%2C%20%20%7B%20EXISTS%3A%20%5B%20%7B%20SELECT%3A%20%20%22createReceived%22%2C%20type%3A%20STRING%20%7D%20%5D%20%7D%20%20%20%5D%7D%2C%20cursorParams%3A%20%7Bfirst%3A%20%24pageLength%2C%20after%3A%20%24cursorId%2C%20sort%3A%20%7BfieldPath%3A%20%24sortBy%2C%20order%3A%20%24sortOrder%7D%7D)%20%7B%0A%20%20%20%20totalCount%0A%20%20%20%20pageInfo%20%7B%0A%20%20%20%20%20%20hasNextPage%0A%20%20%20%20%20%20endCursor%0A%20%20%20%20%7D%0A%20%20%20%20edges%20%7B%0A%20%20%20%20%20%20cursor%0A%20%20%20%20%20%20object%20%7B%0A%20%20%20%20%20%20%20%20...%20on%20Product%20%7B%0A%20%20%20%20%20%20%20%20%20%20createReceived%0A%20%20%20%20%20%20%20%20%20%20id%0A%20%20%20%20%20%20%20%20%20%20name%0A%20%20%20%20%20%20%20%20%20%20partNumber%0A%20%20%20%20%20%20%20%20%20%20productType%0A%20%20%20%20%20%20%20%20%20%20category%20%7B%0A%20%20%20%20%20%20%20%20%20%20%20%20name%0A%20%20%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%20%20%20%20status%0A%20%20%20%20%20%20%20%20%20%20plannerCode%0A%20%20%20%20%20%20%20%20%20%20value%0A%20%20%20%20%20%20%20%20%20%20valueCurrency%0A%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%7D%0A%20%20%20%20%7D%0A%20%20%7D%0A%7D%0A&operationName=ProductSearchResults&variables=%7B%0A%20%20%22tenantId%22%3A%20%22e4883d84-4397-4cbd-9772-8a6bdafc18d6%22%2C%0A%20%20%22sortOrder%22%3A%20%22DESC%22%2C%0A%20%20%22pageLength%22%3A%2050%0A%7D)
- Query Params

```javascript
{
  "tenantId": "a5de4a1b-d963-4158-9776-2c56786a7e2a",
    "searchStrings": { 
    "fields": ["name", "partNumber", "category.name", "plannerCode", "product.name", "line.name", "brand.name", "product.plannerCode"]
    "searchString": "LightTree Plant 1 Birmingham"
  }
}

```

- Widget Screenshot  
  /// Placeholder for Screenshot ///

</details>

## When selecting Inventory tab

<details>  
  
<summary> Inventory tab's Filter </summary>  
 
- GraphQL

```GraphQL
query InventoryFilters($tenantId: String!, $typeAheadFilter: BooleanExp = {CONSTANT_VALUE: true}) {
  InventoryPlannerCode: searchStrings(simpleFilter: {type: Inventory, tenantId: $tenantId}, advancedFilter: {AND: [{EQUALS: [{SELECT: "matchedFields", type: STRING}, {VALUE: "plannerCode", type: STRING}]}, $typeAheadFilter]}, cursorParams: {first: 50, sort: {fieldPath: "matchingString", order: ASC}}) {
    totalCount
    pageInfo {
      hasNextPage
    }
    edges {
      cursor
      object {
        id: matchingString
        name: matchingString
      }
    }
  }
  ProductPlannerCode: searchStrings(simpleFilter: {type: Product, tenantId: $tenantId}, advancedFilter: {AND: [{EQUALS: [{SELECT: "matchedFields", type: STRING}, {VALUE: "plannerCode", type: STRING}]}, $typeAheadFilter]}, cursorParams: {first: 50, sort: {fieldPath: "matchingString", order: ASC}}) {
    totalCount
    pageInfo {
      hasNextPage
    }
    edges {
      cursor
      object {
        id: matchingString
        name: matchingString
      }
    }
  }
  ProductCategory: searchStrings(simpleFilter: {type: Catalog, tenantId: $tenantId}, advancedFilter: {AND: [{EQUALS: [{SELECT: "matchedFields", type: STRING}, {VALUE: "name", type: STRING}]}, $typeAheadFilter]}, cursorParams: {first: 50, sort: {fieldPath: "matchingString", order: ASC}}) {
    totalCount
    pageInfo {
      hasNextPage
    }
    edges {
      cursor
      object {
        id: matchingString
        name: matchingString
      }
    }
  }
  LocationName: searchStrings(simpleFilter: {type: Location, tenantId: $tenantId}, advancedFilter: {AND: [{EQUALS: [{SELECT: "matchedFields", type: STRING}, {VALUE: "locationName", type: STRING}]}, $typeAheadFilter]}, cursorParams: {first: 50, sort: {fieldPath: "matchingString", order: ASC}}) {
    totalCount
    pageInfo {
      hasNextPage
    }
    edges {
      cursor
      object {
        id: matchingString
        name: matchingString
      }
    }
  }
  LocationIdentifier: searchStrings(simpleFilter: {type: Location, tenantId: $tenantId}, advancedFilter: {AND: [{EQUALS: [{SELECT: "matchedFields", type: STRING}, {VALUE: "locationIdentifier", type: STRING}]}, $typeAheadFilter]}, cursorParams: {first: 50, sort: {fieldPath: "matchingString", order: ASC}}) {
    totalCount
    pageInfo {
      hasNextPage
    }
    edges {
      cursor
      object {
        id: matchingString
        name: matchingString
      }
    }
  }
  InventoryType: searchStrings(simpleFilter: {type: Inventory, tenantId: $tenantId}, advancedFilter: {AND: [{EQUALS: [{SELECT: "matchedFields", type: STRING}, {VALUE: "inventoryType", type: STRING}]}, $typeAheadFilter]}, cursorParams: {first: 50, sort: {fieldPath: "matchingString", order: ASC}}) {
    totalCount
    pageInfo {
      hasNextPage
    }
    edges {
      cursor
      object {
        id: matchingString
        name: matchingString
      }
    }
  }
}


```
[ProductFilters](https://data.infohub.shared-services-wdc.np.wce.ibm.com/?query=query%20InventoryFilters(%24tenantId%3A%20String!%2C%20%24typeAheadFilter%3A%20BooleanExp%20%3D%20%7BCONSTANT_VALUE%3A%20true%7D)%20%7B%0A%20%20InventoryPlannerCode%3A%20searchStrings(simpleFilter%3A%20%7Btype%3A%20Inventory%2C%20tenantId%3A%20%24tenantId%7D%2C%20advancedFilter%3A%20%7BAND%3A%20%5B%7BEQUALS%3A%20%5B%7BSELECT%3A%20%22matchedFields%22%2C%20type%3A%20STRING%7D%2C%20%7BVALUE%3A%20%22plannerCode%22%2C%20type%3A%20STRING%7D%5D%7D%2C%20%24typeAheadFilter%5D%7D%2C%20cursorParams%3A%20%7Bfirst%3A%2050%2C%20sort%3A%20%7BfieldPath%3A%20%22matchingString%22%2C%20order%3A%20ASC%7D%7D)%20%7B%0A%20%20%20%20totalCount%0A%20%20%20%20pageInfo%20%7B%0A%20%20%20%20%20%20hasNextPage%0A%20%20%20%20%7D%0A%20%20%20%20edges%20%7B%0A%20%20%20%20%20%20cursor%0A%20%20%20%20%20%20object%20%7B%0A%20%20%20%20%20%20%20%20id%3A%20matchingString%0A%20%20%20%20%20%20%20%20name%3A%20matchingString%0A%20%20%20%20%20%20%7D%0A%20%20%20%20%7D%0A%20%20%7D%0A%20%20ProductPlannerCode%3A%20searchStrings(simpleFilter%3A%20%7Btype%3A%20Product%2C%20tenantId%3A%20%24tenantId%7D%2C%20advancedFilter%3A%20%7BAND%3A%20%5B%7BEQUALS%3A%20%5B%7BSELECT%3A%20%22matchedFields%22%2C%20type%3A%20STRING%7D%2C%20%7BVALUE%3A%20%22plannerCode%22%2C%20type%3A%20STRING%7D%5D%7D%2C%20%24typeAheadFilter%5D%7D%2C%20cursorParams%3A%20%7Bfirst%3A%2050%2C%20sort%3A%20%7BfieldPath%3A%20%22matchingString%22%2C%20order%3A%20ASC%7D%7D)%20%7B%0A%20%20%20%20totalCount%0A%20%20%20%20pageInfo%20%7B%0A%20%20%20%20%20%20hasNextPage%0A%20%20%20%20%7D%0A%20%20%20%20edges%20%7B%0A%20%20%20%20%20%20cursor%0A%20%20%20%20%20%20object%20%7B%0A%20%20%20%20%20%20%20%20id%3A%20matchingString%0A%20%20%20%20%20%20%20%20name%3A%20matchingString%0A%20%20%20%20%20%20%7D%0A%20%20%20%20%7D%0A%20%20%7D%0A%20%20ProductCategory%3A%20searchStrings(simpleFilter%3A%20%7Btype%3A%20Catalog%2C%20tenantId%3A%20%24tenantId%7D%2C%20advancedFilter%3A%20%7BAND%3A%20%5B%7BEQUALS%3A%20%5B%7BSELECT%3A%20%22matchedFields%22%2C%20type%3A%20STRING%7D%2C%20%7BVALUE%3A%20%22name%22%2C%20type%3A%20STRING%7D%5D%7D%2C%20%24typeAheadFilter%5D%7D%2C%20cursorParams%3A%20%7Bfirst%3A%2050%2C%20sort%3A%20%7BfieldPath%3A%20%22matchingString%22%2C%20order%3A%20ASC%7D%7D)%20%7B%0A%20%20%20%20totalCount%0A%20%20%20%20pageInfo%20%7B%0A%20%20%20%20%20%20hasNextPage%0A%20%20%20%20%7D%0A%20%20%20%20edges%20%7B%0A%20%20%20%20%20%20cursor%0A%20%20%20%20%20%20object%20%7B%0A%20%20%20%20%20%20%20%20id%3A%20matchingString%0A%20%20%20%20%20%20%20%20name%3A%20matchingString%0A%20%20%20%20%20%20%7D%0A%20%20%20%20%7D%0A%20%20%7D%0A%20%20LocationName%3A%20searchStrings(simpleFilter%3A%20%7Btype%3A%20Location%2C%20tenantId%3A%20%24tenantId%7D%2C%20advancedFilter%3A%20%7BAND%3A%20%5B%7BEQUALS%3A%20%5B%7BSELECT%3A%20%22matchedFields%22%2C%20type%3A%20STRING%7D%2C%20%7BVALUE%3A%20%22locationName%22%2C%20type%3A%20STRING%7D%5D%7D%2C%20%24typeAheadFilter%5D%7D%2C%20cursorParams%3A%20%7Bfirst%3A%2050%2C%20sort%3A%20%7BfieldPath%3A%20%22matchingString%22%2C%20order%3A%20ASC%7D%7D)%20%7B%0A%20%20%20%20totalCount%0A%20%20%20%20pageInfo%20%7B%0A%20%20%20%20%20%20hasNextPage%0A%20%20%20%20%7D%0A%20%20%20%20edges%20%7B%0A%20%20%20%20%20%20cursor%0A%20%20%20%20%20%20object%20%7B%0A%20%20%20%20%20%20%20%20id%3A%20matchingString%0A%20%20%20%20%20%20%20%20name%3A%20matchingString%0A%20%20%20%20%20%20%7D%0A%20%20%20%20%7D%0A%20%20%7D%0A%20%20LocationIdentifier%3A%20searchStrings(simpleFilter%3A%20%7Btype%3A%20Location%2C%20tenantId%3A%20%24tenantId%7D%2C%20advancedFilter%3A%20%7BAND%3A%20%5B%7BEQUALS%3A%20%5B%7BSELECT%3A%20%22matchedFields%22%2C%20type%3A%20STRING%7D%2C%20%7BVALUE%3A%20%22locationIdentifier%22%2C%20type%3A%20STRING%7D%5D%7D%2C%20%24typeAheadFilter%5D%7D%2C%20cursorParams%3A%20%7Bfirst%3A%2050%2C%20sort%3A%20%7BfieldPath%3A%20%22matchingString%22%2C%20order%3A%20ASC%7D%7D)%20%7B%0A%20%20%20%20totalCount%0A%20%20%20%20pageInfo%20%7B%0A%20%20%20%20%20%20hasNextPage%0A%20%20%20%20%7D%0A%20%20%20%20edges%20%7B%0A%20%20%20%20%20%20cursor%0A%20%20%20%20%20%20object%20%7B%0A%20%20%20%20%20%20%20%20id%3A%20matchingString%0A%20%20%20%20%20%20%20%20name%3A%20matchingString%0A%20%20%20%20%20%20%7D%0A%20%20%20%20%7D%0A%20%20%7D%0A%20%20InventoryType%3A%20searchStrings(simpleFilter%3A%20%7Btype%3A%20Inventory%2C%20tenantId%3A%20%24tenantId%7D%2C%20advancedFilter%3A%20%7BAND%3A%20%5B%7BEQUALS%3A%20%5B%7BSELECT%3A%20%22matchedFields%22%2C%20type%3A%20STRING%7D%2C%20%7BVALUE%3A%20%22inventoryType%22%2C%20type%3A%20STRING%7D%5D%7D%2C%20%24typeAheadFilter%5D%7D%2C%20cursorParams%3A%20%7Bfirst%3A%2050%2C%20sort%3A%20%7BfieldPath%3A%20%22matchingString%22%2C%20order%3A%20ASC%7D%7D)%20%7B%0A%20%20%20%20totalCount%0A%20%20%20%20pageInfo%20%7B%0A%20%20%20%20%20%20hasNextPage%0A%20%20%20%20%7D%0A%20%20%20%20edges%20%7B%0A%20%20%20%20%20%20cursor%0A%20%20%20%20%20%20object%20%7B%0A%20%20%20%20%20%20%20%20id%3A%20matchingString%0A%20%20%20%20%20%20%20%20name%3A%20matchingString%0A%20%20%20%20%20%20%7D%0A%20%20%20%20%7D%0A%20%20%7D%0A%7D%0A&variables=%7B%0A%20%20%22tenantId%22%3A%20%22a5de4a1b-d963-4158-9776-2c56786a7e2a%22%2C%0A%20%20%20%22typeAheadFilter%22%3A%20%7B%0A%20%20%20%20%22OR%22%3A%20%5B%0A%20%20%20%20%20%20%7B%0A%20%20%20%20%20%20%20%22EQUALS%22%3A%20%5B%0A%20%20%20%20%20%20%20%20%7B%0A%20%20%20%20%20%20%20%20%20%20%22SELECT%22%3A%20%22matchingString%22%2C%0A%20%20%20%20%20%20%20%20%20%20%22type%22%3A%20%22STRING%22%0A%20%20%20%20%20%20%20%20%7D%2C%0A%20%20%20%20%20%20%20%20%7B%0A%20%20%20%20%20%20%20%20%20%20%22VALUE%22%3A%20%22Mechanicals%22%2C%0A%20%20%20%20%20%20%20%20%20%20%22type%22%3A%20%22STRING%22%0A%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%5D%0A%20%20%20%20%7D%0A%20%20%20%5D%0A%20%20%7D%0A%7D)
- Query Params

```javascript
 {
  "tenantId": "a5de4a1b-d963-4158-9776-2c56786a7e2a",
   "typeAheadFilter": {
    "OR": [
      {
       "EQUALS": [
        {
          "SELECT": "matchingString",
          "type": "STRING"
        },
        {
          "VALUE": "Mechanicals",
          "type": "STRING"
        }
      ]
    }
   ]
  }
}

```

- Widget Screenshot  
  /// Placeholder for Screenshot ///

</details>


<details>  
  
<summary>When selecting Inventory tab</summary>  
 
- GraphQL

```GraphQL

query InventorySearchResults($tenantId:String,$searchFieldsForString:SearchFieldsForStringInput,$cursorId:String,$pageLength:Int=20,$sortBy:String="id",$sortOrder:SortOrder=DESC,$inventoryPlannerCodeFilter:BooleanExp={CONSTANT_VALUE:true},$productPlannerCodeFilter:BooleanExp={CONSTANT_VALUE:true},$productCategoryFilter:BooleanExp={CONSTANT_VALUE:true},$locationNameFilter:BooleanExp={CONSTANT_VALUE:true},$locationIDFilter:BooleanExp={CONSTANT_VALUE:true},$inventoryTypeFilter:BooleanExp={CONSTANT_VALUE:true}){inventorySearchResults:businessObjects(hint:{viewId:"graph"},simpleFilter:{type:Inventory,tenantId:$tenantId,searchFieldsForString:$searchFieldsForString},advancedFilter:{AND:[$inventoryPlannerCodeFilter,$productPlannerCodeFilter,$productCategoryFilter,$locationNameFilter,$locationIDFilter,$inventoryTypeFilter,{EXISTS:[{SELECT:"createReceived",type:STRING}]}]},cursorParams:{first:$pageLength,after:$cursorId,sort:{fieldPath:$sortBy,order:$sortOrder}}){totalCount pageInfo{hasNextPage endCursor}edges{cursor object{...on Inventory{id createReceived inventoryType location{locationName locationIdentifier}quantity quantityUnits daysOfSupplyBelowLowerThreshold quantityBelowLowerThreshold daysOfSupplyAboveUpperThreshold quantityAboveUpperThreshold velocityCode daysOfSupply value valueCurrency plannerCode product{status name partNumber plannerCode category{name}}}}}}}

```
[InventorySearchResults](https://data.infohub.shared-services-wdc.np.wce.ibm.com/?query=query%20InventorySearchResults(%24tenantId%3A%20String%2C%20%24searchFieldsForString%3A%20SearchFieldsForStringInput%2C%20%24cursorId%3A%20String%2C%20%24pageLength%3A%20Int%20%3D%2020%2C%20%24sortBy%3A%20String%20%3D%20%22id%22%2C%20%24sortOrder%3A%20SortOrder%20%3D%20DESC%2C%20%24inventoryPlannerCodeFilter%3A%20BooleanExp%20%3D%20%7BCONSTANT_VALUE%3A%20true%7D%2C%20%24productPlannerCodeFilter%3A%20BooleanExp%20%3D%20%7BCONSTANT_VALUE%3A%20true%7D%2C%20%24productCategoryFilter%3A%20BooleanExp%20%3D%20%7BCONSTANT_VALUE%3A%20true%7D%2C%20%24locationNameFilter%3A%20BooleanExp%20%3D%20%7BCONSTANT_VALUE%3A%20true%7D%2C%20%24locationIDFilter%3A%20BooleanExp%20%3D%20%7BCONSTANT_VALUE%3A%20true%7D%2C%20%24inventoryTypeFilter%3A%20BooleanExp%20%3D%20%7BCONSTANT_VALUE%3A%20true%7D)%20%7B%0A%20%20inventorySearchResults%3A%20businessObjects(hint%3A%20%7BviewId%3A%20%22graph%22%7D%2C%20simpleFilter%3A%20%7Btype%3A%20Inventory%2C%20tenantId%3A%20%24tenantId%2C%20searchFieldsForString%3A%20%24searchFieldsForString%7D%2C%20advancedFilter%3A%20%7BAND%3A%20%5B%24inventoryPlannerCodeFilter%2C%20%24productPlannerCodeFilter%2C%20%24productCategoryFilter%2C%20%24locationNameFilter%2C%20%24locationIDFilter%2C%20%24inventoryTypeFilter%2C%20%7BEXISTS%3A%20%5B%7BSELECT%3A%20%22createReceived%22%2C%20type%3A%20STRING%7D%5D%7D%5D%7D%2C%20cursorParams%3A%20%7Bfirst%3A%20%24pageLength%2C%20after%3A%20%24cursorId%2C%20sort%3A%20%7BfieldPath%3A%20%24sortBy%2C%20order%3A%20%24sortOrder%7D%7D)%20%7B%0A%20%20%20%20totalCount%0A%20%20%20%20pageInfo%20%7B%0A%20%20%20%20%20%20hasNextPage%0A%20%20%20%20%20%20endCursor%0A%20%20%20%20%7D%0A%20%20%20%20edges%20%7B%0A%20%20%20%20%20%20cursor%0A%20%20%20%20%20%20object%20%7B%0A%20%20%20%20%20%20%20%20...%20on%20Inventory%20%7B%0A%20%20%20%20%20%20%20%20%20%20id%0A%20%20%20%20%20%20%20%20%20%20createReceived%0A%20%20%20%20%20%20%20%20%20%20inventoryType%0A%20%20%20%20%20%20%20%20%20%20location%20%7B%0A%20%20%20%20%20%20%20%20%20%20%20%20locationName%0A%20%20%20%20%20%20%20%20%20%20%20%20locationIdentifier%0A%20%20%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%20%20%20%20quantity%0A%20%20%20%20%20%20%20%20%20%20quantityUnits%0A%20%20%20%20%20%20%20%20%20%20daysOfSupplyBelowLowerThreshold%0A%20%20%20%20%20%20%20%20%20%20quantityBelowLowerThreshold%0A%20%20%20%20%20%20%20%20%20%20daysOfSupplyAboveUpperThreshold%0A%20%20%20%20%20%20%20%20%20%20quantityAboveUpperThreshold%0A%20%20%20%20%20%20%20%20%20%20velocityCode%0A%20%20%20%20%20%20%20%20%20%20daysOfSupply%0A%20%20%20%20%20%20%20%20%20%20value%0A%20%20%20%20%20%20%20%20%20%20valueCurrency%0A%20%20%20%20%20%20%20%20%20%20plannerCode%0A%20%20%20%20%20%20%20%20%20%20product%20%7B%0A%20%20%20%20%20%20%20%20%20%20%20%20status%0A%20%20%20%20%20%20%20%20%20%20%20%20name%0A%20%20%20%20%20%20%20%20%20%20%20%20partNumber%0A%20%20%20%20%20%20%20%20%20%20%20%20plannerCode%0A%20%20%20%20%20%20%20%20%20%20%20%20category%20%7B%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20name%0A%20%20%20%20%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%7D%0A%20%20%20%20%7D%0A%20%20%7D%0A%7D%0A&variables=%7B%0A%20%20%22tenantId%22%3A%20%22a5de4a1b-d963-4158-9776-2c56786a7e2a%22%2C%0A%20%20%22sortOrder%22%3A%20%22DESC%22%0A%7D)
- Query Params

```javascript
{
  "tenantId": "a5de4a1b-d963-4158-9776-2c56786a7e2a",
  "sortOrder": "DESC",
  "searchStrings": { 
    "fields": ["location.locationIdentifier", "product.partNumber", "product.category.name", "product.plannerCode", "product.name", "location.name", "locationGroup.locationGroupName", "locationGroup.locationGroupIdentifier"]
    "searchString": "LightTree Plant 1 Birmingham"
  }
}
```

- Widget Screenshot  
  /// Placeholder for Screenshot ///

</details>

## When selecting Shipment tab

<details>  
  
<summary> Shipment tab's Filter </summary>  
 
- GraphQL

```GraphQL
query ShipmentFilters($tenantId: String!, $typeAheadFilter: BooleanExp = {CONSTANT_VALUE: true}) {
  CustomerName: searchStrings(simpleFilter: {type: Organization, tenantId: $tenantId}, advancedFilter: {AND: [{EQUALS: [{SELECT: "matchedFields", type: STRING}, {VALUE: "name", type: STRING}]}, $typeAheadFilter]}, cursorParams: {first: 50, sort: {fieldPath: "matchingString", order: ASC}}) {
    totalCount
    pageInfo {
      hasNextPage
    }
    edges {
      cursor
      object {
        id: matchingString
        name: matchingString
      }
    }
  }
  CustomerIdentifier: searchStrings(simpleFilter: {type: Organization, tenantId: $tenantId}, advancedFilter: {AND: [{EQUALS: [{SELECT: "matchedFields", type: STRING}, {VALUE: "organizationIdentifier", type: STRING}]}, $typeAheadFilter]}, cursorParams: {first: 50, sort: {fieldPath: "matchingString", order: ASC}}) {
    totalCount
    pageInfo {
      hasNextPage
    }
    edges {
      cursor
      object {
        id: matchingString
        name: matchingString
      }
    }
  }
  SupplierName: searchStrings(simpleFilter: {type: Organization, tenantId: $tenantId}, advancedFilter: {AND: [{EQUALS: [{SELECT: "matchedFields", type: STRING}, {VALUE: "name", type: STRING}]}, $typeAheadFilter]}, cursorParams: {first: 50, sort: {fieldPath: "matchingString", order: ASC}}) {
    totalCount
    pageInfo {
      hasNextPage
    }
    edges {
      cursor
      object {
        id: matchingString
        name: matchingString
      }
    }
  }
  SupplierIdentifier: searchStrings(simpleFilter: {type: Organization, tenantId: $tenantId}, advancedFilter: {AND: [{EQUALS: [{SELECT: "matchedFields", type: STRING}, {VALUE: "organizationIdentifier", type: STRING}]}, $typeAheadFilter]}, cursorParams: {first: 50, sort: {fieldPath: "matchingString", order: ASC}}) {
    totalCount
    pageInfo {
      hasNextPage
    }
    edges {
      cursor
      object {
        id: matchingString
        name: matchingString
      }
    }
  }
  CarrierName: searchStrings(simpleFilter: {type: Organization, tenantId: $tenantId}, advancedFilter: {AND: [{EQUALS: [{SELECT: "matchedFields", type: STRING}, {VALUE: "name", type: STRING}]}, $typeAheadFilter]}, cursorParams: {first: 50, sort: {fieldPath: "matchingString", order: ASC}}) {
    totalCount
    pageInfo {
      hasNextPage
    }
    edges {
      cursor
      object {
        id: matchingString
        name: matchingString
      }
    }
  }
  CarrierIdentifier: searchStrings(simpleFilter: {type: Organization, tenantId: $tenantId}, advancedFilter: {AND: [{EQUALS: [{SELECT: "matchedFields", type: STRING}, {VALUE: "organizationIdentifier", type: STRING}]}, $typeAheadFilter]}, cursorParams: {first: 50, sort: {fieldPath: "matchingString", order: ASC}}) {
    totalCount
    pageInfo {
      hasNextPage
    }
    edges {
      cursor
      object {
        id: matchingString
        name: matchingString
      }
    }
  }
  ProductCategory: searchStrings(simpleFilter: {type: Catalog, tenantId: $tenantId}, advancedFilter: {AND: [{EQUALS: [{SELECT: "matchedFields", type: STRING}, {VALUE: "name", type: STRING}]}, $typeAheadFilter]}, cursorParams: {first: 50, sort: {fieldPath: "matchingString", order: ASC}}) {
    totalCount
    pageInfo {
      hasNextPage
    }
    edges {
      cursor
      object {
        id: matchingString
        name: matchingString
      }
    }
  }
  ShipFromLocationName: searchStrings(simpleFilter: {type: Location, tenantId: $tenantId}, advancedFilter: {AND: [{EQUALS: [{SELECT: "matchedFields", type: STRING}, {VALUE: "locationName", type: STRING}]}, $typeAheadFilter]}, cursorParams: {first: 50, sort: {fieldPath: "matchingString", order: ASC}}) {
    totalCount
    pageInfo {
      hasNextPage
    }
    edges {
      cursor
      object {
        id: matchingString
        name: matchingString
      }
    }
  }
  ShipFromLocationIdentifier: searchStrings(simpleFilter: {type: Location, tenantId: $tenantId}, advancedFilter: {AND: [{EQUALS: [{SELECT: "matchedFields", type: STRING}, {VALUE: "locationIdentifier", type: STRING}]}, $typeAheadFilter]}, cursorParams: {first: 50, sort: {fieldPath: "matchingString", order: ASC}}) {
    totalCount
    pageInfo {
      hasNextPage
    }
    edges {
      cursor
      object {
        id: matchingString
        name: matchingString
      }
    }
  }
  ShipToLocationName: searchStrings(simpleFilter: {type: Location, tenantId: $tenantId}, advancedFilter: {AND: [{EQUALS: [{SELECT: "matchedFields", type: STRING}, {VALUE: "locationName", type: STRING}]}, $typeAheadFilter]}, cursorParams: {first: 50, sort: {fieldPath: "matchingString", order: ASC}}) {
    totalCount
    pageInfo {
      hasNextPage
    }
    edges {
      cursor
      object {
        id: matchingString
        name: matchingString
      }
    }
  }
  ShipToLocationIdentifier: searchStrings(simpleFilter: {type: Location, tenantId: $tenantId}, advancedFilter: {AND: [{EQUALS: [{SELECT: "matchedFields", type: STRING}, {VALUE: "locationIdentifier", type: STRING}]}, $typeAheadFilter]}, cursorParams: {first: 50, sort: {fieldPath: "matchingString", order: ASC}}) {
    totalCount
    pageInfo {
      hasNextPage
    }
    edges {
      cursor
      object {
        id: matchingString
        name: matchingString
      }
    }
  }
  ShipmentType: searchStrings(simpleFilter: {type: Shipment, tenantId: $tenantId}, advancedFilter: {AND: [{EQUALS: [{SELECT: "matchedFields", type: STRING}, {VALUE: "shipmentType", type: STRING}]}, $typeAheadFilter]}, cursorParams: {first: 50, sort: {fieldPath: "matchingString", order: ASC}}) {
    totalCount
    pageInfo {
      hasNextPage
    }
    edges {
      cursor
      object {
        id: matchingString
        name: matchingString
      }
    }
  }
}

```
[ShipmentFilters](https://data.infohub.shared-services-wdc.np.wce.ibm.com/?query=query%20ShipmentFilters(%24tenantId%3A%20String!%2C%20%24typeAheadFilter%3A%20BooleanExp%20%3D%20%7BCONSTANT_VALUE%3A%20true%7D)%20%7B%0A%20%20CustomerName%3A%20searchStrings(simpleFilter%3A%20%7Btype%3A%20Organization%2C%20tenantId%3A%20%24tenantId%7D%2C%20advancedFilter%3A%20%7BAND%3A%20%5B%7BEQUALS%3A%20%5B%7BSELECT%3A%20%22matchedFields%22%2C%20type%3A%20STRING%7D%2C%20%7BVALUE%3A%20%22name%22%2C%20type%3A%20STRING%7D%5D%7D%2C%20%24typeAheadFilter%5D%7D%2C%20cursorParams%3A%20%7Bfirst%3A%2050%2C%20sort%3A%20%7BfieldPath%3A%20%22matchingString%22%2C%20order%3A%20ASC%7D%7D)%20%7B%0A%20%20%20%20totalCount%0A%20%20%20%20pageInfo%20%7B%0A%20%20%20%20%20%20hasNextPage%0A%20%20%20%20%7D%0A%20%20%20%20edges%20%7B%0A%20%20%20%20%20%20cursor%0A%20%20%20%20%20%20object%20%7B%0A%20%20%20%20%20%20%20%20id%3A%20matchingString%0A%20%20%20%20%20%20%20%20name%3A%20matchingString%0A%20%20%20%20%20%20%7D%0A%20%20%20%20%7D%0A%20%20%7D%0A%20%20CustomerIdentifier%3A%20searchStrings(simpleFilter%3A%20%7Btype%3A%20Organization%2C%20tenantId%3A%20%24tenantId%7D%2C%20advancedFilter%3A%20%7BAND%3A%20%5B%7BEQUALS%3A%20%5B%7BSELECT%3A%20%22matchedFields%22%2C%20type%3A%20STRING%7D%2C%20%7BVALUE%3A%20%22organizationIdentifier%22%2C%20type%3A%20STRING%7D%5D%7D%2C%20%24typeAheadFilter%5D%7D%2C%20cursorParams%3A%20%7Bfirst%3A%2050%2C%20sort%3A%20%7BfieldPath%3A%20%22matchingString%22%2C%20order%3A%20ASC%7D%7D)%20%7B%0A%20%20%20%20totalCount%0A%20%20%20%20pageInfo%20%7B%0A%20%20%20%20%20%20hasNextPage%0A%20%20%20%20%7D%0A%20%20%20%20edges%20%7B%0A%20%20%20%20%20%20cursor%0A%20%20%20%20%20%20object%20%7B%0A%20%20%20%20%20%20%20%20id%3A%20matchingString%0A%20%20%20%20%20%20%20%20name%3A%20matchingString%0A%20%20%20%20%20%20%7D%0A%20%20%20%20%7D%0A%20%20%7D%0A%20%20SupplierName%3A%20searchStrings(simpleFilter%3A%20%7Btype%3A%20Organization%2C%20tenantId%3A%20%24tenantId%7D%2C%20advancedFilter%3A%20%7BAND%3A%20%5B%7BEQUALS%3A%20%5B%7BSELECT%3A%20%22matchedFields%22%2C%20type%3A%20STRING%7D%2C%20%7BVALUE%3A%20%22name%22%2C%20type%3A%20STRING%7D%5D%7D%2C%20%24typeAheadFilter%5D%7D%2C%20cursorParams%3A%20%7Bfirst%3A%2050%2C%20sort%3A%20%7BfieldPath%3A%20%22matchingString%22%2C%20order%3A%20ASC%7D%7D)%20%7B%0A%20%20%20%20totalCount%0A%20%20%20%20pageInfo%20%7B%0A%20%20%20%20%20%20hasNextPage%0A%20%20%20%20%7D%0A%20%20%20%20edges%20%7B%0A%20%20%20%20%20%20cursor%0A%20%20%20%20%20%20object%20%7B%0A%20%20%20%20%20%20%20%20id%3A%20matchingString%0A%20%20%20%20%20%20%20%20name%3A%20matchingString%0A%20%20%20%20%20%20%7D%0A%20%20%20%20%7D%0A%20%20%7D%0A%20%20SupplierIdentifier%3A%20searchStrings(simpleFilter%3A%20%7Btype%3A%20Organization%2C%20tenantId%3A%20%24tenantId%7D%2C%20advancedFilter%3A%20%7BAND%3A%20%5B%7BEQUALS%3A%20%5B%7BSELECT%3A%20%22matchedFields%22%2C%20type%3A%20STRING%7D%2C%20%7BVALUE%3A%20%22organizationIdentifier%22%2C%20type%3A%20STRING%7D%5D%7D%2C%20%24typeAheadFilter%5D%7D%2C%20cursorParams%3A%20%7Bfirst%3A%2050%2C%20sort%3A%20%7BfieldPath%3A%20%22matchingString%22%2C%20order%3A%20ASC%7D%7D)%20%7B%0A%20%20%20%20totalCount%0A%20%20%20%20pageInfo%20%7B%0A%20%20%20%20%20%20hasNextPage%0A%20%20%20%20%7D%0A%20%20%20%20edges%20%7B%0A%20%20%20%20%20%20cursor%0A%20%20%20%20%20%20object%20%7B%0A%20%20%20%20%20%20%20%20id%3A%20matchingString%0A%20%20%20%20%20%20%20%20name%3A%20matchingString%0A%20%20%20%20%20%20%7D%0A%20%20%20%20%7D%0A%20%20%7D%0A%20%20CarrierName%3A%20searchStrings(simpleFilter%3A%20%7Btype%3A%20Organization%2C%20tenantId%3A%20%24tenantId%7D%2C%20advancedFilter%3A%20%7BAND%3A%20%5B%7BEQUALS%3A%20%5B%7BSELECT%3A%20%22matchedFields%22%2C%20type%3A%20STRING%7D%2C%20%7BVALUE%3A%20%22name%22%2C%20type%3A%20STRING%7D%5D%7D%2C%20%24typeAheadFilter%5D%7D%2C%20cursorParams%3A%20%7Bfirst%3A%2050%2C%20sort%3A%20%7BfieldPath%3A%20%22matchingString%22%2C%20order%3A%20ASC%7D%7D)%20%7B%0A%20%20%20%20totalCount%0A%20%20%20%20pageInfo%20%7B%0A%20%20%20%20%20%20hasNextPage%0A%20%20%20%20%7D%0A%20%20%20%20edges%20%7B%0A%20%20%20%20%20%20cursor%0A%20%20%20%20%20%20object%20%7B%0A%20%20%20%20%20%20%20%20id%3A%20matchingString%0A%20%20%20%20%20%20%20%20name%3A%20matchingString%0A%20%20%20%20%20%20%7D%0A%20%20%20%20%7D%0A%20%20%7D%0A%20%20CarrierIdentifier%3A%20searchStrings(simpleFilter%3A%20%7Btype%3A%20Organization%2C%20tenantId%3A%20%24tenantId%7D%2C%20advancedFilter%3A%20%7BAND%3A%20%5B%7BEQUALS%3A%20%5B%7BSELECT%3A%20%22matchedFields%22%2C%20type%3A%20STRING%7D%2C%20%7BVALUE%3A%20%22organizationIdentifier%22%2C%20type%3A%20STRING%7D%5D%7D%2C%20%24typeAheadFilter%5D%7D%2C%20cursorParams%3A%20%7Bfirst%3A%2050%2C%20sort%3A%20%7BfieldPath%3A%20%22matchingString%22%2C%20order%3A%20ASC%7D%7D)%20%7B%0A%20%20%20%20totalCount%0A%20%20%20%20pageInfo%20%7B%0A%20%20%20%20%20%20hasNextPage%0A%20%20%20%20%7D%0A%20%20%20%20edges%20%7B%0A%20%20%20%20%20%20cursor%0A%20%20%20%20%20%20object%20%7B%0A%20%20%20%20%20%20%20%20id%3A%20matchingString%0A%20%20%20%20%20%20%20%20name%3A%20matchingString%0A%20%20%20%20%20%20%7D%0A%20%20%20%20%7D%0A%20%20%7D%0A%20%20ProductCategory%3A%20searchStrings(simpleFilter%3A%20%7Btype%3A%20Catalog%2C%20tenantId%3A%20%24tenantId%7D%2C%20advancedFilter%3A%20%7BAND%3A%20%5B%7BEQUALS%3A%20%5B%7BSELECT%3A%20%22matchedFields%22%2C%20type%3A%20STRING%7D%2C%20%7BVALUE%3A%20%22name%22%2C%20type%3A%20STRING%7D%5D%7D%2C%20%24typeAheadFilter%5D%7D%2C%20cursorParams%3A%20%7Bfirst%3A%2050%2C%20sort%3A%20%7BfieldPath%3A%20%22matchingString%22%2C%20order%3A%20ASC%7D%7D)%20%7B%0A%20%20%20%20totalCount%0A%20%20%20%20pageInfo%20%7B%0A%20%20%20%20%20%20hasNextPage%0A%20%20%20%20%7D%0A%20%20%20%20edges%20%7B%0A%20%20%20%20%20%20cursor%0A%20%20%20%20%20%20object%20%7B%0A%20%20%20%20%20%20%20%20id%3A%20matchingString%0A%20%20%20%20%20%20%20%20name%3A%20matchingString%0A%20%20%20%20%20%20%7D%0A%20%20%20%20%7D%0A%20%20%7D%0A%20%20ShipFromLocationName%3A%20searchStrings(simpleFilter%3A%20%7Btype%3A%20Location%2C%20tenantId%3A%20%24tenantId%7D%2C%20advancedFilter%3A%20%7BAND%3A%20%5B%7BEQUALS%3A%20%5B%7BSELECT%3A%20%22matchedFields%22%2C%20type%3A%20STRING%7D%2C%20%7BVALUE%3A%20%22locationName%22%2C%20type%3A%20STRING%7D%5D%7D%2C%20%24typeAheadFilter%5D%7D%2C%20cursorParams%3A%20%7Bfirst%3A%2050%2C%20sort%3A%20%7BfieldPath%3A%20%22matchingString%22%2C%20order%3A%20ASC%7D%7D)%20%7B%0A%20%20%20%20totalCount%0A%20%20%20%20pageInfo%20%7B%0A%20%20%20%20%20%20hasNextPage%0A%20%20%20%20%7D%0A%20%20%20%20edges%20%7B%0A%20%20%20%20%20%20cursor%0A%20%20%20%20%20%20object%20%7B%0A%20%20%20%20%20%20%20%20id%3A%20matchingString%0A%20%20%20%20%20%20%20%20name%3A%20matchingString%0A%20%20%20%20%20%20%7D%0A%20%20%20%20%7D%0A%20%20%7D%0A%20%20ShipFromLocationIdentifier%3A%20searchStrings(simpleFilter%3A%20%7Btype%3A%20Location%2C%20tenantId%3A%20%24tenantId%7D%2C%20advancedFilter%3A%20%7BAND%3A%20%5B%7BEQUALS%3A%20%5B%7BSELECT%3A%20%22matchedFields%22%2C%20type%3A%20STRING%7D%2C%20%7BVALUE%3A%20%22locationIdentifier%22%2C%20type%3A%20STRING%7D%5D%7D%2C%20%24typeAheadFilter%5D%7D%2C%20cursorParams%3A%20%7Bfirst%3A%2050%2C%20sort%3A%20%7BfieldPath%3A%20%22matchingString%22%2C%20order%3A%20ASC%7D%7D)%20%7B%0A%20%20%20%20totalCount%0A%20%20%20%20pageInfo%20%7B%0A%20%20%20%20%20%20hasNextPage%0A%20%20%20%20%7D%0A%20%20%20%20edges%20%7B%0A%20%20%20%20%20%20cursor%0A%20%20%20%20%20%20object%20%7B%0A%20%20%20%20%20%20%20%20id%3A%20matchingString%0A%20%20%20%20%20%20%20%20name%3A%20matchingString%0A%20%20%20%20%20%20%7D%0A%20%20%20%20%7D%0A%20%20%7D%0A%20%20ShipToLocationName%3A%20searchStrings(simpleFilter%3A%20%7Btype%3A%20Location%2C%20tenantId%3A%20%24tenantId%7D%2C%20advancedFilter%3A%20%7BAND%3A%20%5B%7BEQUALS%3A%20%5B%7BSELECT%3A%20%22matchedFields%22%2C%20type%3A%20STRING%7D%2C%20%7BVALUE%3A%20%22locationName%22%2C%20type%3A%20STRING%7D%5D%7D%2C%20%24typeAheadFilter%5D%7D%2C%20cursorParams%3A%20%7Bfirst%3A%2050%2C%20sort%3A%20%7BfieldPath%3A%20%22matchingString%22%2C%20order%3A%20ASC%7D%7D)%20%7B%0A%20%20%20%20totalCount%0A%20%20%20%20pageInfo%20%7B%0A%20%20%20%20%20%20hasNextPage%0A%20%20%20%20%7D%0A%20%20%20%20edges%20%7B%0A%20%20%20%20%20%20cursor%0A%20%20%20%20%20%20object%20%7B%0A%20%20%20%20%20%20%20%20id%3A%20matchingString%0A%20%20%20%20%20%20%20%20name%3A%20matchingString%0A%20%20%20%20%20%20%7D%0A%20%20%20%20%7D%0A%20%20%7D%0A%20%20ShipToLocationIdentifier%3A%20searchStrings(simpleFilter%3A%20%7Btype%3A%20Location%2C%20tenantId%3A%20%24tenantId%7D%2C%20advancedFilter%3A%20%7BAND%3A%20%5B%7BEQUALS%3A%20%5B%7BSELECT%3A%20%22matchedFields%22%2C%20type%3A%20STRING%7D%2C%20%7BVALUE%3A%20%22locationIdentifier%22%2C%20type%3A%20STRING%7D%5D%7D%2C%20%24typeAheadFilter%5D%7D%2C%20cursorParams%3A%20%7Bfirst%3A%2050%2C%20sort%3A%20%7BfieldPath%3A%20%22matchingString%22%2C%20order%3A%20ASC%7D%7D)%20%7B%0A%20%20%20%20totalCount%0A%20%20%20%20pageInfo%20%7B%0A%20%20%20%20%20%20hasNextPage%0A%20%20%20%20%7D%0A%20%20%20%20edges%20%7B%0A%20%20%20%20%20%20cursor%0A%20%20%20%20%20%20object%20%7B%0A%20%20%20%20%20%20%20%20id%3A%20matchingString%0A%20%20%20%20%20%20%20%20name%3A%20matchingString%0A%20%20%20%20%20%20%7D%0A%20%20%20%20%7D%0A%20%20%7D%0A%20%20ShipmentType%3A%20searchStrings(simpleFilter%3A%20%7Btype%3A%20Shipment%2C%20tenantId%3A%20%24tenantId%7D%2C%20advancedFilter%3A%20%7BAND%3A%20%5B%7BEQUALS%3A%20%5B%7BSELECT%3A%20%22matchedFields%22%2C%20type%3A%20STRING%7D%2C%20%7BVALUE%3A%20%22shipmentType%22%2C%20type%3A%20STRING%7D%5D%7D%2C%20%24typeAheadFilter%5D%7D%2C%20cursorParams%3A%20%7Bfirst%3A%2050%2C%20sort%3A%20%7BfieldPath%3A%20%22matchingString%22%2C%20order%3A%20ASC%7D%7D)%20%7B%0A%20%20%20%20totalCount%0A%20%20%20%20pageInfo%20%7B%0A%20%20%20%20%20%20hasNextPage%0A%20%20%20%20%7D%0A%20%20%20%20edges%20%7B%0A%20%20%20%20%20%20cursor%0A%20%20%20%20%20%20object%20%7B%0A%20%20%20%20%20%20%20%20id%3A%20matchingString%0A%20%20%20%20%20%20%20%20name%3A%20matchingString%0A%20%20%20%20%20%20%7D%0A%20%20%20%20%7D%0A%20%20%7D%0A%7D%0A&operationName=ShipmentFilters&variables=%7B%0A%20%20%22tenantId%22%3A%20%22a5de4a1b-d963-4158-9776-2c56786a7e2a%22%2C%0A%20%20%20%22typeAheadFilter%22%3A%20%7B%0A%20%20%20%20%22OR%22%3A%20%5B%0A%20%20%20%20%20%20%7B%0A%20%20%20%20%20%20%20%22EQUALS%22%3A%20%5B%0A%20%20%20%20%20%20%20%20%7B%0A%20%20%20%20%20%20%20%20%20%20%22SELECT%22%3A%20%22matchingString%22%2C%0A%20%20%20%20%20%20%20%20%20%20%22type%22%3A%20%22STRING%22%0A%20%20%20%20%20%20%20%20%7D%2C%0A%20%20%20%20%20%20%20%20%7B%0A%20%20%20%20%20%20%20%20%20%20%22VALUE%22%3A%20%22Air%20Freight%20Express%22%2C%0A%20%20%20%20%20%20%20%20%20%20%22type%22%3A%20%22STRING%22%0A%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%5D%0A%20%20%20%20%7D%0A%20%20%20%5D%0A%20%20%7D%0A%7D)
- Query Params

```javascript
 {
  "tenantId": "a5de4a1b-d963-4158-9776-2c56786a7e2a",
   "typeAheadFilter": {
    "OR": [
      {
       "EQUALS": [
        {
          "SELECT": "matchingString",
          "type": "STRING"
        },
        {
          "VALUE": "Air Freight Express",
          "type": "STRING"
        }
      ]
    }
   ]
  }
}

```

- Widget Screenshot  
  /// Placeholder for Screenshot ///

</details>
<details>  
  
<summary>When selecting Shipment tab</summary>  
 
- GraphQL

```GraphQL
query ShipmentSearchResults($tenantId:String,$searchFieldsForString:SearchFieldsForStringInput,$cursorId:String,$pageLength:Int=20,$sortBy:String="shipmentType",$sortOrder:SortOrder=DESC,$customerNameFilter:BooleanExp={CONSTANT_VALUE:true},$customerIDFilter:BooleanExp={CONSTANT_VALUE:true},$supplierNameFilter:BooleanExp={CONSTANT_VALUE:true},$supplierIDFilter:BooleanExp={CONSTANT_VALUE:true},$carrierNameFilter:BooleanExp={CONSTANT_VALUE:true},$carrierIDFilter:BooleanExp={CONSTANT_VALUE:true},$shipFromLocationNameFilter:BooleanExp={CONSTANT_VALUE:true},$shipFromLocationIDFilter:BooleanExp={CONSTANT_VALUE:true},$shipToLocationNameFilter:BooleanExp={CONSTANT_VALUE:true},$shipToLocationIDFilter:BooleanExp={CONSTANT_VALUE:true},$shipmentTypeFilter:BooleanExp={CONSTANT_VALUE:true},$productCategoryFilter:BooleanExp={CONSTANT_VALUE:true}){shipmentSearchResults:businessObjects(hint:{viewId:"graph"},simpleFilter:{type:Shipment,tenantId:$tenantId,searchFieldsForString:$searchFieldsForString},advancedFilter:{AND:[$customerNameFilter,$customerIDFilter,$supplierNameFilter,$supplierIDFilter,$carrierNameFilter,$carrierIDFilter,$shipFromLocationNameFilter,$shipFromLocationIDFilter,$shipToLocationNameFilter,$shipToLocationIDFilter,$shipmentTypeFilter,$productCategoryFilter,{EXISTS:[{SELECT:"createReceived",type:STRING}]}]},cursorParams:{first:$pageLength,after:$cursorId,sort:{fieldPath:$sortBy,order:$sortOrder}}){totalCount pageInfo{hasNextPage endCursor}edges{cursor object{...on Shipment{id createReceived dateCreated shipmentType shipmentIdentifier statusByDate requestedTimeOfArrival actualShipDate estimatedTimeOfArrival predictedTimeOfArrival actualTimeOfArrival committedTimeOfArrival revisedEstimatedTimeOfArrival lineCount shipFromLocation{locationName locationIdentifier}shipToLocation{locationName locationIdentifier}vendor{name organizationIdentifier}carrier{name organizationIdentifier}buyer{name organizationIdentifier}}}}}}

```
[ShipmentSearchResults](https://data.infohub.shared-services-wdc.np.wce.ibm.com/?query=query%20ShipmentSearchResults(%24tenantId%3A%20String%2C%20%24searchFieldsForString%3A%20SearchFieldsForStringInput%2C%20%24cursorId%3A%20String%2C%20%24pageLength%3A%20Int%20%3D%2020%2C%20%24sortBy%3A%20String%20%3D%20%22shipmentType%22%2C%20%24sortOrder%3A%20SortOrder%20%3D%20DESC%2C%20%24customerNameFilter%3A%20BooleanExp%20%3D%20%7BCONSTANT_VALUE%3A%20true%7D%2C%20%24customerIDFilter%3A%20BooleanExp%20%3D%20%7BCONSTANT_VALUE%3A%20true%7D%2C%20%24supplierNameFilter%3A%20BooleanExp%20%3D%20%7BCONSTANT_VALUE%3A%20true%7D%2C%20%24supplierIDFilter%3A%20BooleanExp%20%3D%20%7BCONSTANT_VALUE%3A%20true%7D%2C%20%24carrierNameFilter%3A%20BooleanExp%20%3D%20%7BCONSTANT_VALUE%3A%20true%7D%2C%20%24carrierIDFilter%3A%20BooleanExp%20%3D%20%7BCONSTANT_VALUE%3A%20true%7D%2C%20%24shipFromLocationNameFilter%3A%20BooleanExp%20%3D%20%7BCONSTANT_VALUE%3A%20true%7D%2C%20%24shipFromLocationIDFilter%3A%20BooleanExp%20%3D%20%7BCONSTANT_VALUE%3A%20true%7D%2C%20%24shipToLocationNameFilter%3A%20BooleanExp%20%3D%20%7BCONSTANT_VALUE%3A%20true%7D%2C%20%24shipToLocationIDFilter%3A%20BooleanExp%20%3D%20%7BCONSTANT_VALUE%3A%20true%7D%2C%20%24shipmentTypeFilter%3A%20BooleanExp%20%3D%20%7BCONSTANT_VALUE%3A%20true%7D%2C%20%24productCategoryFilter%3A%20BooleanExp%20%3D%20%7BCONSTANT_VALUE%3A%20true%7D)%20%7B%0A%20%20shipmentSearchResults%3A%20businessObjects(hint%3A%20%7BviewId%3A%20%22graph%22%7D%2C%20simpleFilter%3A%20%7Btype%3A%20Shipment%2C%20tenantId%3A%20%24tenantId%2C%20searchFieldsForString%3A%20%24searchFieldsForString%7D%2C%20advancedFilter%3A%20%7BAND%3A%20%5B%24customerNameFilter%2C%20%24customerIDFilter%2C%20%24supplierNameFilter%2C%20%24supplierIDFilter%2C%20%24carrierNameFilter%2C%20%24carrierIDFilter%2C%20%24shipFromLocationNameFilter%2C%20%24shipFromLocationIDFilter%2C%20%24shipToLocationNameFilter%2C%20%24shipToLocationIDFilter%2C%20%24shipmentTypeFilter%2C%20%24productCategoryFilter%2C%20%7BEXISTS%3A%20%5B%7BSELECT%3A%20%22createReceived%22%2C%20type%3A%20STRING%7D%5D%7D%5D%7D%2C%20cursorParams%3A%20%7Bfirst%3A%20%24pageLength%2C%20after%3A%20%24cursorId%2C%20sort%3A%20%7BfieldPath%3A%20%24sortBy%2C%20order%3A%20%24sortOrder%7D%7D)%20%7B%0A%20%20%20%20totalCount%0A%20%20%20%20pageInfo%20%7B%0A%20%20%20%20%20%20hasNextPage%0A%20%20%20%20%20%20endCursor%0A%20%20%20%20%7D%0A%20%20%20%20edges%20%7B%0A%20%20%20%20%20%20cursor%0A%20%20%20%20%20%20object%20%7B%0A%20%20%20%20%20%20%20%20...%20on%20Shipment%20%7B%0A%20%20%20%20%20%20%20%20%20%20id%0A%20%20%20%20%20%20%20%20%20%20createReceived%0A%20%20%20%20%20%20%20%20%20%20dateCreated%0A%20%20%20%20%20%20%20%20%20%20shipmentType%0A%20%20%20%20%20%20%20%20%20%20shipmentIdentifier%0A%20%20%20%20%20%20%20%20%20%20statusByDate%0A%20%20%20%20%20%20%20%20%20%20requestedTimeOfArrival%0A%20%20%20%20%20%20%20%20%20%20actualShipDate%0A%20%20%20%20%20%20%20%20%20%20estimatedTimeOfArrival%0A%20%20%20%20%20%20%20%20%20%20predictedTimeOfArrival%0A%20%20%20%20%20%20%20%20%20%20actualTimeOfArrival%0A%20%20%20%20%20%20%20%20%20%20committedTimeOfArrival%0A%20%20%20%20%20%20%20%20%20%20revisedEstimatedTimeOfArrival%0A%20%20%20%20%20%20%20%20%20%20lineCount%0A%20%20%20%20%20%20%20%20%20%20shipFromLocation%20%7B%0A%20%20%20%20%20%20%20%20%20%20%20%20locationName%0A%20%20%20%20%20%20%20%20%20%20%20%20locationIdentifier%0A%20%20%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%20%20%20%20shipToLocation%20%7B%0A%20%20%20%20%20%20%20%20%20%20%20%20locationName%0A%20%20%20%20%20%20%20%20%20%20%20%20locationIdentifier%0A%20%20%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%20%20%20%20vendor%20%7B%0A%20%20%20%20%20%20%20%20%20%20%20%20name%0A%20%20%20%20%20%20%20%20%20%20%20%20organizationIdentifier%0A%20%20%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%20%20%20%20carrier%20%7B%0A%20%20%20%20%20%20%20%20%20%20%20%20name%0A%20%20%20%20%20%20%20%20%20%20%20%20organizationIdentifier%0A%20%20%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%20%20%20%20buyer%20%7B%0A%20%20%20%20%20%20%20%20%20%20%20%20name%0A%20%20%20%20%20%20%20%20%20%20%20%20organizationIdentifier%0A%20%20%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%7D%0A%20%20%20%20%7D%0A%20%20%7D%0A%7D%0A&variables=%7B%0A%20%20%22tenantId%22%3A%20%22a5de4a1b-d963-4158-9776-2c56786a7e2a%22%2C%0A%20%20%22sortOrder%22%3A%20%22DESC%22%0A%7D)
- Query Params

```javascript
{
  "tenantId": "a5de4a1b-d963-4158-9776-2c56786a7e2a",
  "sortOrder": "DESC",
   searchFieldsForString: {
fields: ["shipmentLines.orderLine.product.partNumber", "vendor.organizationIdentifier", "buyer.organizationIdentifier",
"carrier.organizationIdentifier", "shipFromLocation.locationIdentifier", "shipToLocation.locationIdentifier",
"shipmentLines.orderLine.product.name", "shipmentLines.orderLine.product.category.name", "buyer.name", "vendor.name", "carrier.name", "shipFromLocation.locationName", "shipToLocation.locationName"],
searchString: "LightTree Plant 1 Birmingham"
   }
}
```

- Widget Screenshot  
  /// Placeholder for Screenshot ///

</details>

## When selecting Order tab

<details>  
  
<summary> Order tab's Filter </summary>  
 
- GraphQL

```GraphQL
query OrderFilters($tenantId: String!, $typeAheadFilter: BooleanExp = {CONSTANT_VALUE: true}) {
  CustomerName: searchStrings(simpleFilter: {type: Organization, tenantId: $tenantId}, advancedFilter: {AND: [{EQUALS: [{SELECT: "matchedFields", type: STRING}, {VALUE: "name", type: STRING}]}, $typeAheadFilter]}, cursorParams: {first: 50, sort: {fieldPath: "matchingString", order: ASC}}) {
    totalCount
    pageInfo {
      hasNextPage
    }
    edges {
      cursor
      object {
        id: matchingString
        name: matchingString
      }
    }
  }
  CustomerIdentifier: searchStrings(simpleFilter: {type: Organization, tenantId: $tenantId}, advancedFilter: {AND: [{EQUALS: [{SELECT: "matchedFields", type: STRING}, {VALUE: "organizationIdentifier", type: STRING}]}, $typeAheadFilter]}, cursorParams: {first: 50, sort: {fieldPath: "matchingString", order: ASC}}) {
    totalCount
    pageInfo {
      hasNextPage
    }
    edges {
      cursor
      object {
        id: matchingString
        name: matchingString
      }
    }
  }
  SupplierName: searchStrings(simpleFilter: {type: Organization, tenantId: $tenantId}, advancedFilter: {AND: [{EQUALS: [{SELECT: "matchedFields", type: STRING}, {VALUE: "name", type: STRING}]}, $typeAheadFilter]}, cursorParams: {first: 50, sort: {fieldPath: "matchingString", order: ASC}}) {
    totalCount
    pageInfo {
      hasNextPage
    }
    edges {
      cursor
      object {
        id: matchingString
        name: matchingString
      }
    }
  }
  SupplierIdentifier: searchStrings(simpleFilter: {type: Organization, tenantId: $tenantId}, advancedFilter: {AND: [{EQUALS: [{SELECT: "matchedFields", type: STRING}, {VALUE: "organizationIdentifier", type: STRING}]}, $typeAheadFilter]}, cursorParams: {first: 50, sort: {fieldPath: "matchingString", order: ASC}}) {
    totalCount
    pageInfo {
      hasNextPage
    }
    edges {
      cursor
      object {
        id: matchingString
        name: matchingString
      }
    }
  }
  ShipFromLocationName: searchStrings(simpleFilter: {type: Location, tenantId: $tenantId}, advancedFilter: {AND: [{EQUALS: [{SELECT: "matchedFields", type: STRING}, {VALUE: "locationName", type: STRING}]}, $typeAheadFilter]}, cursorParams: {first: 50, sort: {fieldPath: "matchingString", order: ASC}}) {
    totalCount
    pageInfo {
      hasNextPage
    }
    edges {
      cursor
      object {
        id: matchingString
        name: matchingString
      }
    }
  }
  ShipFromLocationIdentifier: searchStrings(simpleFilter: {type: Location, tenantId: $tenantId}, advancedFilter: {AND: [{EQUALS: [{SELECT: "matchedFields", type: STRING}, {VALUE: "locationIdentifier", type: STRING}]}, $typeAheadFilter]}, cursorParams: {first: 50, sort: {fieldPath: "matchingString", order: ASC}}) {
    totalCount
    pageInfo {
      hasNextPage
    }
    edges {
      cursor
      object {
        id: matchingString
        name: matchingString
      }
    }
  }
  ShipToLocationName: searchStrings(simpleFilter: {type: Location, tenantId: $tenantId}, advancedFilter: {AND: [{EQUALS: [{SELECT: "matchedFields", type: STRING}, {VALUE: "locationName", type: STRING}]}, $typeAheadFilter]}, cursorParams: {first: 50, sort: {fieldPath: "matchingString", order: ASC}}) {
    totalCount
    pageInfo {
      hasNextPage
    }
    edges {
      cursor
      object {
        id: matchingString
        name: matchingString
      }
    }
  }
  ShipToLocationIdentifier: searchStrings(simpleFilter: {type: Location, tenantId: $tenantId}, advancedFilter: {AND: [{EQUALS: [{SELECT: "matchedFields", type: STRING}, {VALUE: "locationIdentifier", type: STRING}]}, $typeAheadFilter]}, cursorParams: {first: 50, sort: {fieldPath: "matchingString", order: ASC}}) {
    totalCount
    pageInfo {
      hasNextPage
    }
    edges {
      cursor
      object {
        id: matchingString
        name: matchingString
      }
    }
  }
  OrderType: searchStrings(simpleFilter: {type: Order, tenantId: $tenantId}, advancedFilter: {AND: [{EQUALS: [{SELECT: "matchedFields", type: STRING}, {VALUE: "orderType", type: STRING}]}, $typeAheadFilter]}, cursorParams: {first: 50, sort: {fieldPath: "matchingString", order: ASC}}) {
    totalCount
    pageInfo {
      hasNextPage
    }
    edges {
      cursor
      object {
        id: matchingString
        name: matchingString
      }
    }
  }
  OrderStatus: searchStrings(simpleFilter: {type: Order, tenantId: $tenantId}, advancedFilter: {AND: [{EQUALS: [{SELECT: "matchedFields", type: STRING}, {VALUE: "orderStatus", type: STRING}]}, $typeAheadFilter]}, cursorParams: {first: 50, sort: {fieldPath: "matchingString", order: ASC}}) {
    totalCount
    pageInfo {
      hasNextPage
    }
    edges {
      cursor
      object {
        id: matchingString
        name: matchingString
      }
    }
  }
}

```
[OrderFilters](https://data.infohub.shared-services-wdc.np.wce.ibm.com/?query=query%20OrderFilters(%24tenantId%3A%20String!%2C%20%24typeAheadFilter%3A%20BooleanExp%20%3D%20%7BCONSTANT_VALUE%3A%20true%7D)%20%7B%0A%20%20CustomerName%3A%20searchStrings(simpleFilter%3A%20%7Btype%3A%20Organization%2C%20tenantId%3A%20%24tenantId%7D%2C%20advancedFilter%3A%20%7BAND%3A%20%5B%7BEQUALS%3A%20%5B%7BSELECT%3A%20%22matchedFields%22%2C%20type%3A%20STRING%7D%2C%20%7BVALUE%3A%20%22name%22%2C%20type%3A%20STRING%7D%5D%7D%2C%20%24typeAheadFilter%5D%7D%2C%20cursorParams%3A%20%7Bfirst%3A%2050%2C%20sort%3A%20%7BfieldPath%3A%20%22matchingString%22%2C%20order%3A%20ASC%7D%7D)%20%7B%0A%20%20%20%20totalCount%0A%20%20%20%20pageInfo%20%7B%0A%20%20%20%20%20%20hasNextPage%0A%20%20%20%20%7D%0A%20%20%20%20edges%20%7B%0A%20%20%20%20%20%20cursor%0A%20%20%20%20%20%20object%20%7B%0A%20%20%20%20%20%20%20%20id%3A%20matchingString%0A%20%20%20%20%20%20%20%20name%3A%20matchingString%0A%20%20%20%20%20%20%7D%0A%20%20%20%20%7D%0A%20%20%7D%0A%20%20CustomerIdentifier%3A%20searchStrings(simpleFilter%3A%20%7Btype%3A%20Organization%2C%20tenantId%3A%20%24tenantId%7D%2C%20advancedFilter%3A%20%7BAND%3A%20%5B%7BEQUALS%3A%20%5B%7BSELECT%3A%20%22matchedFields%22%2C%20type%3A%20STRING%7D%2C%20%7BVALUE%3A%20%22organizationIdentifier%22%2C%20type%3A%20STRING%7D%5D%7D%2C%20%24typeAheadFilter%5D%7D%2C%20cursorParams%3A%20%7Bfirst%3A%2050%2C%20sort%3A%20%7BfieldPath%3A%20%22matchingString%22%2C%20order%3A%20ASC%7D%7D)%20%7B%0A%20%20%20%20totalCount%0A%20%20%20%20pageInfo%20%7B%0A%20%20%20%20%20%20hasNextPage%0A%20%20%20%20%7D%0A%20%20%20%20edges%20%7B%0A%20%20%20%20%20%20cursor%0A%20%20%20%20%20%20object%20%7B%0A%20%20%20%20%20%20%20%20id%3A%20matchingString%0A%20%20%20%20%20%20%20%20name%3A%20matchingString%0A%20%20%20%20%20%20%7D%0A%20%20%20%20%7D%0A%20%20%7D%0A%20%20SupplierName%3A%20searchStrings(simpleFilter%3A%20%7Btype%3A%20Organization%2C%20tenantId%3A%20%24tenantId%7D%2C%20advancedFilter%3A%20%7BAND%3A%20%5B%7BEQUALS%3A%20%5B%7BSELECT%3A%20%22matchedFields%22%2C%20type%3A%20STRING%7D%2C%20%7BVALUE%3A%20%22name%22%2C%20type%3A%20STRING%7D%5D%7D%2C%20%24typeAheadFilter%5D%7D%2C%20cursorParams%3A%20%7Bfirst%3A%2050%2C%20sort%3A%20%7BfieldPath%3A%20%22matchingString%22%2C%20order%3A%20ASC%7D%7D)%20%7B%0A%20%20%20%20totalCount%0A%20%20%20%20pageInfo%20%7B%0A%20%20%20%20%20%20hasNextPage%0A%20%20%20%20%7D%0A%20%20%20%20edges%20%7B%0A%20%20%20%20%20%20cursor%0A%20%20%20%20%20%20object%20%7B%0A%20%20%20%20%20%20%20%20id%3A%20matchingString%0A%20%20%20%20%20%20%20%20name%3A%20matchingString%0A%20%20%20%20%20%20%7D%0A%20%20%20%20%7D%0A%20%20%7D%0A%20%20SupplierIdentifier%3A%20searchStrings(simpleFilter%3A%20%7Btype%3A%20Organization%2C%20tenantId%3A%20%24tenantId%7D%2C%20advancedFilter%3A%20%7BAND%3A%20%5B%7BEQUALS%3A%20%5B%7BSELECT%3A%20%22matchedFields%22%2C%20type%3A%20STRING%7D%2C%20%7BVALUE%3A%20%22organizationIdentifier%22%2C%20type%3A%20STRING%7D%5D%7D%2C%20%24typeAheadFilter%5D%7D%2C%20cursorParams%3A%20%7Bfirst%3A%2050%2C%20sort%3A%20%7BfieldPath%3A%20%22matchingString%22%2C%20order%3A%20ASC%7D%7D)%20%7B%0A%20%20%20%20totalCount%0A%20%20%20%20pageInfo%20%7B%0A%20%20%20%20%20%20hasNextPage%0A%20%20%20%20%7D%0A%20%20%20%20edges%20%7B%0A%20%20%20%20%20%20cursor%0A%20%20%20%20%20%20object%20%7B%0A%20%20%20%20%20%20%20%20id%3A%20matchingString%0A%20%20%20%20%20%20%20%20name%3A%20matchingString%0A%20%20%20%20%20%20%7D%0A%20%20%20%20%7D%0A%20%20%7D%0A%20%20ShipFromLocationName%3A%20searchStrings(simpleFilter%3A%20%7Btype%3A%20Location%2C%20tenantId%3A%20%24tenantId%7D%2C%20advancedFilter%3A%20%7BAND%3A%20%5B%7BEQUALS%3A%20%5B%7BSELECT%3A%20%22matchedFields%22%2C%20type%3A%20STRING%7D%2C%20%7BVALUE%3A%20%22locationName%22%2C%20type%3A%20STRING%7D%5D%7D%2C%20%24typeAheadFilter%5D%7D%2C%20cursorParams%3A%20%7Bfirst%3A%2050%2C%20sort%3A%20%7BfieldPath%3A%20%22matchingString%22%2C%20order%3A%20ASC%7D%7D)%20%7B%0A%20%20%20%20totalCount%0A%20%20%20%20pageInfo%20%7B%0A%20%20%20%20%20%20hasNextPage%0A%20%20%20%20%7D%0A%20%20%20%20edges%20%7B%0A%20%20%20%20%20%20cursor%0A%20%20%20%20%20%20object%20%7B%0A%20%20%20%20%20%20%20%20id%3A%20matchingString%0A%20%20%20%20%20%20%20%20name%3A%20matchingString%0A%20%20%20%20%20%20%7D%0A%20%20%20%20%7D%0A%20%20%7D%0A%20%20ShipFromLocationIdentifier%3A%20searchStrings(simpleFilter%3A%20%7Btype%3A%20Location%2C%20tenantId%3A%20%24tenantId%7D%2C%20advancedFilter%3A%20%7BAND%3A%20%5B%7BEQUALS%3A%20%5B%7BSELECT%3A%20%22matchedFields%22%2C%20type%3A%20STRING%7D%2C%20%7BVALUE%3A%20%22locationIdentifier%22%2C%20type%3A%20STRING%7D%5D%7D%2C%20%24typeAheadFilter%5D%7D%2C%20cursorParams%3A%20%7Bfirst%3A%2050%2C%20sort%3A%20%7BfieldPath%3A%20%22matchingString%22%2C%20order%3A%20ASC%7D%7D)%20%7B%0A%20%20%20%20totalCount%0A%20%20%20%20pageInfo%20%7B%0A%20%20%20%20%20%20hasNextPage%0A%20%20%20%20%7D%0A%20%20%20%20edges%20%7B%0A%20%20%20%20%20%20cursor%0A%20%20%20%20%20%20object%20%7B%0A%20%20%20%20%20%20%20%20id%3A%20matchingString%0A%20%20%20%20%20%20%20%20name%3A%20matchingString%0A%20%20%20%20%20%20%7D%0A%20%20%20%20%7D%0A%20%20%7D%0A%20%20ShipToLocationName%3A%20searchStrings(simpleFilter%3A%20%7Btype%3A%20Location%2C%20tenantId%3A%20%24tenantId%7D%2C%20advancedFilter%3A%20%7BAND%3A%20%5B%7BEQUALS%3A%20%5B%7BSELECT%3A%20%22matchedFields%22%2C%20type%3A%20STRING%7D%2C%20%7BVALUE%3A%20%22locationName%22%2C%20type%3A%20STRING%7D%5D%7D%2C%20%24typeAheadFilter%5D%7D%2C%20cursorParams%3A%20%7Bfirst%3A%2050%2C%20sort%3A%20%7BfieldPath%3A%20%22matchingString%22%2C%20order%3A%20ASC%7D%7D)%20%7B%0A%20%20%20%20totalCount%0A%20%20%20%20pageInfo%20%7B%0A%20%20%20%20%20%20hasNextPage%0A%20%20%20%20%7D%0A%20%20%20%20edges%20%7B%0A%20%20%20%20%20%20cursor%0A%20%20%20%20%20%20object%20%7B%0A%20%20%20%20%20%20%20%20id%3A%20matchingString%0A%20%20%20%20%20%20%20%20name%3A%20matchingString%0A%20%20%20%20%20%20%7D%0A%20%20%20%20%7D%0A%20%20%7D%0A%20%20ShipToLocationIdentifier%3A%20searchStrings(simpleFilter%3A%20%7Btype%3A%20Location%2C%20tenantId%3A%20%24tenantId%7D%2C%20advancedFilter%3A%20%7BAND%3A%20%5B%7BEQUALS%3A%20%5B%7BSELECT%3A%20%22matchedFields%22%2C%20type%3A%20STRING%7D%2C%20%7BVALUE%3A%20%22locationIdentifier%22%2C%20type%3A%20STRING%7D%5D%7D%2C%20%24typeAheadFilter%5D%7D%2C%20cursorParams%3A%20%7Bfirst%3A%2050%2C%20sort%3A%20%7BfieldPath%3A%20%22matchingString%22%2C%20order%3A%20ASC%7D%7D)%20%7B%0A%20%20%20%20totalCount%0A%20%20%20%20pageInfo%20%7B%0A%20%20%20%20%20%20hasNextPage%0A%20%20%20%20%7D%0A%20%20%20%20edges%20%7B%0A%20%20%20%20%20%20cursor%0A%20%20%20%20%20%20object%20%7B%0A%20%20%20%20%20%20%20%20id%3A%20matchingString%0A%20%20%20%20%20%20%20%20name%3A%20matchingString%0A%20%20%20%20%20%20%7D%0A%20%20%20%20%7D%0A%20%20%7D%0A%20%20OrderType%3A%20searchStrings(simpleFilter%3A%20%7Btype%3A%20Order%2C%20tenantId%3A%20%24tenantId%7D%2C%20advancedFilter%3A%20%7BAND%3A%20%5B%7BEQUALS%3A%20%5B%7BSELECT%3A%20%22matchedFields%22%2C%20type%3A%20STRING%7D%2C%20%7BVALUE%3A%20%22orderType%22%2C%20type%3A%20STRING%7D%5D%7D%2C%20%24typeAheadFilter%5D%7D%2C%20cursorParams%3A%20%7Bfirst%3A%2050%2C%20sort%3A%20%7BfieldPath%3A%20%22matchingString%22%2C%20order%3A%20ASC%7D%7D)%20%7B%0A%20%20%20%20totalCount%0A%20%20%20%20pageInfo%20%7B%0A%20%20%20%20%20%20hasNextPage%0A%20%20%20%20%7D%0A%20%20%20%20edges%20%7B%0A%20%20%20%20%20%20cursor%0A%20%20%20%20%20%20object%20%7B%0A%20%20%20%20%20%20%20%20id%3A%20matchingString%0A%20%20%20%20%20%20%20%20name%3A%20matchingString%0A%20%20%20%20%20%20%7D%0A%20%20%20%20%7D%0A%20%20%7D%0A%20%20OrderStatus%3A%20searchStrings(simpleFilter%3A%20%7Btype%3A%20Order%2C%20tenantId%3A%20%24tenantId%7D%2C%20advancedFilter%3A%20%7BAND%3A%20%5B%7BEQUALS%3A%20%5B%7BSELECT%3A%20%22matchedFields%22%2C%20type%3A%20STRING%7D%2C%20%7BVALUE%3A%20%22orderStatus%22%2C%20type%3A%20STRING%7D%5D%7D%2C%20%24typeAheadFilter%5D%7D%2C%20cursorParams%3A%20%7Bfirst%3A%2050%2C%20sort%3A%20%7BfieldPath%3A%20%22matchingString%22%2C%20order%3A%20ASC%7D%7D)%20%7B%0A%20%20%20%20totalCount%0A%20%20%20%20pageInfo%20%7B%0A%20%20%20%20%20%20hasNextPage%0A%20%20%20%20%7D%0A%20%20%20%20edges%20%7B%0A%20%20%20%20%20%20cursor%0A%20%20%20%20%20%20object%20%7B%0A%20%20%20%20%20%20%20%20id%3A%20matchingString%0A%20%20%20%20%20%20%20%20name%3A%20matchingString%0A%20%20%20%20%20%20%7D%0A%20%20%20%20%7D%0A%20%20%7D%0A%7D%0A&variables=%7B%0A%20%20%22tenantId%22%3A%20%22a5de4a1b-d963-4158-9776-2c56786a7e2a%22%2C%0A%20%20%20%22typeAheadFilter%22%3A%20%7B%0A%20%20%20%20%22OR%22%3A%20%5B%0A%20%20%20%20%20%20%7B%0A%20%20%20%20%20%20%20%22EQUALS%22%3A%20%5B%0A%20%20%20%20%20%20%20%20%7B%0A%20%20%20%20%20%20%20%20%20%20%22SELECT%22%3A%20%22matchingString%22%2C%0A%20%20%20%20%20%20%20%20%20%20%22type%22%3A%20%22STRING%22%0A%20%20%20%20%20%20%20%20%7D%2C%0A%20%20%20%20%20%20%20%20%7B%0A%20%20%20%20%20%20%20%20%20%20%22VALUE%22%3A%20%22Corporal%20Brass%22%2C%0A%20%20%20%20%20%20%20%20%20%20%22type%22%3A%20%22STRING%22%0A%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%5D%0A%20%20%20%20%7D%0A%20%20%20%5D%0A%20%20%7D%0A%7D)
- Query Params

```javascript
{
  "tenantId": "a5de4a1b-d963-4158-9776-2c56786a7e2a",
   "typeAheadFilter": {
    "OR": [
      {
       "EQUALS": [
        {
          "SELECT": "matchingString",
          "type": "STRING"
        },
        {
          "VALUE": "Corporal Brass",
          "type": "STRING"
        }
      ]
    }
   ]
  }
}

```

- Widget Screenshot  
  /// Placeholder for Screenshot ///

</details>
<details>  
  
<summary>When selecting Order tab</summary>  
 
- GraphQL

```GraphQL
query OrderSearchResults($tenantId:String,$searchFieldsForString:SearchFieldsForStringInput,$cursorId:String,$pageLength:Int=20,$sortBy:String="id",$sortOrder:SortOrder=DESC,$customerNameFilter:BooleanExp={CONSTANT_VALUE:true},$customerIDFilter:BooleanExp={CONSTANT_VALUE:true},$supplierNameFilter:BooleanExp={CONSTANT_VALUE:true},$supplierIDFilter:BooleanExp={CONSTANT_VALUE:true},$shipFromLocationNameFilter:BooleanExp={CONSTANT_VALUE:true},$shipFromLocationIDFilter:BooleanExp={CONSTANT_VALUE:true},$shipToLocationNameFilter:BooleanExp={CONSTANT_VALUE:true},$shipToLocationIDFilter:BooleanExp={CONSTANT_VALUE:true},$orderTypeFilter:BooleanExp={CONSTANT_VALUE:true},$orderStatusFilter:BooleanExp={CONSTANT_VALUE:true}){orderSearchResults:businessObjects(hint:{viewId:"graph"},simpleFilter:{type:Order,tenantId:$tenantId,searchFieldsForString:$searchFieldsForString},advancedFilter:{AND:[$customerNameFilter,$customerIDFilter,$supplierNameFilter,$supplierIDFilter,$shipFromLocationNameFilter,$shipFromLocationIDFilter,$shipToLocationNameFilter,$shipToLocationIDFilter,$orderTypeFilter,$orderStatusFilter,{EXISTS:[{SELECT:"createReceived",type:STRING}]}]},cursorParams:{first:$pageLength,after:$cursorId,sort:{fieldPath:$sortBy,order:$sortOrder}}){totalCount pageInfo{hasNextPage endCursor}edges{cursor object{id...on Order{orderType createReceived orderStatus deliveryStatusByDate shipmentStatusByDate buyer{name organizationIdentifier}vendor{name organizationIdentifier}shipFromInstructionLocation{locationName locationIdentifier}shipToLocation{locationName locationIdentifier}orderIdentifier createdDate requestedShipDate plannedShipDate}}}}}

```
[OrderSearchResults](https://data.infohub.shared-services-wdc.np.wce.ibm.com/?query=query%20OrderSearchResults(%24tenantId%3A%20String%2C%20%24searchFieldsForString%3A%20SearchFieldsForStringInput%2C%20%24cursorId%3A%20String%2C%20%24pageLength%3A%20Int%20%3D%2020%2C%20%24sortBy%3A%20String%20%3D%20%22id%22%2C%20%24sortOrder%3A%20SortOrder%20%3D%20DESC%2C%20%24customerNameFilter%3A%20BooleanExp%20%3D%20%7BCONSTANT_VALUE%3A%20true%7D%2C%20%24customerIDFilter%3A%20BooleanExp%20%3D%20%7BCONSTANT_VALUE%3A%20true%7D%2C%20%24supplierNameFilter%3A%20BooleanExp%20%3D%20%7BCONSTANT_VALUE%3A%20true%7D%2C%20%24supplierIDFilter%3A%20BooleanExp%20%3D%20%7BCONSTANT_VALUE%3A%20true%7D%2C%20%24shipFromLocationNameFilter%3A%20BooleanExp%20%3D%20%7BCONSTANT_VALUE%3A%20true%7D%2C%20%24shipFromLocationIDFilter%3A%20BooleanExp%20%3D%20%7BCONSTANT_VALUE%3A%20true%7D%2C%20%24shipToLocationNameFilter%3A%20BooleanExp%20%3D%20%7BCONSTANT_VALUE%3A%20true%7D%2C%20%24shipToLocationIDFilter%3A%20BooleanExp%20%3D%20%7BCONSTANT_VALUE%3A%20true%7D%2C%20%24orderTypeFilter%3A%20BooleanExp%20%3D%20%7BCONSTANT_VALUE%3A%20true%7D%2C%20%24orderStatusFilter%3A%20BooleanExp%20%3D%20%7BCONSTANT_VALUE%3A%20true%7D)%20%7B%0A%20%20orderSearchResults%3A%20businessObjects(hint%3A%20%7BviewId%3A%20%22graph%22%7D%2C%20simpleFilter%3A%20%7Btype%3A%20Order%2C%20tenantId%3A%20%24tenantId%2C%20searchFieldsForString%3A%20%24searchFieldsForString%7D%2C%20advancedFilter%3A%20%7BAND%3A%20%5B%24customerNameFilter%2C%20%24customerIDFilter%2C%20%24supplierNameFilter%2C%20%24supplierIDFilter%2C%20%24shipFromLocationNameFilter%2C%20%24shipFromLocationIDFilter%2C%20%24shipToLocationNameFilter%2C%20%24shipToLocationIDFilter%2C%20%24orderTypeFilter%2C%20%24orderStatusFilter%2C%20%7BEXISTS%3A%20%5B%7BSELECT%3A%20%22createReceived%22%2C%20type%3A%20STRING%7D%5D%7D%5D%7D%2C%20cursorParams%3A%20%7Bfirst%3A%20%24pageLength%2C%20after%3A%20%24cursorId%2C%20sort%3A%20%7BfieldPath%3A%20%24sortBy%2C%20order%3A%20%24sortOrder%7D%7D)%20%7B%0A%20%20%20%20totalCount%0A%20%20%20%20pageInfo%20%7B%0A%20%20%20%20%20%20hasNextPage%0A%20%20%20%20%20%20endCursor%0A%20%20%20%20%7D%0A%20%20%20%20edges%20%7B%0A%20%20%20%20%20%20cursor%0A%20%20%20%20%20%20object%20%7B%0A%20%20%20%20%20%20%20%20id%0A%20%20%20%20%20%20%20%20...%20on%20Order%20%7B%0A%20%20%20%20%20%20%20%20%20%20orderType%0A%20%20%20%20%20%20%20%20%20%20createReceived%0A%20%20%20%20%20%20%20%20%20%20orderStatus%0A%20%20%20%20%20%20%20%20%20%20deliveryStatusByDate%0A%20%20%20%20%20%20%20%20%20%20shipmentStatusByDate%0A%20%20%20%20%20%20%20%20%20%20buyer%20%7B%0A%20%20%20%20%20%20%20%20%20%20%20%20name%0A%20%20%20%20%20%20%20%20%20%20%20%20organizationIdentifier%0A%20%20%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%20%20%20%20vendor%20%7B%0A%20%20%20%20%20%20%20%20%20%20%20%20name%0A%20%20%20%20%20%20%20%20%20%20%20%20organizationIdentifier%0A%20%20%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%20%20%20%20shipFromInstructionLocation%20%7B%0A%20%20%20%20%20%20%20%20%20%20%20%20locationName%0A%20%20%20%20%20%20%20%20%20%20%20%20locationIdentifier%0A%20%20%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%20%20%20%20shipToLocation%20%7B%0A%20%20%20%20%20%20%20%20%20%20%20%20locationName%0A%20%20%20%20%20%20%20%20%20%20%20%20locationIdentifier%0A%20%20%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%20%20%20%20orderIdentifier%0A%20%20%20%20%20%20%20%20%20%20createdDate%0A%20%20%20%20%20%20%20%20%20%20requestedShipDate%0A%20%20%20%20%20%20%20%20%20%20plannedShipDate%0A%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%7D%0A%20%20%20%20%7D%0A%20%20%7D%0A%7D%0A&variables=%7B%0A%20%20%22tenantId%22%3A%20%22a5de4a1b-d963-4158-9776-2c56786a7e2a%22%2C%0A%20%20%22sortOrder%22%3A%20%22DESC%22%0A%7D)
- Query Params

```javascript
{
  "tenantId": "a5de4a1b-d963-4158-9776-2c56786a7e2a",
  "sortOrder": "DESC",
   searchFieldsForString: {
fields: ["vendor.organizationIdentifier", "buyer.organizationIdentifier",
"shipFromInstructionLocation.locationIdentifier", "shipToLocation.locationIdentifier",
"shipFromInstructionLocation.locationName", "shipFromInstructionLocation.locationGroups.locationName", "buyer.name", "vendor.name", "shipToLocation.locationName", "shipToLocation.locationGroups.locationName"],
searchString: "LightTree Plant 1 Birmingham"
   }
}
```

- Widget Screenshot  
  /// Placeholder for Screenshot ///

</details>

## When selecting Orderline tab

<details>  
  
<summary> Orderline tab's Filter </summary>  
 
- GraphQL

```GraphQL
query OrderLineFilters($tenantId: String!, $typeAheadFilter: BooleanExp = {CONSTANT_VALUE: true}) {
  CustomerName: searchStrings(simpleFilter: {type: Organization, tenantId: $tenantId}, advancedFilter: {AND: [$typeAheadFilter, {EQUALS: [{SELECT: "matchedFields", type: STRING}, {VALUE: "name", type: STRING}]}]}, cursorParams: {first: 50, sort: {fieldPath: "matchingString", order: ASC}}) {
    totalCount
    pageInfo {
      hasNextPage
    }
    edges {
      cursor
      object {
        id: matchingString
        name: matchingString
      }
    }
  }
  CustomerIdentifier: searchStrings(simpleFilter: {type: Organization, tenantId: $tenantId}, advancedFilter: {AND: [$typeAheadFilter, {EQUALS: [{SELECT: "matchedFields", type: STRING}, {VALUE: "organizationIdentifier", type: STRING}]}]}, cursorParams: {first: 50, sort: {fieldPath: "matchingString", order: ASC}}) {
    totalCount
    pageInfo {
      hasNextPage
    }
    edges {
      cursor
      object {
        id: matchingString
        name: matchingString
      }
    }
  }
  SupplierName: searchStrings(simpleFilter: {type: Organization, tenantId: $tenantId}, advancedFilter: {AND: [$typeAheadFilter, {EQUALS: [{SELECT: "matchedFields", type: STRING}, {VALUE: "name", type: STRING}]}]}, cursorParams: {first: 50, sort: {fieldPath: "matchingString", order: ASC}}) {
    totalCount
    pageInfo {
      hasNextPage
    }
    edges {
      cursor
      object {
        id: matchingString
        name: matchingString
      }
    }
  }
  SupplierIdentifier: searchStrings(simpleFilter: {type: Organization, tenantId: $tenantId}, advancedFilter: {AND: [$typeAheadFilter, {EQUALS: [{SELECT: "matchedFields", type: STRING}, {VALUE: "organizationIdentifier", type: STRING}]}]}, cursorParams: {first: 50, sort: {fieldPath: "matchingString", order: ASC}}) {
    totalCount
    pageInfo {
      hasNextPage
    }
    edges {
      cursor
      object {
        id: matchingString
        name: matchingString
      }
    }
  }
  ProductCategory: searchStrings(simpleFilter: {type: Catalog, tenantId: $tenantId}, advancedFilter: {AND: [$typeAheadFilter, {EQUALS: [{SELECT: "matchedFields", type: STRING}, {VALUE: "name", type: STRING}]}]}, cursorParams: {first: 50, sort: {fieldPath: "matchingString", order: ASC}}) {
    totalCount
    pageInfo {
      hasNextPage
    }
    edges {
      cursor
      object {
        id: matchingString
        name: matchingString
      }
    }
  }
  ShipFromLocationName: searchStrings(simpleFilter: {type: Location, tenantId: $tenantId}, advancedFilter: {AND: [$typeAheadFilter, {EQUALS: [{SELECT: "matchedFields", type: STRING}, {VALUE: "locationName", type: STRING}]}]}, cursorParams: {first: 50, sort: {fieldPath: "matchingString", order: ASC}}) {
    totalCount
    pageInfo {
      hasNextPage
    }
    edges {
      cursor
      object {
        id: matchingString
        name: matchingString
      }
    }
  }
  ShipFromLocationIdentifier: searchStrings(simpleFilter: {type: Location, tenantId: $tenantId}, advancedFilter: {AND: [$typeAheadFilter, {EQUALS: [{SELECT: "matchedFields", type: STRING}, {VALUE: "locationIdentifier", type: STRING}]}]}, cursorParams: {first: 50, sort: {fieldPath: "matchingString", order: ASC}}) {
    totalCount
    pageInfo {
      hasNextPage
    }
    edges {
      cursor
      object {
        id: matchingString
        name: matchingString
      }
    }
  }
  ShipToLocationName: searchStrings(simpleFilter: {type: Location, tenantId: $tenantId}, advancedFilter: {AND: [$typeAheadFilter, {EQUALS: [{SELECT: "matchedFields", type: STRING}, {VALUE: "locationName", type: STRING}]}]}, cursorParams: {first: 50, sort: {fieldPath: "matchingString", order: ASC}}) {
    totalCount
    pageInfo {
      hasNextPage
    }
    edges {
      cursor
      object {
        id: matchingString
        name: matchingString
      }
    }
  }
  ShipToLocationIdentifier: searchStrings(simpleFilter: {type: Location, tenantId: $tenantId}, advancedFilter: {AND: [$typeAheadFilter, {EQUALS: [{SELECT: "matchedFields", type: STRING}, {VALUE: "locationIdentifier", type: STRING}]}]}, cursorParams: {first: 50, sort: {fieldPath: "matchingString", order: ASC}}) {
    totalCount
    pageInfo {
      hasNextPage
    }
    edges {
      cursor
      object {
        id: matchingString
        name: matchingString
      }
    }
  }
  OrderType: searchStrings(simpleFilter: {type: Order, tenantId: $tenantId}, advancedFilter: {AND: [$typeAheadFilter, {EQUALS: [{SELECT: "matchedFields", type: STRING}, {VALUE: "orderType", type: STRING}]}]}, cursorParams: {first: 50, sort: {fieldPath: "matchingString", order: ASC}}) {
    totalCount
    pageInfo {
      hasNextPage
    }
    edges {
      cursor
      object {
        id: matchingString
        name: matchingString
      }
    }
  }
  OrderStatus: searchStrings(simpleFilter: {type: OrderLine, tenantId: $tenantId}, advancedFilter: {AND: [$typeAheadFilter, {EQUALS: [{SELECT: "matchedFields", type: STRING}, {VALUE: "status", type: STRING}]}]}, cursorParams: {first: 50, sort: {fieldPath: "matchingString", order: ASC}}) {
    totalCount
    pageInfo {
      hasNextPage
    }
    edges {
      cursor
      object {
        id: matchingString
        name: matchingString
      }
    }
  }
}

```
[OrderLineFilters](https://data.infohub.shared-services-wdc.np.wce.ibm.com/?query=query%20OrderLineFilters(%24tenantId%3A%20String!%2C%20%24typeAheadFilter%3A%20BooleanExp%20%3D%20%7BCONSTANT_VALUE%3A%20true%7D)%20%7B%0A%20%20CustomerName%3A%20searchStrings(simpleFilter%3A%20%7Btype%3A%20Organization%2C%20tenantId%3A%20%24tenantId%7D%2C%20advancedFilter%3A%20%7BAND%3A%20%5B%24typeAheadFilter%2C%20%7BEQUALS%3A%20%5B%7BSELECT%3A%20%22matchedFields%22%2C%20type%3A%20STRING%7D%2C%20%7BVALUE%3A%20%22name%22%2C%20type%3A%20STRING%7D%5D%7D%5D%7D%2C%20cursorParams%3A%20%7Bfirst%3A%2050%2C%20sort%3A%20%7BfieldPath%3A%20%22matchingString%22%2C%20order%3A%20ASC%7D%7D)%20%7B%0A%20%20%20%20totalCount%0A%20%20%20%20pageInfo%20%7B%0A%20%20%20%20%20%20hasNextPage%0A%20%20%20%20%7D%0A%20%20%20%20edges%20%7B%0A%20%20%20%20%20%20cursor%0A%20%20%20%20%20%20object%20%7B%0A%20%20%20%20%20%20%20%20id%3A%20matchingString%0A%20%20%20%20%20%20%20%20name%3A%20matchingString%0A%20%20%20%20%20%20%7D%0A%20%20%20%20%7D%0A%20%20%7D%0A%20%20CustomerIdentifier%3A%20searchStrings(simpleFilter%3A%20%7Btype%3A%20Organization%2C%20tenantId%3A%20%24tenantId%7D%2C%20advancedFilter%3A%20%7BAND%3A%20%5B%24typeAheadFilter%2C%20%7BEQUALS%3A%20%5B%7BSELECT%3A%20%22matchedFields%22%2C%20type%3A%20STRING%7D%2C%20%7BVALUE%3A%20%22organizationIdentifier%22%2C%20type%3A%20STRING%7D%5D%7D%5D%7D%2C%20cursorParams%3A%20%7Bfirst%3A%2050%2C%20sort%3A%20%7BfieldPath%3A%20%22matchingString%22%2C%20order%3A%20ASC%7D%7D)%20%7B%0A%20%20%20%20totalCount%0A%20%20%20%20pageInfo%20%7B%0A%20%20%20%20%20%20hasNextPage%0A%20%20%20%20%7D%0A%20%20%20%20edges%20%7B%0A%20%20%20%20%20%20cursor%0A%20%20%20%20%20%20object%20%7B%0A%20%20%20%20%20%20%20%20id%3A%20matchingString%0A%20%20%20%20%20%20%20%20name%3A%20matchingString%0A%20%20%20%20%20%20%7D%0A%20%20%20%20%7D%0A%20%20%7D%0A%20%20SupplierName%3A%20searchStrings(simpleFilter%3A%20%7Btype%3A%20Organization%2C%20tenantId%3A%20%24tenantId%7D%2C%20advancedFilter%3A%20%7BAND%3A%20%5B%24typeAheadFilter%2C%20%7BEQUALS%3A%20%5B%7BSELECT%3A%20%22matchedFields%22%2C%20type%3A%20STRING%7D%2C%20%7BVALUE%3A%20%22name%22%2C%20type%3A%20STRING%7D%5D%7D%5D%7D%2C%20cursorParams%3A%20%7Bfirst%3A%2050%2C%20sort%3A%20%7BfieldPath%3A%20%22matchingString%22%2C%20order%3A%20ASC%7D%7D)%20%7B%0A%20%20%20%20totalCount%0A%20%20%20%20pageInfo%20%7B%0A%20%20%20%20%20%20hasNextPage%0A%20%20%20%20%7D%0A%20%20%20%20edges%20%7B%0A%20%20%20%20%20%20cursor%0A%20%20%20%20%20%20object%20%7B%0A%20%20%20%20%20%20%20%20id%3A%20matchingString%0A%20%20%20%20%20%20%20%20name%3A%20matchingString%0A%20%20%20%20%20%20%7D%0A%20%20%20%20%7D%0A%20%20%7D%0A%20%20SupplierIdentifier%3A%20searchStrings(simpleFilter%3A%20%7Btype%3A%20Organization%2C%20tenantId%3A%20%24tenantId%7D%2C%20advancedFilter%3A%20%7BAND%3A%20%5B%24typeAheadFilter%2C%20%7BEQUALS%3A%20%5B%7BSELECT%3A%20%22matchedFields%22%2C%20type%3A%20STRING%7D%2C%20%7BVALUE%3A%20%22organizationIdentifier%22%2C%20type%3A%20STRING%7D%5D%7D%5D%7D%2C%20cursorParams%3A%20%7Bfirst%3A%2050%2C%20sort%3A%20%7BfieldPath%3A%20%22matchingString%22%2C%20order%3A%20ASC%7D%7D)%20%7B%0A%20%20%20%20totalCount%0A%20%20%20%20pageInfo%20%7B%0A%20%20%20%20%20%20hasNextPage%0A%20%20%20%20%7D%0A%20%20%20%20edges%20%7B%0A%20%20%20%20%20%20cursor%0A%20%20%20%20%20%20object%20%7B%0A%20%20%20%20%20%20%20%20id%3A%20matchingString%0A%20%20%20%20%20%20%20%20name%3A%20matchingString%0A%20%20%20%20%20%20%7D%0A%20%20%20%20%7D%0A%20%20%7D%0A%20%20ProductCategory%3A%20searchStrings(simpleFilter%3A%20%7Btype%3A%20Catalog%2C%20tenantId%3A%20%24tenantId%7D%2C%20advancedFilter%3A%20%7BAND%3A%20%5B%24typeAheadFilter%2C%20%7BEQUALS%3A%20%5B%7BSELECT%3A%20%22matchedFields%22%2C%20type%3A%20STRING%7D%2C%20%7BVALUE%3A%20%22name%22%2C%20type%3A%20STRING%7D%5D%7D%5D%7D%2C%20cursorParams%3A%20%7Bfirst%3A%2050%2C%20sort%3A%20%7BfieldPath%3A%20%22matchingString%22%2C%20order%3A%20ASC%7D%7D)%20%7B%0A%20%20%20%20totalCount%0A%20%20%20%20pageInfo%20%7B%0A%20%20%20%20%20%20hasNextPage%0A%20%20%20%20%7D%0A%20%20%20%20edges%20%7B%0A%20%20%20%20%20%20cursor%0A%20%20%20%20%20%20object%20%7B%0A%20%20%20%20%20%20%20%20id%3A%20matchingString%0A%20%20%20%20%20%20%20%20name%3A%20matchingString%0A%20%20%20%20%20%20%7D%0A%20%20%20%20%7D%0A%20%20%7D%0A%20%20ShipFromLocationName%3A%20searchStrings(simpleFilter%3A%20%7Btype%3A%20Location%2C%20tenantId%3A%20%24tenantId%7D%2C%20advancedFilter%3A%20%7BAND%3A%20%5B%24typeAheadFilter%2C%20%7BEQUALS%3A%20%5B%7BSELECT%3A%20%22matchedFields%22%2C%20type%3A%20STRING%7D%2C%20%7BVALUE%3A%20%22locationName%22%2C%20type%3A%20STRING%7D%5D%7D%5D%7D%2C%20cursorParams%3A%20%7Bfirst%3A%2050%2C%20sort%3A%20%7BfieldPath%3A%20%22matchingString%22%2C%20order%3A%20ASC%7D%7D)%20%7B%0A%20%20%20%20totalCount%0A%20%20%20%20pageInfo%20%7B%0A%20%20%20%20%20%20hasNextPage%0A%20%20%20%20%7D%0A%20%20%20%20edges%20%7B%0A%20%20%20%20%20%20cursor%0A%20%20%20%20%20%20object%20%7B%0A%20%20%20%20%20%20%20%20id%3A%20matchingString%0A%20%20%20%20%20%20%20%20name%3A%20matchingString%0A%20%20%20%20%20%20%7D%0A%20%20%20%20%7D%0A%20%20%7D%0A%20%20ShipFromLocationIdentifier%3A%20searchStrings(simpleFilter%3A%20%7Btype%3A%20Location%2C%20tenantId%3A%20%24tenantId%7D%2C%20advancedFilter%3A%20%7BAND%3A%20%5B%24typeAheadFilter%2C%20%7BEQUALS%3A%20%5B%7BSELECT%3A%20%22matchedFields%22%2C%20type%3A%20STRING%7D%2C%20%7BVALUE%3A%20%22locationIdentifier%22%2C%20type%3A%20STRING%7D%5D%7D%5D%7D%2C%20cursorParams%3A%20%7Bfirst%3A%2050%2C%20sort%3A%20%7BfieldPath%3A%20%22matchingString%22%2C%20order%3A%20ASC%7D%7D)%20%7B%0A%20%20%20%20totalCount%0A%20%20%20%20pageInfo%20%7B%0A%20%20%20%20%20%20hasNextPage%0A%20%20%20%20%7D%0A%20%20%20%20edges%20%7B%0A%20%20%20%20%20%20cursor%0A%20%20%20%20%20%20object%20%7B%0A%20%20%20%20%20%20%20%20id%3A%20matchingString%0A%20%20%20%20%20%20%20%20name%3A%20matchingString%0A%20%20%20%20%20%20%7D%0A%20%20%20%20%7D%0A%20%20%7D%0A%20%20ShipToLocationName%3A%20searchStrings(simpleFilter%3A%20%7Btype%3A%20Location%2C%20tenantId%3A%20%24tenantId%7D%2C%20advancedFilter%3A%20%7BAND%3A%20%5B%24typeAheadFilter%2C%20%7BEQUALS%3A%20%5B%7BSELECT%3A%20%22matchedFields%22%2C%20type%3A%20STRING%7D%2C%20%7BVALUE%3A%20%22locationName%22%2C%20type%3A%20STRING%7D%5D%7D%5D%7D%2C%20cursorParams%3A%20%7Bfirst%3A%2050%2C%20sort%3A%20%7BfieldPath%3A%20%22matchingString%22%2C%20order%3A%20ASC%7D%7D)%20%7B%0A%20%20%20%20totalCount%0A%20%20%20%20pageInfo%20%7B%0A%20%20%20%20%20%20hasNextPage%0A%20%20%20%20%7D%0A%20%20%20%20edges%20%7B%0A%20%20%20%20%20%20cursor%0A%20%20%20%20%20%20object%20%7B%0A%20%20%20%20%20%20%20%20id%3A%20matchingString%0A%20%20%20%20%20%20%20%20name%3A%20matchingString%0A%20%20%20%20%20%20%7D%0A%20%20%20%20%7D%0A%20%20%7D%0A%20%20ShipToLocationIdentifier%3A%20searchStrings(simpleFilter%3A%20%7Btype%3A%20Location%2C%20tenantId%3A%20%24tenantId%7D%2C%20advancedFilter%3A%20%7BAND%3A%20%5B%24typeAheadFilter%2C%20%7BEQUALS%3A%20%5B%7BSELECT%3A%20%22matchedFields%22%2C%20type%3A%20STRING%7D%2C%20%7BVALUE%3A%20%22locationIdentifier%22%2C%20type%3A%20STRING%7D%5D%7D%5D%7D%2C%20cursorParams%3A%20%7Bfirst%3A%2050%2C%20sort%3A%20%7BfieldPath%3A%20%22matchingString%22%2C%20order%3A%20ASC%7D%7D)%20%7B%0A%20%20%20%20totalCount%0A%20%20%20%20pageInfo%20%7B%0A%20%20%20%20%20%20hasNextPage%0A%20%20%20%20%7D%0A%20%20%20%20edges%20%7B%0A%20%20%20%20%20%20cursor%0A%20%20%20%20%20%20object%20%7B%0A%20%20%20%20%20%20%20%20id%3A%20matchingString%0A%20%20%20%20%20%20%20%20name%3A%20matchingString%0A%20%20%20%20%20%20%7D%0A%20%20%20%20%7D%0A%20%20%7D%0A%20%20OrderType%3A%20searchStrings(simpleFilter%3A%20%7Btype%3A%20Order%2C%20tenantId%3A%20%24tenantId%7D%2C%20advancedFilter%3A%20%7BAND%3A%20%5B%24typeAheadFilter%2C%20%7BEQUALS%3A%20%5B%7BSELECT%3A%20%22matchedFields%22%2C%20type%3A%20STRING%7D%2C%20%7BVALUE%3A%20%22orderType%22%2C%20type%3A%20STRING%7D%5D%7D%5D%7D%2C%20cursorParams%3A%20%7Bfirst%3A%2050%2C%20sort%3A%20%7BfieldPath%3A%20%22matchingString%22%2C%20order%3A%20ASC%7D%7D)%20%7B%0A%20%20%20%20totalCount%0A%20%20%20%20pageInfo%20%7B%0A%20%20%20%20%20%20hasNextPage%0A%20%20%20%20%7D%0A%20%20%20%20edges%20%7B%0A%20%20%20%20%20%20cursor%0A%20%20%20%20%20%20object%20%7B%0A%20%20%20%20%20%20%20%20id%3A%20matchingString%0A%20%20%20%20%20%20%20%20name%3A%20matchingString%0A%20%20%20%20%20%20%7D%0A%20%20%20%20%7D%0A%20%20%7D%0A%20%20OrderStatus%3A%20searchStrings(simpleFilter%3A%20%7Btype%3A%20OrderLine%2C%20tenantId%3A%20%24tenantId%7D%2C%20advancedFilter%3A%20%7BAND%3A%20%5B%24typeAheadFilter%2C%20%7BEQUALS%3A%20%5B%7BSELECT%3A%20%22matchedFields%22%2C%20type%3A%20STRING%7D%2C%20%7BVALUE%3A%20%22status%22%2C%20type%3A%20STRING%7D%5D%7D%5D%7D%2C%20cursorParams%3A%20%7Bfirst%3A%2050%2C%20sort%3A%20%7BfieldPath%3A%20%22matchingString%22%2C%20order%3A%20ASC%7D%7D)%20%7B%0A%20%20%20%20totalCount%0A%20%20%20%20pageInfo%20%7B%0A%20%20%20%20%20%20hasNextPage%0A%20%20%20%20%7D%0A%20%20%20%20edges%20%7B%0A%20%20%20%20%20%20cursor%0A%20%20%20%20%20%20object%20%7B%0A%20%20%20%20%20%20%20%20id%3A%20matchingString%0A%20%20%20%20%20%20%20%20name%3A%20matchingString%0A%20%20%20%20%20%20%7D%0A%20%20%20%20%7D%0A%20%20%7D%0A%7D%0A&variables=%7B%0A%20%20%22tenantId%22%3A%20%22a5de4a1b-d963-4158-9776-2c56786a7e2a%22%2C%0A%20%20%20%22typeAheadFilter%22%3A%20%7B%0A%20%20%20%20%22OR%22%3A%20%5B%0A%20%20%20%20%20%20%7B%0A%20%20%20%20%20%20%20%22EQUALS%22%3A%20%5B%0A%20%20%20%20%20%20%20%20%7B%0A%20%20%20%20%20%20%20%20%20%20%22SELECT%22%3A%20%22matchingString%22%2C%0A%20%20%20%20%20%20%20%20%20%20%22type%22%3A%20%22STRING%22%0A%20%20%20%20%20%20%20%20%7D%2C%0A%20%20%20%20%20%20%20%20%7B%0A%20%20%20%20%20%20%20%20%20%20%22VALUE%22%3A%20%22Amos%20Wire%20Products%20Inc%22%2C%0A%20%20%20%20%20%20%20%20%20%20%22type%22%3A%20%22STRING%22%0A%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%5D%0A%20%20%20%20%7D%0A%20%20%20%5D%0A%20%20%7D%0A%7D)
- Query Params

```javascript
{
  "tenantId": "a5de4a1b-d963-4158-9776-2c56786a7e2a",
   "typeAheadFilter": {
    "OR": [
      {
       "EQUALS": [
        {
          "SELECT": "matchingString",
          "type": "STRING"
        },
        {
          "VALUE": "Amos Wire Products Inc",
          "type": "STRING"
        }
      ]
    }
   ]
  }
}

```

- Widget Screenshot  
  /// Placeholder for Screenshot ///

</details>
<details>  
  
<summary>When selecting Orderline tab</summary>  
 
- GraphQL

```GraphQL
query OrderLineSearchResults($tenantId:String,$searchFieldsForString:SearchFieldsForStringInput,$cursorId:String,$pageLength:Int=20,$sortBy:String="orderLineIdentifier",$sortOrder:SortOrder=DESC,$customerNameFilter:BooleanExp={CONSTANT_VALUE:true},$customerIDFilter:BooleanExp={CONSTANT_VALUE:true},$supplierNameFilter:BooleanExp={CONSTANT_VALUE:true},$supplierIDFilter:BooleanExp={CONSTANT_VALUE:true},$shipFromLocationNameFilter:BooleanExp={CONSTANT_VALUE:true},$shipFromLocationIDFilter:BooleanExp={CONSTANT_VALUE:true},$shipToLocationNameFilter:BooleanExp={CONSTANT_VALUE:true},$shipToLocationIDFilter:BooleanExp={CONSTANT_VALUE:true},$orderTypeFilter:BooleanExp={CONSTANT_VALUE:true},$orderStatusFilter:BooleanExp={CONSTANT_VALUE:true},$productCategoryFilter:BooleanExp={CONSTANT_VALUE:true}){orderLineSearchResults:businessObjects(hint:{viewId:"graph"},simpleFilter:{type:OrderLine,tenantId:$tenantId,searchFieldsForString:$searchFieldsForString},advancedFilter:{AND:[$customerNameFilter,$customerIDFilter,$supplierNameFilter,$supplierIDFilter,$shipFromLocationNameFilter,$shipFromLocationIDFilter,$shipToLocationNameFilter,$shipToLocationIDFilter,$orderTypeFilter,$orderStatusFilter,$productCategoryFilter,{EXISTS:[{SELECT:"createReceived",type:STRING}]}]},cursorParams:{first:$pageLength,after:$cursorId,sort:{fieldPath:$sortBy,order:$sortOrder}}){totalCount pageInfo{hasNextPage endCursor}edges{cursor object{id...on OrderLine{orderLineNumber createReceived order{orderIdentifier orderType buyer{name organizationIdentifier}vendor{name organizationIdentifier}shipToLocation{locationName locationIdentifier}shipFromInstructionLocation{locationName locationIdentifier}}deliveryStatusByDate shipmentStatusByDate orderLineIdentifier status createdDate requestedShipDate plannedShipDate quantity quantityUnits product{name partNumber category{name}}}}}}}


```
[OrderLineSearchResults](https://data.infohub.shared-services-wdc.np.wce.ibm.com/?query=query%20OrderLineSearchResults(%24tenantId%3A%20String%2C%20%24searchFieldsForString%3A%20SearchFieldsForStringInput%2C%20%24cursorId%3A%20String%2C%20%24pageLength%3A%20Int%20%3D%2020%2C%20%24sortBy%3A%20String%20%3D%20%22orderLineIdentifier%22%2C%20%24sortOrder%3A%20SortOrder%20%3D%20DESC%2C%20%24customerNameFilter%3A%20BooleanExp%20%3D%20%7BCONSTANT_VALUE%3A%20true%7D%2C%20%24customerIDFilter%3A%20BooleanExp%20%3D%20%7BCONSTANT_VALUE%3A%20true%7D%2C%20%24supplierNameFilter%3A%20BooleanExp%20%3D%20%7BCONSTANT_VALUE%3A%20true%7D%2C%20%24supplierIDFilter%3A%20BooleanExp%20%3D%20%7BCONSTANT_VALUE%3A%20true%7D%2C%20%24shipFromLocationNameFilter%3A%20BooleanExp%20%3D%20%7BCONSTANT_VALUE%3A%20true%7D%2C%20%24shipFromLocationIDFilter%3A%20BooleanExp%20%3D%20%7BCONSTANT_VALUE%3A%20true%7D%2C%20%24shipToLocationNameFilter%3A%20BooleanExp%20%3D%20%7BCONSTANT_VALUE%3A%20true%7D%2C%20%24shipToLocationIDFilter%3A%20BooleanExp%20%3D%20%7BCONSTANT_VALUE%3A%20true%7D%2C%20%24orderTypeFilter%3A%20BooleanExp%20%3D%20%7BCONSTANT_VALUE%3A%20true%7D%2C%20%24orderStatusFilter%3A%20BooleanExp%20%3D%20%7BCONSTANT_VALUE%3A%20true%7D%2C%20%24productCategoryFilter%3A%20BooleanExp%20%3D%20%7BCONSTANT_VALUE%3A%20true%7D)%20%7B%0A%20%20orderLineSearchResults%3A%20businessObjects(hint%3A%20%7BviewId%3A%20%22graph%22%7D%2C%20simpleFilter%3A%20%7Btype%3A%20OrderLine%2C%20tenantId%3A%20%24tenantId%2C%20searchFieldsForString%3A%20%24searchFieldsForString%7D%2C%20advancedFilter%3A%20%7BAND%3A%20%5B%24customerNameFilter%2C%20%24customerIDFilter%2C%20%24supplierNameFilter%2C%20%24supplierIDFilter%2C%20%24shipFromLocationNameFilter%2C%20%24shipFromLocationIDFilter%2C%20%24shipToLocationNameFilter%2C%20%24shipToLocationIDFilter%2C%20%24orderTypeFilter%2C%20%24orderStatusFilter%2C%20%24productCategoryFilter%2C%20%7BEXISTS%3A%20%5B%7BSELECT%3A%20%22createReceived%22%2C%20type%3A%20STRING%7D%5D%7D%5D%7D%2C%20cursorParams%3A%20%7Bfirst%3A%20%24pageLength%2C%20after%3A%20%24cursorId%2C%20sort%3A%20%7BfieldPath%3A%20%24sortBy%2C%20order%3A%20%24sortOrder%7D%7D)%20%7B%0A%20%20%20%20totalCount%0A%20%20%20%20pageInfo%20%7B%0A%20%20%20%20%20%20hasNextPage%0A%20%20%20%20%20%20endCursor%0A%20%20%20%20%7D%0A%20%20%20%20edges%20%7B%0A%20%20%20%20%20%20cursor%0A%20%20%20%20%20%20object%20%7B%0A%20%20%20%20%20%20%20%20id%0A%20%20%20%20%20%20%20%20...%20on%20OrderLine%20%7B%0A%20%20%20%20%20%20%20%20%20%20orderLineNumber%0A%20%20%20%20%20%20%20%20%20%20createReceived%0A%20%20%20%20%20%20%20%20%20%20order%20%7B%0A%20%20%20%20%20%20%20%20%20%20%20%20orderIdentifier%0A%20%20%20%20%20%20%20%20%20%20%20%20orderType%0A%20%20%20%20%20%20%20%20%20%20%20%20buyer%20%7B%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20name%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20organizationIdentifier%0A%20%20%20%20%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%20%20%20%20%20%20vendor%20%7B%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20name%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20organizationIdentifier%0A%20%20%20%20%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%20%20%20%20%20%20shipToLocation%20%7B%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20locationName%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20locationIdentifier%0A%20%20%20%20%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%20%20%20%20%20%20shipFromInstructionLocation%20%7B%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20locationName%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20locationIdentifier%0A%20%20%20%20%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%20%20%20%20deliveryStatusByDate%0A%20%20%20%20%20%20%20%20%20%20shipmentStatusByDate%0A%20%20%20%20%20%20%20%20%20%20orderLineIdentifier%0A%20%20%20%20%20%20%20%20%20%20status%0A%20%20%20%20%20%20%20%20%20%20createdDate%0A%20%20%20%20%20%20%20%20%20%20requestedShipDate%0A%20%20%20%20%20%20%20%20%20%20plannedShipDate%0A%20%20%20%20%20%20%20%20%20%20quantity%0A%20%20%20%20%20%20%20%20%20%20quantityUnits%0A%20%20%20%20%20%20%20%20%20%20product%20%7B%0A%20%20%20%20%20%20%20%20%20%20%20%20name%0A%20%20%20%20%20%20%20%20%20%20%20%20partNumber%0A%20%20%20%20%20%20%20%20%20%20%20%20category%20%7B%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20name%0A%20%20%20%20%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%7D%0A%20%20%20%20%7D%0A%20%20%7D%0A%7D%0A&variables=%7B%0A%20%20%22tenantId%22%3A%20%22a5de4a1b-d963-4158-9776-2c56786a7e2a%22%2C%0A%20%20%22sortOrder%22%3A%20%22DESC%22%0A%7D)
- Query Params

```javascript
{
  "tenantId": "a5de4a1b-d963-4158-9776-2c56786a7e2a",
  "sortOrder": "DESC",
searchFieldsForString: {
fields: ["product.partNumber", "order.vendor.organizationIdentifier", "order.buyer.organizationIdentifier",
"order.shipFromInstructionLocation.locationIdentifier", "order.shipToLocation.locationIdentifier", "product.name",
"product.category.name", "order.buyer.name", "order.vendor.name", "order.shipFromInstructionLocation.locationName", "order.shipToLocation.locationName", "order.shipFromInstructionLocation.locationGroups.locationName", "order.shipToLocation.locationGroups.locationName"],
searchString: "LightTree Plant 1 Birmingham"
}
}
```

- Widget Screenshot  
  /// Placeholder for Screenshot ///

</details>

## When selecting DemandPlan tab

<details>  
  
<summary> DemandPlan tab's Filter </summary>  
 
- GraphQL

```GraphQL
query DemandPlanFilters($tenantId: String!, $typeAheadFilter: BooleanExp = {CONSTANT_VALUE: true}) {
  LocationName: searchStrings(simpleFilter: {type: Location, tenantId: $tenantId}, advancedFilter: {AND: [{EQUALS: [{SELECT: "matchedFields", type: STRING}, {VALUE: "locationName", type: STRING}]}, $typeAheadFilter]}, cursorParams: {first: 50, sort: {fieldPath: "matchingString", order: ASC}}) {
    totalCount
    pageInfo {
      hasNextPage
    }
    edges {
      cursor
      object {
        id: matchingString
        name: matchingString
      }
    }
  }
  LocationIdentifier: searchStrings(simpleFilter: {type: Location, tenantId: $tenantId}, advancedFilter: {AND: [{EQUALS: [{SELECT: "matchedFields", type: STRING}, {VALUE: "locationIdentifier", type: STRING}]}, $typeAheadFilter]}, cursorParams: {first: 50, sort: {fieldPath: "matchingString", order: ASC}}) {
    totalCount
    pageInfo {
      hasNextPage
    }
    edges {
      cursor
      object {
        id: matchingString
        name: matchingString
      }
    }
  }
  ProductCategory: searchStrings(simpleFilter: {type: Catalog, tenantId: $tenantId}, advancedFilter: {AND: [{EQUALS: [{SELECT: "matchedFields", type: STRING}, {VALUE: "name", type: STRING}]}, $typeAheadFilter]}, cursorParams: {first: 50, sort: {fieldPath: "matchingString", order: ASC}}) {
    totalCount
    pageInfo {
      hasNextPage
    }
    edges {
      cursor
      object {
        id: matchingString
        name: matchingString
      }
    }
  }
  PlanParentType: searchStrings(simpleFilter: {type: DemandPlan, tenantId: $tenantId}, advancedFilter: {AND: [{EQUALS: [{SELECT: "matchedFields", type: STRING}, {VALUE: "planParentType", type: STRING}]}, $typeAheadFilter]}, cursorParams: {first: 50, sort: {fieldPath: "matchingString", order: ASC}}) {
    totalCount
    pageInfo {
      hasNextPage
    }
    edges {
      cursor
      object {
        id: matchingString
        name: matchingString
      }
    }
  }
  PlanType: searchStrings(simpleFilter: {type: DemandPlan, tenantId: $tenantId}, advancedFilter: {AND: [{EQUALS: [{SELECT: "matchedFields", type: STRING}, {VALUE: "planType", type: STRING}]}, $typeAheadFilter]}, cursorParams: {first: 50, sort: {fieldPath: "matchingString", order: ASC}}) {
    totalCount
    pageInfo {
      hasNextPage
    }
    edges {
      cursor
      object {
        id: matchingString
        name: matchingString
      }
    }
  }
  PlanningCycle: searchStrings(simpleFilter: {type: DemandPlan, tenantId: $tenantId}, advancedFilter: {AND: [{EQUALS: [{SELECT: "matchedFields", type: STRING}, {VALUE: "planningCycle", type: STRING}]}, $typeAheadFilter]}, cursorParams: {first: 50, sort: {fieldPath: "matchingString", order: ASC}}) {
    totalCount
    pageInfo {
      hasNextPage
    }
    edges {
      cursor
      object {
        id: matchingString
        name: matchingString
      }
    }
  }
}


```
[DemandPlanFilters](https://data.infohub.shared-services-wdc.np.wce.ibm.com/?query=query%20DemandPlanFilters(%24tenantId%3A%20String!%2C%20%24typeAheadFilter%3A%20BooleanExp%20%3D%20%7BCONSTANT_VALUE%3A%20true%7D)%20%7B%0A%20%20LocationName%3A%20searchStrings(simpleFilter%3A%20%7Btype%3A%20Location%2C%20tenantId%3A%20%24tenantId%7D%2C%20advancedFilter%3A%20%7BAND%3A%20%5B%7BEQUALS%3A%20%5B%7BSELECT%3A%20%22matchedFields%22%2C%20type%3A%20STRING%7D%2C%20%7BVALUE%3A%20%22locationName%22%2C%20type%3A%20STRING%7D%5D%7D%2C%20%24typeAheadFilter%5D%7D%2C%20cursorParams%3A%20%7Bfirst%3A%2050%2C%20sort%3A%20%7BfieldPath%3A%20%22matchingString%22%2C%20order%3A%20ASC%7D%7D)%20%7B%0A%20%20%20%20totalCount%0A%20%20%20%20pageInfo%20%7B%0A%20%20%20%20%20%20hasNextPage%0A%20%20%20%20%7D%0A%20%20%20%20edges%20%7B%0A%20%20%20%20%20%20cursor%0A%20%20%20%20%20%20object%20%7B%0A%20%20%20%20%20%20%20%20id%3A%20matchingString%0A%20%20%20%20%20%20%20%20name%3A%20matchingString%0A%20%20%20%20%20%20%7D%0A%20%20%20%20%7D%0A%20%20%7D%0A%20%20LocationIdentifier%3A%20searchStrings(simpleFilter%3A%20%7Btype%3A%20Location%2C%20tenantId%3A%20%24tenantId%7D%2C%20advancedFilter%3A%20%7BAND%3A%20%5B%7BEQUALS%3A%20%5B%7BSELECT%3A%20%22matchedFields%22%2C%20type%3A%20STRING%7D%2C%20%7BVALUE%3A%20%22locationIdentifier%22%2C%20type%3A%20STRING%7D%5D%7D%2C%20%24typeAheadFilter%5D%7D%2C%20cursorParams%3A%20%7Bfirst%3A%2050%2C%20sort%3A%20%7BfieldPath%3A%20%22matchingString%22%2C%20order%3A%20ASC%7D%7D)%20%7B%0A%20%20%20%20totalCount%0A%20%20%20%20pageInfo%20%7B%0A%20%20%20%20%20%20hasNextPage%0A%20%20%20%20%7D%0A%20%20%20%20edges%20%7B%0A%20%20%20%20%20%20cursor%0A%20%20%20%20%20%20object%20%7B%0A%20%20%20%20%20%20%20%20id%3A%20matchingString%0A%20%20%20%20%20%20%20%20name%3A%20matchingString%0A%20%20%20%20%20%20%7D%0A%20%20%20%20%7D%0A%20%20%7D%0A%20%20ProductCategory%3A%20searchStrings(simpleFilter%3A%20%7Btype%3A%20Catalog%2C%20tenantId%3A%20%24tenantId%7D%2C%20advancedFilter%3A%20%7BAND%3A%20%5B%7BEQUALS%3A%20%5B%7BSELECT%3A%20%22matchedFields%22%2C%20type%3A%20STRING%7D%2C%20%7BVALUE%3A%20%22name%22%2C%20type%3A%20STRING%7D%5D%7D%2C%20%24typeAheadFilter%5D%7D%2C%20cursorParams%3A%20%7Bfirst%3A%2050%2C%20sort%3A%20%7BfieldPath%3A%20%22matchingString%22%2C%20order%3A%20ASC%7D%7D)%20%7B%0A%20%20%20%20totalCount%0A%20%20%20%20pageInfo%20%7B%0A%20%20%20%20%20%20hasNextPage%0A%20%20%20%20%7D%0A%20%20%20%20edges%20%7B%0A%20%20%20%20%20%20cursor%0A%20%20%20%20%20%20object%20%7B%0A%20%20%20%20%20%20%20%20id%3A%20matchingString%0A%20%20%20%20%20%20%20%20name%3A%20matchingString%0A%20%20%20%20%20%20%7D%0A%20%20%20%20%7D%0A%20%20%7D%0A%20%20PlanParentType%3A%20searchStrings(simpleFilter%3A%20%7Btype%3A%20DemandPlan%2C%20tenantId%3A%20%24tenantId%7D%2C%20advancedFilter%3A%20%7BAND%3A%20%5B%7BEQUALS%3A%20%5B%7BSELECT%3A%20%22matchedFields%22%2C%20type%3A%20STRING%7D%2C%20%7BVALUE%3A%20%22planParentType%22%2C%20type%3A%20STRING%7D%5D%7D%2C%20%24typeAheadFilter%5D%7D%2C%20cursorParams%3A%20%7Bfirst%3A%2050%2C%20sort%3A%20%7BfieldPath%3A%20%22matchingString%22%2C%20order%3A%20ASC%7D%7D)%20%7B%0A%20%20%20%20totalCount%0A%20%20%20%20pageInfo%20%7B%0A%20%20%20%20%20%20hasNextPage%0A%20%20%20%20%7D%0A%20%20%20%20edges%20%7B%0A%20%20%20%20%20%20cursor%0A%20%20%20%20%20%20object%20%7B%0A%20%20%20%20%20%20%20%20id%3A%20matchingString%0A%20%20%20%20%20%20%20%20name%3A%20matchingString%0A%20%20%20%20%20%20%7D%0A%20%20%20%20%7D%0A%20%20%7D%0A%20%20PlanType%3A%20searchStrings(simpleFilter%3A%20%7Btype%3A%20DemandPlan%2C%20tenantId%3A%20%24tenantId%7D%2C%20advancedFilter%3A%20%7BAND%3A%20%5B%7BEQUALS%3A%20%5B%7BSELECT%3A%20%22matchedFields%22%2C%20type%3A%20STRING%7D%2C%20%7BVALUE%3A%20%22planType%22%2C%20type%3A%20STRING%7D%5D%7D%2C%20%24typeAheadFilter%5D%7D%2C%20cursorParams%3A%20%7Bfirst%3A%2050%2C%20sort%3A%20%7BfieldPath%3A%20%22matchingString%22%2C%20order%3A%20ASC%7D%7D)%20%7B%0A%20%20%20%20totalCount%0A%20%20%20%20pageInfo%20%7B%0A%20%20%20%20%20%20hasNextPage%0A%20%20%20%20%7D%0A%20%20%20%20edges%20%7B%0A%20%20%20%20%20%20cursor%0A%20%20%20%20%20%20object%20%7B%0A%20%20%20%20%20%20%20%20id%3A%20matchingString%0A%20%20%20%20%20%20%20%20name%3A%20matchingString%0A%20%20%20%20%20%20%7D%0A%20%20%20%20%7D%0A%20%20%7D%0A%20%20PlanningCycle%3A%20searchStrings(simpleFilter%3A%20%7Btype%3A%20DemandPlan%2C%20tenantId%3A%20%24tenantId%7D%2C%20advancedFilter%3A%20%7BAND%3A%20%5B%7BEQUALS%3A%20%5B%7BSELECT%3A%20%22matchedFields%22%2C%20type%3A%20STRING%7D%2C%20%7BVALUE%3A%20%22planningCycle%22%2C%20type%3A%20STRING%7D%5D%7D%2C%20%24typeAheadFilter%5D%7D%2C%20cursorParams%3A%20%7Bfirst%3A%2050%2C%20sort%3A%20%7BfieldPath%3A%20%22matchingString%22%2C%20order%3A%20ASC%7D%7D)%20%7B%0A%20%20%20%20totalCount%0A%20%20%20%20pageInfo%20%7B%0A%20%20%20%20%20%20hasNextPage%0A%20%20%20%20%7D%0A%20%20%20%20edges%20%7B%0A%20%20%20%20%20%20cursor%0A%20%20%20%20%20%20object%20%7B%0A%20%20%20%20%20%20%20%20id%3A%20matchingString%0A%20%20%20%20%20%20%20%20name%3A%20matchingString%0A%20%20%20%20%20%20%7D%0A%20%20%20%20%7D%0A%20%20%7D%0A%7D%0A&variables=%7B%0A%20%20%22tenantId%22%3A%20%22a5de4a1b-d963-4158-9776-2c56786a7e2a%22%2C%0A%20%20%20%22typeAheadFilter%22%3A%20%7B%0A%20%20%20%20%22OR%22%3A%20%5B%0A%20%20%20%20%20%20%7B%0A%20%20%20%20%20%20%20%22EQUALS%22%3A%20%5B%0A%20%20%20%20%20%20%20%20%7B%0A%20%20%20%20%20%20%20%20%20%20%22SELECT%22%3A%20%22matchingString%22%2C%0A%20%20%20%20%20%20%20%20%20%20%22type%22%3A%20%22STRING%22%0A%20%20%20%20%20%20%20%20%7D%2C%0A%20%20%20%20%20%20%20%20%7B%0A%20%20%20%20%20%20%20%20%20%20%22VALUE%22%3A%20%22Air%20Freight%20Express%20-%20El%20Paso%22%2C%0A%20%20%20%20%20%20%20%20%20%20%22type%22%3A%20%22STRING%22%0A%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%5D%0A%20%20%20%20%7D%0A%20%20%20%5D%0A%20%20%7D%0A%7D)
- Query Params

```javascript
{
  "tenantId": "a5de4a1b-d963-4158-9776-2c56786a7e2a",
   "typeAheadFilter": {
    "OR": [
      {
       "EQUALS": [
        {
          "SELECT": "matchingString",
          "type": "STRING"
        },
        {
          "VALUE": "Amos Wire Products Inc",
          "type": "STRING"
        }
      ]
    }
   ]
  }
}

```

- Widget Screenshot  
  /// Placeholder for Screenshot ///

</details>
<details>  
  
<summary>When selecting DemandPlan tab</summary>  
 
- GraphQL

```GraphQL

query DemandPlanSearchResults($tenantId:String,$searchFieldsForString:SearchFieldsForStringInput,$cursorId:String,$pageLength:Int=20,$sortBy:String="id",$sortOrder:SortOrder=DESC,$locationNameFilter:BooleanExp={CONSTANT_VALUE:true},$locationIDFilter:BooleanExp={CONSTANT_VALUE:true},$productCategoryFilter:BooleanExp={CONSTANT_VALUE:true},$planParentTypeFilter:BooleanExp={CONSTANT_VALUE:true},$planTypeFilter:BooleanExp={CONSTANT_VALUE:true},$planningCycleFilter:BooleanExp={CONSTANT_VALUE:true}){demandPlanSearchResults:businessObjects(hint:{viewId:"graph"},simpleFilter:{type:DemandPlan,tenantId:$tenantId,searchFieldsForString:$searchFieldsForString},advancedFilter:{AND:[$locationNameFilter,$locationIDFilter,$productCategoryFilter,$planParentTypeFilter,$planTypeFilter,$planningCycleFilter,{EXISTS:[{SELECT:"createReceived",type:STRING}]}]},cursorParams:{first:$pageLength,after:$cursorId,sort:{fieldPath:$sortBy,order:$sortOrder}}){totalCount pageInfo{hasNextPage endCursor}edges{cursor object{...on DemandPlan{planType createReceived planParentType planningCycle startDate duration quantity quantityUnits product{category{name}id name partNumber status plannerCode}location{locationName locationIdentifier}}}}}}


```
[DemandPlanSearchResults](https://data.infohub.shared-services-wdc.np.wce.ibm.com/?query=query%20DemandPlanSearchResults(%24tenantId%3A%20String%2C%20%24searchFieldsForString%3A%20SearchFieldsForStringInput%2C%20%24cursorId%3A%20String%2C%20%24pageLength%3A%20Int%20%3D%2020%2C%20%24sortBy%3A%20String%20%3D%20%22id%22%2C%20%24sortOrder%3A%20SortOrder%20%3D%20DESC%2C%20%24locationNameFilter%3A%20BooleanExp%20%3D%20%7BCONSTANT_VALUE%3A%20true%7D%2C%20%24locationIDFilter%3A%20BooleanExp%20%3D%20%7BCONSTANT_VALUE%3A%20true%7D%2C%20%24productCategoryFilter%3A%20BooleanExp%20%3D%20%7BCONSTANT_VALUE%3A%20true%7D%2C%20%24planParentTypeFilter%3A%20BooleanExp%20%3D%20%7BCONSTANT_VALUE%3A%20true%7D%2C%20%24planTypeFilter%3A%20BooleanExp%20%3D%20%7BCONSTANT_VALUE%3A%20true%7D%2C%20%24planningCycleFilter%3A%20BooleanExp%20%3D%20%7BCONSTANT_VALUE%3A%20true%7D)%20%7B%0A%20%20demandPlanSearchResults%3A%20businessObjects(hint%3A%20%7BviewId%3A%20%22graph%22%7D%2C%20simpleFilter%3A%20%7Btype%3A%20DemandPlan%2C%20tenantId%3A%20%24tenantId%2C%20searchFieldsForString%3A%20%24searchFieldsForString%7D%2C%20advancedFilter%3A%20%7BAND%3A%20%5B%24locationNameFilter%2C%20%24locationIDFilter%2C%20%24productCategoryFilter%2C%20%24planParentTypeFilter%2C%20%24planTypeFilter%2C%20%24planningCycleFilter%2C%20%7BEXISTS%3A%20%5B%7BSELECT%3A%20%22createReceived%22%2C%20type%3A%20STRING%7D%5D%7D%5D%7D%2C%20cursorParams%3A%20%7Bfirst%3A%20%24pageLength%2C%20after%3A%20%24cursorId%2C%20sort%3A%20%7BfieldPath%3A%20%24sortBy%2C%20order%3A%20%24sortOrder%7D%7D)%20%7B%0A%20%20%20%20totalCount%0A%20%20%20%20pageInfo%20%7B%0A%20%20%20%20%20%20hasNextPage%0A%20%20%20%20%20%20endCursor%0A%20%20%20%20%7D%0A%20%20%20%20edges%20%7B%0A%20%20%20%20%20%20cursor%0A%20%20%20%20%20%20object%20%7B%0A%20%20%20%20%20%20%20%20...%20on%20DemandPlan%20%7B%0A%20%20%20%20%20%20%20%20%20%20planType%0A%20%20%20%20%20%20%20%20%20%20createReceived%0A%20%20%20%20%20%20%20%20%20%20planParentType%0A%20%20%20%20%20%20%20%20%20%20planningCycle%0A%20%20%20%20%20%20%20%20%20%20startDate%0A%20%20%20%20%20%20%20%20%20%20duration%0A%20%20%20%20%20%20%20%20%20%20quantity%0A%20%20%20%20%20%20%20%20%20%20quantityUnits%0A%20%20%20%20%20%20%20%20%20%20product%20%7B%0A%20%20%20%20%20%20%20%20%20%20%20%20category%20%7B%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20name%0A%20%20%20%20%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%20%20%20%20%20%20id%0A%20%20%20%20%20%20%20%20%20%20%20%20name%0A%20%20%20%20%20%20%20%20%20%20%20%20partNumber%0A%20%20%20%20%20%20%20%20%20%20%20%20status%0A%20%20%20%20%20%20%20%20%20%20%20%20plannerCode%0A%20%20%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%20%20%20%20location%20%7B%0A%20%20%20%20%20%20%20%20%20%20%20%20locationName%0A%20%20%20%20%20%20%20%20%20%20%20%20locationIdentifier%0A%20%20%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%7D%0A%20%20%20%20%7D%0A%20%20%7D%0A%7D%0A&variables=%7B%0A%20%20%22tenantId%22%3A%20%22a5de4a1b-d963-4158-9776-2c56786a7e2a%22%2C%0A%20%20%22sortOrder%22%3A%20%22DESC%22%2C%0A%20%20%22pageLength%22%3A%2050%0A%7D)
- Query Params

```javascript
{
  "tenantId": "a5de4a1b-d963-4158-9776-2c56786a7e2a",
    "searchStrings": { 
    "fields": ["location.locationIdentifier", "product.name", "product.partNumber", "product.category.name", "product.plannerCode", "location.locationName", "location.name", "locationGroup.locationGroupName", "locationGroup.locationGroupIdentifier"]
    "searchString": "LightTree Plant 1 Birmingham"
  }
}
```

- Widget Screenshot  
  /// Placeholder for Screenshot ///

</details>

## When selecting SupplyPlan tab

<details>  
  
<summary> SupplyPlan tab's Filter </summary>  
 
- GraphQL

```GraphQL
query SupplyPlanFilters($tenantId: String!, $typeAheadFilter: BooleanExp = {CONSTANT_VALUE: true}) {
  LocationName: searchStrings(simpleFilter: {type: Location, tenantId: $tenantId}, advancedFilter: {AND: [{EQUALS: [{SELECT: "matchedFields", type: STRING}, {VALUE: "locationName", type: STRING}]}, $typeAheadFilter]}, cursorParams: {first: 50, sort: {fieldPath: "matchingString", order: ASC}}) {
    totalCount
    pageInfo {
      hasNextPage
    }
    edges {
      cursor
      object {
        id: matchingString
        name: matchingString
      }
    }
  }
  LocationIdentifier: searchStrings(simpleFilter: {type: Location, tenantId: $tenantId}, advancedFilter: {AND: [{EQUALS: [{SELECT: "matchedFields", type: STRING}, {VALUE: "locationIdentifier", type: STRING}]}, $typeAheadFilter]}, cursorParams: {first: 50, sort: {fieldPath: "matchingString", order: ASC}}) {
    totalCount
    pageInfo {
      hasNextPage
    }
    edges {
      cursor
      object {
        id: matchingString
        name: matchingString
      }
    }
  }
  ProductCategory: searchStrings(simpleFilter: {type: Catalog, tenantId: $tenantId}, advancedFilter: {AND: [{EQUALS: [{SELECT: "matchedFields", type: STRING}, {VALUE: "name", type: STRING}]}, $typeAheadFilter]}, cursorParams: {first: 50, sort: {fieldPath: "matchingString", order: ASC}}) {
    totalCount
    pageInfo {
      hasNextPage
    }
    edges {
      cursor
      object {
        id: matchingString
        name: matchingString
      }
    }
  }
  PlanParentType: searchStrings(simpleFilter: {type: SupplyPlan, tenantId: $tenantId}, advancedFilter: {AND: [{EQUALS: [{SELECT: "matchedFields", type: STRING}, {VALUE: "planParentType", type: STRING}]}, $typeAheadFilter]}, cursorParams: {first: 50, sort: {fieldPath: "matchingString", order: ASC}}) {
    totalCount
    pageInfo {
      hasNextPage
    }
    edges {
      cursor
      object {
        id: matchingString
        name: matchingString
      }
    }
  }
  PlanType: searchStrings(simpleFilter: {type: SupplyPlan, tenantId: $tenantId}, advancedFilter: {AND: [{EQUALS: [{SELECT: "matchedFields", type: STRING}, {VALUE: "planType", type: STRING}]}, $typeAheadFilter]}, cursorParams: {first: 50, sort: {fieldPath: "matchingString", order: ASC}}) {
    totalCount
    pageInfo {
      hasNextPage
    }
    edges {
      cursor
      object {
        id: matchingString
        name: matchingString
      }
    }
  }
  PlanningCycle: searchStrings(simpleFilter: {type: SupplyPlan, tenantId: $tenantId}, advancedFilter: {AND: [{EQUALS: [{SELECT: "matchedFields", type: STRING}, {VALUE: "planningCycle", type: STRING}]}, $typeAheadFilter]}, cursorParams: {first: 50, sort: {fieldPath: "matchingString", order: ASC}}) {
    totalCount
    pageInfo {
      hasNextPage
    }
    edges {
      cursor
      object {
        id: matchingString
        name: matchingString
      }
    }
  }
}


```
[SupplyPlanFilters](https://data.infohub.shared-services-wdc.np.wce.ibm.com/?query=query%20SupplyPlanFilters(%24tenantId%3A%20String!%2C%20%24typeAheadFilter%3A%20BooleanExp%20%3D%20%7BCONSTANT_VALUE%3A%20true%7D)%20%7B%0A%20%20LocationName%3A%20searchStrings(simpleFilter%3A%20%7Btype%3A%20Location%2C%20tenantId%3A%20%24tenantId%7D%2C%20advancedFilter%3A%20%7BAND%3A%20%5B%7BEQUALS%3A%20%5B%7BSELECT%3A%20%22matchedFields%22%2C%20type%3A%20STRING%7D%2C%20%7BVALUE%3A%20%22locationName%22%2C%20type%3A%20STRING%7D%5D%7D%2C%20%24typeAheadFilter%5D%7D%2C%20cursorParams%3A%20%7Bfirst%3A%2050%2C%20sort%3A%20%7BfieldPath%3A%20%22matchingString%22%2C%20order%3A%20ASC%7D%7D)%20%7B%0A%20%20%20%20totalCount%0A%20%20%20%20pageInfo%20%7B%0A%20%20%20%20%20%20hasNextPage%0A%20%20%20%20%7D%0A%20%20%20%20edges%20%7B%0A%20%20%20%20%20%20cursor%0A%20%20%20%20%20%20object%20%7B%0A%20%20%20%20%20%20%20%20id%3A%20matchingString%0A%20%20%20%20%20%20%20%20name%3A%20matchingString%0A%20%20%20%20%20%20%7D%0A%20%20%20%20%7D%0A%20%20%7D%0A%20%20LocationIdentifier%3A%20searchStrings(simpleFilter%3A%20%7Btype%3A%20Location%2C%20tenantId%3A%20%24tenantId%7D%2C%20advancedFilter%3A%20%7BAND%3A%20%5B%7BEQUALS%3A%20%5B%7BSELECT%3A%20%22matchedFields%22%2C%20type%3A%20STRING%7D%2C%20%7BVALUE%3A%20%22locationIdentifier%22%2C%20type%3A%20STRING%7D%5D%7D%2C%20%24typeAheadFilter%5D%7D%2C%20cursorParams%3A%20%7Bfirst%3A%2050%2C%20sort%3A%20%7BfieldPath%3A%20%22matchingString%22%2C%20order%3A%20ASC%7D%7D)%20%7B%0A%20%20%20%20totalCount%0A%20%20%20%20pageInfo%20%7B%0A%20%20%20%20%20%20hasNextPage%0A%20%20%20%20%7D%0A%20%20%20%20edges%20%7B%0A%20%20%20%20%20%20cursor%0A%20%20%20%20%20%20object%20%7B%0A%20%20%20%20%20%20%20%20id%3A%20matchingString%0A%20%20%20%20%20%20%20%20name%3A%20matchingString%0A%20%20%20%20%20%20%7D%0A%20%20%20%20%7D%0A%20%20%7D%0A%20%20ProductCategory%3A%20searchStrings(simpleFilter%3A%20%7Btype%3A%20Catalog%2C%20tenantId%3A%20%24tenantId%7D%2C%20advancedFilter%3A%20%7BAND%3A%20%5B%7BEQUALS%3A%20%5B%7BSELECT%3A%20%22matchedFields%22%2C%20type%3A%20STRING%7D%2C%20%7BVALUE%3A%20%22name%22%2C%20type%3A%20STRING%7D%5D%7D%2C%20%24typeAheadFilter%5D%7D%2C%20cursorParams%3A%20%7Bfirst%3A%2050%2C%20sort%3A%20%7BfieldPath%3A%20%22matchingString%22%2C%20order%3A%20ASC%7D%7D)%20%7B%0A%20%20%20%20totalCount%0A%20%20%20%20pageInfo%20%7B%0A%20%20%20%20%20%20hasNextPage%0A%20%20%20%20%7D%0A%20%20%20%20edges%20%7B%0A%20%20%20%20%20%20cursor%0A%20%20%20%20%20%20object%20%7B%0A%20%20%20%20%20%20%20%20id%3A%20matchingString%0A%20%20%20%20%20%20%20%20name%3A%20matchingString%0A%20%20%20%20%20%20%7D%0A%20%20%20%20%7D%0A%20%20%7D%0A%20%20PlanParentType%3A%20searchStrings(simpleFilter%3A%20%7Btype%3A%20SupplyPlan%2C%20tenantId%3A%20%24tenantId%7D%2C%20advancedFilter%3A%20%7BAND%3A%20%5B%7BEQUALS%3A%20%5B%7BSELECT%3A%20%22matchedFields%22%2C%20type%3A%20STRING%7D%2C%20%7BVALUE%3A%20%22planParentType%22%2C%20type%3A%20STRING%7D%5D%7D%2C%20%24typeAheadFilter%5D%7D%2C%20cursorParams%3A%20%7Bfirst%3A%2050%2C%20sort%3A%20%7BfieldPath%3A%20%22matchingString%22%2C%20order%3A%20ASC%7D%7D)%20%7B%0A%20%20%20%20totalCount%0A%20%20%20%20pageInfo%20%7B%0A%20%20%20%20%20%20hasNextPage%0A%20%20%20%20%7D%0A%20%20%20%20edges%20%7B%0A%20%20%20%20%20%20cursor%0A%20%20%20%20%20%20object%20%7B%0A%20%20%20%20%20%20%20%20id%3A%20matchingString%0A%20%20%20%20%20%20%20%20name%3A%20matchingString%0A%20%20%20%20%20%20%7D%0A%20%20%20%20%7D%0A%20%20%7D%0A%20%20PlanType%3A%20searchStrings(simpleFilter%3A%20%7Btype%3A%20SupplyPlan%2C%20tenantId%3A%20%24tenantId%7D%2C%20advancedFilter%3A%20%7BAND%3A%20%5B%7BEQUALS%3A%20%5B%7BSELECT%3A%20%22matchedFields%22%2C%20type%3A%20STRING%7D%2C%20%7BVALUE%3A%20%22planType%22%2C%20type%3A%20STRING%7D%5D%7D%2C%20%24typeAheadFilter%5D%7D%2C%20cursorParams%3A%20%7Bfirst%3A%2050%2C%20sort%3A%20%7BfieldPath%3A%20%22matchingString%22%2C%20order%3A%20ASC%7D%7D)%20%7B%0A%20%20%20%20totalCount%0A%20%20%20%20pageInfo%20%7B%0A%20%20%20%20%20%20hasNextPage%0A%20%20%20%20%7D%0A%20%20%20%20edges%20%7B%0A%20%20%20%20%20%20cursor%0A%20%20%20%20%20%20object%20%7B%0A%20%20%20%20%20%20%20%20id%3A%20matchingString%0A%20%20%20%20%20%20%20%20name%3A%20matchingString%0A%20%20%20%20%20%20%7D%0A%20%20%20%20%7D%0A%20%20%7D%0A%20%20PlanningCycle%3A%20searchStrings(simpleFilter%3A%20%7Btype%3A%20SupplyPlan%2C%20tenantId%3A%20%24tenantId%7D%2C%20advancedFilter%3A%20%7BAND%3A%20%5B%7BEQUALS%3A%20%5B%7BSELECT%3A%20%22matchedFields%22%2C%20type%3A%20STRING%7D%2C%20%7BVALUE%3A%20%22planningCycle%22%2C%20type%3A%20STRING%7D%5D%7D%2C%20%24typeAheadFilter%5D%7D%2C%20cursorParams%3A%20%7Bfirst%3A%2050%2C%20sort%3A%20%7BfieldPath%3A%20%22matchingString%22%2C%20order%3A%20ASC%7D%7D)%20%7B%0A%20%20%20%20totalCount%0A%20%20%20%20pageInfo%20%7B%0A%20%20%20%20%20%20hasNextPage%0A%20%20%20%20%7D%0A%20%20%20%20edges%20%7B%0A%20%20%20%20%20%20cursor%0A%20%20%20%20%20%20object%20%7B%0A%20%20%20%20%20%20%20%20id%3A%20matchingString%0A%20%20%20%20%20%20%20%20name%3A%20matchingString%0A%20%20%20%20%20%20%7D%0A%20%20%20%20%7D%0A%20%20%7D%0A%7D%0A&variables=%7B%0A%20%20%22tenantId%22%3A%20%22a5de4a1b-d963-4158-9776-2c56786a7e2a%22%2C%0A%20%20%20%22typeAheadFilter%22%3A%20%7B%0A%20%20%20%20%22OR%22%3A%20%5B%0A%20%20%20%20%20%20%7B%0A%20%20%20%20%20%20%20%22EQUALS%22%3A%20%5B%0A%20%20%20%20%20%20%20%20%7B%0A%20%20%20%20%20%20%20%20%20%20%22SELECT%22%3A%20%22matchingString%22%2C%0A%20%20%20%20%20%20%20%20%20%20%22type%22%3A%20%22STRING%22%0A%20%20%20%20%20%20%20%20%7D%2C%0A%20%20%20%20%20%20%20%20%7B%0A%20%20%20%20%20%20%20%20%20%20%22VALUE%22%3A%20%22Benchmark%20Lighting%20-%20Wheaton%22%2C%0A%20%20%20%20%20%20%20%20%20%20%22type%22%3A%20%22STRING%22%0A%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%5D%0A%20%20%20%20%7D%0A%20%20%20%5D%0A%20%20%7D%0A%7D)
- Query Params

```javascript
{
  "tenantId": "a5de4a1b-d963-4158-9776-2c56786a7e2a",
   "typeAheadFilter": {
    "OR": [
      {
       "EQUALS": [
        {
          "SELECT": "matchingString",
          "type": "STRING"
        },
        {
          "VALUE": "Air Freight Express - El Paso",
          "type": "STRING"
        }
      ]
    }
   ]
  }
}

```

- Widget Screenshot  
  /// Placeholder for Screenshot ///

</details>
<details>  
  
<summary>When selecting SupplyPlan tab</summary>  
 
- GraphQL

```GraphQL

query SupplyPlanSearchResults($tenantId:String,$searchFieldsForString:SearchFieldsForStringInput,$cursorId:String,$pageLength:Int=20,$sortBy:String="id",$sortOrder:SortOrder=DESC,$locationNameFilter:BooleanExp={CONSTANT_VALUE:true},$locationIDFilter:BooleanExp={CONSTANT_VALUE:true},$productCategoryFilter:BooleanExp={CONSTANT_VALUE:true},$planTypeFilter:BooleanExp={CONSTANT_VALUE:true},$planSubTypeFilter:BooleanExp={CONSTANT_VALUE:true},$planningCycleFilter:BooleanExp={CONSTANT_VALUE:true}){supplyPlanSearchResults:businessObjects(hint:{viewId:"graph"},simpleFilter:{type:SupplyPlan,tenantId:$tenantId,searchFieldsForString:$searchFieldsForString},advancedFilter:{AND:[$locationNameFilter$locationIDFilter$productCategoryFilter$planTypeFilter$planSubTypeFilter$planningCycleFilter,{EXISTS:[{SELECT:"createReceived",type:STRING}]}]},cursorParams:{first:$pageLength,after:$cursorId,sort:{fieldPath:$sortBy,order:$sortOrder}}){totalCount pageInfo{hasNextPage endCursor}edges{cursor object{...on SupplyPlan{createReceived planningCycle planType planParentType startDate duration quantity quantityUnits product{category{name}id name partNumber status plannerCode}location{locationName locationIdentifier}}}}}}

```
[SupplyPlanSearchResults](https://data.infohub.shared-services-wdc.np.wce.ibm.com/?query=query%20SupplyPlanSearchResults(%24tenantId%3A%20String%2C%20%24searchFieldsForString%3A%20SearchFieldsForStringInput%2C%20%24cursorId%3A%20String%2C%20%24pageLength%3A%20Int%20%3D%2020%2C%20%24sortBy%3A%20String%20%3D%20%22id%22%2C%20%24sortOrder%3A%20SortOrder%20%3D%20DESC%2C%20%24locationNameFilter%3A%20BooleanExp%20%3D%20%7BCONSTANT_VALUE%3A%20true%7D%2C%20%24locationIDFilter%3A%20BooleanExp%20%3D%20%7BCONSTANT_VALUE%3A%20true%7D%2C%20%24productCategoryFilter%3A%20BooleanExp%20%3D%20%7BCONSTANT_VALUE%3A%20true%7D%2C%20%24planTypeFilter%3A%20BooleanExp%20%3D%20%7BCONSTANT_VALUE%3A%20true%7D%2C%20%24planSubTypeFilter%3A%20BooleanExp%20%3D%20%7BCONSTANT_VALUE%3A%20true%7D%2C%20%24planningCycleFilter%3A%20BooleanExp%20%3D%20%7BCONSTANT_VALUE%3A%20true%7D)%20%7B%0A%20%20supplyPlanSearchResults%3A%20businessObjects(hint%3A%20%7BviewId%3A%20%22graph%22%7D%2C%20simpleFilter%3A%20%7Btype%3A%20SupplyPlan%2C%20tenantId%3A%20%24tenantId%2C%20searchFieldsForString%3A%20%24searchFieldsForString%7D%2C%20advancedFilter%3A%20%7BAND%3A%20%5B%24locationNameFilter%2C%20%24locationIDFilter%2C%20%24productCategoryFilter%2C%20%24planTypeFilter%2C%20%24planSubTypeFilter%2C%20%24planningCycleFilter%2C%20%7BEXISTS%3A%20%5B%7BSELECT%3A%20%22createReceived%22%2C%20type%3A%20STRING%7D%5D%7D%5D%7D%2C%20cursorParams%3A%20%7Bfirst%3A%20%24pageLength%2C%20after%3A%20%24cursorId%2C%20sort%3A%20%7BfieldPath%3A%20%24sortBy%2C%20order%3A%20%24sortOrder%7D%7D)%20%7B%0A%20%20%20%20totalCount%0A%20%20%20%20pageInfo%20%7B%0A%20%20%20%20%20%20hasNextPage%0A%20%20%20%20%20%20endCursor%0A%20%20%20%20%7D%0A%20%20%20%20edges%20%7B%0A%20%20%20%20%20%20cursor%0A%20%20%20%20%20%20object%20%7B%0A%20%20%20%20%20%20%20%20...%20on%20SupplyPlan%20%7B%0A%20%20%20%20%20%20%20%20%20%20createReceived%0A%20%20%20%20%20%20%20%20%20%20planningCycle%0A%20%20%20%20%20%20%20%20%20%20planType%0A%20%20%20%20%20%20%20%20%20%20planParentType%0A%20%20%20%20%20%20%20%20%20%20startDate%0A%20%20%20%20%20%20%20%20%20%20duration%0A%20%20%20%20%20%20%20%20%20%20quantity%0A%20%20%20%20%20%20%20%20%20%20quantityUnits%0A%20%20%20%20%20%20%20%20%20%20product%20%7B%0A%20%20%20%20%20%20%20%20%20%20%20%20category%20%7B%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20name%0A%20%20%20%20%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%20%20%20%20%20%20id%0A%20%20%20%20%20%20%20%20%20%20%20%20name%0A%20%20%20%20%20%20%20%20%20%20%20%20partNumber%0A%20%20%20%20%20%20%20%20%20%20%20%20status%0A%20%20%20%20%20%20%20%20%20%20%20%20plannerCode%0A%20%20%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%20%20%20%20location%20%7B%0A%20%20%20%20%20%20%20%20%20%20%20%20locationName%0A%20%20%20%20%20%20%20%20%20%20%20%20locationIdentifier%0A%20%20%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%7D%0A%20%20%20%20%7D%0A%20%20%7D%0A%7D%0A&operationName=SupplyPlanSearchResults&variables=%7B%0A%20%20%22tenantId%22%3A%20%22a5de4a1b-d963-4158-9776-2c56786a7e2a%22%2C%0A%20%20%22sortOrder%22%3A%20%22DESC%22%0A%7D)
- Query Params

```javascript
{
  "tenantId": "a5de4a1b-d963-4158-9776-2c56786a7e2a",
  "sortOrder": "DESC",
  "searchStrings": { 
    "fields": ["location.locationIdentifier", "product.partNumber", "product.category.name", "product.plannerCode", "product.name", "location.locationName", "locationGroup.locationGroupName", "locationGroup.locationGroupIdentifier"]
    "searchString": "LightTree Plant 1 Birmingham"
  }
}
```

- Widget Screenshot  
  /// Placeholder for Screenshot ///

</details>

## When selecting Organization tab
<details>  
  
<summary> Organization tab's Filter </summary>  
 
- GraphQL

```GraphQL
query OrganizationFilters($tenantId: String!, $typeAheadFilter: BooleanExp = {CONSTANT_VALUE: true}, $orgTypeFilter: BooleanExp = {CONSTANT_VALUE: true}) {
  OrganizationName: searchStrings(simpleFilter: {type: Organization, tenantId: $tenantId}, advancedFilter: {AND: [{EQUALS: [{SELECT: "matchedFields", type: STRING}, {VALUE: "name", type: STRING}]}, $typeAheadFilter]}, cursorParams: {first: 50, sort: {fieldPath: "matchingString", order: ASC}}) {
    totalCount
    pageInfo {
      hasNextPage
    }
    edges {
      cursor
      object {
        id: matchingString
        name: matchingString
      }
    }
  }
  OrganizationIdentifier: searchStrings(simpleFilter: {type: Organization, tenantId: $tenantId}, advancedFilter: {AND: [{EQUALS: [{SELECT: "matchedFields", type: STRING}, {VALUE: "organizationIdentifier", type: STRING}]}, $typeAheadFilter]}, cursorParams: {first: 50, sort: {fieldPath: "matchingString", order: ASC}}) {
    totalCount
    pageInfo {
      hasNextPage
    }
    edges {
      cursor
      object {
        id: matchingString
        name: matchingString
      }
    }
  }
  LocationName: searchStrings(simpleFilter: {type: Location, tenantId: $tenantId}, advancedFilter: {AND: [{EQUALS: [{SELECT: "matchedFields", type: STRING}, {VALUE: "locationName", type: STRING}]}, $typeAheadFilter]}, cursorParams: {first: 50, sort: {fieldPath: "matchingString", order: ASC}}) {
    totalCount
    pageInfo {
      hasNextPage
    }
    edges {
      cursor
      object {
        id: matchingString
        name: matchingString
      }
    }
  }
  LocationIdentifier: searchStrings(simpleFilter: {type: Location, tenantId: $tenantId}, advancedFilter: {AND: [{EQUALS: [{SELECT: "matchedFields", type: STRING}, {VALUE: "locationIdentifier", type: STRING}]}, $typeAheadFilter]}, cursorParams: {first: 50, sort: {fieldPath: "matchingString", order: ASC}}) {
    totalCount
    pageInfo {
      hasNextPage
    }
    edges {
      cursor
      object {
        id: matchingString
        name: matchingString
      }
    }
  }
  OrganizationType: businessObjects(simpleFilter: {type: Organization, tenantId: $tenantId, fieldNameForDistinctValues: "orgType"}, advancedFilter: {AND: [$orgTypeFilter]}, cursorParams: {first: 50, sort: {fieldPath: "orgType", order: ASC}}) {
    totalCount
    pageInfo {
      hasNextPage
      endCursor
    }
    edges {
      cursor
      object {
        ... on Organization {
          id: orgType
          name: orgType
        }
      }
    }
  }
}

```
[OrganizationFilters](https://data.infohub.shared-services-wdc.np.wce.ibm.com/?query=query%20OrganizationFilters(%24tenantId%3A%20String!%2C%20%24typeAheadFilter%3A%20BooleanExp%20%3D%20%7BCONSTANT_VALUE%3A%20true%7D%2C%20%24orgTypeFilter%3A%20BooleanExp%20%3D%20%7BCONSTANT_VALUE%3A%20true%7D)%20%7B%0A%20%20OrganizationName%3A%20searchStrings(simpleFilter%3A%20%7Btype%3A%20Organization%2C%20tenantId%3A%20%24tenantId%7D%2C%20advancedFilter%3A%20%7BAND%3A%20%5B%7BEQUALS%3A%20%5B%7BSELECT%3A%20%22matchedFields%22%2C%20type%3A%20STRING%7D%2C%20%7BVALUE%3A%20%22name%22%2C%20type%3A%20STRING%7D%5D%7D%2C%20%24typeAheadFilter%5D%7D%2C%20cursorParams%3A%20%7Bfirst%3A%2050%2C%20sort%3A%20%7BfieldPath%3A%20%22matchingString%22%2C%20order%3A%20ASC%7D%7D)%20%7B%0A%20%20%20%20totalCount%0A%20%20%20%20pageInfo%20%7B%0A%20%20%20%20%20%20hasNextPage%0A%20%20%20%20%7D%0A%20%20%20%20edges%20%7B%0A%20%20%20%20%20%20cursor%0A%20%20%20%20%20%20object%20%7B%0A%20%20%20%20%20%20%20%20id%3A%20matchingString%0A%20%20%20%20%20%20%20%20name%3A%20matchingString%0A%20%20%20%20%20%20%7D%0A%20%20%20%20%7D%0A%20%20%7D%0A%20%20OrganizationIdentifier%3A%20searchStrings(simpleFilter%3A%20%7Btype%3A%20Organization%2C%20tenantId%3A%20%24tenantId%7D%2C%20advancedFilter%3A%20%7BAND%3A%20%5B%7BEQUALS%3A%20%5B%7BSELECT%3A%20%22matchedFields%22%2C%20type%3A%20STRING%7D%2C%20%7BVALUE%3A%20%22organizationIdentifier%22%2C%20type%3A%20STRING%7D%5D%7D%2C%20%24typeAheadFilter%5D%7D%2C%20cursorParams%3A%20%7Bfirst%3A%2050%2C%20sort%3A%20%7BfieldPath%3A%20%22matchingString%22%2C%20order%3A%20ASC%7D%7D)%20%7B%0A%20%20%20%20totalCount%0A%20%20%20%20pageInfo%20%7B%0A%20%20%20%20%20%20hasNextPage%0A%20%20%20%20%7D%0A%20%20%20%20edges%20%7B%0A%20%20%20%20%20%20cursor%0A%20%20%20%20%20%20object%20%7B%0A%20%20%20%20%20%20%20%20id%3A%20matchingString%0A%20%20%20%20%20%20%20%20name%3A%20matchingString%0A%20%20%20%20%20%20%7D%0A%20%20%20%20%7D%0A%20%20%7D%0A%20%20LocationName%3A%20searchStrings(simpleFilter%3A%20%7Btype%3A%20Location%2C%20tenantId%3A%20%24tenantId%7D%2C%20advancedFilter%3A%20%7BAND%3A%20%5B%7BEQUALS%3A%20%5B%7BSELECT%3A%20%22matchedFields%22%2C%20type%3A%20STRING%7D%2C%20%7BVALUE%3A%20%22locationName%22%2C%20type%3A%20STRING%7D%5D%7D%2C%20%24typeAheadFilter%5D%7D%2C%20cursorParams%3A%20%7Bfirst%3A%2050%2C%20sort%3A%20%7BfieldPath%3A%20%22matchingString%22%2C%20order%3A%20ASC%7D%7D)%20%7B%0A%20%20%20%20totalCount%0A%20%20%20%20pageInfo%20%7B%0A%20%20%20%20%20%20hasNextPage%0A%20%20%20%20%7D%0A%20%20%20%20edges%20%7B%0A%20%20%20%20%20%20cursor%0A%20%20%20%20%20%20object%20%7B%0A%20%20%20%20%20%20%20%20id%3A%20matchingString%0A%20%20%20%20%20%20%20%20name%3A%20matchingString%0A%20%20%20%20%20%20%7D%0A%20%20%20%20%7D%0A%20%20%7D%0A%20%20LocationIdentifier%3A%20searchStrings(simpleFilter%3A%20%7Btype%3A%20Location%2C%20tenantId%3A%20%24tenantId%7D%2C%20advancedFilter%3A%20%7BAND%3A%20%5B%7BEQUALS%3A%20%5B%7BSELECT%3A%20%22matchedFields%22%2C%20type%3A%20STRING%7D%2C%20%7BVALUE%3A%20%22locationIdentifier%22%2C%20type%3A%20STRING%7D%5D%7D%2C%20%24typeAheadFilter%5D%7D%2C%20cursorParams%3A%20%7Bfirst%3A%2050%2C%20sort%3A%20%7BfieldPath%3A%20%22matchingString%22%2C%20order%3A%20ASC%7D%7D)%20%7B%0A%20%20%20%20totalCount%0A%20%20%20%20pageInfo%20%7B%0A%20%20%20%20%20%20hasNextPage%0A%20%20%20%20%7D%0A%20%20%20%20edges%20%7B%0A%20%20%20%20%20%20cursor%0A%20%20%20%20%20%20object%20%7B%0A%20%20%20%20%20%20%20%20id%3A%20matchingString%0A%20%20%20%20%20%20%20%20name%3A%20matchingString%0A%20%20%20%20%20%20%7D%0A%20%20%20%20%7D%0A%20%20%7D%0A%20%20OrganizationType%3A%20businessObjects(simpleFilter%3A%20%7Btype%3A%20Organization%2C%20tenantId%3A%20%24tenantId%2C%20fieldNameForDistinctValues%3A%20%22orgType%22%7D%2C%20advancedFilter%3A%20%7BAND%3A%20%5B%24orgTypeFilter%5D%7D%2C%20cursorParams%3A%20%7Bfirst%3A%2050%2C%20sort%3A%20%7BfieldPath%3A%20%22orgType%22%2C%20order%3A%20ASC%7D%7D)%20%7B%0A%20%20%20%20totalCount%0A%20%20%20%20pageInfo%20%7B%0A%20%20%20%20%20%20hasNextPage%0A%20%20%20%20%20%20endCursor%0A%20%20%20%20%7D%0A%20%20%20%20edges%20%7B%0A%20%20%20%20%20%20cursor%0A%20%20%20%20%20%20object%20%7B%0A%20%20%20%20%20%20%20%20...%20on%20Organization%20%7B%0A%20%20%20%20%20%20%20%20%20%20id%3A%20orgType%0A%20%20%20%20%20%20%20%20%20%20name%3A%20orgType%0A%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%7D%0A%20%20%20%20%7D%0A%20%20%7D%0A%7D%0A&variables=%7B%0A%20%20%22tenantId%22%3A%20%22a5de4a1b-d963-4158-9776-2c56786a7e2a%22%2C%0A%20%20%20%22typeAheadFilter%22%3A%20%7B%0A%20%20%20%20%22OR%22%3A%20%5B%0A%20%20%20%20%20%20%7B%0A%20%20%20%20%20%20%20%22EQUALS%22%3A%20%5B%0A%20%20%20%20%20%20%20%20%7B%0A%20%20%20%20%20%20%20%20%20%20%22SELECT%22%3A%20%22matchingString%22%2C%0A%20%20%20%20%20%20%20%20%20%20%22type%22%3A%20%22STRING%22%0A%20%20%20%20%20%20%20%20%7D%2C%0A%20%20%20%20%20%20%20%20%7B%0A%20%20%20%20%20%20%20%20%20%20%22VALUE%22%3A%20%22Air%20Freight%20Express%22%2C%0A%20%20%20%20%20%20%20%20%20%20%22type%22%3A%20%22STRING%22%0A%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%5D%0A%20%20%20%20%7D%0A%20%20%20%5D%0A%20%20%7D%0A%7D)
- Query Params

```javascript
{
  "tenantId": "a5de4a1b-d963-4158-9776-2c56786a7e2a",
   "typeAheadFilter": {
    "OR": [
      {
       "EQUALS": [
        {
          "SELECT": "matchingString",
          "type": "STRING"
        },
        {
          "VALUE": "Air Freight Express",
          "type": "STRING"
        }
      ]
    }
   ]
  }
}

```

- Widget Screenshot  
  /// Placeholder for Screenshot ///

</details>

<details>  
  
<summary>When selecting Organization tab</summary>  
 
- GraphQL

```GraphQL

query OrganizationSearchResults($tenantId:String$searchFieldsForString:SearchFieldsForStringInput,$cursorId:String,$pageLength:Int=20,$sortBy:String="id",$sortOrder:SortOrder=DESC,$organizationNameFilter:BooleanExp={CONSTANT_VALUE:true},$organizationIDFilter:BooleanExp={CONSTANT_VALUE:true},$locationNameFilter:BooleanExp={CONSTANT_VALUE:true},$locationIDFilter:BooleanExp={CONSTANT_VALUE:true},$organizationTypeFilter:BooleanExp={CONSTANT_VALUE:true}){organizationSearchResults:businessObjects(hint:{viewId:"graph"}simpleFilter:{type:Organization,tenantId:$tenantId,searchFieldsForString:$searchFieldsForString},advancedFilter:{AND:[$organizationNameFilter$organizationIDFilter$locationNameFilter$locationIDFilter,$organizationTypeFilter,{EXISTS:[{SELECT:"createReceived",type:STRING}]}]},cursorParams:{first:$pageLength,after:$cursorId,sort:{fieldPath:$sortBy,order:$sortOrder}}){totalCount pageInfo{hasNextPage endCursor}edges{cursor object{...on Organization{id createReceived name organizationIdentifier orgType division location{locationName locationIdentifier city stateProvince country geo postalCode address1 address2}}}}}}

```
[OrganizationSearchResults](https://data.infohub.shared-services-wdc.np.wce.ibm.com/?query=query%20OrganizationSearchResults(%24tenantId%3A%20String%2C%20%24searchFieldsForString%3A%20SearchFieldsForStringInput%2C%20%24cursorId%3A%20String%2C%20%24pageLength%3A%20Int%20%3D%2020%2C%20%24sortBy%3A%20String%20%3D%20%22id%22%2C%20%24sortOrder%3A%20SortOrder%20%3D%20DESC%2C%20%24organizationNameFilter%3A%20BooleanExp%20%3D%20%7BCONSTANT_VALUE%3A%20true%7D%2C%20%24organizationIDFilter%3A%20BooleanExp%20%3D%20%7BCONSTANT_VALUE%3A%20true%7D%2C%20%24locationNameFilter%3A%20BooleanExp%20%3D%20%7BCONSTANT_VALUE%3A%20true%7D%2C%20%24locationIDFilter%3A%20BooleanExp%20%3D%20%7BCONSTANT_VALUE%3A%20true%7D%2C%20%24organizationTypeFilter%3A%20BooleanExp%20%3D%20%7BCONSTANT_VALUE%3A%20true%7D)%20%7B%0A%20%20organizationSearchResults%3A%20businessObjects(hint%3A%20%7BviewId%3A%20%22graph%22%7D%2C%20simpleFilter%3A%20%7Btype%3A%20Organization%2C%20tenantId%3A%20%24tenantId%2C%20searchFieldsForString%3A%20%24searchFieldsForString%7D%2C%20advancedFilter%3A%20%7BAND%3A%20%5B%24organizationNameFilter%2C%20%24organizationIDFilter%2C%20%24locationNameFilter%2C%20%24locationIDFilter%2C%20%24organizationTypeFilter%2C%20%7BEXISTS%3A%20%5B%7BSELECT%3A%20%22createReceived%22%2C%20type%3A%20STRING%7D%5D%7D%5D%7D%2C%20cursorParams%3A%20%7Bfirst%3A%20%24pageLength%2C%20after%3A%20%24cursorId%2C%20sort%3A%20%7BfieldPath%3A%20%24sortBy%2C%20order%3A%20%24sortOrder%7D%7D)%20%7B%0A%20%20%20%20totalCount%0A%20%20%20%20pageInfo%20%7B%0A%20%20%20%20%20%20hasNextPage%0A%20%20%20%20%20%20endCursor%0A%20%20%20%20%7D%0A%20%20%20%20edges%20%7B%0A%20%20%20%20%20%20cursor%0A%20%20%20%20%20%20object%20%7B%0A%20%20%20%20%20%20%20%20...%20on%20Organization%20%7B%0A%20%20%20%20%20%20%20%20%20%20id%0A%20%20%20%20%20%20%20%20%20%20createReceived%0A%20%20%20%20%20%20%20%20%20%20name%0A%20%20%20%20%20%20%20%20%20%20organizationIdentifier%0A%20%20%20%20%20%20%20%20%20%20orgType%0A%20%20%20%20%20%20%20%20%20%20division%0A%20%20%20%20%20%20%20%20%20%20location%20%7B%0A%20%20%20%20%20%20%20%20%20%20%20%20locationName%0A%20%20%20%20%20%20%20%20%20%20%20%20locationIdentifier%0A%20%20%20%20%20%20%20%20%20%20%20%20city%0A%20%20%20%20%20%20%20%20%20%20%20%20stateProvince%0A%20%20%20%20%20%20%20%20%20%20%20%20country%0A%20%20%20%20%20%20%20%20%20%20%20%20geo%0A%20%20%20%20%20%20%20%20%20%20%20%20postalCode%0A%20%20%20%20%20%20%20%20%20%20%20%20address1%0A%20%20%20%20%20%20%20%20%20%20%20%20address2%0A%20%20%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%7D%0A%20%20%20%20%7D%0A%20%20%7D%0A%7D%0A&operationName=OrganizationSearchResults&variables=%7B%0A%20%20%22tenantId%22%3A%20%22a5de4a1b-d963-4158-9776-2c56786a7e2a%22%2C%0A%20%20%22sortOrder%22%3A%20%22DESC%22%0A%7D)
- Query Params

```javascript
{
  "tenantId": "a5de4a1b-d963-4158-9776-2c56786a7e2a",
  "sortOrder": "DESC",
    "searchStrings": { 
    "fields": [ "organizationIdentifier", "location.locationIdentifier", "location.name", "location.locationName", "name", "order.buyer.organizationIdentifier",  "order.vendor.organizationIdentifier", "order.carrier.organizationIdentifier", "buyer.organizationIdentifier", "vendor.organizationIdentifier", "carrier.organizationIdentifier",  "order.buyer.name"
, "order.vendor.name", "order.carrier.name", "buyer.name", "vendor.name", "carrier.name"]
    "searchString": "LightTree Plant 1 Birmingham"
  }
}
```

- Widget Screenshot  
  /// Placeholder for Screenshot ///

</details>

***


# Related Topics

* [Recommended: Loading data by using CSV files](https://github.com/IBM/intelligence-suite/wiki/Loading-data-by-using-CSV-files) It is recommended that you use a flat file simple canonical CSV format for your data loads, so that your data is easy to build, consume, and initially load. CSV files are the recommended method because they can be used to efficiently set up demo data, daily data integration, and automated data loads for production data.

* [Exploring the data model](https://github.com/IBM/intelligence-suite/wiki/Exploring-the-data-model) The data model demonstrates the relationships between the data objects used by the Intelligence Suite. The data that you load is used to populate the Control Tower dashboards and details pages.

* [Data Import 101 Tutorial](https://github.com/IBM/intelligence-suite/wiki/Tutorial-Data-Import-101)

    Learn to import bulk data by creating import rules and by uploading object files to IBM Cloud Object Storage.

* [Data Import 102 Tutorial](https://github.com/IBM/intelligence-suite-data-platform/wiki/Tutorial-Data-Import-102)

    Learn to import bulk CSV data by creating import rules with transform and by uploading CSV object files to IBM Cloud Object Storage.