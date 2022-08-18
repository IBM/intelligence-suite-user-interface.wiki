Picking up from [Example 2](https://github.ibm.com/SC-Shared-Services/planning-UIHub/wiki/SCIS-Customization-Example-2), we are going to create a **simple bar chart** widget.

# Links
* [Supply Chain Intelligence Suite APIs](https://developer.ibm.com/apis/catalog/scintellsuite--supply-chain-intelligence-suite/)  
* [Widget Management Service APIs](Widget-Management-API)  
* [Widget Definition Properties Dictionary](Widget-Definition-Properties)  
* [Carbon chart types](https://www.carbondesignsystem.com/data-visualization/chart-types/)  
* [Carbon simple bar](https://charts.carbondesignsystem.com/angular/?path=/story/simple-charts-bar-simple--vertical-simple-bar-discrete)

# Goal 
We will add a simple bar chart to our screen.  The fundamental different with the bar chart from the donut chart, is that we will create the bar chart using an aggregation query when fetching data.

![Bar chart 1](https://github.com/IBM/intelligence-suite-user-interface/blob/main/images/tutorial_barChart1.png)

# Prerequisite  
1. Install a REST client such as [Postman](https://www.postman.com/downloads/)  
2. Install a GraphQL client such as [Insomnia](https://insomnia.rest/download)  
3. Gather your instance clientId and orgId.  Your administrator should have this information.

# Steps  
1. First we need to create a query to pull back data for our chart
2. Transform data from a query result to a Carbon chart   
3. Create a new Widget Definition  
4. Assign the new Widget Definition to the new layout and create a subscription  
5. Delete existing user layouts  

## Note:  
In the following examples, you need to make suitable replacements for the following: `<INSERT_YOUR_ORG_ID_HERE>`, `<INSERT_YOUR_TENANT_ID_HERE>`, `<redacted>`

## Step 1: Create a query  

1. First authenticate into SCIS using your clientId and orgId to obtain a JWT.  CURL examples are given.  You will need to provide your clientId (begins with `saascore-`) and orgId.  Basic auth requires a IBM identity (username and password).  i.e. 
```  
curl --location --request GET 'https://api.ibm.com/saascore/run/authentication-retrieve?orgId=<INSERT_YOUR_ORG_ID_HERE>' \
--header 'X-IBM-Client-Id: saascore-<INSERT_YOUR_TENANT_ID_HERE>' \
--header 'Accept: application/json' \
--header 'Authorization: Basic <redacted>'
```  

The result is a JWT.  Save the JWT for subsequent API calls.  In Postman I use this test script to save the JWT into a collection. It saves me from manually copying the JWT.  
```  
var response = responseBody;
pm.collectionVariables.set("wmsJWT", response);
```

For the purposes of this example, we will create a aggregate query to find the average days of supply by planner.  Sample query:  
```  
query AverageDaysOfSupply($tenantId: String) {
	businessObjects(
		advancedFilter: {
			LESS_THAN: [
				{ SELECT: "daysOfSupply", type: INT }
				{ type: INT, VALUE: "66366" }
			]
		}
		aggregationParams: {
			paginationParams: { sort: { fieldPath: "avgSupply", order: ASC } }
			dimension: { fieldPath: "plannerCode", type: STRING }
			reduce: {
				expression: { fieldPath: "daysOfSupply", operator: AVG, type: FLOAT }
				output: { resultAlias: "avgSupply", type: FLOAT }
			}
		}

		cursorParams: { first: 0 }
		hint: { viewId: "inventoryflow" }
		simpleFilter: { tenantId: $tenantId, type: Inventory }
	) {
		totalCount
		aggregationResultsTotalCount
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

With variables:
```  
{
	"tenantId": "{{ _.Hub_tenant_id }}"
}
```  

This will yield a result looking like:   
```   
{
  "data": {
    "businessObjects": {
      "totalCount": 154,
      "aggregationResultsTotalCount": 10,
      "aggregationResults": [
        {
          "dimensionValues": [
            {
              "name": "plannerCode",
              "value": "Enclosures"
            }
          ],
          "values": [
            {
              "name": "avgSupply.avg",
              "numValue": 15.0
            }
          ]
        },
        {
          "dimensionValues": [
            {
              "name": "plannerCode",
              "value": "Controllers"
            }
          ],
          "values": [
            {
              "name": "avgSupply.avg",
              "numValue": 17.25
            }
          ]
        },
   ...

```   

### Step 2: Transform data from a query result to a Carbon chart
In this step we are going to create a data transform template to convert the data query result into a format your visualization (simple bar) expects. 

The SelectTransform playground will help you create transformations: https://selecttransform.github.io/playground/.    You can find the Carbon design bar chart [here](https://charts.carbondesignsystem.com/angular/?path=/story/simple-charts-bar-simple--vertical-simple-bar-discrete).  It will help you understand the input.  A simple transformation will convert the data into the Carbon format:   

```json  
{
    "totalCount": "{{ this.data.businessObjects.totalCount }}",
    "errors": "{{#? this.errors}}",
    "pageInfo": "{}",
    "results": {
        "{{#each this.data.businessObjects.aggregationResults}}": {
            "group": "{{dimensionValues[0].value}}",
            "value": "{{values[0].numValue}}"
        }
    }
}
```  

### Step 3: Create a new Widget Definition
First we start with a basic Widget Definition. Give it unique ID's and some descriptions.  In contrast to Example 2, we will include the transformation and query in the Widget Definition initially.  

**Note**: If you use jsontostring.com to serialize your transformation, it makes some mistakes.  In this case, ensure there is a space between `#each` and `this.data` after the transformation.  

```  
{
	"offeringId": "SCO",
	"id": "INVENTORY_CHART_SUPPLY_BY_PLANNER",
	"state": "ACTIVE",
	"identifier": "INVENTORY_CHART_SUPPLY_BY_PLANNER",
	"type": "Dashboard_Widget",
	"tenantId":"<INSERT_YOUR_TENANT_ID_HERE>",
	"path": "/api",
	"vendor": "CUSTOM",
	"defaultLanguage": "en",
	"version": 1,
	"descriptions": {
		"en": {
			"name": "Average Inventory Supply by Planner",
			"description": "Average Inventory Supply by Planner"
		}
	},
	"devConfigurations": [{
			"name": "header.type",
			"values": ["text_header"],
			"metaInformation": "widgetOption"
		}, {
			"name": "header.title",
			"values": ["Average Inventory Supply by Planner"],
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
		}, 
		{
			"name": "transformation",
			"values": [
				"{\"totalCount\":\"{{this.data.businessObjects.totalCount}}\",\"errors\":\"{{#? this.errors}}\",\"pageInfo\":\"{}\",\"results\":{\"{{#each this.data.businessObjects.aggregationResults}}\":{\"group\":\"{{dimensionValues[0].value}}\",\"value\":\"{{values[0].numValue}}\"}}}"
			],
			"metaInformation": "widgetOption"
		}, {
			"name": "queries[0].fields",
			"values": ["query avgInventorySupplyByPlanner($tenantId: String) {businessObjects( advancedFilter: { LESS_THAN: [ { SELECT: \"daysOfSupply\", type: INT } { type: INT, VALUE: \"66366\" } ] } aggregationParams: { paginationParams: { sort: { fieldPath: \"avgSupply\", order: ASC } } dimension: { fieldPath: \"plannerCode\", type: STRING } reduce: { expression: { fieldPath: \"daysOfSupply\", operator: AVG, type: FLOAT } output: { resultAlias: \"avgSupply\", type: FLOAT } } } cursorParams: { first: 0 } hint: { viewId: \"inventoryflow\" } simpleFilter: { tenantId: $tenantId, type: Inventory } ) { totalCount aggregationResultsTotalCount  aggregationResults { dimensionValues {  name value } values { name numValue }}}}"],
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
}
```   

We also need to add the chart type properties. These help configure what you see in the visualization. Some of these properties vary with different types of charts.
```  
	{
                "name": "chart.type",
                "values": ["simpleBar"],
                "metaInformation": "widgetOption"
        }, {
		"name": "chart.options.axes.bottom.mapsTo",
		"values": ["group"],
		"metaInformation": "widgetOption"
	}, {
		"name": "chart.options.axes.bottom.scaleType",
		"values": ["labels"],
		"metaInformation": "widgetOption"
	}, {
		"name": "chart.options.axes.bottom.title",
		"values": ["Supplier ID"],
		"metaInformation": "widgetOption"
	}, {
		"name": "chart.options.axes.left.mapsTo",
		"values": ["value"],
		"metaInformation": "widgetOption"
	}, {
		"name": "chart.options.axes.left.title",
		"values": ["SUM"],
		"metaInformation": "widgetOption"
	}, {
		"name": "chart.options.tooltip.showTotal",
		"values": ["true"],
		"metaInformation": "widgetOption"
	}
```            

<details>
  <summary>Full Request</summary>  

```  
curl --location --request POST 'https://api.ibm.com/supplychainui/run/na/api/v1/wms/widget_definitions' \
--header 'Content-Type: application/json' \
--header 'x-ibm-client-id: supplychainui-<INSERT_YOUR_TENANT_ID_HERE>' \
--header 'Authorization: Bearer <redacted>' \
--data-raw '{
    "offeringId": "SCO",
    "id": "INVENTORY_CHART_SUPPLY_BY_PLANNER",
    "state": "ACTIVE",
    "identifier": "INVENTORY_CHART_SUPPLY_BY_PLANNER",
    "type": "Dashboard_Widget",
    "tenantId": "<INSERT_YOUR_TENANT_ID_HERE>",
    "path": "/api",
    "vendor": "CUSTOM",
    "defaultLanguage": "en",
    "version": 1,
    "descriptions": {
        "en": {
            "name": "Average Inventory Supply by Planner",
            "description": "Average Inventory Supply by Planner"
        }
    },
    "devConfigurations": [{
            "name": "header.type",
            "values": ["text_header"],
            "metaInformation": "widgetOption"
        }, {
            "name": "header.title",
            "values": ["Average Inventory Supply by Planner"],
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
        }, {
                "name": "chart.type",
                "values": ["simpleBar"],
                "metaInformation": "widgetOption"
        }, {
            "name": "chart.options.axes.bottom.mapsTo",
            "values": ["group"],
            "metaInformation": "widgetOption"
        }, {
            "name": "chart.options.axes.bottom.scaleType",
            "values": ["labels"],
            "metaInformation": "widgetOption"
        }, {
            "name": "chart.options.axes.bottom.title",
            "values": ["Supplier ID"],
            "metaInformation": "widgetOption"
        }, {
            "name": "chart.options.axes.left.mapsTo",
            "values": ["value"],
            "metaInformation": "widgetOption"
        }, {
            "name": "chart.options.axes.left.title",
            "values": ["SUM"],
            "metaInformation": "widgetOption"
        }, {
            "name": "chart.options.tooltip.showTotal",
            "values": ["true"],
            "metaInformation": "widgetOption"
        },
        {
            "name": "transformation",
            "values": [
                "{\"totalCount\":\"{{this.data.businessObjects.totalCount}}\",\"errors\":\"{{#? this.errors}}\",\"pageInfo\":\"{}\",\"results\":{\"{{#each this.data.businessObjects.aggregationResults}}\":{\"group\":\"{{dimensionValues[0].value}}\",\"value\":\"{{values[0].numValue}}\"}}}"
            ],
            "metaInformation": "widgetOption"
        }, {
            "name": "queries[0].fields",
            "values": ["query avgInventorySupplyByPlanner($tenantId: String) {businessObjects( advancedFilter: { LESS_THAN: [ { SELECT: \"daysOfSupply\", type: INT } { type: INT, VALUE: \"66366\" } ] } aggregationParams: { paginationParams: { sort: { fieldPath: \"avgSupply\", order: ASC } } dimension: { fieldPath: \"plannerCode\", type: STRING } reduce: { expression: { fieldPath: \"daysOfSupply\", operator: AVG, type: FLOAT } output: { resultAlias: \"avgSupply\", type: FLOAT } } } cursorParams: { first: 0 } hint: { viewId: \"inventoryflow\" } simpleFilter: { tenantId: $tenantId, type: Inventory } ) { totalCount aggregationResultsTotalCount  aggregationResults { dimensionValues {  name value } values { name numValue }}}}"],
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

Remember if you need to change the Widget Definition, you can send the exact same body, but simply change your method to `PUT` and append your Id to the URL `https://api.ibm.com/supplychainui/run/na/api/v1/wms/widget_definitions/INVENTORY_CHART_SUPPLY_BY_PLANNER`.


Step 4: Assign the new Widget Definition to a layout and create a subscription

1. Now that we have a widget, we need to subscribe the widget to the tenant account. This will allow the account to use the widget. i.e. 

```  
curl --location --request POST 'https://api.ibm.com/supplychainui/run/na/api/v1/wms/subscriptions/subscribe' \
--header 'Content-Type: application/json' \
--header 'x-ibm-client-id: supplychainui-<INSERT_YOUR_TENANT_ID_HERE>' \
--header 'Authorization: Bearer <redacted>' \ 
--data-raw '{
  "widgetDefinitionId": "INVENTORY_CHART_SUPPLY_BY_PLANNER",
  "state": "ACTIVE",
  "subscriptionConfig": [],
  "tenantId":"<INSERT_YOUR_TENANT_ID_HERE>"
}' 
```  

2. Next we update our Layout Template with the new widget.  In the tutorial case, we will use the layout template from the previous example.  We add code such as this to the template: 

```  
{
	"offeringId": "SCO",
	"sequence": 5.0,
	"tenantId": "{{tenantId}}",
	"id": "INVENTORY_CHART_SUPPLY_BY_PLANNER",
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
}
```  

We can delete or update the existing layout template. We will delete it for simplicity.

```  
curl --location --request DELETE 'https://api.ibm.com/supplychainui/run/na/api/v1/wms/layout_templates/custom_data_inventory' \
--header 'Content-Type: application/json' \
--header 'x-ibm-client-id: supplychainui-<INSERT_YOUR_TENANT_ID_HERE>' \
--header 'Authorization: Bearer <redacted>'  
```  

You can either PUT the changes to the layout template or DELETE/POST your change. It may be cleaner to DELETE/POST. You can delete a layout template with:
```  
curl --location --request DELETE 'https://api.ibm.com/supplychainui/run/na/api/v1/wms/layout_templates/custom_data_inventory' \
--header 'Content-Type: application/json' \
--header 'x-ibm-client-id: supplychainui-<INSERT_YOUR_TENANT_ID_HERE>' \
--header 'Authorization: Bearer <redacted>'
```  

<details>
  <summary>POST layout template</summary>  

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
            "sequence": 1.0,
            "tenantId": "all-tenants",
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
            "sequence": 2.0,
            "tenantId": "all-tenants",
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
            "sequence": 3.0,
            "tenantId": "<INSERT_YOUR_TENANT_ID_HERE>",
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
    "version": 3
}'
```   
</details>  



## Step 5: Delete existing user layouts

Currently you will have to delete your users layouts before the new layouts can be generated based on the template you updated. The following query will list all your existing layouts:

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
--header 'Authorization: Bearer <redacted>'
```  

Note: Layouts are user specific. So if your Postman user is different from your logged in user, then you may be deleting the wrong users layouts. To fix this, copy the Bearer token from your Web Browser session and use that in Postman as your Bearer token.

Test on https://www.supply-chain.ibm.com


**The chart should look similar to:**  
![Bar chart 2](https://github.com/IBM/intelligence-suite-user-interface/blob/main/images/tutorial_barChart2.png)

# Related Topics

* [Recommended: Loading data by using CSV files](https://github.com/IBM/intelligence-suite/wiki/Loading-data-by-using-CSV-files) It is recommended that you use a flat file simple canonical CSV format for your data loads, so that your data is easy to build, consume, and initially load. CSV files are the recommended method because they can be used to efficiently set up demo data, daily data integration, and automated data loads for production data.

* [Exploring the data model](https://github.com/IBM/intelligence-suite/wiki/Exploring-the-data-model) The data model demonstrates the relationships between the data objects used by the Intelligence Suite. The data that you load is used to populate the Control Tower dashboards and details pages.

* [Data Import 101 Tutorial](https://github.com/IBM/intelligence-suite/wiki/Tutorial-Data-Import-101)

    Learn to import bulk data by creating import rules and by uploading object files to IBM Cloud Object Storage.

* [Data Import 102 Tutorial](https://github.com/IBM/intelligence-suite-data-platform/wiki/Tutorial-Data-Import-102)

    Learn to import bulk CSV data by creating import rules with transform and by uploading CSV object files to IBM Cloud Object Storage.
