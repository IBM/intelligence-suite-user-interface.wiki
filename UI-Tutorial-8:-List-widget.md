This tutorial will walk through a customization example using SCIS production to **add a new view all page** to your solution.  In [tutorial 7](https://github.ibm.com/SC-Shared-Services/planning-UIHub/wiki/SCIS-Customization-Example-7) we added a table widget to our custom dashboard and that widget had a View All link to the layout template called `CUSTOM_DASHBOARD_INVENTORY_VIEW_ALL_LAYOUT_TEMPLATE`.  In this tutorial, we will create that new template with an expanded view of the table widget from tutorial 7.  

# Links
* [Supply Chain Intelligence Suite APIs](https://developer.ibm.com/apis/catalog/scintellsuite--supply-chain-intelligence-suite/)  
* [Widget Management Service APIs](Widget-Management-API)  
* [Widget Definition Properties Dictionary](Widget-Definition-Properties)  
* [Select Transform Playground](https://selecttransform.github.io/playground/)  
* [jsontostring.com](https://jsontostring.com/)

# Goal 
To add new View All screen with a more verbose inventory widget.  The inventory widget will simply add a few new columns and support paging.  

![List widget](https://github.com/IBM/intelligence-suite-user-interface/blob/main/images/tutorial_list1.png)

# Prerequisite  
1. Install a REST client such as [Postman](https://www.postman.com/downloads/)  
2. Install a GraphQL client such as [Insomnia](https://insomnia.rest/download)  
3. Gather your instance clientId and orgId.  Your administrator should have this information.

# Steps 
1. Create a new verbose widget definition 
2. Add a widget subscription 
3. Create a new layout template (view all page)   
4. Test early 
5. Tweak the widget definition  

## Note:  
In the following examples, you need to make suitable replacements for the following: `<INSERT_YOUR_ORG_ID_HERE>`, `<INSERT_YOUR_TENANT_ID_HERE>`, `<redacted>`

## Step 1: Create a new verbose widget definition 

We will start out by making this very simple so we can see something working within a few minutes.  We will use the exact same widget created in [tutorial 7](https://github.ibm.com/SC-Shared-Services/planning-UIHub/wiki/SCIS-Customization-Example-7).  We will simply change the id to `CUSTOM_DASHBOARD_INVENTORY_TABLE_VIEW_ALL`.  In a later step we can tweak it.  

<details>
  <summary>POST New Widget Definition</summary>    

```  
curl --location --request POST 'https://api.ibm.com/supplychainui/run/na/api/v1/wms/widget_definitions' \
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
            "name": "icons[0].type",
            "values": ["kebab_menu"], 
            "metaInformation": "widgetOption"
        }, {
            "name": "icons[0].options[0]",
            "values": ["move"], 
            "metaInformation": "widgetOption"
        }, {
            "name": "data.service",
            "values": ["infohub"]
        }, {
            "name": "queries[0].fields",
            "values": ["query InventoryPosition( $tenantId: String! $cursorId: String $sortBy: String = \"quantity\" $sortOrder: SortOrder = DESC $locationCityFilter: BooleanExp = { CONSTANT_VALUE: true } $locationFilter: BooleanExp = { CONSTANT_VALUE: true } $categoryFilter: BooleanExp = { CONSTANT_VALUE: true } $inventoryPlannerCodeFilter: BooleanExp = { CONSTANT_VALUE: true }) {businessObjects(simpleFilter: { type: Inventory, tenantId: $tenantId }advancedFilter: {AND: [$locationFilter $locationCityFilter $categoryFilter $inventoryPlannerCodeFilter ] } hint: { viewId: \"graph\" } cursorParams: { first: 15 after: $cursorId sort: { fieldPath: $sortBy, order: $sortOrder } } ) { totalCount pageInfo { hasNextPage } edges { cursor object { ... on Inventory { product { partNumber } daysOfSupply futureStockoutCount turns quantity}}}}}"], 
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
        }, {
            "name": "custom.appliedFilters",
            "values": ["refreshData"], 
            "metaInformation": "stateSubscription"
        }, {
            "name": "draggable",
            "values": ["true"], 
            "metaInformation": "widgetOption"
        }, {
            "name": "horizontalScroll.enable",
            "values": ["false"], 
            "metaInformation": "tableOption"
        }, {
            "name": "showFooter",
            "values": ["true"], 
            "metaInformation": "widgetOption"
        }, {
            "name": "widget.footer.customTemplate",
            "values": ["linkTpl"], 
            "metaInformation": "widgetOption"
        }, {
            "name": "widget.footer.label",
            "values": ["View all"], 
            "metaInformation": "widgetOption"
        }, {
            "name": "widget.footer.href.type",
            "values": ["LAYOUT_TEMPLATE"], 
            "metaInformation": "widgetOption"
        }, {
            "name": "widget.footer.href.id",
            "values": ["CUSTOM_DASHBOARD_INVENTORY_VIEW_ALL_LAYOUT_TEMPLATE"], 
            "metaInformation": "widgetOption"
        }, {
            "name": "pagination.enable",
            "values": ["false"], 
            "metaInformation": "tableOption"
        }, {
            "name": "stickyTableHeader",
            "values": ["false"], 
            "metaInformation": "tableOption"
        }, {
            "name": "stripes",
            "values": ["false"], 
            "metaInformation": "tableOption"
        }, {
            "name": "configurable",
            "values": ["false"], 
            "metaInformation": "tableOption"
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
            "name": "widgetInitialized",
            "values": ["loadState", "refreshData"], 
            "metaInformation": "eventSubscription"
        }, {
            "name": "transformation",
            "values": ["{\"errors\":\"{{#? this.errors}}\",\"pageInfo\":\"{{this.data.businessObjects.pageInfo}}\",\"totalCount\":\"{{this.data.businessObjects.totalCount}}\",\"results\":{\"{{#each this.data.businessObjects.edges}}\":{\"cursor\":\"{{this.cursor}}\",\"daysOfSupply\":\"{{this.object.daysOfSupply}}\",\"futureStockoutCount\":\"{{this.object.futureStockoutCount}}\",\"turns\":\"{{this.object.turns}}\",\"quantity\":\"{{this.object.quantity}}\",\"product\":\"{{this.object.product}}\"}}}"], 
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

## Step 2: Add a widget subscription  

We will now subscribe the widget definition to our tenant account.

```  
curl --location --request POST 'https://api.ibm.com/supplychainui/run/na/api/v1/wms/subscriptions/subscribe' \
--header 'Content-Type: application/json' \
--header 'x-ibm-client-id: supplychainui-<INSERT_YOUR_TENANT_ID_HERE>' \
--header 'Authorization: Bearer <redacted>' \
--data-raw '{
  "widgetDefinitionId": "CUSTOM_DASHBOARD_INVENTORY_TABLE_VIEW_ALL",
  "state": "ACTIVE",
  "subscriptionConfig": [],
  "tenantId":"<INSERT_YOUR_TENANT_ID_HERE>"
}'
```

## Step 3: Create a new layout template

The template we create is very simple. You can add more widgets to it if you would like.  For now we simply give it the name `CUSTOM_DASHBOARD_INVENTORY_VIEW_ALL_LAYOUT_TEMPLATE` and add our new widget to it called `CUSTOM_DASHBOARD_INVENTORY_TABLE_VIEW_ALL`.  

<details>
  <summary>POST Custom View All Layout Template</summary>    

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
    "widgets": [{
            "tenantId": "<INSERT_YOUR_TENANT_ID_HERE>",
            "sequence": 0.0,
            "widgetDefinitionId": "CUSTOM_DASHBOARD_INVENTORY_TABLE_VIEW_ALL",
            "name": "Inventory Units",
            "widgetProperties": {},
            "displayProperties": {
                "xPos": "0",
                "yPos": "0",
                "rowSpan": "80",
                "colSpan": "4",
                "chartType": "data_table",
                "fullBodyWidget": "true",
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

## Step 4: Test early  

Now login to https://www.supply-chain.ibm.com/ and visit the custom dashboard. Clicking the number showing on the table widget you created should link you to the following URL: `https://www.supply-chain.ibm.com/supply-chain-intelligence/dashboard?cuiURL=%2Ftemplate%2FCUSTOM_DASHBOARD_INVENTORY_VIEW_ALL_LAYOUT_TEMPLATE`  
 
Once you verify the new screen works, we can move on to step 5.  
![List widget](https://github.com/IBM/intelligence-suite-user-interface/blob/main/images/tutorial_list2.png)

## Step 5: Tweak the widget definition 

Since we have more space on the screen, we can pull back more data and show additional column.  Here are something things you might want to do.

Enable horizontal scrolling since we might add more columns.  
```  
{
	"name": "horizontalScroll.enable",
	"values": ["true"], 
	"metaInformation": "tableOption"
}
```  

We want this table to support pagination.  We need to add the following properties to not only enable paging, but to listen to the paging click event.  
```  
{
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
}
```   

We also need to pass in the pageLength parameter into our query: 
```  
{
	"name": "queries[0].variables.pageLength",
	"values": ["{{ inventoryPosition.pageLength }}"],
	"metaInformation": "infohub.variable.dynamic"
}
```  
We also add the `$pageLength` parameter to our query and set the default to be 10.  In order to make paging work properly, `endCursor` needs to be specified.  After adding a few more fields to our query, it now looks like: 
```  
query InventoryPosition(
	$tenantId: String!
	$cursorId: String
	$sortBy: String = "quantity"
	$sortOrder: SortOrder = DESC
	$locationCityFilter: BooleanExp = { CONSTANT_VALUE: true }
	$locationFilter: BooleanExp = { CONSTANT_VALUE: true }
	$categoryFilter: BooleanExp = { CONSTANT_VALUE: true }
	$inventoryPlannerCodeFilter: BooleanExp = { CONSTANT_VALUE: true }
	$pageLength: Int = 10
) {
	businessObjects(
		simpleFilter: { type: Inventory, tenantId: $tenantId }
		advancedFilter: {
			AND: [
				$locationFilter
				$locationCityFilter
				$categoryFilter
				$inventoryPlannerCodeFilter
			]
		}
		hint: { viewId: "graph" }
		cursorParams: {
			first: $pageLength
			after: $cursorId
			sort: { fieldPath: $sortBy, order: $sortOrder }
		}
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
						locationName
					}
				}
			}
		}
	}
}

```  

Since we added 4 new fields to our data query, we need to update the transformation and add 4 simple lines at the end:
```  
{
 "errors": "{{#? this.errors}}",
 "pageInfo": "{{this.data.businessObjects.pageInfo}}",
 "totalCount": "{{this.data.businessObjects.totalCount}}",
 "results": {
	 "{{#each this.data.businessObjects.edges}}": {
		 "cursor": "{{this.cursor}}",
		 "daysOfSupply": "{{this.object.daysOfSupply}}",
		 "futureStockoutCount": "{{this.object.futureStockoutCount}}",
		 "turns": "{{this.object.turns}}",
		 "quantity": "{{this.object.quantity}}",
		 "product": "{{this.object.product}}",
		 "plannerCode": "{{this.object.plannerCode}}",
		 "shelfLife": "{{this.object.shelfLife}}",
		 "value": "{{this.object.value}}",
		 "location": "{{this.object.location}}"
	 }
 }
}
```  


Next we are going to remove the 'view all' from the footer.  We will delete all properties that have a reference to footer, such as `showFooter`, `widget.footer.customTemplate`, `widget.footer.label`, `widget.footer.href.type`, `widget.footer.href.id`.  We will also remove header values that may not make sense such as `kebab_menu`,  `icons[0].options[0]`.  We will also remove the `draggable` option.  

Now lets update the full widget definition:  

<details>
  <summary>PUT Updated Widget Definition</summary>    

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
            "name": "data.service",
            "values": ["infohub"]
        }, {
            "name": "queries[0].fields",
            "values": ["query InventoryPosition( $tenantId: String! $cursorId: String $sortBy: String = \"quantity\" $sortOrder: SortOrder = DESC $locationCityFilter: BooleanExp = { CONSTANT_VALUE: true } $locationFilter: BooleanExp = { CONSTANT_VALUE: true } $categoryFilter: BooleanExp = { CONSTANT_VALUE: true } $inventoryPlannerCodeFilter: BooleanExp = { CONSTANT_VALUE: true }, $pageLength: Int = 10) {businessObjects(simpleFilter: { type: Inventory, tenantId: $tenantId }advancedFilter: {AND: [$locationFilter $locationCityFilter $categoryFilter $inventoryPlannerCodeFilter ] } hint: { viewId: \"graph\" } cursorParams: { first: $pageLength after: $cursorId sort: { fieldPath: $sortBy, order: $sortOrder } } ) { totalCount pageInfo { hasNextPage endCursor} edges { cursor object { ... on Inventory { product { partNumber } daysOfSupply futureStockoutCount turns quantity plannerCode shelfLife value location { locationName } }}}}}"], 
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
        }, {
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
            "values": ["inventoryPositionList.row"],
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
            "values": ["{\"errors\":\"{{#? this.errors}}\",\"pageInfo\":\"{{this.data.businessObjects.pageInfo}}\",\"totalCount\":\"{{this.data.businessObjects.totalCount}}\",\"results\":{\"{{#each this.data.businessObjects.edges}}\":{\"cursor\":\"{{this.cursor}}\",\"daysOfSupply\":\"{{this.object.daysOfSupply}}\",\"futureStockoutCount\":\"{{this.object.futureStockoutCount}}\",\"turns\":\"{{this.object.turns}}\",\"quantity\":\"{{this.object.quantity}}\",\"product\":\"{{this.object.product}}\",\"plannerCode\":\"{{this.object.plannerCode}}\",\"shelfLife\":\"{{this.object.shelfLife}}\",\"value\":\"{{this.object.value}}\",\"location\":\"{{this.object.location}}\"}}}"], 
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


# Related Topics

* [Recommended: Loading data by using CSV files](https://github.com/IBM/intelligence-suite/wiki/Loading-data-by-using-CSV-files) It is recommended that you use a flat file simple canonical CSV format for your data loads, so that your data is easy to build, consume, and initially load. CSV files are the recommended method because they can be used to efficiently set up demo data, daily data integration, and automated data loads for production data.

* [Exploring the data model](https://github.com/IBM/intelligence-suite/wiki/Exploring-the-data-model) The data model demonstrates the relationships between the data objects used by the Intelligence Suite. The data that you load is used to populate the Control Tower dashboards and details pages.

* [Data Import 101 Tutorial](https://github.com/IBM/intelligence-suite/wiki/Tutorial-Data-Import-101)

    Learn to import bulk data by creating import rules and by uploading object files to IBM Cloud Object Storage.

* [Data Import 102 Tutorial](https://github.com/IBM/intelligence-suite-data-platform/wiki/Tutorial-Data-Import-102)

    Learn to import bulk CSV data by creating import rules with transform and by uploading CSV object files to IBM Cloud Object Storage.
