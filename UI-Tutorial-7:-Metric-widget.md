This page will walk through a customization example using SCIS production to **add a table widget** to our custom dashboard.   

# Links
* [Supply Chain Intelligence Suite APIs](https://developer.ibm.com/apis/catalog/scintellsuite--supply-chain-intelligence-suite/)  
* [Widget Management Service APIs](Widget-Management-API)  
* [Widget Definition Properties Dictionary](Widget-Definition-Properties)  
* [Select Transform Playground](https://selecttransform.github.io/playground/)  
* [jsontostring.com](https://jsontostring.com/)

# Goal 
To add new widget to a dashboard and have it work with the dashboard filters.  The new table widget will provide a link to a new details page to be described in a future customization example.  A table widget is the most complicated.  In the table we will include:  
1. A link from the header to a View All page  
2. A default sort order 
3. A default set of columns   
4. Ability to sort 3 column of the table  
5. Ability to filter the data by all 4 dashboard filters  
6. Ability to link to inventory details  

![Metric widget](https://github.com/IBM/intelligence-suite-user-interface/blob/main/images/tutorial_metricWidget1.png)

# Prerequisite  
1. Install a REST client such as [Postman](https://www.postman.com/downloads/)  
2. Install a GraphQL client such as [Insomnia](https://insomnia.rest/download)  
3. Gather your instance clientId and orgId.  Your administrator should have this information.

# Steps 
1. Create a new data query 
2. Create a new table widget 
3. Add a widget subscription 
4. Update our Custom Layout Template  
5. Delete existing user layouts and test  

## Note:  
In the following examples, you need to make suitable replacements for the following: `<INSERT_YOUR_ORG_ID_HERE>`, `<INSERT_YOUR_TENANT_ID_HERE>`, `<redacted>`

## Step 1: Create a new data query   

Our query will again be simple but it will include the 4 dashboard filters.  Our table will show the part number, quantity level, future stock and turns. 
 Here is our example query:

```  
query InventoryPosition(
  $tenantId: String!,
  $cursorId: String,
  $sortBy: String = "quantity",
  $sortOrder: SortOrder = DESC,
  $locationCityFilter: BooleanExp = {CONSTANT_VALUE: true},
  $locationFilter: BooleanExp = {CONSTANT_VALUE: true},
  $categoryFilter: BooleanExp = {CONSTANT_VALUE: true},
  $inventoryPlannerCodeFilter: BooleanExp = {CONSTANT_VALUE: true}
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
		cursorParams: { first: 15, after: $cursorId 
		  sort: { fieldPath: $sortBy, order: $sortOrder}}
	) {
		totalCount
		pageInfo {
			hasNextPage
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
				}
			}
		}
	}
}
```  

With variables:  
```  
{
  "tenantId": "{{ _.Hub_tenant_id }}",
  "sortOrder": "DESC",
  "cursorId": ""
}
```  

Our filter parameters look like:  
**locationFilter**:
```  
{
    "EQUALS_ANY": [{
            "SELECT": "location.id", "type": "STRING"
        }, {
            "VALUES": {{custom.appliedFilters.Location.ids}}, "type": "STRING"
        }
    ]
}
```  

**inventoryPlannerCodeFilter**:  
```  
{
    "EQUALS_ANY": [{
            "SELECT": "plannerCode", "type": "STRING"
        }, {
            "VALUES": {{custom.appliedFilters.PlannerCode.ids}}, "type": "STRING"
        }
    ]
}
```  

**categoryFilter**:  
```  
{
    "EQUALS_ANY": [{
            "SELECT": "product.category.id", "type": "STRING"
        }, {
            "VALUES": {{custom.appliedFilters.Category.ids}}, "type": "STRING"
        }
    ]
}
```  

**locationCityFilter**: 
```  
{
    "EQUALS_ANY": [{
            "SELECT": "location.city", "type": "STRING"
        }, {
            "VALUES": {{custom.appliedFilters.LocationCity.ids}}, "type": "STRING"
        }
    ]
}
```  

## Step 2: Create a new table widget    

In this step we will create a new widget definition based on the query above.  This section will discuss some of the widget definition configuration and give you the final definition.  

1. First we set the header of the widget.  In this case we want to create a title and infront of the title we add a metric. The metric is optional and so the link link.  We will add a link to a page in a future tutorial.  The link is simply a Layout Template id.  
```  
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
        }
```  

2. We need to handle sorting and paging in the table. We do not page on a dashboard but we do on a View All screen.  To do this, we need to pass in the following parameters to the query.  Parameters with meta information of `infohub.variable.dynamic`, represent variables that will be passed into the graph query.  The 2 sort parameters instruct the query builder to set both `sortBy` and `sortOrder` parameters based on criteria set in memory at the namespace `inventoryPosition`.  The namespace `inventoryPosition` can be any name you give it as long as it is unique (unless you want sorting to be shared across widgets).  
```  
{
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
}

```  


For sorting click actions to work on this widget, we need to specify a state to store the sort and a state subscription to act as an event listener. The second property is a little more specific and only refreshes the widget when `inventoryPosition.sort` is changed. 
```  
{
	"name": "columnSorted",
	"values": ["inventoryPosition"], 
	"metaInformation": "stateScope"
}, {
	"name": "inventoryPosition.sort",
	"values": ["refreshData","refreshSavedState"], 
	"metaInformation": "stateSubscription"
}
```  

As a further note, the default sort order of the query is in the query itself as a default parameter.  

3.  We need to define a transformation for the data. The simple transform will remove a few layers from the response data and put the results in an array named `results`.  Our transformation [using selecttransform](https://selecttransform.github.io/playground/) will look like: 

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
            "product": "{{this.object.product}}"
        }
    }
}
```  

Note, we can use [jsontostring.com](https://jsontostring.com/) to convert the transformation JSON into a string to be placed inside the widget definition.  Double check there is a space after the `#each ` keyword.  If your transformation has an error, you will see a transformation exception in the devTools console.  

4.  In this step we define the columns.  Each coloumn can have the following column specifications:
* columns[x].header.label: A display string for the column header
* columns[x].hidden: true/false value indicating if the whole column should be hidden
* columns[x].sortable: true/false value indicating if a column can be sorted
* columns[x].cell.label: A value that is put into the column, after the transformation
* columns[x].sequence: An integer representing the order of this column.  First column, second, third,..
* columns[x].cell.customTemplate: A data formatter similar to formatting options for a cell in Excel.  Values supported: numberTpl, linkTpl, textTpl, dateTpl, currencyTpl, assigneeTpl

Our first column is the most interesting because we define it to not be sortable, and add a link to navigate to a detail page about the Inventory unit:  
```  
{
	"name": "columns[0].header.label",
	"values": ["Product ID"], 
	"metaInformation": "tableColumn"
}, {
	"name": "columns[0].sortable",
	"values": ["false"], 
	"metaInformation": "tableColumn"
}, {
	"name": "columns[0].hidden",
	"values": ["false"], 
	"metaInformation": "tableColumn"
}, {
	"name": "columns[0].sequence",
	"values": ["0"], 
	"metaInformation": "tableColumn"
}, {
	"name": "columns[0].cell.label",
	"values": ["{{ product.partNumber }}"], 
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
} 
```  



5. Finally we need to encode the actual data query and filters into the definition.  
<details>
  <summary>POST Table Widget Definition</summary>    

``` 
curl --location --request PUT 'https://api.ibm.com/supplychainui/run/na/api/v1/wms/widget_definitions/CUSTOM_DASHBOARD_INVENTORY_TABLE' \
--header 'Content-Type: application/json' \
--header 'x-ibm-client-id: supplychainui-<INSERT_YOUR_TENANT_ID_HERE>' \
--header 'Authorization: Bearer <redacted>' \
--data-raw '{
    "offeringId": "SCO",
    "id": "CUSTOM_DASHBOARD_INVENTORY_TABLE",
    "state": "ACTIVE",
    "identifier": "CUSTOM_DASHBOARD_INVENTORY_TABLE",
    "type": "Dashboard_Widget",
    "tenantId":"<INSERT_YOUR_TENANT_ID_HERE>",
    "path": "/api",
    "vendor": "IBM",
    "defaultLanguage": "en",
    "version": 1,
    "descriptions": {
        "en": {
            "name": "Stock by Inventory Level",
            "description": "Stock by Inventory Level"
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


## Step 3: Add a widget subscription 

We will now subscribe the widget definition to our tenant account.  

```  
curl --location --request POST 'https://api.ibm.com/supplychainui/run/na/api/v1/wms/subscriptions/subscribe' \
--header 'Content-Type: application/json' \
--header 'x-ibm-client-id: supplychainui-<INSERT_YOUR_TENANT_ID_HERE>' \
--header 'Authorization: Bearer <redacted>' \
--data-raw '{
  "widgetDefinitionId": "CUSTOM_DASHBOARD_INVENTORY_TABLE",
  "state": "ACTIVE",
  "subscriptionConfig": [],
  "tenantId":"<INSERT_YOUR_TENANT_ID_HERE>"
}'  
```  

## Step 4: Update our Custom Layout Template  

We will now update the Custom template that we created in earlier tutorials with the new table widget.  Delete the template and post a new one.  The new widget we will add to the template is:  

```  
{
	"sequence": 7.0,
	"tenantId": "{{tenantId}}",
	"widgetDefinitionId": "CUSTOM_DASHBOARD_INVENTORY_TABLE",
	"name": "Stock by Inventory Level",
	"widgetProperties": {},
	"displayProperties": {
		"colSpan": "2",
		"rowSpan": "24",
		"xPos": "0",
		"yPos": "0",
		"chartType": "data_table",
		"enabled": "true",
		"section": "layout_body"
	}
}
```  


<details>
  <summary>POST Custom Layout Template</summary>    

``` 
curl --location --request POST 'https://api.ibm.com/supplychainui/run/na/api/v1/wms/layout_templates' \
--header 'Content-Type: application/json' \
--header 'x-ibm-client-id: supplychainui-<INSERT_YOUR_TENANT_ID_HERE>' \
--header 'Authorization: Bearer <redacted>' \
--data-raw '{
    "id": "custom_data_inventory",
    "offeringId": "SCO",
    "state": "ACTIVE",
    "sequence": 5.0,
    "tenantId": "922903c2-0982-406a-a1bb-c9fd7d99cfb3",
    "defaultLanguage": "en",
    "descriptions": {
        "en": {
            "name": "Custom",
            "description": "Custom"
        }
    },
    "type": "Dashboard",
    "widgets": [
        {
            "tenantId": "<INSERT_YOUR_TENANT_ID_HERE>",
            "sequence": 0.0,
            "widgetDefinitionId": "CUSTOM_DASHBOARD_FILTER",
            "name": "Custom Dashboard Filter",
            "widgetProperties": {},
            "displayProperties": {
                "colSpan": "6",
                "rowSpan": "5",
                "xPos": "0",
                "yPos": "0",
                "chartType": "filter",
                "fullBodyWidget": "false",
                "enabled": "true",
                "section": "layout_header"
            }
        },
        {
            "tenantId": "<INSERT_YOUR_TENANT_ID_HERE>",
            "sequence": 1.0,
            "widgetDefinitionId": "CUSTOM_DASHBOARD_ACTIVE_FILTERS",
            "name": "Custom active filters",
            "widgetProperties": {},
            "displayProperties": {
                "chartType": "active_filters",
                "section": "layout_subheader",
                "enabled": "true",
                "fullBodyWidget": "true"
            }
        },
        {
            "tenantId": "<INSERT_YOUR_TENANT_ID_HERE>",
            "sequence": 3.0,
            "widgetDefinitionId": "DATA_INVENTORY_KPI",
            "name": "Data Inventory",
            "widgetProperties": {},
            "displayProperties": {
                "colSpan": "2",
                "rowSpan": "11",
                "xPos": "0",
                "yPos": "0",
                "chartType": "summary",
                "enabled": "true",
                "section": "layout_body"
            }
        },
        {
            "sequence": 4.0,
            "tenantId": "<INSERT_YOUR_TENANT_ID_HERE>",
            "widgetDefinitionId": "INVENTORY_CHART_GROUPED_DOS",
            "name": "Inventory Days Of Supply Groups",
            "widgetProperties": {},
            "displayProperties": {
                "colSpan": "2",
                "rowSpan": "22",
                "xPos": "2",
                "yPos": "0",
                "chartType": "carbon_chart",
                "enabled": "true",
                "section": "layout_body"
            }
        },
        {
            "sequence": 5.0,
            "tenantId": "<INSERT_YOUR_TENANT_ID_HERE>",
            "widgetDefinitionId": "INVENTORY_CHART_SUPPLY_BY_PLANNER",
            "name": "Inventory Supply by Planner",
            "widgetProperties": {},
            "displayProperties": {
                "colSpan": "2",
                "rowSpan": "35",
                "xPos": "0",
                "yPos": "1",
                "chartType": "carbon_chart",
                "enabled": "true",
                "section": "layout_body"
            }
        },
        {
            "sequence": 6.0,
            "tenantId": "<INSERT_YOUR_TENANT_ID_HERE>",
            "widgetDefinitionId": "INVENTORY_METER_CHART_GROUPED_DOS",
            "name": "Inventory Days of Supply Groups Meter",
            "widgetProperties": {},
            "displayProperties": {
                "colSpan": "2",
                "rowSpan": "24",
                "xPos": "0",
                "yPos": "0",
                "chartType": "carbon_chart",
                "enabled": "true",
                "section": "layout_body"
            }
        },

        {
            "sequence": 7.0,
            "tenantId": "<INSERT_YOUR_TENANT_ID_HERE>",
            "widgetDefinitionId": "CUSTOM_DASHBOARD_INVENTORY_TABLE",
            "name": "Stock by Inventory Level",
            "widgetProperties": {},
            "displayProperties": {
                "colSpan": "2",
                "rowSpan": "24",
                "xPos": "0",
                "yPos": "0",
                "chartType": "data_table",
                "enabled": "true",
                "section": "layout_body"
            }
        }


    ],
    "properties": [
        {
            "name": "breadcrumbEnabled",
            "values": [
                "false"
            ]
        },
        {
            "name": "breadcrumbList",
            "metaInformation": "layoutOption",
            "values": [
                "{\"label\": \"Dashboard\", \"routeName\": \"/\"}"
            ]
        },
        {
            "name": "timestampEnabled",
            "values": [
                "false"
            ]
        },
        {
            "name": "ivAssistantEnabled",
            "metaInformation": "layoutOption",
            "values": [
                "true"
            ]
        },
        {
            "name": "hideTitle",
            "metaInformation": "layoutOption",
            "values": [
                "true"
            ]
        },
        {
            "name": "state.empty.title",
            "metaInformation": "layoutOption",
            "values": [
                "No data"
            ]
        },
        {
            "name": "state.empty.body",
            "metaInformation": "layoutOption",
            "values": [
                "There is no data to display"
            ]
        },
        {
            "name": "state.empty.image",
            "metaInformation": "layoutOption",
            "values": [
                "dataEmpty"
            ]
        },
        {
            "name": "state.empty.link.label",
            "metaInformation": "layoutOption",
            "values": [
                "Learn more"
            ]
        },
        {
            "name": "state.empty.link.href.type",
            "metaInformation": "layoutOption",
            "values": [
                "NEW_WINDOW"
            ]
        },
        {
            "name": "state.empty.link.href.path",
            "metaInformation": "layoutOption",
            "values": [
                "https://www.ibm.com/docs/en/sscis?topic=troubleshooting-no-data-display"
            ]
        }
    ],
    "version": 2
}' 
```  

</details> 


## Step 5: Delete existing user layouts and test  

Currently you will have to delete your users layouts before the new layouts can be generated based on the template you updated. The following query will list all your existing layouts:

```  
curl --location --request GET 'https://api.ibm.com/supplychainui/run/na/api/v1/wms/layouts?type=Dashboard' \
--header 'Content-Type: application/json' \
--header 'x-ibm-client-id: supplychainui-<INSERT_YOUR_TENANT_ID_HERE>' \
--header 'Authorization: Bearer <redacted>'
```  
Custom Layout Template
For every layout `id`, you will need to delete it using the query:

```  
curl --location --request DELETE 'https://api.ibm.com/supplychainui/run/na/api/v1/wms/layouts/<INSERT_ID_HERE>' \
--header 'Content-Type: application/json' \
--header 'x-ibm-client-id: supplychainui-<INSERT_YOUR_TENANT_ID_HERE>' \
--header 'Authorization: Bearer <redacted>'
```  

Note: Layouts are user specific. So if your Postman user is different from your logged in user, then you may be deleting the wrong users layouts. To fix this, copy the Bearer token from your Web Browser session and use that in Postman as your Bearer token.

Test on https://www.supply-chain.ibm.com

# Related Topics

* [Recommended: Loading data by using CSV files](https://github.com/IBM/intelligence-suite/wiki/Loading-data-by-using-CSV-files) It is recommended that you use a flat file simple canonical CSV format for your data loads, so that your data is easy to build, consume, and initially load. CSV files are the recommended method because they can be used to efficiently set up demo data, daily data integration, and automated data loads for production data.

* [Exploring the data model](https://github.com/IBM/intelligence-suite/wiki/Exploring-the-data-model) The data model demonstrates the relationships between the data objects used by the Intelligence Suite. The data that you load is used to populate the Control Tower dashboards and details pages.

* [Data Import 101 Tutorial](https://github.com/IBM/intelligence-suite/wiki/Tutorial-Data-Import-101)

    Learn to import bulk data by creating import rules and by uploading object files to IBM Cloud Object Storage.

* [Data Import 102 Tutorial](https://github.com/IBM/intelligence-suite-data-platform/wiki/Tutorial-Data-Import-102)

    Learn to import bulk CSV data by creating import rules with transform and by uploading CSV object files to IBM Cloud Object Storage.
