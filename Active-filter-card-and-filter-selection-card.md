This page will walk through a customization example using SCIS to **add a new filter** to our custom dashboard. An **active** filters card and a **filter** card will both be added to the dashboard and we will configure 1 card to observe filter changes.  

# Links
* [Supply Chain Intelligence Suite APIs](https://developer.ibm.com/apis/catalog/scintellsuite--supply-chain-intelligence-suite/)  
* [Widget Management Service APIs](Widget-Management-API)  
* [Widget Definition Properties Dictionary](Widget-Definition-Properties)  
* [Select Transform Playground](https://selecttransform.github.io/playground/)  
* [jsontostring.com](https://jsontostring.com/)

# Goal 
To add new filters to a dashboard and have our existing cards subscribe to filter changes.  We are going to remove the existing filter cards from our dashboard and create new filter cards.  We will describe updating the donut card to use the new filters.  

![Add new filter](https://github.com/IBM/intelligence-suite-user-interface/blob/main/images/tutorial_addNewFilter1.png)

# Prerequisite  
1. Install a REST client such as [Postman](https://www.postman.com/downloads/)  
2. Install a GraphQL client such as [Insomnia](https://insomnia.rest/download)  
3. Gather your instance clientId and orgId.  Your administrator should have this information.

# Steps  
1. Gather data
2. Create a new active filter card (CUSTOM_DASHBOARD_ACTIVE_FILTERS)
3. Create a new filter card (CUSTOM_DASHBOARD_FILTER)
4. Create 2 widget definition subscriptions
5. Update our Custom Layout Template  
6. Update the donut chart card   
7. Delete existing user layouts and test  

## Note:  
In the following examples, you need to make suitable replacements for the following: `<INSERT_YOUR_ORG_ID_HERE>`, `<INSERT_YOUR_TENANT_ID_HERE>`, `<redacted>`

## Step 1: Gather data

First we gather existing definitions.  This step is not required, but is mentioned for your understanding. 

1. First authenticate into SCIS using your clientId and orgId to obtain a JWT.  CURL examples are given.  You will need to provide your clientId (begins with `saascore-`) and orgId.  Basic auth requires a IBM identity (username and password).  i.e. 
```  
curl --location --request GET 'https://api.ibm.com/saascore/run/authentication-retrieve?orgId=<INSERT_YOUR_ORG_ID_HERE>' \
--header 'x-ibm-client-id: saascore-<INSERT_YOUR_TENANT_ID_HERE>' \
--header 'Accept: application/json' \
--header 'Authorization: Basic <redacted>'
```  

The result is a JWT.  Save the JWT for subsequent API calls.  In Postman I use this test script to save the JWT into a collection. It saves me from manually copying the JWT.  
```  
var response = responseBody;
pm.collectionVariables.set("wmsJWT", response); 
```  

Fetch our layout template. We do this because this is the template we want to change the filters on.   You will notice we used the `DASHBOARD_ACTIVE_FILTERS` and `SCO_ICT_DASHBOARD_FILTER`.  We will simply replace these in a later step.  

```  
curl --location --request GET 'https://api.ibm.com/supplychainui/run/na/api/v1/wms/layout_templates/custom_data_inventory' \
--header 'Accept: application/json' \
--header 'Content-Type: application/json' \
--header 'x-ibm-client-id: supplychainui-<INSERT_YOUR_TENANT_ID_HERE>' \
--header 'Authorization: Bearer <redacted>'  
```  

Likewise we will pull the 2 widget definitions used above so we can copy/modify them.  

``` 
curl --location --request GET 'https://api.ibm.com/supplychainui/run/na/api/v1/wms/widget_definitions/SCO_ICT_DASHBOARD_FILTER' \
--header 'Accept: application/json' \
--header 'Content-Type: application/json' \
--header 'x-ibm-client-id: supplychainui-<INSERT_YOUR_TENANT_ID_HERE>' \
--header 'Authorization: Bearer <redacted>'  
```  

```  
curl --location --request GET 'https://api.ibm.com/supplychainui/run/na/api/v1/wms/widget_definitions/DASHBOARD_ACTIVE_FILTERS' \
--header 'Accept: application/json' \
--header 'Content-Type: application/json' \
--header 'x-ibm-client-id: supplychainui-<INSERT_YOUR_TENANT_ID_HERE>' \
--header 'Authorization: Bearer <redacted>'  
```  



## Step 2: Create a new active filter card (CUSTOM_DASHBOARD_ACTIVE_FILTERS)

The active filter is simply a storage bucket that displays all selected filters for the tab.  This card is super simple.  We are going to call our dashboard scope `custom`.  The data scope and state subscriptions are important because this is the location in memory when these filters are applied.  All cards on the tab listen to state subscription events when fired.  

<details>
  <summary>POST Active Filter Widget Definition</summary>    

``` 
curl --location --request POST 'https://api.ibm.com/supplychainui/run/na/api/v1/wms/widget_definitions/' \
--header 'Content-Type: application/json' \
--header 'x-ibm-client-id: supplychainui-<INSERT_YOUR_TENANT_ID_HERE>' \
--header 'Authorization: Bearer <redacted>' \
--data-raw '{
    "offeringId": "SCO",
    "id": "CUSTOM_DASHBOARD_ACTIVE_FILTERS",
    "state": "ACTIVE",
    "identifier": "CUSTOM_DASHBOARD_ACTIVE_FILTERS",
    "type": "Dashboard_Widget",
    "tenantId": "<INSERT_YOUR_TENANT_ID_HERE>",
    "path": "/api",
    "vendor": "IBM",
    "defaultLanguage": "en",
    "version": 1,
    "descriptions": {
        "en": {
            "name": "Custom Dashboard Active Filters",
            "description": "Custom Dashboard Active Filters"
        }
    },
    "devConfigurations": [
        {
            "name": "data.service",
            "values": ["uihub"]
        }, {
            "name": "data.scope",
            "values": ["custom.appliedFilters"]
        }, {
            "name": "filterChanged",
            "values": ["custom"],
            "metaInformation": "stateScope"
        }, {
            "name": "custom.appliedFilters",
            "values": ["refreshData"],
            "metaInformation": "stateSubscription"
        }
    ],
    "userConfigurations": [
        {
            "name": "chartType",
            "values": ["active_filters"],
            "description": {
                "name": "Not applicable",
                "description": "Not applicable",
                "language": "en"
            }
        }
    ],
    "adminConfigurations": []
}'
```  

</details>  

## Step 3: Create a new filter selection card (CUSTOM_DASHBOARD_FILTER)
First we will start with a visual of the filter selection widget.   

![Add new filter](https://github.com/IBM/intelligence-suite-user-interface/blob/main/images/tutorial_addNewFilter2.png)


This filter selection card is a little more difficult to write because for each category in the widget, there is an underlying query.  The queries are simple, but there are several.  When text is typed into the search filter, 1 query for each category is executed.  For our dashboard, several of these categories do not make sense, so we will remove some filters.  Then we will add a new filter.  In this case, inventory managers are used to finding inventory locations by city and our existing filters do not support that.  In our example we:  

1. Remove all queries we do not need
2. We add a new query called `LocationByCity`  
3. Add a new filter section called `Inventory Location by City'.  
4. In the filter, we will show the city `name` and store the city value in a field called `id`.  It in the the query: `... on Location { id: city name: city }`  
5. We set `custom` to be our stateScope.  You can name this anything you like as long as it is unique across your dashboards.  
6. In the property `filter.fields[2].id`, we store all the selected cities in memory `custom.LocationCity`.  

<details>
  <summary>POST Filter Widget Definition</summary>    

``` 
curl --location --request POST'https://api.ibm.com/supplychainui/run/na/api/v1/wms/widget_definitions' \
--header 'Content-Type: application/json' \
--header 'x-ibm-client-id: supplychainui-<INSERT_YOUR_TENANT_ID_HERE>' \
--header 'Authorization: Bearer <redacted>' \
--data-raw '{
    "offeringId": "SCO",
    "id": "CUSTOM_DASHBOARD_FILTER",
    "state": "ACTIVE",
    "identifier": "CUSTOM_DASHBOARD_FILTER",
    "type": "Dashboard_Widget",
    "tenantId": "<INSERT_YOUR_TENANT_ID_HERE>",
    "path": "/api",
    "vendor": "IBM",
    "defaultLanguage": "en",
    "version": 1,
    "descriptions": {
        "en": {
            "name": "Custom Filters",
            "description": "Custom Filters"
        }
    },
    "devConfigurations": [
        {
            "name": "data.service",
            "values": ["infohub"]
        }, {
            "name": "queries[0].processor",
            "values": ["EDGES"],
            "metaInformation": "infohub.processor"
        }, {
            "name": "queries[0].fields",
            "values": ["query Location( $tenantId: String!, $typeAheadFilter: BooleanExp = { CONSTANT_VALUE: true } ) { businessObjects(simpleFilter: {type: Location, tenantId: $tenantId}, advancedFilter: {AND: [$typeAheadFilter, {EQUALS: [{SELECT: \"locationType\", type: STRING}, {VALUE: \"OPERATIONS\", type: STRING}]}]}, hint: {viewId: \"graph\"}, cursorParams: {first: 15}) { totalCount pageInfo { hasNextPage } edges { cursor object { ... on Location { id name: locationName locationType } } } } }"],
            "metaInformation": "infohub.fields"
        }, {
            "name": "queries[0].variables.tenantId",
            "values": ["{{ tenantId }}"],
            "metaInformation": "infohub.variable.dynamic"
        }, {
            "name": "queries[0].variables.typeAheadFilter",
            "values": ["{ \"CONTAINS\": [ {\"SELECT\": \"locationName\", \"type\": \"STRING\" }, { \"VALUE\": \"{{ custom.searchText }}\", \"type\": \"STRING\" } ] }"],
            "metaInformation": "infohub.variable.dynamicExpr"
        }, {
            "name": "queries[1].processor",
            "values": ["EDGES"],
            "metaInformation": "infohub.processor"
        }, {
            "name": "queries[1].fields",
            "values": ["query Category( $tenantId: String!, $typeAheadFilter: BooleanExp = { CONSTANT_VALUE: true } ) { businessObjects( simpleFilter: { type: Catalog, tenantId: $tenantId }, advancedFilter: { AND: [ { EQUALS: [ { type: STRING, SELECT: \"levelType\" }, { type: STRING, VALUE: \"CATEGORY\" } ] }, { EQUALS: [ { type: STRING, SELECT: \"catalogType\" }, { type: STRING, VALUE: \"PRODUCT\" } ] }, $typeAheadFilter ] }, hint: { viewId: \"graph\" }, cursorParams: { first: 50, sort: { fieldPath: \"name\", order: ASC } } ) { totalCount pageInfo { hasNextPage } edges { cursor object { ... on Catalog { id name } } } } }"],
            "metaInformation": "infohub.fields"
        }, {
            "name": "queries[1].variables.tenantId",
            "values": ["{{ tenantId }}"],
            "metaInformation": "infohub.variable.dynamic"
        }, {
            "name": "queries[1].variables.typeAheadFilter",
            "values": ["{ \"CONTAINS\": [ {\"SELECT\": \"name\", \"type\": \"STRING\" }, { \"VALUE\": \"{{ custom.searchText }}\", \"type\": \"STRING\" } ] }"],
            "metaInformation": "infohub.variable.dynamicExpr"
        }, {
            "name": "queries[2].processor",
            "values": ["EDGES"],
            "metaInformation": "infohub.processor"
        }, {
            "name": "queries[2].fields",
            "values": ["query LocationByCity( $tenantId: String!, $typeAheadFilter: BooleanExp = { CONSTANT_VALUE: true } ) { businessObjects(simpleFilter: {type: Location, tenantId: $tenantId}, advancedFilter: {AND: [$typeAheadFilter, {EQUALS: [{SELECT: \"locationType\", type: STRING}, {VALUE: \"OPERATIONS\", type: STRING}]}]}, hint: {viewId: \"graph\"}, cursorParams: {first: 15}) { totalCount pageInfo { hasNextPage } edges { cursor object { ... on Location { id: city name: city } } } } }"],
            "metaInformation": "infohub.fields"
        }, {
            "name": "queries[2].variables.tenantId",
            "values": ["{{ tenantId }}"],
            "metaInformation": "infohub.variable.dynamic"
        }, {
            "name": "queries[2].variables.typeAheadFilter",
            "values": ["{ \"CONTAINS\": [ {\"SELECT\": \"city\", \"type\": \"STRING\" }, { \"VALUE\": \"{{ custom.searchText }}\", \"type\": \"STRING\" } ] }"],
            "metaInformation": "infohub.variable.dynamicExpr"
        }, {
            "name": "queries[3].processor",
            "values": ["EDGES"],
            "metaInformation": "infohub.processor"
        }, {
            "name": "queries[3].fields",
            "values": ["query Customer( $tenantId: String!, $typeAheadFilter: BooleanExp = { CONSTANT_VALUE: true }, $sortBy: String = \"name\" ) { businessObjects( simpleFilter: { type: Organization, tenantId: $tenantId }, advancedFilter: { AND: [ $typeAheadFilter, { EQUALS: [ { SELECT: \"orgType\", type: STRING }, { VALUE: \"CUSTOMER\", type: STRING } ] } ] }, hint: { viewId: \"graph\" }, cursorParams: { first: 15, sort: {order: ASC, fieldPath: $sortBy } } ) { totalCount pageInfo { hasNextPage } edges { cursor object { ... on Organization { id name } } } } }"],
            "metaInformation": "infohub.fields"
        }, {
            "name": "queries[3].variables.tenantId",
            "values": ["{{ tenantId }}"],
            "metaInformation": "infohub.variable.dynamic"
        }, {
            "name": "queries[3].variables.typeAheadFilter",
            "values": ["{ \"CONTAINS\": [ {\"SELECT\": \"name\", \"type\": \"STRING\" }, { \"VALUE\": \"{{ custom.searchText }}\", \"type\": \"STRING\" } ] }"],
            "metaInformation": "infohub.variable.dynamicExpr"
        }, {
            "name": "filter.fields[0].id",
            "values": ["Location"],
            "metaInformation": "filterOption"
        }, {
            "name": "filter.fields[0].label",
            "values": ["Inventory location"],
            "metaInformation": "filterOption"
        }, {
            "name": "filter.fields[0].required",
            "values": ["false"],
            "metaInformation": "filterOption"
        }, {
            "name": "filter.fields[0].multiSelect",
            "values": ["true"],
            "metaInformation": "filterOption"
        }, {
            "name": "filter.fields[1].id",
            "values": ["Category"],
            "metaInformation": "filterOption"
        }, {
            "name": "filter.fields[1].label",
            "values": ["Product category"],
            "metaInformation": "filterOption"
        }, {
            "name": "filter.fields[1].required",
            "values": ["false"],
            "metaInformation": "filterOption"
        }, {
            "name": "filter.fields[1].multiSelect",
            "values": ["true"],
            "metaInformation": "filterOption"
        }, {
            "name": "filter.fields[2].id",
            "values": ["LocationCity"],
            "metaInformation": "filterOption"
        }, {
            "name": "filter.fields[2].label",
            "values": ["Inventory location by city"],
            "metaInformation": "filterOption"
        }, {
            "name": "filter.fields[2].required",
            "values": ["false"],
            "metaInformation": "filterOption"
        }, {
            "name": "filter.fields[2].multiSelect",
            "values": ["true"],
            "metaInformation": "filterOption"
        }, {
            "name": "filter.fields[3].id",
            "values": ["PlannerCode"],
            "metaInformation": "filterOption"
        }, {
            "name": "filter.fields[3].label",
            "values": ["Inventory planner code"],
            "metaInformation": "filterOption"
        }, {
            "name": "filter.fields[3].required",
            "values": ["false"],
            "metaInformation": "filterOption"
        }, {
            "name": "filter.fields[3].multiSelect",
            "values": ["true"],
            "metaInformation": "filterOption"
        }, {
            "name": "filter.title",
            "values": ["Filters"],
            "metaInformation": "filterOption"
        }, {
            "name": "filter.placeholders.search",
            "values": ["Search for filter"],
            "metaInformation": "filterOption"
        }, {
            "name": "filter.placeholders.tags",
            "values": ["No filters selected"],
            "metaInformation": "filterOption"
        }, {
            "name": "filter.selections",
            "values": ["{{custom.appliedFilters}}"],
            "metaInformation": "filterOption"
        }, {
            "name": "widgetInitialized",
            "values": ["loadState",
                "refreshData"],
            "metaInformation": "eventSubscription"
        }, {
            "name": "filterSearched",
            "values": ["custom"],
            "metaInformation": "stateScope"
        }, {
            "name": "filterChanged",
            "values": ["custom"],
            "metaInformation": "stateScope"
        }, {
            "name": "custom.searchText",
            "values": ["refreshData"],
            "metaInformation": "stateSubscription"
        }, {
            "name": "custom.appliedFilters",
            "values": ["refreshSavedState"],
            "metaInformation": "stateSubscription"
        }, {
            "name": "configureState.buttonClicked",
            "values": ["open"],
            "metaInformation": "eventSubscription"
        }, {
            "name": "custom.appliedFilters",
            "values": ["refreshOptions"],
            "metaInformation": "stateSubscription"
        }
    ],
    "userConfigurations": [
        {
            "name": "chartType",
            "values": ["filter"],
            "description": {
                "name": "Not applicable",
                "description": "Not applicable",
				"language": "en"
            }
        }
    ],
    "adminConfigurations": []
}'
```  

</details>  

## Step 4: Create 2 widget definition subscriptions  
We will now subscribe the 2 new filter definitions to our tenant account.  

```  
curl --location --request POST 'https://api.ibm.com/supplychainui/run/na/api/v1/wms/subscriptions/subscribe' \
--header 'Content-Type: application/json' \
--header 'x-ibm-client-id: supplychainui-<INSERT_YOUR_TENANT_ID_HERE>' \
--header 'Authorization: Bearer <redacted>' \
--data-raw '{
  "widgetDefinitionId": "CUSTOM_DASHBOARD_ACTIVE_FILTERS",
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
  "widgetDefinitionId": "CUSTOM_DASHBOARD_FILTER",
  "state": "ACTIVE",
  "subscriptionConfig": [],
  "tenantId":"<INSERT_YOUR_TENANT_ID_HERE>"
}'
```  


## Step 5: Update the custom layout template  

We will now update the Custom template that we created in earlier tutorials with the new filter and active filter cards.  Delete the template and post a new one.  

<details>
  <summary>POST Update Layout Template</summary>    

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

## Step 6: Update the donut chart card   
In this step we will simply update the donut chart card to listen and query by the new filter.  We need to do 3 things:
1. Change the applied filters listener from `inventory.appliedFilters` to `custom.appliedFilters`.  All our query filters should change as well.  
2. Add a new `queries[0].variables.locationCityFilter` property to filter inventory by locaiton cities.  
3. Update the graph query to accept the filter.  

Completed example below:  

<details>
  <summary>PUT Donut Widget Definition</summary>    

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
            "name": "custom.appliedFilters",
            "values": [
                "refreshData"
            ],
            "metaInformation": "stateSubscription"
        }, {
            "name": "queries[0].variables.locationFilter",
            "values": [
                "{\"EQUALS_ANY\":[{\"SELECT\":\"location.id\",\"type\":\"STRING\"},{\"VALUES\":{{custom.appliedFilters.Location.ids}},\"type\":\"STRING\"}]}"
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
                "query daysOfSupplyBreakdown($tenantId: String, $locationCityFilter: BooleanExp = {CONSTANT_VALUE: true}, $locationFilter: BooleanExp = {CONSTANT_VALUE: true}) { oneToTen: businessObjects( simpleFilter: { tenantId: $tenantId, type: Inventory } hint: { viewId: \"inventoryflow\" } advancedFilter: { AND: [ { GREATER_THAN: [ { SELECT: \"daysOfSupply\", type: FLOAT } { VALUE: \"0.0\", type: FLOAT } ] } { LESS_THAN: [ { SELECT: \"daysOfSupply\", type: FLOAT } { VALUE: \"10.0\", type: FLOAT } ] } $locationCityFilter $locationFilter ] } ) { totalCount }  tenToTwenty: businessObjects( simpleFilter: { tenantId: $tenantId, type: Inventory } hint: { viewId: \"inventoryflow\" } advancedFilter: { AND: [ { GREATER_THAN: [ { SELECT: \"daysOfSupply\", type: FLOAT } { VALUE: \"9.9\", type: FLOAT } ] } { LESS_THAN: [ { SELECT: \"daysOfSupply\", type: FLOAT } { VALUE: \"20.0\", type: FLOAT } ] } $locationFilter ] } ) { totalCount }  twentyToThirty: businessObjects( simpleFilter: { tenantId: $tenantId, type: Inventory } hint: { viewId: \"inventoryflow\" } advancedFilter: { AND: [ { GREATER_THAN: [ { SELECT: \"daysOfSupply\", type: FLOAT } { VALUE: \"19.9\", type: FLOAT } ] } { LESS_THAN: [ { SELECT: \"daysOfSupply\", type: FLOAT } { VALUE: \"30.0\", type: FLOAT } ] } $locationFilter ] } ) { totalCount } } "
            ],
            "metaInformation": "infohub.fields"
        }, {
            "name": "queries[0].variables.locationCityFilter",
            "values": [
                "{\"EQUALS_ANY\":[{\"SELECT\":\"location.city\",\"type\":\"STRING\"},{\"VALUES\":{{custom.appliedFilters.LocationCity.ids}},\"type\":\"STRING\"}]}"
            ],
            "metaInformation": "infohub.variable.dynamicExpr"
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



## Step 7: Delete existing user layouts and test  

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

# Related Topics

* [Recommended: Loading data by using CSV files](https://github.com/IBM/intelligence-suite/wiki/Loading-data-by-using-CSV-files) It is recommended that you use a flat file simple canonical CSV format for your data loads, so that your data is easy to build, consume, and initially load. CSV files are the recommended method because they can be used to efficiently set up demo data, daily data integration, and automated data loads for production data.

* [Exploring the data model](https://github.com/IBM/intelligence-suite/wiki/Exploring-the-data-model) The data model demonstrates the relationships between the data objects used by the Intelligence Suite. The data that you load is used to populate the Control Tower dashboards and details pages.

* [Data Import 101 Tutorial](https://github.com/IBM/intelligence-suite/wiki/Tutorial-Data-Import-101)

    Learn to import bulk data by creating import rules and by uploading object files to IBM Cloud Object Storage.

* [Data Import 102 Tutorial](https://github.com/IBM/intelligence-suite-data-platform/wiki/Tutorial-Data-Import-102)

    Learn to import bulk CSV data by creating import rules with transform and by uploading CSV object files to IBM Cloud Object Storage.
