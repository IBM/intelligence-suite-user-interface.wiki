This page will walk through a customization example using SCIS.  We will create a new tab on the dashboard and create a KPI widget.  

# Links
* [Supply Chain Intelligence Suite APIs](https://developer.ibm.com/apis/catalog/scintellsuite--supply-chain-intelligence-suite/)  
* [Widget Management Service APIs](Widget-Management-API)  
* [Widget Definition Properties Dictionary](Widget-Definition-Properties)  

# Goal 
We will add a new widget and a new tab to the dashboard section.  i.e. 
<!--- ![new tab1](https://github.com/IBM/intelligence-suite-user-interface/blob/main/images/tutorial_newtab1.png) --->

# Prerequisite  
1. Install a REST client such as [Postman](https://www.postman.com/downloads/)  
2. Gather your instance tenantId and orgId.  Your administrator should have this information  

# Steps  
1. Create a new Widget Definition and Layout Template, including a subscription
2. Delete existing user layouts
3. Test on https://www.supply-chain.ibm.com/

## Note:  
In the following examples, you need to make suitable replacements for the following: `<INSERT_YOUR_ORG_ID_HERE>`, `<INSERT_YOUR_TENANT_ID_HERE>`, `<redacted>`

## Step 1: Create a new Widget Definition and Layout Template 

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

2. Now we will create a new Widget to put on the screen.  We will create a KPI widget with a single value.  For simplicity, you may want to copy and start from an existing widget that is similar.  To pull an existing widget, I pulled the following widget with the API `GET https://api.ibm.com/supplychainui/run/na/api/v1/wms/widget_definitions/INVENTORY_LATE_PLANNED_DELIVERY`.    
Once you have created your widget definition, we will post it to the server.  This is a working definition.  Make sure to replace variables (in angle brackets): 

<details>
  <summary>POST widget_definitions</summary>    

``` 
curl --location --request POST 'https://api.ibm.com/supplychainui/run/na/api/v1/wms/widget_definitions' \
--header 'Content-Type: application/json' \
--header 'x-ibm-client-Id: supplychainui-<INSERT_YOUR_TENANT_ID_HERE>' \
--header 'Authorization: Bearer <redacted>' \
--data-raw '{
    "offeringId": "SCO",
    "id": "DATA_INVENTORY_KPI",
    "state": "ACTIVE",
    "identifier": "DATA_INVENTORY_KPI",
    "type": "Dashboard_Widget",
    "path": "/api",
    "vendor": "IBM",
    "defaultLanguage": "en",
    "tenantId":"<INSERT_YOUR_TENANT_ID_HERE>",
    "version": 1,
    "descriptions": {
        "en": {
            "name": "Data Inventory Counts",
            "description": "Data Inventory Counts"
        }
    },
    "devConfigurations": [
        {
            "name": "header.type",
            "values": [
                "text_header"
            ],
            "metaInformation": "widgetOption"
        },
        {
            "name": "header.title",
            "values": [
                "Open inbound orders"
            ],
            "metaInformation": "widgetOption"
        },
        {
            "name": "header.tooltip",
            "values": [
                "All inbound orders that have not shipped yet."
            ],
            "metaInformation": "widgetOption"
        },
        {
            "name": "icons[0].type",
            "values": [
                "kebab_menu"
            ],
            "metaInformation": "widgetOption"
        },
        {
            "name": "icons[0].options[0]",
            "values": [
                "move"
            ],
            "metaInformation": "widgetOption"
        },
        {
            "name": "draggable",
            "values": [
                "true"
            ],
            "metaInformation": "widgetOption"
        },
        {
            "name": "data.service",
            "values": [
                "infohub"
            ]
        },
        {
            "name": "queries[0].fields",
            "values": [
                "query dashboardMetrics($tenantId: String, $customerFilter: BooleanExp = {CONSTANT_VALUE: true}, $supplierFilter: BooleanExp = {CONSTANT_VALUE: true}, $originFilter: BooleanExp = {CONSTANT_VALUE: true}, $destinationFilter: BooleanExp = {CONSTANT_VALUE: true}) { OpenSupplyOrders: businessObjects(advancedFilter: {AND: [{EQUALS: [{SELECT: \"shipmentStatusByDate\", type: STRING}, {type: STRING, VALUE: \"NOT_SHIPPED\"}]}, {EQUALS: [{SELECT: \"orderType\", type: STRING}, {type: STRING, VALUE: \"INBOUND\"}]},$customerFilter, $supplierFilter, $originFilter, $destinationFilter]}, cursorParams: {first: 0}, hint: {viewId: \"graph\"}, simpleFilter: {tenantId: $tenantId, type: Order}) { totalCount }}"
            ],
            "metaInformation": "infohub.fields"
        },
        {
            "name": "queries[0].variables.tenantId",
            "values": [
                "{{ tenantId }}"
            ],
            "metaInformation": "infohub.variable.dynamic"
        },
        {
            "name": "queries[0].variables.customerFilter",
            "values": [
                "{ \"EQUALS_ANY\": [ {\"SELECT\": \"buyer.id\", \"type\": \"STRING\" }, { \"VALUES\": {{ inventory.appliedFilters.Customer.ids }}, \"type\": \"STRING\" } ] }"
            ],
            "metaInformation": "infohub.variable.dynamicExpr"
        },
        {
            "name": "queries[0].variables.supplierFilter",
            "values": [
                "{ \"EQUALS_ANY\": [ {\"SELECT\": \"vendor.id\", \"type\": \"STRING\" }, { \"VALUES\": {{ inventory.appliedFilters.Supplier.ids }}, \"type\": \"STRING\" } ] }"
            ],
            "metaInformation": "infohub.variable.dynamicExpr"
        },
        {
            "name": "queries[0].variables.originFilter",
            "values": [
                "{ \"EQUALS_ANY\": [ {\"SELECT\": \"shipFromLocation.id\", \"type\": \"STRING\" }, { \"VALUES\": {{ inventory.appliedFilters.Origin.ids }}, \"type\": \"STRING\" } ] }"
            ],
            "metaInformation": "infohub.variable.dynamicExpr"
        },
        {
            "name": "queries[0].variables.destinationFilter",
            "values": [
                "{ \"EQUALS_ANY\": [ {\"SELECT\": \"shipToLocation.id\", \"type\": \"STRING\" }, { \"VALUES\": {{ inventory.appliedFilters.Destination.ids }}, \"type\": \"STRING\" } ] }"
            ],
            "metaInformation": "infohub.variable.dynamicExpr"
        },
        {
            "name": "items[0].count.href.labelType",
            "values": [
                "numberTpl"
            ],
            "metaInformation": "gridOption"
        },
        {
            "name": "items[0].count.label",
            "values": [
                "{{ openSupplyOrdersCount }}"
            ],
            "metaInformation": "gridOption"
        },
        {
            "name": "items[0].units.direction",
            "values": [
                "horizontal"
            ],
            "metaInformation": "gridOption"
        },
        {
            "name": "items[0].units.label",
            "values": [
                "Orders"
            ],
            "metaInformation": "gridOption"
        },
        {
            "name": "items[0].count.customTemplate",
            "values": [
                "linkTpl"
            ],
            "metaInformation": "gridOption"
        },
        {
            "name": "items[0].count.href.type",
            "values": [
                "LAYOUT_TEMPLATE"
            ],
            "metaInformation": "gridOption"
        },
        {
            "name": "items[0].count.href.id",
            "values": [
                "OPEN_SUPPLY_ORDER_KPI_VIEW_ALL_LAYOUT_TEMPLATE"
            ],
            "metaInformation": "gridOption"
        },
        {
            "name": "inventory.appliedFilters",
            "values": [
                "refreshData"
            ],
            "metaInformation": "stateSubscription"
        },
        {
            "name": "widgetInitialized",
            "values": [
                "refreshData"
            ],
            "metaInformation": "eventSubscription"
        },
        {
            "name": "transformation",
            "values": [
                "{ \"errors\": \"{{#? this.errors}}\", \"pageInfo\": \"{}\", \"totalCount\": [\"{{this.data.OpenSupplyOrders.totalCount}}\"], \"results\": [ { \"openSupplyOrdersCount\": \"{{this.data.OpenSupplyOrders.totalCount}}\" } ] }"
            ],
            "metaInformation": "widgetOption"
        },
        {
            "name": "state.empty.title",
            "values": [
                "No data"
            ],
            "metaInformation": "widgetOption"
        },
        {
            "name": "state.empty.body",
            "values": [
                "There is no business data to display"
            ],
            "metaInformation": "widgetOption"
        },
        {
            "name": "state.empty.link.label",
            "values": [
                "Learn more"
            ],
            "metaInformation": "widgetOption"
        },
        {
            "name": "state.empty.link.href.type",
            "values": [
                "NEW_WINDOW"
            ],
            "metaInformation": "widgetOption"
        },
        {
            "name": "state.empty.link.href.path",
            "values": [
                "https://www.ibm.com/docs/en/sscis?topic=troubleshooting-no-data-display"
            ],
            "metaInformation": "widgetOption"
        }
    ],
    "userConfigurations": [
        {
            "name": "chartType",
            "values": [
                "summary"
            ]
        }
    ],
    "adminConfigurations": []
}'
```  

</details>  


If you make a mistake, the widget can be deleted with the API:  
```  
curl --location --request DELETE 'https://api.ibm.com/supplychainui/run/na/api/v1/wms/widget_definitions/DATA_INVENTORY_KPI' \
--header 'x-ibm-client-Id: supplychainui-<INSERT_YOUR_TENANT_ID_HERE>' \
--header 'Authorization: Bearer <redacted>' \ 
```  

3. Now that we have a widget, we need to subscribe the widget to the tenant account.  A subscription entitles your tenant to use the widget.  This subscription will add the widget to the  `GET /entitlements` API.  The entitlements API call is used in the UI to fetch all widget definitions the tenant is allowed to use.  Subscriptions are used for widget migration scenarios not described in this tutorial.  They are also used for widget definition overrides, also not described in this tutorial. 

```  
curl --location --request POST 'https://api.ibm.com/supplychainui/run/na/api/v1/wms/subscriptions/subscribe' \
--header 'Content-Type: application/json' \
--header 'x-ibm-client-Id: supplychainui-<INSERT_YOUR_TENANT_ID_HERE>' \
--header 'Authorization: Bearer <redacted>' \ 
--data-raw '{
  "widgetDefinitionId": "DATA_INVENTORY_KPI",
  "state": "ACTIVE",
  "subscriptionConfig": [],
  "tenantId":"<INSERT_YOUR_TENANT_ID_HERE>"
}'
```  

4.  We will create a layout template in this step.  You can think of your layout template as a tab on the users dashboard.  The layout template contains 1 or more widgets.  We will make it the fifth tab `sequence:5.0` and call it `Custom`.  For this use case, make sure `type:Dashboard`.  One thing to note for future, when creating a layout template we use the `descriptions` attribute instead of the `description` attribute.  Some widgets reference the shared `all-tenants` tenant Id widget definitions, while all custom widgets are part of your tenant.  When referencing a shared widget at the `all-tenants` level, you need to specify the `all-tenants` tenandId and the `widgetDefinitionId`.  

<details>
  <summary>POST layout_templates</summary>     

```  
curl --location --request POST 'https://api.ibm.com/supplychainui/run/na/api/v1/wms/layout_templates' \
--header 'Content-Type: application/json' \
--header 'x-ibm-client-Id: supplychainui-<INSERT_YOUR_TENANT_ID_HERE>' \
--header 'Authorization: Bearer <redacted>' \ 
--data-raw '{
    "id": "custom_data_inventory",
    "offeringId": "SCO",
    "state": "ACTIVE",
    "sequence": 5.0,
    "tenantId":"<INSERT_YOUR_TENANT_ID_HERE>",
    "defaultLanguage":"en",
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
            "layoutId": "custom_data_inventory",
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
            "layoutId": "custom_data_inventory",
            "sequence": 2.0,
            "widgetDefinitionId": "DASHBOARD_ACTIVE_FILTERS",
            "name": "Dashboard active filters",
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
            "sequence": 1.0,
            "widgetDefinitionId": "DATA_INVENTORY_KPI",
            "name": "Data Inventory",
            "widgetProperties": {},
            "displayProperties": {
                "colSpan": "2",
                "rowSpan": "7",
                "xPos": "0",
                "yPos": "0",
                "chartType": "summary",
                "fullBodyWidget": "false",
                "enabled": "true",
                "section": "layout_body"
            }
        }
    ],

    "properties": [
        {
            "name": "breadcrumbEnabled",
            "values": [ "false" ]
        },
        {
            "name": "breadcrumbList",
            "metaInformation": "layoutOption",
            "values": [ "{\"label\": \"Dashboard\", \"routeName\": \"/\"}" ]
        },
        {
            "name": "timestampEnabled",
            "values": [ "false" ]
        },
        {
            "name": "ivAssistantEnabled",
            "metaInformation": "layoutOption",
            "values": [ "true" ]
        },
        {
            "name": "hideTitle",
            "metaInformation": "layoutOption",
            "values": [ "true" ]
        },
        {
            "name": "state.empty.title",
            "metaInformation": "layoutOption",
            "values": [ "No data" ]
        },
        {
            "name": "state.empty.body",
            "metaInformation": "layoutOption",
            "values": [ "There is no data to display" ]
        },
        {
            "name": "state.empty.image",
            "metaInformation": "layoutOption",
            "values": [ "dataEmpty" ]
        },
        {
            "name": "state.empty.link.label",
            "metaInformation": "layoutOption",
            "values": [ "Learn more" ]
        },
        {
            "name": "state.empty.link.href.type",
            "metaInformation": "layoutOption",
            "values": [ "NEW_WINDOW" ]
        },
        {
            "name": "state.empty.link.href.path",
            "metaInformation": "layoutOption",
            "values": [ "https://www.ibm.com/docs/en/sscis?topic=troubleshooting-no-data-display" ]
        }
    ],
    "version": 1
}'
```  
</details>  

     

## Step 2: Delete existing user layouts 

This step is **not** needed if you updated a layout_template and incremented the `version` number.  Incrementing the version number is mandatory for all users of the system to see updates.  If you wish to delete layouts manually for your specific user, follow these instructions.  

Above we created Layout Templates which are user agnostic.  The UI generates layouts from the templates.  A layout is a personalized dashboard tab.  It is possible that your user has some layouts already created under their name.  If they have personal layouts, we should delete them all so the layouts can be created fresh again.  Lets find all layouts: 

```  
curl --location --request GET 'https://api.ibm.com/supplychainui/run/na/api/v1/wms/layouts?type=Dashboard' \
--header 'Content-Type: application/json' \
--header 'x-ibm-client-Id: supplychainui-<INSERT_YOUR_TENANT_ID_HERE>' \
--header 'Authorization: Bearer <redacted>' 
```  

Take the `id` from all the layouts and delete them using the following api.  
```  
curl --location --request DELETE 'https://api.ibm.com/supplychainui/run/na/api/v1/wms/layouts/<INSERT_ID_HERE>' \
--header 'Content-Type: application/json' \
--header 'x-ibm-client-Id: supplychainui-<INSERT_YOUR_TENANT_ID_HERE>' \
--header 'Authorization: Bearer <redacted>'  
```  

Note:  Layouts are user specific.  So if your Postman user is different from your logged in user, then you may be deleting the wrong users layouts.  To fix this, copy the Bearer token from your Web Browser session and use that in Postman as your Bearer token.  

## Step 3: Test 

1. Log into https://www.supply-chain.ibm.com/ 
2. Click on the `Custom` tab and you should see your new tab and widget

<!--- ![new tab2](https://github.com/IBM/intelligence-suite-user-interface/blob/main/images/tutorial_newtab2.png) --->

# Related Topics

* [Recommended: Loading data by using CSV files](https://github.com/IBM/intelligence-suite/wiki/Loading-data-by-using-CSV-files) It is recommended that you use a flat file simple canonical CSV format for your data loads, so that your data is easy to build, consume, and initially load. CSV files are the recommended method because they can be used to efficiently set up demo data, daily data integration, and automated data loads for production data.

* [Exploring the data model](https://github.com/IBM/intelligence-suite/wiki/Exploring-the-data-model) The data model demonstrates the relationships between the data objects used by the Intelligence Suite. The data that you load is used to populate the Control Tower dashboards and details pages.

* [Data Import 101 Tutorial](https://github.com/IBM/intelligence-suite/wiki/Tutorial-Data-Import-101)

    Learn to import bulk data by creating import rules and by uploading object files to IBM Cloud Object Storage.

* [Data Import 102 Tutorial](https://github.com/IBM/intelligence-suite-data-platform/wiki/Tutorial-Data-Import-102)

    Learn to import bulk CSV data by creating import rules with transform and by uploading CSV object files to IBM Cloud Object Storage.