### Summary

In the case where a layout template includes a data table widget and an iframe widget, it is possible for the iframe widget to update its query params depending on which row is selected. 

To enable this, certain configurations are needed on the data table and iframe widgets.

### Configurations for data table

```

{
  "name": "enablePersistRowData",
  "values": ["true"],
  "metaInformation": "tableOption"
},
{
  "name": "persistRowDataScope",
  "values": [""], // optional, the scope we'll save it under in state, default is `selectedRowData`
  "metaInformation": "tableOption"
}

```

This option will persist the `id` of the clicked row to `subscribable.$shared.selectedRowData` (could be something other than selectedRowData if specified) in our store. For this option to work we need an `id` for every row (needs to be set in the transformation).

to clear the state when the widget is destroyed:

```
{
  "name": "widgetDestroyed",
  "values": ["clearStates"],
   "metaInformation": "eventSubscription"
},
{
  "name": "clearStates",
  "values": ["iframeQueryParam"], // this should be the name of the scope you want to clear.
  "metaInformation": "eventPayload"
}

```

it will be stored in state in the following structure: 

```

{
  subscribable: {
    $shared: {
     selectedRowData: { // could be something other than persistedRowData if specified
        id: '',
        rowData: {} // the values in the row
      }
    }
  }
}

```

### Configurations for iframe widget

```

{
  "name": "iframe.baseUrl",
  "values": ["UIHub"],
  "metaInformation": "widgetOption"
},
{
  "name": "iframe.path",
  "values": [""], // eg value: `/template/DEFAULT_INVENTORY_DETAIL_LAYOUT_TEMPLATE`
  "metaInformation": "widgetOption"
},
{
  "name": "iframe.queryParams",
  "values": [""], // eg value: `inventoryId={{ iframeQueryParam.id }}&hiddenLayoutSections=queue`
  "metaInformation": "widgetOption"
},
{
  "name": "iframe.token",
  "values": ["{{ token.raw }}"],
  "metaInformation": "widgetOption"
},
{
  "name": "iframe.cuiToken",
  "values": ["{{ cuiToken }}"],
  "metaInformation": "widgetOption"
},
{
  "name": "iframe.tenantId",
  "values": ["{{ tenantId }}"],
  "metaInformation": "widgetOption"
},
{
  "name": "iframe.offeringId",
  "values": ["{{ offeringId }}"],
  "metaInformation": "widgetOption"
},
{
  "name": "iframe.viewData",
  "values": ["{{ viewData }}"],
  "metaInformation": "widgetOption"
},
{
  "name": "token",
  "values": ["refreshOptions"],
  "metaInformation": "stateSubscription"
},
{
  "name": "cuiToken",
  "values": ["refreshOptions"],
  "metaInformation": "stateSubscription"
},
{
  "name": "iframeQueryParam", // this is the value we store in state when we click on a row, has to match the scope set in data table WD
  "values": ["refreshOptions"], // we refresh the iframe every time that value changes
  "metaInformation": "stateSubscription"
}

```

### Behavior

Clicking on any row within the data table will update the query param passed to the iframe widget. 

### Example: Data table with iframe widget

**Data table: Out of stock inventory**

Clicking on a row saves the Inventory object information under iframeQueryParam in the state. The id can be accessed with iframeQueryParam.id and any other attribute is under iframeQueryParam.rowData.

<details>

