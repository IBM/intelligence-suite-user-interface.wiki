This tutorial will walk through a customization example using SCIS production to add 2 widgets and **understand events**.  An **event** is some action and bit of data thrown up in the air.  All widgets on the screen see the event and can act on it.  In [tutorial 8](https://github.ibm.com/SC-Shared-Services/planning-UIHub/wiki/SCIS-Customization-Example-8) we created a view all screen.  In this tutorial, we will make the table you created clickable.  And when a row is clicked, we will have 2 other widgets that respond to the event and refresh their data.  

# Links
* [Supply Chain Intelligence Suite APIs](https://developer.ibm.com/apis/catalog/scintellsuite--supply-chain-intelligence-suite/)  
* [Widget Management Service APIs](Widget-Management-API)  
* [Widget Definition Properties Dictionary](Widget-Definition-Properties)  
* [Select Transform Playground](https://selecttransform.github.io/playground/)  
* [jsontostring.com](https://jsontostring.com/)

# Goal 
To make the Inventory unit table clickable and load 2 other widgets based on the data row you selected.   
![Modify detail page](https://github.com/IBM/intelligence-suite-user-interface/blob/main/images/tutorial_modifyDetail1.png)

# Prerequisite  
1. Install a REST client such as [Postman](https://www.postman.com/downloads/)  
2. Install a GraphQL client such as [Insomnia](https://insomnia.rest/download)  
3. Gather your instance clientId and orgId.  Your administrator should have this information.

# Steps 
1. Update the existing widget
2. Add a location details widget 
3. Add a inventory details widget
4. Add widget subscriptions
5. Update the view all template
6. Test
7. Notes about events

## Note:  
In the following examples, you need to make suitable replacements for the following: `<INSERT_YOUR_ORG_ID_HERE>`, `<INSERT_YOUR_TENANT_ID_HERE>`, `<redacted>`

## Step 1: Update the existing widget  

In [tutorial 8](https://github.ibm.com/SC-Shared-Services/planning-UIHub/wiki/SCIS-Customization-Example-8) we create the widget definition `CUSTOM_DASHBOARD_INVENTORY_TABLE_VIEW_ALL`.  In this tutorial we will update the widget in the following ways: 
* We make it unmovable
* We will auto resize to the inner content
* We will make the rows selectable 
* We will automatically select the first row on load 
* We will fire an event when a row is clicked 

To make the widget not movable, we remove the definition property: 
```  
{
	"name": "draggable",
	"values": ["true"], 
	"metaInformation": "widgetOption"
}  
```  

To auto resize content, we add the definition:  
```  
{
	"name": "resizeToContent",
	"values": ["true"],
	"metaInformation": "widgetOption"
}
```  

To make a row selectable, we need to do a few things.  First we add this to the definition:  
```  
{
	"name": "enableRowSelect",
	"values": ["true"],
	"metaInformation": "tableOption"
}
```  

Next our query **must** return a unique ID for every single row and call it `id`.  We didn't query it in our previous tutorial, so we will update the query fields to look like:
```  
... on Inventory { 
	id 
	product { 
		partNumber 
	} 
	daysOfSupply 
	futureStockoutCount
	turns
	quantity
	plannerCode
	shelfLife
	value
	location { 
		id 
		locationName 
	} 
}
```  

To auto select the first row of the table, we add the definition:  
``` 
{
	"name": "selectFirstRow",
	"values": ["true"],
	"metaInformation": "tableOption"
}
```   

To fire an event when a row is clicked we simply create the namespace `inventoryPositionListRow.row` and create a state scope for the `rowClicked` event.  A stateScope will essentially emit an event to the web browser for all other widgets to listen to.  And the whole rows data object is stored at `inventoryPositionListRow.row`.  

```  
{
	"name": "rowClicked",
	"values": ["inventoryPositionListRow.row"],
	"metaInformation": "stateScope"
}
```  
<details>
  <summary>PUT Updated Inventory Units Widget Definition</summary>    

```   
curl --location --request PUT 'https://api.ibm.com/supplychainui/run/na/api/v1/wms/widget_definitions/CUSTOM_DASHBOARD_INVENTORY_TABLE_VIEW_ALL' \
--header 'Content-Type: application/json' \
--header 'x-ibm-client-id: supplychainui-<INSERT_YOUR_TENANT_ID_HERE>' \
--header 'Authorization: Bearer <redacted>' \
--data-raw '{
    "offeringId": "SCO",
    "id": "CUSTOM_DASHBOARD_INVENTORY_TABLE_VIEW_ALL",
    "state": "ACTIVE",
    "identifier": "CUSTOM_DASHBOARD_INVENTORY_TABLE_VIEW_ALL",
    "type": "Dashboard_Widget",
    "tenantId":"<INSERT_YOUR_TENANT_ID_HERE>",
    "path": "/api",
    "vendor": "IBM",
    "defaultLanguage": "en",
    "version": 1,
    "descriptions": {
        "en": {
            "name": "Stock by Inventory Level",
            "description": "Stock by Inventory Level - view all"
        }
    },
    "devConfigurations": [
        {
            "name": "header.path",
            "values": ["/template/CUSTOM_DASHBOARD_INVENTORY_VIEW_ALL_LAYOUT_TEMPLATE"], 
            "metaInformation": "widgetOption"
        }, {
            "name": "header.type",
            "values": ["metric_header"], 
            "metaInformation": "widgetOption"
        }, {
            "name": "header.value",
            "values": ["{{ totalCount }}"], 
            "metaInformation": "widgetOption"
        }, {
            "name": "header.title",
            "values": ["Inventory units"], 
            "metaInformation": "widgetOption"
        }, {
            "name": "header.tooltip",
            "values": ["Stock by Inventory Level Tooltip."], 
            "metaInformation": "widgetOption"
        }, {
            "name": "resizeToContent",
            "values": ["true"],
            "metaInformation": "widgetOption"
        }, {
            "name": "data.service",
            "values": ["infohub"]
        }, {
            "name": "queries[0].fields",
            "values": ["query InventoryPosition( $tenantId: String! $cursorId: String $sortBy: String = \"quantity\" $sortOrder: SortOrder = DESC $locationCityFilter: BooleanExp = { CONSTANT_VALUE: true } $locationFilter: BooleanExp = { CONSTANT_VALUE: true } $categoryFilter: BooleanExp = { CONSTANT_VALUE: true } $inventoryPlannerCodeFilter: BooleanExp = { CONSTANT_VALUE: true }, $pageLength: Int = 10) {businessObjects(simpleFilter: { type: Inventory, tenantId: $tenantId }advancedFilter: {AND: [$locationFilter $locationCityFilter $categoryFilter $inventoryPlannerCodeFilter ] } hint: { viewId: \"graph\" } cursorParams: { first: $pageLength after: $cursorId sort: { fieldPath: $sortBy, order: $sortOrder } } ) { totalCount pageInfo { hasNextPage endCursor} edges { cursor object { ... on Inventory { id product { partNumber } daysOfSupply futureStockoutCount turns quantity plannerCode shelfLife value location { id locationName } }}}}}"], 
            "metaInformation": "infohub.fields"
        }, {
            "name": "queries[0].variables.tenantId",
            "values": ["{{ tenantId }}"], 
            "metaInformation": "infohub.variable.dynamic"
        }, {
            "name": "queries[0].variables.sortBy",
            "values": ["{{ inventoryPosition.sort.by }}"], 
            "metaInformation": "infohub.variable.dynamic"
        }, {
            "name": "queries[0].variables.sortOrder",
            "values": ["{{ inventoryPosition.sort.order }}"], 
            "metaInformation": "infohub.variable.dynamic"
        }, {
            "name": "queries[0].variables.cursorId",
            "values": ["{{ cursorId }}"],
            "metaInformation": "infohub.variable.dynamic"
        }, {
            "name": "queries[0].variables.pageLength",
            "values": ["{{ inventoryPosition.pageLength }}"],
            "metaInformation": "infohub.variable.dynamic"
        }, {
            "name": "queries[0].variables.locationFilter",
            "values": ["{ \"EQUALS_ANY\": [ {\"SELECT\": \"location.id\", \"type\": \"STRING\" }, { \"VALUES\": {{custom.appliedFilters.Location.ids}}, \"type\": \"STRING\" } ] }"], 
            "metaInformation": "infohub.variable.dynamicExpr"
        }, {
            "name": "queries[0].variables.inventoryPlannerCodeFilter",
            "values": ["{ \"EQUALS_ANY\": [ {\"SELECT\": \"plannerCode\", \"type\": \"STRING\" }, { \"VALUES\": {{custom.appliedFilters.PlannerCode.ids}}, \"type\": \"STRING\" } ] }"], 
            "metaInformation": "infohub.variable.dynamicExpr"
        }, {
            "name": "queries[0].variables.categoryFilter",
            "values": ["{ \"EQUALS_ANY\": [ {\"SELECT\": \"product.category.id\", \"type\": \"STRING\" }, { \"VALUES\": {{custom.appliedFilters.Category.ids}}, \"type\": \"STRING\" } ] }"], 
            "metaInformation": "infohub.variable.dynamicExpr"
        }, {
            "name": "queries[0].variables.locationCityFilter",
            "values": ["{\"EQUALS_ANY\":[{\"SELECT\":\"location.city\",\"type\":\"STRING\"},{\"VALUES\":{{custom.appliedFilters.LocationCity.ids}},\"type\":\"STRING\"}]}"], 
            "metaInformation": "infohub.variable.dynamicExpr"
        }, {
            "name": "columnSorted",
            "values": ["inventoryPosition"], 
            "metaInformation": "stateScope"
        }, {
            "name": "inventoryPosition.sort",
            "values": ["refreshData","refreshSavedState"], 
            "metaInformation": "stateSubscription"
        },{
            "name": "enableRowSelect",
            "values": ["true"],
            "metaInformation": "tableOption"
        }, {
            "name": "selectFirstRow",
            "values": ["true"],
            "metaInformation": "tableOption"
        },{
            "name": "custom.appliedFilters",
            "values": ["refreshData"], 
            "metaInformation": "stateSubscription"
        }, {
            "name": "horizontalScroll.enable",
            "values": ["true"], 
            "metaInformation": "tableOption"
        }, {
            "name": "pagination.enable",
            "values": ["true"],
            "metaInformation": "tableOption"
        }, {
            "name": "pageInput.enable",
            "values": ["true"],
            "metaInformation": "tableOption"
        }, {
            "name": "pageChanged",
            "values": ["inventoryPosition"],
            "metaInformation": "stateScope"
        }, {
            "name": "inventoryPosition.page",
            "values": ["refreshData"],
            "metaInformation": "stateSubscription"
        }, {
            "name": "inventoryPosition.pageLength",
            "values": ["refreshData"],
            "metaInformation": "stateSubscription"
        }, {
            "name": "rowClicked",
            "values": ["inventoryPositionListRow.row"],
            "metaInformation": "stateScope"
        }, {
            "name": "columns[0].cell.label",
            "values": ["{{ product.partNumber }}"], 
            "metaInformation": "tableColumn"
        }, {
            "name": "columns[0].header.label",
            "values": ["Product ID"], 
            "metaInformation": "tableColumn"
        }, {
            "name": "columns[0].sortable",
            "values": ["false"], 
            "metaInformation": "tableColumn"
        }, {
            "name": "columns[0].cell.customTemplate",
            "values": ["linkTpl"], 
            "metaInformation": "tableColumn"
        }, {
            "name": "columns[0].cell.href.type",
            "values": ["LAYOUT_TEMPLATE"], 
            "metaInformation": "tableColumn"
        }, {
            "name": "columns[0].cell.href.id",
            "values": ["DEFAULT_INVENTORY_DETAIL_LAYOUT_TEMPLATE"], 
            "metaInformation": "tableColumn"
        }, {
            "name": "columns[0].cell.href.params",
            "values": ["inventoryId={{ id }},hiddenLayoutSections=queue"], 
            "metaInformation": "tableColumn"
        }, {
            "name": "columns[0].sequence",
            "values": ["0"], 
            "metaInformation": "tableColumn"
        }, {
            "name": "columns[1].cell.label",
            "values": ["{{ quantity }}"], 
            "metaInformation": "tableColumn"
        }, {
            "name": "columns[1].header.label",
            "values": ["Quantity"], 
            "metaInformation": "tableColumn"
        }, {
            "name": "columns[1].sortable",
            "values": ["true"], 
            "metaInformation": "tableColumn"
        }, {
            "name": "columns[1].cell.customTemplate",
            "values": ["numberTpl"], 
            "metaInformation": "tableColumn"
        }, {
            "name": "columns[1].sequence",
            "values": ["1"], 
            "metaInformation": "tableColumn"
        }, {
            "name": "columns[2].cell.label",
            "values": ["{{ turns }}"], 
            "metaInformation": "tableColumn"
        }, {
            "name": "columns[2].header.label",
            "values": ["Turns"], 
            "metaInformation": "tableColumn"
        }, {
            "name": "columns[2].sortable",
            "values": ["true"], 
            "metaInformation": "tableColumn"
        }, {
            "name": "columns[2].cell.customTemplate",
            "values": ["numberTpl"], 
            "metaInformation": "tableColumn"
        }, {
            "name": "columns[2].sequence",
            "values": ["2"], 
            "metaInformation": "tableColumn"
        }, {
            "name": "columns[3].cell.label",
            "values": ["{{ daysOfSupply }}"], 
            "metaInformation": "tableColumn"
        }, {
            "name": "columns[3].header.label",
            "values": ["Days of Supply"], 
            "metaInformation": "tableColumn"
        }, {
            "name": "columns[3].sortable",
            "values": ["true"], 
            "metaInformation": "tableColumn"
        }, {
            "name": "columns[3].cell.customTemplate",
            "values": ["numberTpl"], 
            "metaInformation": "tableColumn"
        }, {
            "name": "columns[3].sequence",
            "values": ["3"], 
            "metaInformation": "tableColumn"
        }, {
            "name": "columns[4].cell.label",
            "values": ["{{ plannerCode }}"], 
            "metaInformation": "tableColumn"
        }, {
            "name": "columns[4].header.label",
            "values": ["Planner Code"], 
            "metaInformation": "tableColumn"
        }, {
            "name": "columns[4].sortable",
            "values": ["true"], 
            "metaInformation": "tableColumn"
        }, {
            "name": "columns[4].sequence",
            "values": ["4"], 
            "metaInformation": "tableColumn"
        }, {
            "name": "columns[5].cell.label",
            "values": ["{{ shelfLife }}"], 
            "metaInformation": "tableColumn"
        }, {
            "name": "columns[5].header.label",
            "values": ["Shelf Life"], 
            "metaInformation": "tableColumn"
        }, {
            "name": "columns[5].sortable",
            "values": ["true"], 
            "metaInformation": "tableColumn"
        }, {
            "name": "columns[5].cell.customTemplate",
            "values": ["numberTpl"], 
            "metaInformation": "tableColumn"
        }, {
            "name": "columns[5].sequence",
            "values": ["5"], 
            "metaInformation": "tableColumn"
        }, {
            "name": "columns[6].cell.label",
            "values": ["{{ value }}"], 
            "metaInformation": "tableColumn"
        }, {
            "name": "columns[6].header.label",
            "values": ["Value"], 
            "metaInformation": "tableColumn"
        }, {
            "name": "columns[6].sortable",
            "values": ["true"], 
            "metaInformation": "tableColumn"
        }, {
            "name": "columns[6].cell.customTemplate",
            "values": ["currencyTpl"], 
            "metaInformation": "tableColumn"
        }, {
            "name": "columns[6].sequence",
            "values": ["6"], 
            "metaInformation": "tableColumn"
        }, {
            "name": "columns[7].cell.label",
            "values": ["{{ location.locationName }}"], 
            "metaInformation": "tableColumn"
        }, {
            "name": "columns[7].header.label",
            "values": ["Location Name"], 
            "metaInformation": "tableColumn"
        }, {
            "name": "columns[7].sortable",
            "values": ["false"], 
            "metaInformation": "tableColumn"
        }, {
            "name": "columns[7].sequence",
            "values": ["7"], 
            "metaInformation": "tableColumn"
        }, {
            "name": "widgetInitialized",
            "values": ["loadState", "refreshData"], 
            "metaInformation": "eventSubscription"
        }, {
            "name": "transformation",
            "values": ["{\"errors\":\"{{#? this.errors}}\",\"pageInfo\":\"{{this.data.businessObjects.pageInfo}}\",\"totalCount\":\"{{this.data.businessObjects.totalCount}}\",\"results\":{\"{{#each this.data.businessObjects.edges}}\":{\"cursor\":\"{{this.cursor}}\",\"daysOfSupply\":\"{{this.object.daysOfSupply}}\",\"futureStockoutCount\":\"{{this.object.futureStockoutCount}}\",\"turns\":\"{{this.object.turns}}\",\"quantity\":\"{{this.object.quantity}}\",\"product\":\"{{this.object.product}}\",\"plannerCode\":\"{{this.object.plannerCode}}\",\"shelfLife\":\"{{this.object.shelfLife}}\",\"value\":\"{{this.object.value}}\",\"location\":\"{{this.object.location}}\",\"id\": \"{{this.object.id}}\"}}}"], 
            "metaInformation": "widgetOption"
        }, {
            "name": "state.empty.title",
            "values": ["No data"], 
            "metaInformation": "widgetOption"
        }, {
            "name": "state.empty.body",
            "values": ["There is no business data to display"], 
            "metaInformation": "widgetOption"
        }, {
            "name": "state.empty.link.label",
            "values": ["Learn more"], 
            "metaInformation": "widgetOption"
        }, {
            "name": "state.empty.link.href.type",
            "values": ["NEW_WINDOW"], 
            "metaInformation": "widgetOption"
        }, {
            "name": "state.empty.link.href.path",
            "values": ["https://www.ibm.com/docs/en/sscis?topic=troubleshooting-no-data-display"], 
            "metaInformation": "widgetOption"
        }
    ],
    "userConfigurations": [
        {
            "name": "chartType",
            "values": ["data_table"]
        }
    ],
    "adminConfigurations": []
}'
```  

</details> 

## Step 2: Add a location details widget 

This widget is super simple. It will query a location object based on the selected row in the previous query.  The trick here is that the widget needs to listen to an event.  To do this we simply add the following lines:
```  
{
	"name": "inventoryPositionListRow.row",
	"values": ["refreshData"],
	"metaInformation": "stateSubscription"
}
```   

Now this widget waits for the data to change in the namespace `inventoryPositionListRow.row`.  When this data is changed, the widget needs to fire its query to load data about a location.  This widget will not issue the exact same query, so we need to fetch the data object (the selected row) at location `inventoryPositionListRow.row` in memory and fetch the `location.id`.  We use the following property to read the new location id from the event memory and set a new parameter on our query.  Changing the query will cause a new query to fire.  

```  
{
	"name": "queries[0].variables.locationId",
	"values": ["{{ inventoryPositionListRow.row.location.id }}"], 
	"metaInformation": "infohub.variable.dynamic"
}
```  

<details>
  <summary>POST New Location Details Widget Definition</summary>    

```  
curl --location --request POST 'https://api.ibm.com/supplychainui/run/na/api/v1/wms/widget_definitions' \
--header 'Content-Type: application/json' \
--header 'x-ibm-client-id: supplychainui-<INSERT_YOUR_TENANT_ID_HERE>' \
--header 'Authorization: Bearer <redacted>' \
--data-raw '{
    "offeringId": "SCO",
    "id": "CUSTOM_DASHBOARD_LOC_DETAIL_VIEW_ALL",
    "state": "ACTIVE",
    "identifier": "CUSTOM_DASHBOARD_LOC_DETAIL_VIEW_ALL",
    "type": "Dashboard_Widget",
    "tenantId":"<INSERT_YOUR_TENANT_ID_HERE>",
    "path": "/api",
    "vendor": "IBM",
    "defaultLanguage": "en",
    "version": 1,
    "descriptions": {
        "en": {
            "name": "Location Details",
            "description": "Location Details"
        }
    },
    "devConfigurations": [{
            "name": "resizeToContent",
            "values": ["true"],
            "metaInformation": "widgetOption",
            "sensitive": false
        }, {
            "name": "header.type",
            "values": ["text_header"],
            "metaInformation": "widgetOption",
            "required": false
        }, {
            "name": "header.title",
            "values": ["Location Details"],
            "metaInformation": "widgetOption",
            "required": false
        }, {
            "name": "draggable",
            "values": ["true"], 
            "metaInformation": "widgetOption"
        }, {
            "name": "data.service",
            "values": ["infohub"]
        }, {
            "name": "queries[0].fields",
            "values": ["query LocationDetails($tenantId: String! $locationId: String = \"a\") { businessObjects( simpleFilter: { type: Location, tenantId: $tenantId } advancedFilter: { AND: [  {EQUALS: [{SELECT: \"id\", type: STRING} {VALUE: $locationId, type: STRING} ]} ]} hint: { viewId: \"graph\" } ) { totalCount pageInfo { hasNextPage endCursor } edges { cursor object { ... on Location { id locationName address1 address2 city country geo locationSubtype locationType stateProvince}}}}}"], 
            "metaInformation": "infohub.fields"
        }, {
            "name": "queries[0].variables.tenantId",
            "values": ["{{ tenantId }}"], 
            "metaInformation": "infohub.variable.dynamic"
        }, {
            "name": "queries[0].variables.locationId",
            "values": ["{{ inventoryPositionListRow.row.location.id }}"], 
            "metaInformation": "infohub.variable.dynamic"
        }, {
            "name": "direction",
            "values": ["vertical"],
            "metaInformation": "gridOption",
            "required": false
        }, {
            "name": "item[0].title",
            "values": ["Location Name"],
            "metaInformation": "gridOption"
        }, {
            "name": "item[0].name",
            "values": ["locationName"],
            "metaInformation": "gridOption"
        }, {
            "name": "item[1].title",
            "values": ["Address 1"],
            "metaInformation": "gridOption"
        }, {
            "name": "item[1].name",
            "values": ["address1"],
            "metaInformation": "gridOption"
        }, {
            "name": "item[2].title",
            "values": ["Address 2"],
            "metaInformation": "gridOption"
        }, {
            "name": "item[2].name",
            "values": ["address2"],
            "metaInformation": "gridOption"
        }, {
            "name": "item[3].title",
            "values": ["City"],
            "metaInformation": "gridOption"
        }, {
            "name": "item[3].name",
            "values": ["city"],
            "metaInformation": "gridOption"
        }, {
            "name": "item[4].title",
            "values": ["State"],
            "metaInformation": "gridOption"
        }, {
            "name": "item[4].name",
            "values": ["state"],
            "metaInformation": "gridOption"
        }, {
            "name": "item[5].title",
            "values": ["Country"],
            "metaInformation": "gridOption"
        }, {
            "name": "item[5].name",
            "values": ["country"],
            "metaInformation": "gridOption"
        }, {
            "name": "item[6].title",
            "values": ["Location Type"],
            "metaInformation": "gridOption"
        }, {
            "name": "item[6].name",
            "values": ["locationType"],
            "metaInformation": "gridOption"
        }, {
            "name": "widgetInitialized",
            "values": ["refreshData"], 
            "metaInformation": "eventSubscription"
        }, {
            "name": "inventoryPositionListRow.row",
            "values": ["refreshData"],
            "metaInformation": "stateSubscription"
        }, {
            "name": "transformation",
            "values": ["{\"errors\":\"{{#? this.errors}}\",\"pageInfo\":{},\"totalCount\":\"{{this.data.businessObjects.totalCount}}\",\"results\":{\"{{#each this.data.businessObjects.edges}}\":{\"cursor\":\"{{this.cursor}}\",\"id\":\"{{this.object.id}}\",\"locationName\":\"{{this.object.locationName}}\",\"address1\":\"{{this.object.address1}}\",\"address2\":\"{{this.object.address2}}\",\"city\":\"{{this.object.city}}\",\"country\":\"{{this.object.country}}\",\"geo\":\"{{this.object.geo}}\",\"locationSubtype\":\"{{this.object.locationSubtype}}\",\"locationType\":\"{{this.object.locationType}}\",\"stateProvince\":\"{{this.object.stateProvince}}\"}}}"], 
            "metaInformation": "widgetOption"
        }, {
            "name": "state.empty.title",
            "values": ["Location Details"],
            "metaInformation": "widgetOption"
        }, {
            "name": "state.empty.body",
            "values": ["Select a row in the table above"],
            "metaInformation": "widgetOption"
        }
    ],
    "userConfigurations": [
        {
            "name": "chartType",
            "values": ["grid_details"]
        }
    ],
    "adminConfigurations": []
}'  
```  

</details> 


## Step 3: Add a inventory details widget  
This widget is almost a copy of the previous.  Adding 2 widget listeners simply shows that multiple listeners can act on the same event.  This widget listens to the same event at `inventoryPositionListRow.row`, but queries for an inventory object instead of a location object.  As an alternative, we could have had 1 widget make 2 queries.  As long as the state of a widget query `infohub.variable.dynamic` changes, the query will fire.  

Additionally we made these 2 widgets moveable by setting:  
```  
{
	"name": "draggable",
	"values": ["true"], 
	"metaInformation": "widgetOption"
}
```  

<details>
  <summary>POST New Inventory Details Widget Definition</summary>    

```  
curl --location --request POST 'https://api.ibm.com/supplychainui/run/na/api/v1/wms/widget_definitions' \
--header 'Content-Type: application/json' \
--header 'x-ibm-client-id: supplychainui-<INSERT_YOUR_TENANT_ID_HERE>' \
--header 'Authorization: Bearer <redacted>' \
--data-raw '{
    "offeringId": "SCO",
    "id": "CUSTOM_DASHBOARD_INV_DETAIL_VIEW_ALL",
    "state": "ACTIVE",
    "identifier": "CUSTOM_DASHBOARD_INV_DETAIL_VIEW_ALL",
    "type": "Dashboard_Widget",
    "tenantId":"<INSERT_YOUR_TENANT_ID_HERE>",
    "path": "/api",
    "vendor": "IBM",
    "defaultLanguage": "en",
    "version": 1,
    "descriptions": {
        "en": {
            "name": "Inventory Details",
            "description": "Inventory Details"
        }
    },
    "devConfigurations": [{
            "name": "header.type",
            "values": ["text_header"],
            "metaInformation": "widgetOption",
            "required": false
        }, {
            "name": "header.title",
            "values": ["Inventory Details"],
            "metaInformation": "widgetOption",
            "required": false
        }, {
            "name": "draggable",
            "values": ["true"], 
            "metaInformation": "widgetOption"
        }, {
            "name": "data.service",
            "values": ["infohub"]
        }, {
            "name": "queries[0].fields",
            "values": ["query InventoryDetails($tenantId: String! $inventoryId: String = \"\") { businessObjects( simpleFilter: { type: Inventory, tenantId: $tenantId } advancedFilter: { AND: [  {EQUALS: [{SELECT: \"id\", type: STRING} {VALUE: $inventoryId, type: STRING} ]} ]} hint: { viewId: \"graph\" } ) { totalCount pageInfo { hasNextPage endCursor } edges { cursor object { ... on Inventory { product { partNumber } id  daysOfSupply quantity value }}}}}"], 
            "metaInformation": "infohub.fields"
        }, {
            "name": "queries[0].variables.tenantId",
            "values": ["{{ tenantId }}"], 
            "metaInformation": "infohub.variable.dynamic"
        }, {
            "name": "queries[0].variables.inventoryId",
            "values": ["{{ inventoryPositionListRow.row.id }}"], 
            "metaInformation": "infohub.variable.dynamic"
        }, {
            "name": "item[0].title",
            "values": ["Product ID"],
            "metaInformation": "gridOption"
        }, {
            "name": "item[0].name",
            "values": ["product.partNumber"],
            "metaInformation": "gridOption"
        }, {
            "name": "item[1].title",
            "values": ["Days of Supply"],
            "metaInformation": "gridOption"
        }, {
            "name": "item[1].name",
            "values": ["daysOfSupply"],
            "metaInformation": "gridOption"
        }, {
            "name": "item[1].count.href.labelType",
            "values": ["numberTpl"],
            "metaInformation": "gridOption"
        }, {
            "name": "item[2].title",
            "values": ["Value"],
            "metaInformation": "gridOption"
        }, {
            "name": "item[2].name",
            "values": ["value"],
            "metaInformation": "gridOption"
        }, {
            "name": "item[3].title",
            "values": ["Quantity"],
            "metaInformation": "gridOption"
        }, {
            "name": "item[3].name",
            "values": ["quantity"],
            "metaInformation": "gridOption"
        }, {
            "name": "widgetInitialized",
            "values": ["refreshData"], 
            "metaInformation": "eventSubscription"
        }, {
            "name": "inventoryPositionListRow.row",
            "values": ["refreshData"],
            "metaInformation": "stateSubscription"
        }, {
            "name": "transformation",
            "values": ["{\"errors\":\"{{#? this.errors}}\",\"pageInfo\":{},\"totalCount\":\"{{this.data.businessObjects.totalCount}}\",\"results\":{\"{{#each this.data.businessObjects.edges}}\":{\"cursor\":\"{{this.cursor}}\",\"id\":\"{{this.object.id}}\",\"product\":\"{{this.object.product}}\",\"daysOfSupply\":\"{{this.object.daysOfSupply}}\",\"quantity\":\"{{this.object.quantity}}\",\"value\":\"{{this.object.value}}\"}}}"], 
            "metaInformation": "widgetOption"
        }, {
            "name": "state.empty.title",
            "values": ["Inventory Details"],
            "metaInformation": "widgetOption"
        }, {
            "name": "state.empty.body",
            "values": ["Select a row in the table"],
            "metaInformation": "widgetOption"
        }
    ],
    "userConfigurations": [
        {
            "name": "chartType",
            "values": ["grid_details"]
        }
    ],
    "adminConfigurations": []
}'
```  

</details> 

## Step 4: Add widget subscriptions  

Now we simply add 2 subscriptions for our 2 new widgets.  

```  
curl --location --request POST 'https://api.ibm.com/supplychainui/run/na/api/v1/wms/subscriptions/subscribe' \
--header 'Content-Type: application/json' \
--header 'x-ibm-client-id: supplychainui-<INSERT_YOUR_TENANT_ID_HERE>' \
--header 'Authorization: Bearer <redacted>' \
--data-raw '{
  "widgetDefinitionId": "CUSTOM_DASHBOARD_LOC_DETAIL_VIEW_ALL",
  "state": "ACTIVE",
  "subscriptionConfig": [],
  "tenantId":"<INSERT_YOUR_TENANT_ID_HERE>"
}'
```  

```  
curl --location --request POST 'https://api.ibm.com/supplychainui/run/na/api/v1/wms/subscriptions/subscribe' \
--header 'Content-Type: application/json' \
--header 'x-ibm-client-id: supplychainui-<INSERT_YOUR_TENANT_ID_HERE>' \
--header 'Authorization: Bearer <redacted>' \
--data-raw '{
  "widgetDefinitionId": "CUSTOM_DASHBOARD_INV_DETAIL_VIEW_ALL",
  "state": "ACTIVE",
  "subscriptionConfig": [],
  "tenantId":"<INSERT_YOUR_TENANT_ID_HERE>"
}'
```  

## Step 5: Update the view all template

We will update the template to include the 2 new widgets and resize them to fit side by side.  First delete the View All template before inserting the new one.   

```  
curl --location --request DELETE 'https://api.ibm.com/supplychainui/run/na/api/v1/wms/layout_templates/CUSTOM_DASHBOARD_INVENTORY_VIEW_ALL_LAYOUT_TEMPLATE' \
--header 'Content-Type: application/json' \
--header 'x-ibm-client-id: supplychainui-<INSERT_YOUR_TENANT_ID_HERE>' \
--header 'Authorization: Bearer <redacted>' \
```  


<details>
  <summary>POST Updated Layout Template</summary>    

```  
curl --location --request POST 'https://api.ibm.com/supplychainui/run/na/api/v1/wms/layout_templates' \
--header 'Content-Type: application/json' \
--header 'x-ibm-client-id: supplychainui-<INSERT_YOUR_TENANT_ID_HERE>' \
--header 'Authorization: Bearer <redacted>' \
--data-raw '{
    "id": "CUSTOM_DASHBOARD_INVENTORY_VIEW_ALL_LAYOUT_TEMPLATE",
    "offeringId": "SCO",
    "state": "ACTIVE",
    "sequence": 0.0,
    "tenantId": "<INSERT_YOUR_TENANT_ID_HERE>",
    "type": "View_All_Layout",
	"defaultLanguage": "en",
    "descriptions": {
        "en": {
            "name": "Inventory By Product",
            "description": "Inventory By Product"
        }
    },
    "widgets": [
        {
            "tenantId": "<INSERT_YOUR_TENANT_ID_HERE>",
            "sequence": 0.0,
            "widgetDefinitionId": "CUSTOM_DASHBOARD_INVENTORY_TABLE_VIEW_ALL",
            "name": "Inventory Units",
            "widgetProperties": {},
            "displayProperties": {
                "xPos": "0",
                "yPos": "0",
                "rowSpan": "30",
                "colSpan": "2",
                "chartType": "data_table",
                "fullBodyWidget": "true",
                "enabled": "true",
                "section": "layout_body"
            }
        },

        {
            "tenantId": "<INSERT_YOUR_TENANT_ID_HERE>",
            "sequence": 2.0,
            "widgetDefinitionId": "CUSTOM_DASHBOARD_LOC_DETAIL_VIEW_ALL",
            "name": "Location Details",
            "widgetProperties": {},
            "displayProperties": {
                "xPos": "2",
                "yPos": "0",
                "rowSpan": "15",
                "colSpan": "2",
                "chartType": "grid_details",
                "enabled": "true",
                "section": "layout_body"
            }
        },
        {
            "tenantId": "<INSERT_YOUR_TENANT_ID_HERE>",
            "sequence": 3.0,
            "widgetDefinitionId": "CUSTOM_DASHBOARD_INV_DETAIL_VIEW_ALL",
            "name": "Inventory Details",
            "widgetProperties": {},
            "displayProperties": {
                "xPos": "2",
                "yPos": "1",
                "rowSpan": "15",
                "colSpan": "2",
                "chartType": "grid_details",
                "enabled": "true",
                "section": "layout_body"
            }
        }
    ],
    "properties": [{
            "name": "breadcrumbEnabled",
            "metaInformation": "layoutOption",
            "values": ["true"]
        }, {
            "name": "breadcrumbList",
            "metaInformation": "layoutOption",
            "values": ["{\"label\": \"Inventory By Product\", \"routeName\": \"/template/CUSTOM_DASHBOARD_INVENTORY_VIEW_ALL_LAYOUT_TEMPLATE\"}"]
        }, {
            "name": "timestampEnabled",
            "metaInformation": "layoutOption",
            "values": ["true"]
        }, {
            "name": "ivAssistantEnabled",
            "metaInformation": "layoutOption",
            "values": ["true"]
        }, {
            "name": "state.empty.title",
            "metaInformation": "layoutOption",
            "values": ["No data"]
        }, {
            "name": "state.empty.body",
            "metaInformation": "layoutOption",
            "values": ["There is no data to display"]
        }, {
            "name": "state.empty.image",
            "metaInformation": "layoutOption",
            "values": ["dataEmpty"]
        }, {
            "name": "state.empty.link.label",
            "metaInformation": "layoutOption",
            "values": ["Learn more"]
        }, {
            "name": "state.empty.link.href.type",
            "metaInformation": "layoutOption",
            "values": ["NEW_WINDOW"]
        }, {
            "name": "state.empty.link.href.path",
            "metaInformation": "layoutOption",
            "values": ["https://www.ibm.com/docs/en/sscis?topic=troubleshooting-no-data-display"]
        }
    ],
    "version": 1
}'
```  

</details>  


## Step 6: Test
Visit https://www.supply-chain.ibm.com/ to test your changes.  As you click each row, the 2 other widgets will reload data instantly.  If you click the same row twice, the data does not reload because it is in memory already.  

## Step 7: Notes about events and state stores.  

When you create a namespace such as `inventoryPositionListRow.row` in this example, it persists in memory through the users session.  If you noticed, on the dashboard you might have filtered results.  The filters are kept in memory and recalled from your widget on the View All page.  If you have 2 different pages, you may want your namespaces to be named differently.  

The following are names of all events supported by the framework.  Each event can be fired by an action from another widget or component.  

* widgetInitialized
* widgetDestroyed
* pageChanged
* filterSearched
* filterChanged
* searched
* columnSorted
* tabSelected
* rowClicked
* buttonClicked
* persistData
* comboBoxSearch
* comboBoxTypeAhead

# Related Topics

* [Recommended: Loading data by using CSV files](https://github.com/IBM/intelligence-suite/wiki/Loading-data-by-using-CSV-files) It is recommended that you use a flat file simple canonical CSV format for your data loads, so that your data is easy to build, consume, and initially load. CSV files are the recommended method because they can be used to efficiently set up demo data, daily data integration, and automated data loads for production data.

* [Exploring the data model](https://github.com/IBM/intelligence-suite/wiki/Exploring-the-data-model) The data model demonstrates the relationships between the data objects used by the Intelligence Suite. The data that you load is used to populate the Control Tower dashboards and details pages.

* [Data Import 101 Tutorial](https://github.com/IBM/intelligence-suite/wiki/Tutorial-Data-Import-101)

    Learn to import bulk data by creating import rules and by uploading object files to IBM Cloud Object Storage.

* [Data Import 102 Tutorial](https://github.com/IBM/intelligence-suite-data-platform/wiki/Tutorial-Data-Import-102)

    Learn to import bulk CSV data by creating import rules with transform and by uploading CSV object files to IBM Cloud Object Storage.