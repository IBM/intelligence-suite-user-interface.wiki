This page will walk through a customization example using SCIS production to create a **meter widget**.   It builds based on [Example 2](https://github.ibm.com/SC-Shared-Services/planning-UIHub/wiki/SCIS-Customization-Example-2).

# Links
* [Supply Chain Intelligence Suite APIs](https://developer.ibm.com/apis/catalog/scintellsuite--supply-chain-intelligence-suite/)  
* [Widget Management Service APIs](Widget-Management-API)  
* [Widget Definition Properties Dictionary](Widget-Definition-Properties)  
* [Example 2](UI-Tutorial-2%3A-Donut-chart) - add a donut widget
* [Carbon chart types](https://www.carbondesignsystem.com/data-visualization/chart-types/)  
* [Carbon meter chart](https://www.carbondesignsystem.com/data-visualization/simple-charts/#meter)
* [Carbon chart interfaces](https://charts.carbondesignsystem.com/documentation/modules/_interfaces_charts_.html)  
* [Select Transform Playground](https://selecttransform.github.io/playground/)  
* [jsontostring.com](https://jsontostring.com/)


# Goal 
We will start with a tab similar to what we created in [Example 1](https://github.ibm.com/SC-Shared-Services/planning-UIHub/wiki/SCIS-Customization-Example-1).  We will add a new meter chart widget to show groupings of days of supply inventory.  Our data query is not advanced, as the purpose is to show Widget Definition creation.  This example uses the exact same data query as in [Example 2](https://github.ibm.com/SC-Shared-Services/planning-UIHub/wiki/SCIS-Customization-Example-2).  

![Meter Chart](https://github.com/IBM/intelligence-suite-user-interface/blob/main/images/tutorial_meterChart1.png)  

# Prerequisite  
1. Install a REST client such as [Postman](https://www.postman.com/downloads/)  
2. Install a GraphQL client such as [Insomnia](https://insomnia.rest/download)  
3. Gather your instance clientId and orgId.  Your administrator should have this information.

# Steps  
1. Create a query to fetch data and transformation
2. Create a new Widget Definition  
3. Assign the new Widget Definition to the new layout and create a subscription  
4. Delete existing user layouts  
5. Note: Carbon Chart interfaces 
6. Note: Carbon Charts supported 

## Note:  
In the following examples, you need to make suitable replacements for the following: `<INSERT_YOUR_ORG_ID_HERE>`, `<INSERT_YOUR_TENANT_ID_HERE>`, `<redacted>`

## Step 1: Create a query to fetch data and transformation
1. This step is needed for all widgets, but in this case we will use the query from [Example 2](https://github.ibm.com/SC-Shared-Services/planning-UIHub/wiki/SCIS-Customization-Example-2).  They look like:

```  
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
```  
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

The transformation is very similar.  We omitted the `legendOrder` transformation as well as the `legendOrder` Widget Definition property.  You could add it if you do not like the default order.  

```  
{
    "colorTemplate": {
        "1-10": "#6929c4",
        "10-20": "#009d9a",
        "20-30": "#e0e0e0"
    },
    "totalCount": ["{{this.data.oneToTen.totalCount + this.data.tenToTwenty.totalCount + this.data.twentyToThirty.totalCount }}"],
    "errors": "{{#? this.errors}}",
    "pageInfo": "{}",
    "results": [
		{
            "group": "1-10",
            "value": "{{this.data.oneToTen.totalCount}}"
        }, {
            "group": "10-20",
            "value": "{{this.data.tenToTwenty.totalCount}}"
        }, {
            "group": "20-30",
            "value": "{{this.data.twentyToThirty.totalCount}}"
        }
    ]
}
```  

## Step 2: Create a new Widget Definition  

1. The interesting part of this widget are the chart properties.  For a Meter chart, they look like:   

``` 
        {
            "name": "chart.type",
            "values": ["meterChart"],
            "metaInformation": "widgetOption"
        }, {
            "name": "chart.options.toolbar.enabled",
            "values": ["false"],
            "metaInformation": "widgetOption"
        }, {
            "name": "chart.options.color.pairing.option",
            "values": ["3"],
            "metaInformation": "widgetOption"
        }, {
            "name": "chart.options.color.scale",
            "values": ["{{colorTemplate}}"],
            "metaInformation": "widgetOption"
        }, {
            "name": "chart.options.meter.proportional.total",
            "values": ["{{totalCount}}"],
            "metaInformation": "widgetOption"
        }, {
            "name": "chart.options.meterChartFormatter",
            "values": ["true"],
            "metaInformation": "widgetOption"
        }, {
            "name": "chart.options.height",
            "values": ["100px"],
            "metaInformation": "widgetOption"
        },
```  

2.  We will skip to the full Widget Definition for you to post/put.  

<details>
  <summary>POST widget definition</summary>  

```  
curl --location --request POST 'https://api.ibm.com/supplychainui/run/na/api/v1/wms/widget_definitions' \
--header 'Content-Type: application/json' \
--header 'x-ibm-client-id: supplychainui-<INSERT_YOUR_TENANT_ID_HERE>' \
--header 'Authorization: Bearer <redacted>' \ 
--data-raw '{
    "offeringId": "SCO",
    "id": "INVENTORY_METER_CHART_GROUPED_DOS",
    "state": "ACTIVE",
    "identifier": "INVENTORY_METER_CHART_GROUPED_DOS",
    "type": "Dashboard_Widget",
    "tenantId": "<INSERT_YOUR_TENANT_ID_HERE>",
    "path": "/api",
    "vendor": "CUSTOM",
    "defaultLanguage": "en",
    "version": 1,
    "descriptions": {
        "en": {
            "name": "Inventory Days of Supply Groups Meter",
            "description": "Inventory Days of Supply Groups Meter"
        }
    },
    "devConfigurations": [{
            "name": "header.type",
            "values": ["text_header"],
            "metaInformation": "widgetOption"
        }, {
            "name": "header.title",
            "values": ["Inventory Days of Supply Groups Meter"],
            "metaInformation": "widgetOption"
        }, {
            "name": "subheader.type",
            "values": ["template"],
            "metaInformation": "widgetOption"
        }, {
            "name": "subheader.viewId",
            "values": ["textTpl"],
            "metaInformation": "widgetOption"
        }, {
            "name": "subheader.label",
            "values": ["Showing 3 groups only"],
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
            "values": ["meterChart"],
            "metaInformation": "widgetOption"
        }, {
            "name": "chart.options.toolbar.enabled",
            "values": ["false"],
            "metaInformation": "widgetOption"
        }, {
            "name": "chart.options.color.pairing.option",
            "values": ["3"],
            "metaInformation": "widgetOption"
        }, {
            "name": "chart.options.color.scale",
            "values": ["{{colorTemplate}}"],
            "metaInformation": "widgetOption"
        }, {
            "name": "chart.options.meter.proportional.total",
            "values": ["{{totalCount}}"],
            "metaInformation": "widgetOption"
        }, {
            "name": "chart.options.meterChartFormatter",
            "values": ["true"],
            "metaInformation": "widgetOption"
        }, {
            "name": "chart.options.height",
            "values": ["100px"],
            "metaInformation": "widgetOption"
        },
        { 
            "name": "transformation",
            "values": [
                "{\"colorTemplate\":{\"1-10\":\"#6929c4\",\"10-20\":\"#009d9a\",\"20-30\":\"#e0e0e0\"},\"totalCount\":[\"{{this.data.oneToTen.totalCount+this.data.tenToTwenty.totalCount+this.data.twentyToThirty.totalCount}}\"],\"errors\":\"{{#? this.errors}}\",\"pageInfo\":\"{}\",\"results\":[{\"group\":\"1-10\",\"value\":\"{{this.data.oneToTen.totalCount}}\"},{\"group\":\"10-20\",\"value\":\"{{this.data.tenToTwenty.totalCount}}\"},{\"group\":\"20-30\",\"value\":\"{{this.data.twentyToThirty.totalCount}}\"}]}"
            ],
            "metaInformation": "widgetOption"
        }, {
            "name": "queries[0].fields",
            "values": ["query daysOfSupplyBreakdownMeter($tenantId: String) {    oneToTen: businessObjects(   simpleFilter: {tenantId: $tenantId, type: Inventory}  hint: { viewId: \"inventoryflow\" }  advancedFilter: {  AND: [  {  GREATER_THAN: [  { SELECT: \"daysOfSupply\", type: FLOAT },  { VALUE: \"0.0\", type: FLOAT }  ]  },{  LESS_THAN: [  { SELECT: \"daysOfSupply\", type: FLOAT },  { VALUE: \"10.0\", type: FLOAT }  ]  }  ]  }) { totalCount }      tenToTwenty: businessObjects(   simpleFilter: {tenantId: $tenantId, type: Inventory} hint: { viewId: \"inventoryflow\" }  advancedFilter: {  AND: [  {  GREATER_THAN: [  { SELECT: \"daysOfSupply\", type: FLOAT },  { VALUE: \"10.0\", type: FLOAT }  ]  },{  LESS_THAN: [  { SELECT: \"daysOfSupply\", type: FLOAT },  { VALUE: \"20.0\", type: FLOAT }  ]  }  ]  }) { totalCount }    twentyToThirty: businessObjects(   simpleFilter: {tenantId: $tenantId, type: Inventory} hint: { viewId: \"inventoryflow\" }  advancedFilter: {  AND: [  {  GREATER_THAN: [  { SELECT: \"daysOfSupply\", type: FLOAT },  { VALUE: \"20.0\", type: FLOAT }  ]  },{  LESS_THAN: [  { SELECT: \"daysOfSupply\", type: FLOAT },  { VALUE: \"30.0\", type: FLOAT }  ]  }  ]  }){ totalCount }  }"],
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

## Step 3: Assign the new Widget Definition to a layout and create a subscription 
For this step we will use the tutorial in [Example 1](https://github.ibm.com/SC-Shared-Services/planning-UIHub/wiki/SCIS-Customization-Example-1) as our test layout.    

1. Now that we have a widget, we need to subscribe the widget to the tenant account. This will allow the account to use the widget. i.e.

```  
curl --location --request POST 'https://api.ibm.com/supplychainui/run/na/api/v1/wms/subscriptions/subscribe' \
--header 'Content-Type: application/json' \
--header 'x-ibm-client-id: supplychainui-<INSERT_YOUR_TENANT_ID_HERE>' \
--header 'Authorization: Bearer <redacted>' \ 
--data-raw '{
  "widgetDefinitionId": "INVENTORY_METER_CHART_GROUPED_DOS",
  "state": "ACTIVE",
  "subscriptionConfig": [],
  "tenantId":"<INSERT_YOUR_TENANT_ID_HERE>"
}'
```  

2. We need to update a layout template to include the new widget.  Pull any existing dashboard template you want to add the widget to.  In our case we will add the widget to a dashboard called `custom_data_inventory`.  For simplicity, we will delete the layout template:

```  
curl --location --request DELETE 'https://api.ibm.com/supplychainui/run/na/api/v1/wms/layout_templates/custom_data_inventory' \
--header 'Content-Type: application/json' \
--header 'x-ibm-client-id: supplychainui-<INSERT_YOUR_TENANT_ID_HERE>' \
--header 'Authorization: Bearer <redacted>'
```  

3  We simply need to add the widget to the template using JSON as in the following example.  We have 5 widgets, so we sequence this as 6.0.  

**Note**:  The grid system is 4 `colSpan` wide.  Our previous template has widgets of colSpan=2, so we will keep this pattern.  Each `rowSpan` is 16 pixels high, so we will use the value of 24 to make our widgets equal the same high to look uniform on the screen.    

```  
{
	"offeringId": "SCO",
	"sequence": 6.0,
	"tenantId": "{{tenantId}}",
	"id": "INVENTORY_METER_CHART_GROUPED_DOS",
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
}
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
            "tenantId": "all-tenants",
            "sequence": 1.0,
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
            "sequence": 2.0,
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
    "version": 4
}'
```  

</details>  

## Step 4: Delete existing user layouts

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

![Meter Chart](https://github.com/IBM/intelligence-suite-user-interface/blob/main/images/tutorial_meterChart2.png)  

### Note: Carbon Chart interfaces 
For all carbon charts, the widget definition can pass through data directly.  In the above example, you can specify a `legendOrder`.  The widget definition property would look like:  

```  
{
	"name": "chart.options.legend.order",
	"values": ["{{legendOrder}}"],
	"metaInformation": "widgetOption"
}
```  

You can specify the value directly in the widget property or in the transformation.  The Carbon Chart property the value is mapped to is `chart.options.legend.order`.  You can find the [Carbon chart interfaces here](https://charts.carbondesignsystem.com/documentation/modules/_interfaces_charts_.html) .  


### Note: Carbon Charts supported  
UI Hub currently supports the following chart types: 
* simpleBar
* line
* pie 
* donut
* meterChart 

# Related Topics

* [Recommended: Loading data by using CSV files](https://github.com/IBM/intelligence-suite/wiki/Loading-data-by-using-CSV-files) It is recommended that you use a flat file simple canonical CSV format for your data loads, so that your data is easy to build, consume, and initially load. CSV files are the recommended method because they can be used to efficiently set up demo data, daily data integration, and automated data loads for production data.

* [Exploring the data model](https://github.com/IBM/intelligence-suite/wiki/Exploring-the-data-model) The data model demonstrates the relationships between the data objects used by the Intelligence Suite. The data that you load is used to populate the Control Tower dashboards and details pages.

* [Data Import 101 Tutorial](https://github.com/IBM/intelligence-suite/wiki/Tutorial-Data-Import-101)

    Learn to import bulk data by creating import rules and by uploading object files to IBM Cloud Object Storage.

* [Data Import 102 Tutorial](https://github.com/IBM/intelligence-suite-data-platform/wiki/Tutorial-Data-Import-102)

    Learn to import bulk CSV data by creating import rules with transform and by uploading CSV object files to IBM Cloud Object Storage.