```

{
    "offeringId": "SCO",
    "id": "DATA_IFRAME_POC_TABLE",
    "state": "ACTIVE",
    "identifier": "DATA_IFRAME_POC_TABLE",
    "type": "Dashboard",
    "tenantId": "<TENANT_ID>",
    "createdDate": "2022-08-18T16:13:17.318Z",
    "createdBy": "samsmith@ibm.com",
    "lastModifiedDate": "2022-08-23T14:41:52.881Z",
    "lastModifiedBy": "samsmith@ibm.com",
    "path": "/api",
    "vendor": "IBM",
    "defaultLanguage": "en",
    "version": 1,
    "description": {
        "name": "Out of stock inventory - updaed -1",
        "language": "en",
        "description": "View out of stock inventory"
    },
    "devConfigurations": [
        {
            "name": "header.path",
            "values": [
                "/template/INVENTORY_OUT_OF_STOCK_VIEW_ALL_LAYOUT_TEMPLATE"
            ],
            "metaInformation": "widgetOption"
        },
        {
            "name": "header.type",
            "values": [
                "metric_header"
            ],
            "metaInformation": "widgetOption"
        },
        {
            "name": "header.title",
            "values": [
                "COMMON.OUT_OF_STOCK_INVENTORY"
            ],
            "metaInformation": "widgetOption"
        },
        {
            "name": "header.tooltip",
            "values": [
                "COMMON.OVERVIEW_INVENTORY_OUT_OF_STOCK.TOOLTIP"
            ],
            "metaInformation": "widgetOption"
        },
        {
            "name": "header.value",
            "values": [
                "{{ totalCount }}"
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
            "name": "colSpan",
            "values": [
                "2"
            ],
            "metaInformation": "widgetOption"
        },
        {
            "name": "rowSpan",
            "values": [
                "22"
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
            "name": "queries[0].processor",
            "values": [
                "EDGES"
            ],
            "metaInformation": "infohub.processor"
        },
        {
            "name": "queries[0].fields",
            "values": [
                "query OutOfStockInventory( $tenantId: String, $cursorId: String, $locationFilter: BooleanExp = { CONSTANT_VALUE: true }, $inventoryPlannerCoderFilter: BooleanExp = { CONSTANT_VALUE: true }, $categoryFilter: BooleanExp = { CONSTANT_VALUE: true }, $productStatusFilter: BooleanExp = { CONSTANT_VALUE: true }, $sortBy: String = \"product.name\", $sortOrder: SortOrder = ASC ) { OutOfStockInventory: businessObjects( advancedFilter: { AND: [ { LESS_EQUALS: [ { SELECT: \"quantity\", type: FLOAT }, { VALUE: \"0.0\", type: FLOAT } ] }, { EQUALS: [ { SELECT: \"inventoryType\", type: STRING}, {VALUE: \"PRODUCT\", type: STRING } ] }, $locationFilter, $inventoryPlannerCoderFilter, $categoryFilter, $productStatusFilter ] }, cursorParams: { after: $cursorId, first: 8, sort: { order: $sortOrder, fieldPath: $sortBy } }, hint: { viewId: \"graph\" }, simpleFilter: { tenantId: $tenantId, type: Inventory } ) { totalCount pageInfo { hasNextPage endCursor } edges { cursor object { ... on Inventory { id inventoryType plannerCode quantityBelowLowerThreshold inventoryParentType location { id locationIdentifier locationName locationType } product { id name status partNumber category { id name } } } } } } }"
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
            "name": "queries[0].variables.cursorId",
            "values": [
                "{{ cursorId }}"
            ],
            "metaInformation": "infohub.variable.dynamic"
        },
        {
            "name": "queries[0].variables.locationFilter",
            "values": [
                "{ \"EQUALS_ANY\": [ {\"SELECT\": \"location.id\", \"type\": \"STRING\" }, { \"VALUES\": {{ inventory.appliedFilters.Location.ids }}, \"type\": \"STRING\" } ] }"
            ],
            "metaInformation": "infohub.variable.dynamicExpr"
        },
        {
            "name": "queries[0].variables.inventoryPlannerCodeFilter",
            "values": [
                "{ \"EQUALS_ANY\": [ {\"SELECT\": \"plannerCode\", \"type\": \"STRING\" }, { \"VALUES\": {{ inventory.appliedFilters.PlannerCode.ids }}, \"type\": \"STRING\" } ] }"
            ],
            "metaInformation": "infohub.variable.dynamicExpr"
        },
        {
            "name": "queries[0].variables.categoryFilter",
            "values": [
                "{ \"EQUALS_ANY\": [ {\"SELECT\": \"product.category.id\", \"type\": \"STRING\" }, { \"VALUES\": {{ inventory.appliedFilters.Category.ids }}, \"type\": \"STRING\" } ] }"
            ],
            "metaInformation": "infohub.variable.dynamicExpr"
        },
        {
            "name": "queries[0].variables.productStatusFilter",
            "values": [
                "{ \"EQUALS_ANY\": [ {\"SELECT\": \"product.status\", \"type\": \"STRING\" }, { \"VALUES\": {{ inventory.appliedFilters.ProductStatus.ids }}, \"type\": \"STRING\" } ] }"
            ],
            "metaInformation": "infohub.variable.dynamicExpr"
        },
        {
            "name": "queries[0].variables.sortBy",
            "values": [
                "{{ OutOfStockInventory.sort.by }}"
            ],
            "metaInformation": "infohub.variable.dynamic"
        },
        {
            "name": "queries[0].variables.sortOrder",
            "values": [
                "{{ OutOfStockInventory.sort.order }}"
            ],
            "metaInformation": "infohub.variable.dynamic"
        },
        {
            "name": "columnSorted",
            "values": [
                "OutOfStockInventory"
            ],
            "metaInformation": "stateScope"
        },
        {
            "name": "OutOfStockInventory.sort",
            "values": [
                "refreshData",
                "refreshSavedState"
            ],
            "metaInformation": "stateSubscription"
        },
        {
            "name": "inventory.appliedFilters",
            "values": [
                "refreshData"
            ],
            "metaInformation": "stateSubscription"
        },
        {
            "name": "draggable",
            "values": [
                "true"
            ],
            "metaInformation": "widgetOption"
        },
        {
            "name": "horizontalScroll.enable",
            "values": [
                "false"
            ],
            "metaInformation": "tableOption"
        },
        {
            "name": "selectFirstRow",
            "values": [
                "true"
            ],
            "metaInformation": "tableOption"
        },
        {
            "name": "enableRowSelect",
            "values": [
                "true"
            ],
            "metaInformation": "tableOption"
        },
        {
            "name": "rowClicked",
            "values": [
                "drilldownRowData.row"
            ],
            "metaInformation": "stateScope"
        },
        {
            "name": "showFooter",
            "values": [
                "true"
            ],
            "metaInformation": "widgetOption"
        },
        {
            "name": "widget.footer.customTemplate",
            "values": [
                "linkTpl"
            ],
            "metaInformation": "widgetOption"
        },
        {
            "name": "widget.footer.label",
            "values": [
                "COMMON.VIEW_ALL"
            ],
            "metaInformation": "widgetOption"
        },
        {
            "name": "widget.footer.href.type",
            "values": [
                "LAYOUT_TEMPLATE"
            ],
            "metaInformation": "widgetOption"
        },
        {
            "name": "widget.footer.href.id",
            "values": [
                "INVENTORY_OUT_OF_STOCK_VIEW_ALL_LAYOUT_TEMPLATE"
            ],
            "metaInformation": "widgetOption"
        },
        {
            "name": "pagination.enable",
            "values": [
                "false"
            ],
            "metaInformation": "tableOption"
        },
        {
            "name": "selectableRow.enable",
            "values": [
                "true"
            ],
            "metaInformation": "tableOption"
        },
        {
            "name": "enablePersistRowData",
            "values": [
                "true"
            ],
            "metaInformation": "tableOption"
        },
        {
            "name": "persistRowDataScope",
            "values": [
                "iframeQueryParam"
            ],
            "metaInformation": "tableOption"
        },
        {
            "name": "stickyTableHeader",
            "values": [
                "false"
            ],
            "metaInformation": "tableOption"
        },
        {
            "name": "stripes",
            "values": [
                "false"
            ],
            "metaInformation": "tableOption"
        },
        {
            "name": "configurable",
            "values": [
                "false"
            ],
            "metaInformation": "tableOption"
        },
        {
            "name": "columns[0].cell.label",
            "values": [
                "{{ product.partNumber }}"
            ],
            "metaInformation": "tableColumn"
        },
        {
            "name": "columns[0].header.label",
            "values": [
                "INVENTORY.PRODUCT.ID"
            ],
            "metaInformation": "tableColumn"
        },
        {
            "name": "columns[0].sortable",
            "values": [
                "false"
            ],
            "metaInformation": "tableColumn"
        },
        {
            "name": "columns[0].cell.customTemplate",
            "values": [
                "linkTpl"
            ],
            "metaInformation": "tableColumn"
        },
        {
            "name": "columns[0].cell.href.type",
            "values": [
                "LAYOUT_TEMPLATE"
            ],
            "metaInformation": "tableColumn"
        },
        {
            "name": "columns[0].cell.href.id",
            "values": [
                "DEFAULT_INVENTORY_DETAIL_LAYOUT_TEMPLATE"
            ],
            "metaInformation": "tableColumn"
        },
        {
            "name": "columns[0].cell.href.params",
            "values": [
                "inventoryId={{ id }},hiddenLayoutSections=queue"
            ],
            "metaInformation": "tableColumn"
        },
        {
            "name": "columns[0].hidden",
            "values": [
                "false"
            ],
            "metaInformation": "tableColumn"
        },
        {
            "name": "columns[0].sequence",
            "values": [
                "0"
            ],
            "metaInformation": "tableColumn"
        },
        {
            "name": "columns[1].cell.label",
            "values": [
                "{{ product.name }}"
            ],
            "metaInformation": "tableColumn"
        },
        {
            "name": "columns[1].header.label",
            "values": [
                "INVENTORY.PRODUCT.NAME"
            ],
            "metaInformation": "tableColumn"
        },
        {
            "name": "columns[1].sortable",
            "values": [
                "false"
            ],
            "metaInformation": "tableColumn"
        },
        {
            "name": "columns[1].cell.customTemplate",
            "values": [
                "textTpl"
            ],
            "metaInformation": "tableColumn"
        },
        {
            "name": "columns[1].hidden",
            "values": [
                "false"
            ],
            "metaInformation": "tableColumn"
        },
        {
            "name": "columns[1].sequence",
            "values": [
                "1"
            ],
            "metaInformation": "tableColumn"
        },
        {
            "name": "columns[2].cell.label",
            "values": [
                "{{ location.locationName }}"
            ],
            "metaInformation": "tableColumn"
        },
        {
            "name": "columns[2].header.label",
            "values": [
                "COMMON.LOCATION"
            ],
            "metaInformation": "tableColumn"
        },
        {
            "name": "columns[2].sortable",
            "values": [
                "true"
            ],
            "metaInformation": "tableColumn"
        },
        {
            "name": "columns[2].cell.customTemplate",
            "values": [
                "textTpl"
            ],
            "metaInformation": "tableColumn"
        },
        {
            "name": "columns[2].hidden",
            "values": [
                "false"
            ],
            "metaInformation": "tableColumn"
        },
        {
            "name": "columns[2].sequence",
            "values": [
                "2"
            ],
            "metaInformation": "tableColumn"
        },
        {
            "name": "columns[3].cell.label",
            "values": [
                "{{ quantityBelowLowerThreshold }}"
            ],
            "metaInformation": "tableColumn"
        },
        {
            "name": "columns[3].header.label",
            "values": [
                "INVENTORY.LOW_QUANTITY"
            ],
            "metaInformation": "tableColumn"
        },
        {
            "name": "columns[3].sortable",
            "values": [
                "false"
            ],
            "metaInformation": "tableColumn"
        },
        {
            "name": "columns[3].cell.customTemplate",
            "values": [
                "numberTpl"
            ],
            "metaInformation": "tableColumn"
        },
        {
            "name": "columns[3].hidden",
            "values": [
                "false"
            ],
            "metaInformation": "tableColumn"
        },
        {
            "name": "columns[3].sequence",
            "values": [
                "3"
            ],
            "metaInformation": "tableColumn"
        },
        {
            "name": "widgetDestroyed",
            "values": [
                "clearStates"
            ],
            "metaInformation": "eventSubscription"
        },
        {
            "name": "clearStates",
            "values": [
                "iframeQueryParam"
            ],
            "metaInformation": "eventPayload"
        },
        {
            "name": "widgetInitialized",
            "values": [
                "loadState",
                "refreshData"
            ],
            "metaInformation": "eventSubscription"
        },
        {
            "name": "transformation",
            "values": [
                "{ \"errors\": \"{{#? this.errors}}\", \"pageInfo\": \"{{this.data.OutOfStockInventory.pageInfo}}\", \"totalCount\": \"{{this.data.OutOfStockInventory.totalCount}}\", \"results\": { \"{{#each this.data.OutOfStockInventory.edges}}\": { \"cursor\": \"{{this.cursor}}\", \"id\": \"{{this.object.id}}\", \"quantityBelowLowerThreshold\": \"{{this.object.quantityBelowLowerThreshold}}\", \"location\": \"{{this.object.location}}\", \"product\": \"{{this.object.product}}\" } } }"
            ],
            "metaInformation": "widgetOption"
        },
        {
            "name": "state.empty.title",
            "values": [
                "COMMON.EMPTY_TITLE"
            ],
            "metaInformation": "widgetOption"
        },
        {
            "name": "state.empty.body",
            "values": [
                "COMMON.EMPTY_BODY"
            ],
            "metaInformation": "widgetOption"
        },
        {
            "name": "state.empty.link.label",
            "values": [
                "COMMON.EMPTY_LINK_LABEL"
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
                "data_table"
            ]
        }
    ],
    "adminConfigurations": []
}

```

