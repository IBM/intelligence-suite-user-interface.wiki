# Overview

This page will walk through a customization example using SCIS production to **add a new filter selection to an existinf filter selection card** to a dashboard.   

# Links
* [Supply Chain Intelligence Suite APIs](https://developer.ibm.com/apis/catalog/scintellsuite--supply-chain-intelligence-suite/)  
* [Widget Management Service APIs](Widget-Management-API)  
* [Widget Definition Properties Dictionary](Widget-Definition-Properties)  
* [Example 2](UI-Tutorial-2%3A-Donut-chart) - card we will modify
* [Carbon chart types](https://www.carbondesignsystem.com/data-visualization/chart-types/)  
* [carbon donut chart](https://charts.carbondesignsystem.com/angular/?path=/story/simple-charts-donut--donut)
* [Select Transform Playground](https://selecttransform.github.io/playground/)  
* [jsontostring.com](https://jsontostring.com/)

# Goal 
We are going to use the donut card created in [Example 2](https://github.ibm.com/SC-Shared-Services/planning-UIHub/wiki/SCIS-Customization-Example-2), and we will **add a filter to the query**.  In this case, we will add a `location` filter.   The dashboard we created in [Example 1](https://github.ibm.com/SC-Shared-Services/planning-UIHub/wiki/SCIS-Customization-Example-1) contains a filter widget.  We carried this dashboard through all the rest of the examples without mentioning.  We do not recommend using the same filter on 2 dashboards (more on that later).  

![Add filter](https://github.com/IBM/intelligence-suite-user-interface/blob/main/images/tutorial_addFilter1.png)

# Prerequisite  
1. Install a REST client such as [Postman](https://www.postman.com/downloads/)  
2. Install a GraphQL client such as [Insomnia](https://insomnia.rest/download)  
3. Gather your instance clientId and orgId.  Your administrator should have this information.

# Steps  
1. Update the query
2. Update our Widget Definition  
3. Test the changes

## Note:  
In the following examples, you need to make suitable replacements for the following: `<INSERT_YOUR_ORG_ID_HERE>`, `<INSERT_YOUR_TENANT_ID_HERE>`, `<redacted>`

## Step 1: Update the query  
1. First authenticate into SCIS using your clientId and orgId to obtain a JWT.  CURL examples are given.  You will need to provide your clientId (begins with `saascore-`) and orgId.  Basic auth requires a IBM identity (username and password).  i.e. 
```  
curl --location --request GET 'https://api.ibm.com/saascore/run/authentication-retrieve?orgId=<INSERT_YOUR_ORG_ID_HERE>' \
--header 'x-ibm-client-Id: saascore-<INSERT_YOUR_TENANT_ID_HERE>' \
--header 'Accept: application/json' \
--header 'Authorization: Basic <redacted>'
```  

The result is a JWT.  Save the JWT for subsequent API calls.  In Postman I use this test script to save the JWT into a collection. It saves me from manually copying the JWT.  
```  
var response = responseBody;
pm.collectionVariables.set("wmsJWT", response); 
```  

2. Update the query to include a filter.  

The existing query starts our looking like this: 

```graphql
query daysOfSupplyBreakdown($tenantId: String) {
	oneToTen: businessObjects(
		simpleFilter: { tenantId: $tenantId, type: Inventory }
		hint: { viewId: "inventoryflow" }
		advancedFilter: {
			AND: [
				{
					GREATER_THAN: [
						{ SELECT: "daysOfSupply", type: FLOAT }
						{ VALUE: "0.0", type: FLOAT }
					]
				}
				{
					LESS_THAN: [
						{ SELECT: "daysOfSupply", type: FLOAT }
						{ VALUE: "10.0", type: FLOAT }
					]
				}
			]
		}
	) {
		totalCount
	}
```  

With variables:  
```json
{
	"tenantId": "{{ _.Hub_tenant_id }}"
}  
``` 

Lets add a filter to the query in your graph editor so we can test the query works.  Since we want to filter by a location name, we will add an `AND` clause to the query that looks like:  
```graphql
{
	EQUALS: [
		{ SELECT: "location.locationName", type: STRING }
		{ VALUE: "LightTree Plant 2 Tuscaloosa", type: STRING }
	]
}
```  

To encode the filter in a Widget Definition, we are going to take 2 steps:  

Step 1: Make the filter a Graph variable.   
Step 2: Encode the filter in the Widget Definition.

Lets change our graph query to add a filter parameter like `$locationFilter: BooleanExp = {CONSTANT_VALUE: true}`.  Our query would start with:  

```graphql
query daysOfSupplyBreakdown($tenantId: String, $locationFilter: BooleanExp = {CONSTANT_VALUE: true}) {
	oneToTen: businessObjects(
		simpleFilter: { tenantId: $tenantId, type: Inventory }
		hint: { viewId: "inventoryflow" }
		advancedFilter: {
			AND: [
				{
					GREATER_THAN: [
						{ SELECT: "daysOfSupply", type: FLOAT }
						{ VALUE: "0.0", type: FLOAT }
					]
				}
				{
					LESS_THAN: [
						{ SELECT: "daysOfSupply", type: FLOAT }
						{ VALUE: "10.0", type: FLOAT }
					]
				}
        $locationFilter
			]
		}
	) {
		totalCount
	}
```  

The variables would look like:  
```json
{
  "tenantId": "{{ _.Hub_tenant_id }}",
  "locationFilter": {"EQUALS_ANY": [{"SELECT": "location.locationName","type": "STRING"},{"VALUES": "LightTree Plant 2 Tuscaloosa","type": "STRING"}]}
}
```  

Test your graph query and make sure it still works.  All we did was pull out the filter and place it into a variable.  We also set the filters default value to `true`, in the case a filter is not set.  

Obviously you do not want to leave a hard coded value of `LightTree Plant 2 Tuscaloosa`.  We will make it a variable and we are going to use an ID instead of name, since this is our the existing filter works.  So your graph query variables now look like:  

```json
{
  "tenantId": "{{ _.Hub_tenant_id }}",
  "locationFilter": {"EQUALS_ANY": [{"SELECT": "location.id","type": "STRING"},{"VALUES": "{{inventory.appliedFilters.Location.ids}}","type": "STRING"}]}
}
```  

How did we determine that `Location` was the correct variable?  We peeked at the filter card that we include on our Custom dashboard.  You can find it with a get query: 
```  
curl --location --request GET 'https://api.ibm.com/supplychainui/run/na/api/v1/wms/widget_definitions/SCO_ICT_DASHBOARD_FILTER' \
--header 'Accept: application/json' \
--header 'Content-Type: application/json' \
--header 'x-ibm-client-id: supplychainui-<INSERT_YOUR_TENANT_ID_HERE>' \
--header 'Authorization: Bearer <redacted>'
```  

You need to find the query index you want the value of.  Lets say it is query index 0.  Then look at the `filter.fields[0].id` field.  For example:  
```json
{
	"name": "filter.fields[0].id",
	"values": ["Location"],
	"metaInformation": "filterOption",
}
```  


Now we encode the filter in our Widget Definition.  The result is 1 new locationFilter in the Widget Definition. The name `locationFilter` matches the variable to be passed into the graph query.   
```json
{
	"name": "queries[0].variables.locationFilter",
	"values": [
		"{\"EQUALS_ANY\":[{\"SELECT\":\"location.id\",\"type\":\"STRING\"},{\"VALUES\":{{inventory.appliedFilters.Location.ids}},\"type\":\"STRING\"}]}"
	],
	"metaInformation": "infohub.variable.dynamicExpr"
}
```  

Your Widget Definition also needs a state subscription to listen to filter events.  Make sure this property is in your Widget Definition: 
```json
       {
            "name": "inventory.appliedFilters",
            "values": ["refreshData"],
            "metaInformation": "stateSubscription"
        }
```  

**Important Note**:  One last note on the applied filter.  What we have done is not a good practice.  If you noticed, we tie into the inventory filter.  We listen to the `inventory.appliedFilters` being changed and our location filter is based on `inventory.appliedFilters.Location.ids`.  We subscribed to the `inventory` state because we defined our Layout Template to to use the filter widget SCO_ICT_DASHBOARD_FILTER.  The implication to this is that our new `Custom` dashboard will share the same state as the `Inventory` dashboard and both dashboards may be confused when switching between.  What we really should do is add a new filter card on the custom dashboard.  


## Step 2: Update our Widget Definition  

In this step we simply add the filter, the state subscription and update the data query.  We will PUT the update.  

<details>
  <summary>PUT widget definition</summary>  

```  
curl --location --request PUT 'https://api.ibm.com/supplychainui/run/na/api/v1/wms/widget_definitions/INVENTORY_CHART_GROUPED_DOS' \
--header 'Content-Type: application/json' \
--header 'x-ibm-client-id: supplychainui-<INSERT_YOUR_TENANT_ID_HERE>' \
--header 'Authorization: Bearer <redacted>' \
--data-raw '{
    "offeringId": "SCO",
    "id": "INVENTORY_CHART_GROUPED_DOS",
    "state": "ACTIVE",
    "identifier": "INVENTORY_CHART_GROUPED_DOS",
    "type": "Dashboard_Widget",
    "tenantId": "<INSERT_YOUR_TENANT_ID_HERE>",
    "path": "/api",
    "vendor": "CUSTOM",
    "defaultLanguage": "en",
    "version": 1,
    "descriptions": {
        "en": {
            "name": "Inventory Days of Supply Groups",
            "description": "Days of supply grouped by ranges"
        }
    },
    "devConfigurations": [
        {
            "name": "header.type",
            "values": [
                "text_header"
            ],
            "metaInformation": "widgetOption"
        }, {
            "name": "header.title",
            "values": [
                "Inventory Days of Supply Groups"
            ],
            "metaInformation": "widgetOption"
        }, {
            "name": "header.tooltip",
            "values": [
                "Days of supply of inventory grouped by ranges."
            ],
            "metaInformation": "widgetOption"
        }, {
            "name": "icons[0].type",
            "values": [
                "kebab_menu"
            ],
            "metaInformation": "widgetOption"
        }, {
            "name": "icons[0].options[0]",
            "values": [
                "move"
            ],
            "metaInformation": "widgetOption"
        }, {
            "name": "draggable",
            "values": [
                "true"
            ],
            "metaInformation": "widgetOption"
        }, {
            "name": "data.service",
            "values": [
                "infohub"
            ]
        }, {
            "name": "queries[0].variables.tenantId",
            "values": [
                "{{ tenantId }}"
            ],
            "metaInformation": "infohub.variable.dynamic"
        }, {
            "name": "widgetInitialized",
            "values": [
                "refreshData"
            ],
            "metaInformation": "eventSubscription"
        }, {
            "name": "state.empty.title",
            "values": [
                "No Data"
            ],
            "metaInformation": "widgetOption"
        }, {
            "name": "state.empty.body",
            "values": [
                "There is no business data to display"
            ],
            "metaInformation": "widgetOption"
        }, {
            "name": "state.empty.link.label",
            "values": [
                "Learn more"
            ],
            "metaInformation": "widgetOption"
        }, {
            "name": "state.empty.link.href.type",
            "values": [
                "NEW_WINDOW"
            ],
            "metaInformation": "widgetOption"
        }, {
            "name": "state.empty.link.href.path",
            "values": [
                "https://www.ibm.com/docs/en/sscis?topic=troubleshooting-no-data-display"
            ],
            "metaInformation": "widgetOption"
        }, {
            "name": "showFooter",
            "values": [
                "true"
            ],
            "metaInformation": "widgetOption"
        }, {
            "name": "widget.footer.customTemplate",
            "values": [
                "linkTpl"
            ],
            "metaInformation": "widgetOption"
        }, {
            "name": "widget.footer.label",
            "values": [
                "View all"
            ],
            "metaInformation": "widgetOption"
        }, {
            "name": "widget.footer.href.type",
            "values": [
                "LAYOUT_TEMPLATE"
            ],
            "metaInformation": "widgetOption"
        }, {
            "name": "widget.footer.href.id",
            "values": [
                "INVENTORY_ESTIMATED_LATE_SHIPMENTS_VIEW_ALL_LAYOUT_TEMPLATE"
            ],
            "metaInformation": "widgetOption"
        }, {
            "name": "chart.type",
            "values": [
                "donut"
            ],
            "metaInformation": "widgetOption"
        }, {
            "name": "chart.options.highlightValue",
            "values": [
                "0-10"
            ],
            "metaInformation": "widgetOption"
        }, {
            "name": "chart.options.color.scale",
            "values": [
                "{{colorScale}}"
            ],
            "metaInformation": "widgetOption"
        }, {
            "name": "chart.options.legend.clickable",
            "values": [
                "true"
            ],
            "metaInformation": "widgetOption"
        }, {
            "name": "chart.options.legend.order",
            "values": [
                "{{legendOrder}}"
            ],
            "metaInformation": "widgetOption"
        }, {
            "name": "chart.options.toolbar.enabled",
            "values": [
                "false"
            ],
            "metaInformation": "widgetOption"
        }, {
            "name": "chart.options.donut.center.label",
            "values": [
                "Critical in next 30 days"
            ],
            "metaInformation": "widgetOption"
        }, {
            "name": "chart.options.numberFontSize",
            "values": [
                "42px"
            ],
            "metaInformation": "widgetOption"
        }, {
            "name": "chart.options.titleFontSize",
            "values": [
                "15px"
            ],
            "metaInformation": "widgetOption"
        }, {
            "name": "chart.options.titleYPosition",
            "values": [
                "25px"
            ],
            "metaInformation": "widgetOption"
        }, {
            "name": "chart.options.resizable",
            "values": [
                "true"
            ],
            "metaInformation": "widgetOption"
        }, {
            "name": "chart.options.height",
            "values": [
                "250px"
            ],
            "metaInformation": "widgetOption"
        }, {
            "name": "chart.options.donut.alignment",
            "values": [
                "left"
            ],
            "metaInformation": "widgetOption"
        }, {
            "name": "chart.options.pie.labels",
            "values": [
                "true"
            ],
            "metaInformation": "widgetOption"
        }, {
            "name": "inventory.appliedFilters",
            "values": [
                "refreshData"
            ],
            "metaInformation": "stateSubscription"
        }, {
            "name": "queries[0].variables.locationFilter",
            "values": [
                "{\"EQUALS_ANY\":[{\"SELECT\":\"location.id\",\"type\":\"STRING\"},{\"VALUES\":{{inventory.appliedFilters.Location.ids}},\"type\":\"STRING\"}]}"
            ],
            "metaInformation": "infohub.variable.dynamicExpr"
        }, {
            "name": "transformation",
            "values": [
                "{\"totalCount\":[\"{{this.data.oneToTen.totalCount+this.data.tenToTwenty.totalCount+this.data.twentyToThirty.totalCount}}\"],\"errors\":\"{{#? this.errors}}\",\"pageInfo\":\"{}\",\"results\":[{\"value\":\"{{this.data.oneToTen.totalCount}}\",\"group\":\"0-10\"},{\"value\":\"{{this.data.tenToTwenty.totalCount}}\",\"group\":\"10-20\"},{\"value\":\"{{this.data.twentyToThirty.totalCount}}\",\"group\":\"20-30\"}],\"legendOrder\":[\"0-10\",\"10-20\",\"20-30\"],\"colorScale\":{\"0-10\":\"#9f1853\",\"10-20\":\"#b28600\",\"20-30\":\"#005d5d\"}}"
            ],
            "metaInformation": "widgetOption"
        }, {
            "name": "queries[0].fields",
            "values": [
                "query daysOfSupplyBreakdown($tenantId: String, $locationFilter: BooleanExp = {CONSTANT_VALUE: true}) { oneToTen: businessObjects( simpleFilter: { tenantId: $tenantId, type: Inventory } hint: { viewId: \"inventoryflow\" } advancedFilter: { AND: [ { GREATER_THAN: [ { SELECT: \"daysOfSupply\", type: FLOAT } { VALUE: \"0.0\", type: FLOAT } ] } { LESS_THAN: [ { SELECT: \"daysOfSupply\", type: FLOAT } { VALUE: \"10.0\", type: FLOAT } ] } $locationFilter ] } ) { totalCount }  tenToTwenty: businessObjects( simpleFilter: { tenantId: $tenantId, type: Inventory } hint: { viewId: \"inventoryflow\" } advancedFilter: { AND: [ { GREATER_THAN: [ { SELECT: \"daysOfSupply\", type: FLOAT } { VALUE: \"9.9\", type: FLOAT } ] } { LESS_THAN: [ { SELECT: \"daysOfSupply\", type: FLOAT } { VALUE: \"20.0\", type: FLOAT } ] } $locationFilter ] } ) { totalCount }  twentyToThirty: businessObjects( simpleFilter: { tenantId: $tenantId, type: Inventory } hint: { viewId: \"inventoryflow\" } advancedFilter: { AND: [ { GREATER_THAN: [ { SELECT: \"daysOfSupply\", type: FLOAT } { VALUE: \"19.9\", type: FLOAT } ] } { LESS_THAN: [ { SELECT: \"daysOfSupply\", type: FLOAT } { VALUE: \"30.0\", type: FLOAT } ] } $locationFilter ] } ) { totalCount } } "
            ],
            "metaInformation": "infohub.fields"
        }
    ],
    "userConfigurations": [
        {
            "name": "chartType",
            "values": [
                "carbon_chart"
            ]
        }
    ],
    "adminConfigurations": [],
    "subscriptionData": []
}' 
```  

</details>  

### Step 3: Test the changes 

Simply refresh the browser window to ensure the application gets fully reloaded.  You should see your card changed based on a location filter now.  

1 Filter:  

![Add filter](https://github.com/IBM/intelligence-suite-user-interface/blob/main/images/tutorial_addFilter2.png)


vs 2 Filers selected: 

![Add filter](https://github.com/IBM/intelligence-suite-user-interface/blob/main/images/tutorial_addFilter3.png)

# Related Topics

* [Recommended: Loading data by using CSV files](https://github.com/IBM/intelligence-suite/wiki/Loading-data-by-using-CSV-files) It is recommended that you use a flat file simple canonical CSV format for your data loads, so that your data is easy to build, consume, and initially load. CSV files are the recommended method because they can be used to efficiently set up demo data, daily data integration, and automated data loads for production data.

* [Exploring the data model](https://github.com/IBM/intelligence-suite/wiki/Exploring-the-data-model) The data model demonstrates the relationships between the data objects used by the Intelligence Suite. The data that you load is used to populate the Control Tower dashboards and details pages.

* [Data Import 101 Tutorial](https://github.com/IBM/intelligence-suite/wiki/Tutorial-Data-Import-101)

    Learn to import bulk data by creating import rules and by uploading object files to IBM Cloud Object Storage.

* [Data Import 102 Tutorial](https://github.com/IBM/intelligence-suite-data-platform/wiki/Tutorial-Data-Import-102)

    Learn to import bulk CSV data by creating import rules with transform and by uploading CSV object files to IBM Cloud Object Storage.
