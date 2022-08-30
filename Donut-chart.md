# Overview

This page will walk through a customization example using SCIS production to create a **donut chart card**. The donut chart card is not yet available on the Card builder page so it must be created via WMS API calls.   

# Links
* [Supply Chain Intelligence Suite APIs](https://developer.ibm.com/apis/catalog/scintellsuite--supply-chain-intelligence-suite/)  
* [Widget Management Service APIs](Widget-Management-API)  
* [Widget Definition Properties Dictionary](Widget-Definition-Properties)  
* [Carbon chart types](https://www.carbondesignsystem.com/data-visualization/chart-types/)  
* [carbon donut chart](https://charts.carbondesignsystem.com/angular/?path=/story/simple-charts-donut--donut)
* [Select Transform Playground](https://selecttransform.github.io/playground/)  
* [jsontostring.com](https://jsontostring.com/)


# Goal 
We will start with a tab similar to what we created in [Example 1](https://github.ibm.com/SC-Shared-Services/planning-UIHub/wiki/SCIS-Customization-Example-1).  We will add a new donut chart card to show groupings of days of supply inventory.  Our query is not advanced, as the purpose is to show card creation.  

![Donut chart outcome](https://github.com/IBM/intelligence-suite-user-interface/blob/main/images/tutorial_donutChart1.png)

# Prerequisite  
1. Install a REST client such as [Postman](https://www.postman.com/downloads/)  
2. Install a GraphQL client such as [Insomnia](https://insomnia.rest/download)  
3. Gather your instance tenantId and orgId.  Your administrator should have this information.

# Steps  
1. First we need to create a query to pull back data for our chart
2. Create a transformation of data   
3. Create a new Widget Definition  
4. Assign the new Widget Definition to the new layout and create a subscription  
5. Delete existing user layouts  
6. Tweaking the definition

## Note:  
In the following examples, you need to make suitable replacements for the following: `<INSERT_YOUR_ORG_ID_HERE>`, `<INSERT_YOUR_TENANT_ID_HERE>`, `<redacted>`

## Step 1: Create a query  

1. First authenticate into SCIS using your tenantId and orgId to obtain a JWT.  CURL examples are given.  You will need to provide your tenantId (begins with `saascore-`) and orgId.  Basic auth requires a IBM identity (username and password).  i.e. 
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
For the purposes of this example, we will create a simple query.  We will break up daysOfSupply into 1-10 days, 10-20 days and 10-30 days.  The query looks like: 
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

	tenToTwenty: businessObjects(
		simpleFilter: { tenantId: $tenantId, type: Inventory }
		hint: { viewId: "inventoryflow" }
		advancedFilter: {
			AND: [
				{
					GREATER_THAN: [
						{ SELECT: "daysOfSupply", type: FLOAT }
						{ VALUE: "9.9", type: FLOAT }
					]
				}
				{
					LESS_THAN: [
						{ SELECT: "daysOfSupply", type: FLOAT }
						{ VALUE: "20.0", type: FLOAT }
					]
				}
			]
		}
	) {
		totalCount
	}

	twentyToThirty: businessObjects(
		simpleFilter: { tenantId: $tenantId, type: Inventory }
		hint: { viewId: "inventoryflow" }
		advancedFilter: {
			AND: [
				{
					GREATER_THAN: [
						{ SELECT: "daysOfSupply", type: FLOAT }
						{ VALUE: "19.9", type: FLOAT }
					]
				}
				{
					LESS_THAN: [
						{ SELECT: "daysOfSupply", type: FLOAT }
						{ VALUE: "30.0", type: FLOAT }
					]
				}
			]
		}
	) {
		totalCount
	}
}

```  

With variables:  
```json
{
	"tenantId": "{{ _.Hub_tenant_id }}"
}  
```  

This will yield a result looking like: 
```json
{
  "data": {
    "oneToTen": {
      "totalCount": 19
    },
    "tenToTwenty": {
      "totalCount": 28
    },
    "twentyToThirty": {
      "totalCount": 24
    }
  }
}
```  

## Step 2: Transform Data  
In this step we are going to create a data transform template to convert the data query result into a format your visualization (donut) expects.  The data template we will create takes and requires the following form:  

```json
{
    "totalCount": [],
    "errors": "{{#? this.errors}}",
    "pageInfo": "{}",
    "results":  []
}
```
**IMPORTANT**: **make sure to apply proper spacing in transformation. For example, missing a space between `"{{#?this.errors}}"` will cause the transformation to unable to parse `errors`, causing cards to fail to render and hard to debug. Make sure it's `{{#? this.errors}}`.**

The SelectTransform playground will help you create transformations:  https://selecttransform.github.io/playground/.  You can manually enter the data result in the top left.  The bottom left is the transformation we will create below. 

![Transformation](https://github.com/IBM/intelligence-suite-user-interface/blob/main/images/tutorial_donutChart2.png)

Earlier we constructed the query to have 3 data points.  The transformation of results creates an array of 3 with a single data point and label.  The result of the transformation has a `totalCount` value which is important because this value is used in the donut chart to calculate the percentage value in the middle.  The WidgetDefinition specifies a `chart.options.highlightValue` parameter to specify the group.  In our example `chart.options.highlightValue` is set to the group `1-10` which has a value of 19.  `totalCount` has a value of 61.  31% = 19 / 61.  

The transformation can also introduce new attributes such as `legendOrder` and `colorScale`.  Both those attributes will be used in the Widget Definition.  It is not necessary to select specific colors, but you might want to. The recommended color palette can be found [here](https://www.carbondesignsystem.com/data-visualization/color-palettes/).  


```json
{
    "totalCount": ["{{ this.data.oneToTen.totalCount + this.data.tenToTwenty.totalCount + this.data.twentyToThirty.totalCount }}"],
    "errors": "{{#? this.errors}}",
    "pageInfo": "{}",
    "results": 
	[{
		"value": "{{this.data.oneToTen.totalCount}}",
		"group": "1-10"
	}, {
		"value": "{{this.data.tenToTwenty.totalCount}}",
		"group": "10-20"
	},{
		"value": "{{this.data.twentyToThirty.totalCount}}",
		"group": "20-30"
	}],
    "legendOrder": ["1-10", "10-20", "20-30"],
    "colorScale": {
        "1-10": "#009d9a",
        "10-20": "#6929c4",
	"20-30": "#fa4d56"
    }
}
```  

As reference to the chart type we will visualize, you can peek at the [carbon donut chart](https://charts.carbondesignsystem.com/angular/?path=/story/simple-charts-donut--donut) to see data requirements.  

## Step 3: Create a new Widget Definition  

1. First we start with a basic widget definition.  Give it unique ID's and some descriptions.  

```json
{
	"offeringId": "SCO",
	"id": "INVENTORY_CHART_GROUPED_DOS",
	"state": "ACTIVE",
	"identifier": "INVENTORY_CHART_GROUPED_DOS",
	"type": "Dashboard_Widget",
	"tenantId":"{{Hub_tenant_id}}",
	"path": "/api",
	"vendor": "CUSTOM",
	"defaultLanguage": "en",
	"version": 1,
	"descriptions": {
		"en": {
			"name": "Inventory Days of Supply Groups",
			"description": "Inventory Days of Supply Groups"
		}
	},
	"devConfigurations": [{
			"name": "header.type",
			"values": ["text_header"],
			"metaInformation": "widgetOption"
		}, {
			"name": "header.title",
			"values": ["Inventory Days of Supply Groups"],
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
			"name": "draggable",
			"values": ["true"],
			"metaInformation": "widgetOption"
		}, {
			"name": "data.service",
			"values": ["infohub"]
		}, {
			"name": "inventory.appliedFilters",
			"values": ["refreshData"],
			"metaInformation": "stateSubscription"
		}, {
			"name": "queries[0].variables.tenantId",
			"values": ["{{ tenantId }}"],
			"metaInformation": "infohub.variable.dynamic"
		}, {
			"name": "widgetInitialized",
			"values": ["refreshData"],
			"metaInformation": "eventSubscription"
		}, {
			"name": "state.empty.title",
			"values": ["No Data"],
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
		}, {
			"name": "showFooter",
			"values": ["false"],
			"metaInformation": "widgetOption"
		}
        ],
        "userConfigurations": [{
                "name": "chartType",
                "values": ["carbon_chart"]
            }
        ],
        "adminConfigurations": [],
        "subscriptionData": []
    }
```  

2. We also need to add the chart type properties.  These help configure what you see in the visualization.  Some of these properties vary with different types of charts.  

```json
		{
			"name": "chart.type",
			"values": ["donut"],
			"metaInformation": "widgetOption"
		}, {
			"name": "chart.options.highlightValue",
			"values": ["1-10"],
			"metaInformation": "widgetOption"
		}, {
			"name": "chart.options.color.scale",
			"values": ["{{colorScale}}"],
			"metaInformation": "widgetOption"
		}, {
			"name": "chart.options.legend.clickable",
			"values": ["false"],
			"metaInformation": "widgetOption"
		}, {
			"name": "chart.options.legend.order",
			"values": ["{{legendOrder}}"],
			"metaInformation": "widgetOption"
		}, {
			"name": "chart.options.toolbar.enabled",
			"values": ["false"],
			"metaInformation": "widgetOption"
		}, {
			"name": "chart.options.donut.center.label",
			"values": ["Critical in next 30 days"],
			"metaInformation": "widgetOption"
		}, {
			"name": "chart.options.numberFontSize",
			"values": ["42px"],
			"metaInformation": "widgetOption"
		}, {
			"name": "chart.options.titleFontSize",
			"values": ["15px"],
			"metaInformation": "widgetOption"
		}, {
			"name": "chart.options.titleYPosition",
			"values": ["25px"],
			"metaInformation": "widgetOption"
		}, {
			"name": "chart.options.resizable",
			"values": ["true"],
			"metaInformation": "widgetOption"
		}, {
			"name": "chart.options.height",
			"values": ["250px"],
			"metaInformation": "widgetOption"
		}, {
			"name": "chart.options.donut.alignment",
			"values": ["center"],
			"metaInformation": "widgetOption"
		}, {
			"name": "chart.options.pie.labels",
			"values": ["true"],
			"metaInformation": "widgetOption"
		}
```  

3. We are going to add our transformation into the widget definition.  The format is:  
```json
{
	"name": "transformation",
	"values": [
		"<TEMPLATE>"
	],
	"metaInformation": "widgetOption"
}
```  

Take your transformation template and stringify it.  You can use an online converter if you like, such as [jsontostring.com](https://jsontostring.com/). The result yields:  
```json
{
	"name": "transformation",
	"values": [
		"{\"totalCount\":[\"{{this.data.oneToTen.totalCount+this.data.tenToTwenty.totalCount+this.data.twentyToThirty.totalCount}}\"],\"errors\":\"{{#? this.errors}}\",\"pageInfo\":\"{}\",\"results\":[{\"value\":\"{{this.data.oneToTen.totalCount}}\",\"group\":\"1-10\"},{\"value\":\"{{this.data.tenToTwenty.totalCount}}\",\"group\":\"10-20\"},{\"value\":\"{{this.data.twentyToThirty.totalCount}}\",\"group\":\"20-30\"}],\"legendOrder\":[\"1-10\",\"10-20\",\"20-30\"],\"colorScale\":{\"1-10\":\"#009d9a\",\"10-20\":\"#6929c4\",\"20-30\":\"#fa4d56\"}}"
	],
	"metaInformation": "widgetOption"
}
```  

4. Next we take our Graph QL query and stringify it as well. The GraphIQL editor may mostly convert the query into a string.  You may have to do this manually.  Ensure your double quotes are escaped with `\"`.   This widget only has 1 query, so the name will be `queries[0].fields`.  The Widget Definition property looks like:  
```json
{
	"name": "queries[0].fields",
	"values": ["query daysOfSupplyBreakdown($tenantId: String) {    oneToTen: businessObjects(   simpleFilter: {tenantId: $tenantId, type: Inventory}  hint: { viewId: \"inventoryflow\" }  advancedFilter: {  AND: [  {  GREATER_THAN: [  { SELECT: \"daysOfSupply\", type: FLOAT },  { VALUE: \"0.0\", type: FLOAT }  ]  },{  LESS_THAN: [  { SELECT: \"daysOfSupply\", type: FLOAT },  { VALUE: \"10.0\", type: FLOAT }  ]  }  ]  }) { totalCount }      tenToTwenty: businessObjects(   simpleFilter: {tenantId: $tenantId, type: Inventory} hint: { viewId: \"inventoryflow\" }  advancedFilter: {  AND: [  {  GREATER_THAN: [  { SELECT: \"daysOfSupply\", type: FLOAT },  { VALUE: \"10.0\", type: FLOAT }  ]  },{  LESS_THAN: [  { SELECT: \"daysOfSupply\", type: FLOAT },  { VALUE: \"20.0\", type: FLOAT }  ]  }  ]  }) { totalCount }    twentyToThirty: businessObjects(   simpleFilter: {tenantId: $tenantId, type: Inventory} hint: { viewId: \"inventoryflow\" }  advancedFilter: {  AND: [  {  GREATER_THAN: [  { SELECT: \"daysOfSupply\", type: FLOAT },  { VALUE: \"20.0\", type: FLOAT }  ]  },{  LESS_THAN: [  { SELECT: \"daysOfSupply\", type: FLOAT },  { VALUE: \"30.0\", type: FLOAT }  ]  }  ]  }){ totalCount }  }"],
	"metaInformation": "infohub.fields"
}
```  




 

5. Finally, load the widget definition:  
<details>
  <summary>POST widget definition</summary>  

```  
curl --location --request POST 'https://api.ibm.com/supplychainui/run/na/api/v1/wms/widget_definitions' \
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
        } , {
            "name": "header.title",
            "values": [
                "Inventory Days of Supply Groups"
            ],
            "metaInformation": "widgetOption"
        } , {
            "name": "header.tooltip",
            "values": [
                "Days of supply of inventory grouped by ranges."
            ],
            "metaInformation": "widgetOption"
        } , {
            "name": "icons[0].type",
            "values": [
                "kebab_menu"
            ],
            "metaInformation": "widgetOption"
        } , {
            "name": "icons[0].options[0]",
            "values": [
                "move"
            ],
            "metaInformation": "widgetOption"
        } , {
            "name": "draggable",
            "values": [
                "true"
            ],
            "metaInformation": "widgetOption"
        } , {
            "name": "data.service",
            "values": [
                "infohub"
            ]
        } , {
            "name": "queries[0].variables.tenantId",
            "values": [
                "{{ tenantId }}"
            ],
            "metaInformation": "infohub.variable.dynamic"
        } , {
            "name": "widgetInitialized",
            "values": [
                "refreshData"
            ],
            "metaInformation": "eventSubscription"
        } , {
            "name": "state.empty.title",
            "values": [
                "No Data"
            ],
            "metaInformation": "widgetOption"
        } , {
            "name": "state.empty.body",
            "values": [
                "There is no business data to display"
            ],
            "metaInformation": "widgetOption"
        } , {
            "name": "state.empty.link.label",
            "values": [
                "Learn more"
            ],
            "metaInformation": "widgetOption"
        } , {
            "name": "state.empty.link.href.type",
            "values": [
                "NEW_WINDOW"
            ],
            "metaInformation": "widgetOption"
        } , {
            "name": "state.empty.link.href.path",
            "values": [
                "https://www.ibm.com/docs/en/sscis?topic=troubleshooting-no-data-display"
            ],
            "metaInformation": "widgetOption"
        } , {
            "name": "showFooter",
            "values": [
                "false"
            ],
            "metaInformation": "widgetOption"
        } , {
            "name": "chart.type",
            "values": [
                "donut"
            ],
            "metaInformation": "widgetOption"
        } , {
            "name": "chart.options.highlightValue",
            "values": [
                "1-10"
            ],
            "metaInformation": "widgetOption"
        } , {
            "name": "chart.options.color.scale",
            "values": [
                "{{colorScale}}"
            ],
            "metaInformation": "widgetOption"
        } , {
            "name": "chart.options.legend.clickable",
            "values": [
                "false"
            ],
            "metaInformation": "widgetOption"
        } , {
            "name": "chart.options.legend.order",
            "values": [
                "{{legendOrder}}"
            ],
            "metaInformation": "widgetOption"
        } , {
            "name": "chart.options.toolbar.enabled",
            "values": [
                "false"
            ],
            "metaInformation": "widgetOption"
        } , {
            "name": "chart.options.donut.center.label",
            "values": [
                "Critical in next 30 days"
            ],
            "metaInformation": "widgetOption"
        } , {
            "name": "chart.options.numberFontSize",
            "values": [
                "42px"
            ],
            "metaInformation": "widgetOption"
        } , {
            "name": "chart.options.titleFontSize",
            "values": [
                "15px"
            ],
            "metaInformation": "widgetOption"
        } , {
            "name": "chart.options.titleYPosition",
            "values": [
                "25px"
            ],
            "metaInformation": "widgetOption"
        } , {
            "name": "chart.options.resizable",
            "values": [
                "true"
            ],
            "metaInformation": "widgetOption"
        } , {
            "name": "chart.options.height",
            "values": [
                "250px"
            ],
            "metaInformation": "widgetOption"
        } , {
            "name": "chart.options.donut.alignment",
            "values": [
                "center"
            ],
            "metaInformation": "widgetOption"
        } , {
            "name": "chart.options.pie.labels",
            "values": [
                "true"
            ],
            "metaInformation": "widgetOption"
        } , {
            "name": "transformation",
            "values": [
                "{\"totalCount\":[\"{{this.data.oneToTen.totalCount+this.data.tenToTwenty.totalCount+this.data.twentyToThirty.totalCount}}\"],\"errors\":\"{{#? this.errors}}\",\"pageInfo\":\"{}\",\"results\":[{\"value\":\"{{this.data.oneToTen.totalCount}}\",\"group\":\"1-10\"},{\"value\":\"{{this.data.tenToTwenty.totalCount}}\",\"group\":\"10-20\"},{\"value\":\"{{this.data.twentyToThirty.totalCount}}\",\"group\":\"20-30\"}],\"legendOrder\":[\"1-10\",\"10-20\",\"20-30\"],\"colorScale\":{\"1-10\":\"#009d9a\",\"10-20\":\"#6929c4\",\"20-30\":\"#fa4d56\"}}"
            ],
            "metaInformation": "widgetOption"
        } , {
            "name": "queries[0].fields",
            "values": [
                "query daysOfSupplyBreakdown($tenantId: String) {    oneToTen: businessObjects(   simpleFilter: {tenantId: $tenantId, type: Inventory}  hint: { viewId: \"inventoryflow\" }  advancedFilter: {  AND: [  {  GREATER_THAN: [  { SELECT: \"daysOfSupply\", type: FLOAT },  { VALUE: \"0.0\", type: FLOAT }  ]  },{  LESS_THAN: [  { SELECT: \"daysOfSupply\", type: FLOAT },  { VALUE: \"10.0\", type: FLOAT }  ]  }  ]  }) { totalCount }      tenToTwenty: businessObjects(   simpleFilter: {tenantId: $tenantId, type: Inventory} hint: { viewId: \"inventoryflow\" }  advancedFilter: {  AND: [  {  GREATER_THAN: [  { SELECT: \"daysOfSupply\", type: FLOAT },  { VALUE: \"10.0\", type: FLOAT }  ]  },{  LESS_THAN: [  { SELECT: \"daysOfSupply\", type: FLOAT },  { VALUE: \"20.0\", type: FLOAT }  ]  }  ]  }) { totalCount }    twentyToThirty: businessObjects(   simpleFilter: {tenantId: $tenantId, type: Inventory} hint: { viewId: \"inventoryflow\" }  advancedFilter: {  AND: [  {  GREATER_THAN: [  { SELECT: \"daysOfSupply\", type: FLOAT },  { VALUE: \"20.0\", type: FLOAT }  ]  },{  LESS_THAN: [  { SELECT: \"daysOfSupply\", type: FLOAT },  { VALUE: \"30.0\", type: FLOAT }  ]  }  ]  }){ totalCount }  }"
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


## Step 4: Assign the new Widget Definition to a layout and create a subscription 
For this step we will use the tutorial in [Example 1](https://github.ibm.com/SC-Shared-Services/planning-UIHub/wiki/SCIS-Customization-Example-1) as our test layout.    

1. Now that we have a widget, we need to subscribe the widget to the tenant account. This will allow the account to use the widget. i.e.

```  
curl --location --request POST 'https://api.ibm.com/supplychainui/run/na/api/v1/wms/subscriptions/subscribe' \
--header 'Content-Type: application/json' \
--header 'x-ibm-client-id: supplychainui-<INSERT_YOUR_TENANT_ID_HERE>' \
--header 'Authorization: Bearer <redacted>' \ 
--data-raw '{
  "widgetDefinitionId": "INVENTORY_CHART_GROUPED_DOS",
  "state": "ACTIVE",
  "subscriptionConfig": [],
  "tenantId":"<INSERT_YOUR_TENANT_ID_HERE>"
}'  
```  

2. We need to update a layout template to include the new widget.  Pull any existing dashboard template you want to add the widget to.  In our case we will add the widget to a dashboard called `custom_data_inventory`.  

```  
curl --location --request GET 'https://api.ibm.com/supplychainui/run/na/api/v1/wms/layout_templates/custom_data_inventory' \
--header 'Content-Type: application/json' \
--header 'x-ibm-client-id: supplychainui-<INSERT_YOUR_TENANT_ID_HERE>' \
--header 'Authorization: Bearer <redacted>'  
```  

We simply need to add the card to the template using JSON such as:  

```json
        {
            "offeringId": "SCO",
            "sequence": 4.0,
            "tenantId": "{{tenantId}}",
            "id": "INVENTORY_CHART_GROUPED_DOS",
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
        }  
```   

We can delete or update the existing layout template.  We will delete it for simplicity.  
```  
curl --location --request DELETE 'https://api.ibm.com/supplychainui/run/na/api/v1/wms/layout_templates/custom_data_inventory' \
--header 'Content-Type: application/json' \
--header 'x-ibm-client-id: supplychainui-<INSERT_YOUR_TENANT_ID_HERE>' \
--header 'Authorization: Bearer <redacted>'
```

<details>
  <summary>POST layout templates</summary>  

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
    "tenantId": "<INSERT_YOUR_TENANT_ID_HERE>",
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
            "tenantId": "all-tenants",
            "sequence": 0.0,
            "widgetDefinitionId": "SCO_ICT_DASHBOARD_FILTER",
            "name": "SCO ICT Dashboard Filter",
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
            "tenantId": "all-tenants",
            "sequence": 1.0,
            "widgetDefinitionId": "DASHBOARD_ACTIVE_FILTERS",
            "name": "Dashboard active filters",
            "creator": "samsmith@ibm.com",
            "createdDate": "2020-08-26T19:58:22.154Z",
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

You can either PUT the changes to the layout template or DELETE/POST your change.  It may be cleaner to DELETE/POST.  You can delete a layout template with:  
```  
curl --location --request DELETE 'https://api.ibm.com/supplychainui/run/na/api/v1/wms/layout_templates/custom_data_inventory' \
--header 'Content-Type: application/json' \
--header 'x-ibm-client-id: supplychainui-<INSERT_YOUR_TENANT_ID_HERE>' \
--header 'Authorization: Bearer <redacted>'
```  

## Step 5: Delete existing user layouts

Please note, we are working on a fix for this step, but for now it is required. We created Layout Templates which are user agnostic. The UI generates layouts from the templates. A layout is a personalized dashboard tab. It is possible that your user has some layouts already created under their name. If they have personal layouts, we should delete them all so the layouts can be created fresh again. Lets find all layouts:

```  
curl --location --request GET 'https://api.ibm.com/supplychainui/run/na/api/v1/wms/layouts?type=Dashboard' \
--header 'Content-Type: application/json' \
--header 'x-ibm-client-id: supplychainui-<INSERT_YOUR_TENANT_ID_HERE>' \
--header 'Authorization: Bearer <redacted>'
```  

For every layout `id`, you will need to delete it using the query:  
```  
curl --location --request DELETE 'https://api.ibm.com/supplychainui/run/na/api/v1/wms/layouts/<INSERT_ID_HERE>' \
--header 'Content-Type: application/json' \
--header 'x-ibm-client-id: supplychainui-<INSERT_YOUR_TENANT_ID_HERE>' \
--header 'Authorization: Bearer <redacted'
```  

Note: Layouts are user specific. So if your Postman user is different from your logged in user, then you may be deleting the wrong users layouts. To fix this, copy the Bearer token from your Web Browser session and use that in Postman as your Bearer token.  

Test on https://www.supply-chain.ibm.com  


## Step 6: Tweaking the definition  
This is the fun part.  We can tweak the Widget definition to try new configurations.  In this case we will **not** have to delete layouts or templates.  This only involved making PUT operations to the WidgetDefinition and fully refreshing the UI (F5).  

1. Our colors are all wrong.  1-10 should be red (#9f1853), 10-20 should be yellow (#b28600) and 20-30 should be green (#005d5d).  
2. Lets make `chart.options.legend.clickable` equal true, so we can click on the legend directly.  
3. Since we made our card 2 columns in width, the donut is floating in the center.  Lets set `chart.options.donut.alignment` to `left`. 
4. Lets add a View All link to the bottom of the widget.  We will point at a random page for this example.  Set `showFooter` to true and add the following lines:  

```json
{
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
	"values": ["INVENTORY_ESTIMATED_LATE_SHIPMENTS_VIEW_ALL_LAYOUT_TEMPLATE"],
	"metaInformation": "widgetOption"
}
``` 

PUT the update and refresh the whole screen.  
<details>
  <summary>PUT update widget definition</summary>  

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
	"tenantId":"<INSERT_YOUR_TENANT_ID_HERE>",
	"path": "/api",
	"vendor": "CUSTOM",
	"defaultLanguage": "en",
	"version": 1,
	"descriptions": {
		"en": {
			"name": "Overall Inventory Days of Supply",
			"description": "Days of supply grouped by ranges"
		}
	},
	"devConfigurations": [{
			"name": "header.type",
			"values": ["text_header"],
			"metaInformation": "widgetOption"
		}, {
			"name": "header.title",
			"values": ["Overall Inventory Days of Supply"],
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
			"name": "draggable",
			"values": ["true"],
			"metaInformation": "widgetOption"
		}, {
			"name": "data.service",
			"values": ["infohub"]
		}, {

			"name": "inventory.appliedFilters",
			"values": ["refreshData"],
			"metaInformation": "stateSubscription"
		}, {
			"name": "queries[0].variables.tenantId",
			"values": ["{{ tenantId }}"],
			"metaInformation": "infohub.variable.dynamic"
		}, {
			"name": "widgetInitialized",
			"values": ["refreshData"],
			"metaInformation": "eventSubscription"
		}, {
			"name": "state.empty.title",
			"values": ["No Data"],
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
            "values": ["INVENTORY_ESTIMATED_LATE_SHIPMENTS_VIEW_ALL_LAYOUT_TEMPLATE"],
            "metaInformation": "widgetOption"
        },
		
		{
			"name": "chart.type",
			"values": ["donut"],
			"metaInformation": "widgetOption"
		}, {
			"name": "chart.options.highlightValue",
			"values": ["1-10"],
			"metaInformation": "widgetOption"
		}, {
			"name": "chart.options.color.scale",
			"values": ["{{colorScale}}"],
			"metaInformation": "widgetOption"
		}, {
			"name": "chart.options.legend.clickable",
			"values": ["true"],
			"metaInformation": "widgetOption"
		}, {
			"name": "chart.options.legend.order",
			"values": ["{{legendOrder}}"],
			"metaInformation": "widgetOption"
		}, {
			"name": "chart.options.toolbar.enabled",
			"values": ["false"],
			"metaInformation": "widgetOption"
		}, {
			"name": "chart.options.donut.center.label",
			"values": ["Critical in next 30 days"],
			"metaInformation": "widgetOption"
		}, {
			"name": "chart.options.numberFontSize",
			"values": ["42px"],
			"metaInformation": "widgetOption"
		}, {
			"name": "chart.options.titleFontSize",
			"values": ["15px"],
			"metaInformation": "widgetOption"
		}, {
			"name": "chart.options.titleYPosition",
			"values": ["25px"],
			"metaInformation": "widgetOption"
		}, {
			"name": "chart.options.resizable",
			"values": ["true"],
			"metaInformation": "widgetOption"
		}, {
			"name": "chart.options.height",
			"values": ["250px"],
			"metaInformation": "widgetOption"
		}, {
			"name": "chart.options.donut.alignment",
			"values": ["left"],
			"metaInformation": "widgetOption"
		}, {
			"name": "chart.options.pie.labels",
			"values": ["true"],
			"metaInformation": "widgetOption"
		}, 
		
		{
			"name": "transformation",
			"values": [
				"{\"totalCount\":[\"{{this.data.oneToTen.totalCount+this.data.tenToTwenty.totalCount+this.data.twentyToThirty.totalCount}}\"],\"errors\":\"{{#? this.errors}}\",\"pageInfo\":\"{}\",\"results\":[{\"value\":\"{{this.data.oneToTen.totalCount}}\",\"group\":\"1-10\"},{\"value\":\"{{this.data.tenToTwenty.totalCount}}\",\"group\":\"10-20\"},{\"value\":\"{{this.data.twentyToThirty.totalCount}}\",\"group\":\"20-30\"}],\"legendOrder\":[\"1-10\",\"10-20\",\"20-30\"],\"colorScale\":{\"1-10\":\"#9f1853\",\"10-20\":\"#b28600\",\"20-30\":\"#005d5d\"}}"
			],
			"metaInformation": "widgetOption"
		}, {
			"name": "queries[0].fields",
			"values": ["query orderLinesWithShortages($tenantId: String) { oneToTen: businessObjects(simpleFilter: {tenantId: $tenantId, type: Inventory}  hint: { viewId: \"inventoryflow\" }  advancedFilter: {  AND: [  {  GREATER_THAN: [  { SELECT: \"daysOfSupply\", type: FLOAT },  { VALUE: \"0.0\", type: FLOAT }  ]  },{  LESS_THAN: [  { SELECT: \"daysOfSupply\", type: FLOAT },  { VALUE: \"10.0\", type: FLOAT }  ]  }  ]  }) { totalCount }      tenToTwenty: businessObjects(   simpleFilter: {tenantId: $tenantId, type: Inventory} hint: { viewId: \"inventoryflow\" }  advancedFilter: {  AND: [  {  GREATER_THAN: [  { SELECT: \"daysOfSupply\", type: FLOAT },  { VALUE: \"10.0\", type: FLOAT }  ]  },{  LESS_THAN: [  { SELECT: \"daysOfSupply\", type: FLOAT },  { VALUE: \"20.0\", type: FLOAT }  ]  }  ]  }) { totalCount }    twentyToThirty: businessObjects(   simpleFilter: {tenantId: $tenantId, type: Inventory} hint: { viewId: \"inventoryflow\" }  advancedFilter: {  AND: [  {  GREATER_THAN: [  { SELECT: \"daysOfSupply\", type: FLOAT },  { VALUE: \"20.0\", type: FLOAT }  ]  },{  LESS_THAN: [  { SELECT: \"daysOfSupply\", type: FLOAT },  { VALUE: \"30.0\", type: FLOAT }  ]  }  ]  }){ totalCount }  }"],
			"metaInformation": "infohub.fields"
		}
	],
	"userConfigurations": [{
			"name": "chartType",
			"values": ["carbon_chart"]
		}
	],
	"adminConfigurations": [],
	"subscriptionData": []
}'
```  

</details>  

It should look like:  
![Donut chart](https://github.com/IBM/intelligence-suite-user-interface/blob/main/images/tutorial_donutChart3.png)

# Related Topics

* [Recommended: Loading data by using CSV files](https://github.com/IBM/intelligence-suite/wiki/Loading-data-by-using-CSV-files) It is recommended that you use a flat file simple canonical CSV format for your data loads, so that your data is easy to build, consume, and initially load. CSV files are the recommended method because they can be used to efficiently set up demo data, daily data integration, and automated data loads for production data.

* [Exploring the data model](https://github.com/IBM/intelligence-suite/wiki/Exploring-the-data-model) The data model demonstrates the relationships between the data objects used by the Intelligence Suite. The data that you load is used to populate the Control Tower dashboards and details pages.

* [Data Import 101 Tutorial](https://github.com/IBM/intelligence-suite/wiki/Tutorial-Data-Import-101)

    Learn to import bulk data by creating import rules and by uploading object files to IBM Cloud Object Storage.

* [Data Import 102 Tutorial](https://github.com/IBM/intelligence-suite-data-platform/wiki/Tutorial-Data-Import-102)

    Learn to import bulk CSV data by creating import rules with transform and by uploading CSV object files to IBM Cloud Object Storage.

# Related Topics

* [Recommended: Loading data by using CSV files](https://github.com/IBM/intelligence-suite/wiki/Loading-data-by-using-CSV-files) It is recommended that you use a flat file simple canonical CSV format for your data loads, so that your data is easy to build, consume, and initially load. CSV files are the recommended method because they can be used to efficiently set up demo data, daily data integration, and automated data loads for production data.

* [Exploring the data model](https://github.com/IBM/intelligence-suite/wiki/Exploring-the-data-model) The data model demonstrates the relationships between the data objects used by the Intelligence Suite. The data that you load is used to populate the Control Tower dashboards and details pages.

* [Data Import 101 Tutorial](https://github.com/IBM/intelligence-suite/wiki/Tutorial-Data-Import-101)

    Learn to import bulk data by creating import rules and by uploading object files to IBM Cloud Object Storage.

* [Data Import 102 Tutorial](https://github.com/IBM/intelligence-suite-data-platform/wiki/Tutorial-Data-Import-102)

    Learn to import bulk CSV data by creating import rules with transform and by uploading CSV object files to IBM Cloud Object Storage.