</details>

**Iframe widget: Showing Inventory detail page.**

Only the id is being used but both the inventory id and inventory.product.partNumber are being passed.


<details>

```

{
    "id": "POC_IFRAME",
    "state": "ACTIVE",
    "path": "/api",
    "vendor": "IBM",
    "defaultLanguage": "en",
    "description": {
        "name": "Work Queue Items Additional Details",
        "language": "en",
        "description": "Work Queue Items Additional Details"
    },
    "devConfigurations": [
        {
            "name": "businessObject",
            "values": [
                "refreshOptions"
            ],
            "metaInformation": "stateSubscription"
        },
        {
            "name": "iframe.baseUrl",
            "values": [
                "UIHub"
            ],
            "metaInformation": "widgetOption"
        },
        {
            "name": "iframe.path",
            "values": [
                "/template/DEFAULT_INVENTORY_DETAIL_LAYOUT_TEMPLATE"
            ],
            "metaInformation": "widgetOption"
        },
        {
            "name": "iframe.queryParams",
            "values": [
                "inventoryId={{ iframeQueryParam.id }}&inventoryOther={{ iframeQueryParam.rowData.product.partNumber }}&hiddenLayoutSections=queue"
            ],
            "metaInformation": "widgetOption"
        },
        {
            "name": "iframe.token",
            "values": [
                "{{ token.raw }}"
            ],
            "metaInformation": "widgetOption"
        },
        {
            "name": "iframe.cuiToken",
            "values": [
                "{{ cuiToken }}"
            ],
            "metaInformation": "widgetOption"
        },
        {
            "name": "iframe.tenantId",
            "values": [
                "{{ tenantId }}"
            ],
            "metaInformation": "widgetOption"
        },
        {
            "name": "iframe.offeringId",
            "values": [
                "{{ offeringId }}"
            ],
            "metaInformation": "widgetOption"
        },
        {
            "name": "iframe.viewData",
            "values": [
                "{{ viewData }}"
            ],
            "metaInformation": "widgetOption"
        },
        {
            "name": "token",
            "values": [
                "refreshOptions"
            ],
            "metaInformation": "stateSubscription"
        },
        {
            "name": "cuiToken",
            "values": [
                "refreshOptions"
            ],
            "metaInformation": "stateSubscription"
        },
        {
            "name": "iframeQueryParam",
            "values": [
                "refreshOptions"
            ],
            "metaInformation": "stateSubscription"
        },
        {
            "name": "transformation",
            "values": [
                "{\"errors\":\"{{#? this.errors}}\"}"
            ],
            "metaInformation": "widgetOption"
        }
    ],
    "userConfigurations": [
        {
            "name": "chartType",
            "values": [
                "iframe"
            ]
        }
    ],
    "adminConfigurations": []
}

```

</details>

Final result

![Screen Shot 2022-08-18 at 4 20 41 PM](https://media.github.ibm.com/user/110770/files/cfd37400-1f11-11ed-8e87-086836420205)
![Screen Shot 2022-08-18 at 4 20 51 PM](https://media.github.ibm.com/user/110770/files/cfd37400-1f11-11ed-855e-cd51e2ffc3b1)


# Related Topics

* [Recommended: Loading data by using CSV files](https://github.com/IBM/intelligence-suite/wiki/Loading-data-by-using-CSV-files) It is recommended that you use a flat file simple canonical CSV format for your data loads, so that your data is easy to build, consume, and initially load. CSV files are the recommended method because they can be used to efficiently set up demo data, daily data integration, and automated data loads for production data.

* [Exploring the data model](https://github.com/IBM/intelligence-suite/wiki/Exploring-the-data-model) The data model demonstrates the relationships between the data objects used by the Intelligence Suite. The data that you load is used to populate the Control Tower dashboards and details pages.

* [Data Import 101 Tutorial](https://github.com/IBM/intelligence-suite/wiki/Tutorial-Data-Import-101)

    Learn to import bulk data by creating import rules and by uploading object files to IBM Cloud Object Storage.

* [Data Import 102 Tutorial](https://github.com/IBM/intelligence-suite-data-platform/wiki/Tutorial-Data-Import-102)

    Learn to import bulk CSV data by creating import rules with transform and by uploading CSV object files to IBM Cloud Object Storage.