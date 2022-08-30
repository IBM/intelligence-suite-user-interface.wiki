# Overview
1. [Layout template](#Layout-template)
1. [Layout](#Layout)
1. [Card/Widget](#Widget)
1. [Subscription](#Subscription)
1. [Entitlement](#Entitlement)
1. [Widget Management Server](#Widget-Management-Server)
1. [Data explorer](#Data-explorer)

# Layout Template

To begin development, it is important to know that each page is based off of a layout template. This is a configuration that lives in our back-end widget management service (WMS). It specifies such attributes as: 

1. what the id of the page is (_id_)
1. what the page will represent (_type_)
1. in what order the tab will show up (if type is Dashboard - _sequence_)
1. which widgets are included as part of this page (_widgets_)
1. which widgets will be enabled on the page (widgets - _enabled_)
1. where those widgets will show up (widgets - _section_)
1. what kind of widget will show up (widgets - _chartType_)
1. in what order those widgets will show up (widgets - _sequence_)
1. if breadcrumb feature will show up (properties - _breadcrumbEnabled_)
1. breadcrumb path (properties - _breadcrumbList_)
1. if title will be hidden  (properties - _hideTitle_)
1. if timestamp feature is enabled (properties - _timestampEnabled_)
1. if the page has accordion sections (_accordions[X]…_) 

 It is important to note that layout templates have different types. These types refer to what kind of page is being shown. Layout templates of type Dashboard will show up as a tab under Dashboards like so:

![](https://github.com/IBM/intelligence-suite-user-interface/raw/main/images/home1.png)


<details>
<summary> Example configuration of the Inventory tab with one card </summary>

```
{
  "id": "inventory_tab",
  "offeringId": "SCO",
  "state": "ACTIVE",
  "sequence": 2.0,
  "tenantId": "<tenant_id>",
  "type": "Dashboard",
  "createdDate": "2020-11-12T05:33:18.986Z",
  "creator": "samsmith@ibm.com",
  "lastModifiedDate": "2020-11-12T05:33:18.986Z",
  "lastModifiedBy": "samsmith@ibm.com",
  "widgets": [
    {
      "id": "INVENTORY_APPROACHING_OOS",
      "layoutId": "inventory_tab",
      "sequence": 0,
      "widgetDefinitionId": "INVENTORY_APPROACHING_OOS",
      "name": "Inventory approaching out of stock",
      "creator": "samsmith@ibm.com",
      "createdDate": "2020-11-12T05:33:19.003Z",
      "parentWidgetId": null,
      "widgetProperties": {},
      "displayProperties": {
        "colSpan": "2",
        "rowSpan": "22",
        "xPos": "0",
        "yPos": "22",
        "chartType": "data_table",
        "fullBodyWidget": "false",
        "enabled": "true",
        "section": "layout_body"
      }
    }
  ],
  "defaultLanguage": "en",
  "descriptions": {
    "en": {
      "name": "COMMON.INVENTORY",
      "language": "en",
      "description": "Default inventory Dashboard"
    }
  },
  "properties": [
    {
      "name": "breadcrumbEnabled",
      "values": ["true"],
      "metaInformation": "layoutOption"
    },
    {
      "name": "breadcrumbList",
      "values": ["{\"label\": \"COMMON.DASHBOARD\", \"routeName\": \"/\"}"],
      "metaInformation": "layoutOption"
    },
    {
      "name": "timestampEnabled",
      "values": ["false"],
      "metaInformation": "layoutOption"
    },
    {
      "name": "ivAssistantEnabled",
      "values": ["true"],
      "metaInformation": "layoutOption"
    },
    {
      "name": "hideTitle",
      "values": ["true"],
      "metaInformation": "layoutOption"
    },
    {
      "name": "state.empty.title",
      "values": ["COMMON.EMPTY_TITLE"],
      "metaInformation": "layoutOption"
    },
    {
      "name": "state.empty.body",
      "metaInformation": "layoutOption",
      "values": ["COMMON.EMPTY_BODY"]
    },
    {
      "name": "state.empty.image",
      "metaInformation": "layoutOption",
      "values": ["dataEmpty"]
    },
    {
      "name": "state.empty.link.label",
      "values": ["COMMON.EMPTY_LINK_LABEL"],
      "metaInformation": "layoutOption"
    },
    {
      "name": "state.empty.link.href.type",
      "values": ["NEW_WINDOW"],
      "metaInformation": "layoutOption"
    },
    {
      "name": "state.empty.link.href.path",
      "values": [
        "https://www.ibm.com/docs/en/sscis?topic=troubleshooting-no-data-display"
      ],
      "metaInformation": "layoutOption"
    }
  ],
  "version": 1
}
```

</details>

All other layout template types such as "View_All_Layout" will not show up as tabs and instead represent a detail page that will be linked to within widgets. 

<details>

<summary> Example configuration of inventory approaching OOS view all layout template </summary>

```
{
  "id": "inventory_approaching_oos_view_all",
  "offeringId": "SCO",
  "state": "ACTIVE",
  "sequence": 0,
  "tenantId": "<tenant_id>",
  "type": "View_All_Layout",
  "createdDate": "2020-09-15T15:04:40.270Z",
  "creator": "samsmith@ibm.com",
  "lastModifiedDate": "2020-08-12T15:04:40.270Z",
  "lastModifiedBy": "samsmith@ibm.com",
  "widgets": [
    {
      "id": "INVENTORY_APPROACHING_OOS_VIEW_ALL",
      "layoutId": "inventory_approaching_oos_view_all",
      "sequence": 0,
      "widgetDefinitionId": "INVENTORY_APPROACHING_OOS_VIEW_ALL",
      "name": "Inventory approaching oos",
      "creator": "samsmith@ibm.com",
      "createdDate": "2020-09-15T19:58:22.154Z",
      "parentWidgetId": null,
      "widgetProperties": {},
      "displayProperties": {
        "xPos": "0",
        "yPos": "0",
        "rowSpan": "41",
        "colSpan": "4",
        "chartType": "data_table",
        "fullBodyWidget": "true",
        "enabled": "true",
        "section": "layout_body"
      }
    }
  ],
  "defaultLanguage": "en",
  "descriptions": {
    "en": {
      "name": "COMMON.INVENTORY_AOOS",
      "language": "en",
      "description": "Default Inventory approaching out of stock view all drilldown"
    }
  },
  "properties": [
    {
      "name": "breadcrumbEnabled",
      "values": [true],
      "metaInformation": "layoutOption"
    },
    {
      "name": "breadcrumbList",
      "values": [
        "{\"label\": \"COMMON.INVENTORY_AOOS\", \"routeName\": \"inventory_approaching_oos_view_all\"}"
      ],
      "metaInformation": "layoutOption"
    },
    {
      "name": "timestampEnabled",
      "values": [false],
      "metaInformation": "layoutOption"
    },
    {
      "name": "ivAssistantEnabled",
      "values": [true],
      "metaInformation": "layoutOption"
    },
    {
      "name": "state.empty.title",
      "values": ["COMMON.EMPTY_TITLE"],
      "metaInformation": "layoutOption"
    },
    {
      "name": "state.empty.body",
      "metaInformation": "layoutOption",
      "values": ["COMMON.EMPTY_BODY"]
    },
    {
      "name": "state.empty.image",
      "metaInformation": "layoutOption",
      "values": ["dataEmpty"]
    },
    {
      "name": "state.empty.link.label",
      "values": ["COMMON.EMPTY_LINK_LABEL"],
      "metaInformation": "layoutOption"
    },
    {
      "name": "state.empty.link.href.type",
      "values": ["NEW_WINDOW"],
      "metaInformation": "layoutOption"
    },
    {
      "name": "state.empty.link.href.path",
      "values": [
        "https://www.ibm.com/docs/en/sscis?topic=troubleshooting-no-data-display"
      ],
      "metaInformation": "layoutOption"
    }
  ],
  "version": 1
}
```

</details>


# Layout

A layout refers to the user-specific configurations of a page based off of a layout template. For example, on the Dashboards left navigation tab, each tab is a user layout ("Overview", "Inventory", etc.) so that, if a user moves the widgets there around, they will see that specific card placement persisted for themselves alone. 

# Widget

Each page is made up of one or more cards, which are referred to on the backend as a "widget". These cards display information to the user in a variety of different formats. Each card is based off of a widget definition config file, which outlines what the properties of a card are. The main properties of a widget definition are:

1. offeringId the widget definition is under (_offeringId_)
1. widget definition id of this widget (_id_)
1. whether this widget is active or inactive (_state_)
1. an identifier - should match id (_identifier_)
1. what type of page this widget will appear on (_type_). For more information, see [Widget Types](https://github.com/IBM/intelligence-suite-user-interface/wiki/Widget-Types).
1. tenantId the widget definition is under (_tenantId_)
1. date this widget was created (_createdDate_)
1. who created this widget (_createdBy_)
1. when was this widget last modified (_lastModifiedDate_)
1. who last modified this widget (_lastModifiedBy_)
1. path of this widget - always /api (_path_)
1. vendor - always IBM currently (_vendor_)
1. default language (_defaultLanguage_)
1. version number (_version)
1. description of what the widget is (_descriptions_)
1. display properties (_devConfigurations_)
1. type of widget (userConfigurations - _chartType_)
1. any adminConfigurations, not currently being used (_adminConfigurations_)

The type of devConfigurations for a card depends on its chartType. For more information on card display properties, see [Widget Definition Properties](https://github.com/IBM/intelligence-suite-user-interface/wiki/Widget-Definition-Properties).

An example widget definition for the table card INVENTORY_APPROACHING_OOS_VIEW_ALL is as follows:

<details>

```
{
  "offeringId": "test_offeringId",
  "id": "INVENTORY_APPROACHING_OOS_VIEW_ALL",
  "state": "ACTIVE",
  "identifier": "INVENTORY_APPROACHING_OOS_VIEW_ALL",
  "type": "Dashboard_Widget",
  "tenantId": "test_tenantId",
  "createdDate": "2020-06-18T20:07:11.554Z",
  "createdBy": "samsmith@ibm.com",
  "lastModifiedDate": "2020-06-25T17:02:25.585Z",
  "lastModifiedBy": "samsmith@ibm.com",
  "path": "/api",
  "vendor": "IBM",
  "defaultLanguage": "en",
  "version": 1,
  "descriptions": {
    "en": {
      "name": "Inventory approaching out of stock",
      "language": "en",
      "description": "View inventory approaching out of stock"
    }
  },
  "devConfigurations": [
    {
      "name": "header.type",
      "values": ["metric_header"],
      "metaInformation": "widgetOption"
    },
    {
      "name": "header.title",
      "values": ["Inventory approaching out of stock"],
      "metaInformation": "widgetOption"
    },
    {
      "name": "header.value",
      "values": ["{{ totalCount }}"],
      "metaInformation": "widgetOption"
    },
    { "name": "colSpan", "values": ["2"], "metaInformation": "widgetOption" },
    { "name": "rowSpan", "values": ["2"], "metaInformation": "widgetOption" },
    {
      "name": "resizeToContent",
      "values": ["true"],
      "metaInformation": "widgetOption"
    },
    { "name": "data.service", "values": ["infohub"] },
    {
      "name": "queries[0].processor",
      "values": ["EDGES"],
      "metaInformation": "infohub.processor"
    },
    {
      "name": "queries[0].fields",
      "values": [
        "query InventoryApproachingOOSList($tenantId: String, $cursorId: String, $pageLength: Int, $locationGroupFilter: BooleanExp = { CONSTANT_VALUE: true }, $categoryFilter: BooleanExp = { CONSTANT_VALUE: true } $productStatusFilter: BooleanExp = { CONSTANT_VALUE: true } $sortBy: String = \"quantityBelowLowerThreshold\" $sortOrder: SortOrder = DESC) { inventoryApproachingOOS:businessObjects( advancedFilter: { AND: [ { GREATER_THAN: [ { SELECT: \"quantityBelowLowerThreshold\", type: INT } { type: INT, VALUE: \"0\" } ] } { EQUALS: [{ SELECT: \"class\", type: STRING }, { type: STRING, VALUE: \"NEW\" }] } { EQUALS: [ { SELECT: \"segment\", type: STRING } { type: STRING, VALUE: \"UNSEGMENTED\" } ] } { EQUALS: [ { SELECT: \"inventoryParentType\", type: STRING } { type: STRING, VALUE: \"ONHAND\" } ] } $locationGroupFilter $categoryFilter $productStatusFilter ] } cursorParams: { after: $cursorId first: $pageLength sort: { fieldPath: $sortBy, order: $sortOrder } } hint: { viewId: \"inventoryflow\" } simpleFilter: { tenantId: $tenantId, type: Inventory } ) { totalCount pageInfo { hasNextPage endCursor } edges { cursor object { ... on Inventory { id product { id partNumber name value } location { id locationIdentifier locationName locationType } quantityBelowLowerThreshold daysOfSupply daysOfSupplyTarget expectedLeadTime class segment inventoryParentType quantity quantityUnits velocityCode } } } } }"
      ],
      "metaInformation": "infohub.fields"
    },
    {
      "name": "queries[0].variables.tenantId",
      "values": ["{{ tenantId }}"],
      "metaInformation": "infohub.variable.dynamic"
    },
    {
      "name": "queries[0].variables.sortBy",
      "values": ["{{ approachingOOSViewAll.sort.by }}"],
      "metaInformation": "infohub.variable.dynamic"
    },
    {
      "name": "queries[0].variables.sortOrder",
      "values": ["{{ approachingOOSViewAll.sort.order }}"],
      "metaInformation": "infohub.variable.dynamic"
    },
    {
      "name": "queries[0].variables.cursorId",
      "values": ["{{ cursorId }}"],
      "metaInformation": "infohub.variable.dynamic"
    },
    {
      "name": "queries[0].variables.pageLength",
      "values": ["{{ ApproachingOOS.pageLength }}"],
      "metaInformation": "infohub.variable.dynamic"
    },
    {
      "name": "queries[0].variables.locationGroupFilter",
      "values": [
        "{ \"EQUALS_ANY\": [ {\"SELECT\": \"location.locationGroups.id\", \"type\": \"STRING\" }, { \"VALUES\": {{ hubFilter.appliedFilters.DistributionGroup.ids }}, \"type\": \"STRING\" } ] }"
      ],
      "metaInformation": "infohub.variable.dynamicExpr"
    },
    {
      "name": "queries[0].variables.categoryFilter",
      "values": [
        "{ \"EQUALS_ANY\": [ {\"SELECT\": \"product.category.id\", \"type\": \"STRING\" }, { \"VALUES\": {{ hubFilter.appliedFilters.Category.ids }}, \"type\": \"STRING\" } ] }"
      ],
      "metaInformation": "infohub.variable.dynamicExpr"
    },
    {
      "name": "queries[0].variables.productStatusFilter",
      "values": [
        "{ \"EQUALS_ANY\": [ {\"SELECT\": \"product.status\", \"type\": \"STRING\" }, { \"VALUES\": {{ hubFilter.appliedFilters.ProductStatus.ids }}, \"type\": \"STRING\" } ] }"
      ],
      "metaInformation": "infohub.variable.dynamicExpr"
    },
    {
      "name": "columnSorted",
      "values": ["approachingOOSViewAll"],
      "metaInformation": "stateScope"
    },
    {
      "name": "approachingOOSViewAll.sort",
      "values": ["refreshData", "refreshSavedState"],
      "metaInformation": "stateSubscription"
    },
    {
      "name": "hubFilter.appliedFilters",
      "values": ["refreshData"],
      "metaInformation": "stateSubscription"
    },
    {
      "name": "pageChanged",
      "values": ["ApproachingOOS"],
      "metaInformation": "stateScope"
    },
    {
      "name": "ApproachingOOS.page",
      "values": ["refreshData"],
      "metaInformation": "stateSubscription"
    },
    {
      "name": "ApproachingOOS.pageLength",
      "values": ["refreshData"],
      "metaInformation": "stateSubscription"
    },
    {
      "name": "draggable",
      "values": ["false"],
      "metaInformation": "widgetOption"
    },
    {
      "name": "showFooter",
      "values": ["false"],
      "metaInformation": "tableOption"
    },
    {
      "name": "pagination.enable",
      "values": [true],
      "metaInformation": "tableOption"
    },
    {
      "name": "pageInput.enable",
      "values": [true],
      "metaInformation": "tableOption"
    },
    {
      "name": "horizontalScroll.enable",
      "values": [true],
      "metaInformation": "tableOption"
    },
    {
      "name": "selectableRow.enable",
      "values": [false],
      "metaInformation": "tableOption"
    },
    {
      "name": "stickyTableHeader",
      "values": [false],
      "metaInformation": "tableOption"
    },
    { "name": "stripes", "values": [false], "metaInformation": "tableOption" },
    {
      "name": "configurable",
      "values": [false],
      "metaInformation": "tableOption"
    },
    {
      "name": "multiLevelHeaders.maxNumberOfHeaderRows",
      "values": [2],
      "metaInformation": "tableOption"
    },
    {
      "name": "columns[0].cell.label",
      "values": ["{{ product.partNumber }}"],
      "metaInformation": "tableColumn"
    },
    {
      "name": "columns[0].headers[0].label",
      "values": ["SKU"],
      "metaInformation": "tableColumn"
    },
    {
      "name": "columns[0].headers[1].label",
      "values": ["ID"],
      "metaInformation": "tableColumn"
    },
    {
      "name": "columns[0].sortable",
      "values": [false],
      "metaInformation": "tableColumn"
    },
    {
      "name": "columns[0].cell.customTemplate",
      "values": ["linkTpl"],
      "metaInformation": "tableColumn"
    },
    {
      "name": "columns[0].cell.href.type",
      "values": ["CUI_SHELL"],
      "metaInformation": "tableColumn"
    },
    {
      "name": "columns[0].cell.href.path",
      "values": ["/inventory-hub/inventory/sku"],
      "metaInformation": "tableColumn"
    },
    {
      "name": "columns[0].cell.href.params",
      "values": [
        "productId={{ product.partNumber }},UOM={{ quantityUnits }},productClass={{ class }},nodes={{ location.locationIdentifier }}"
      ],
      "metaInformation": "tableColumn"
    },
    {
      "name": "columns[0].hidden",
      "values": [false],
      "metaInformation": "tableColumn"
    },
    {
      "name": "columns[0].sequence",
      "values": [0],
      "metaInformation": "tableColumn"
    },
    {
      "name": "columns[1].cell.label",
      "values": ["{{ product.name }}"],
      "metaInformation": "tableColumn"
    },
    {
      "name": "columns[1].headers[0].label",
      "values": ["SKU"],
      "metaInformation": "tableColumn"
    },
    {
      "name": "columns[1].headers[1].label",
      "values": ["Name"],
      "metaInformation": "tableColumn"
    },
    {
      "name": "columns[1].sortable",
      "values": [false],
      "metaInformation": "tableColumn"
    },
    {
      "name": "columns[1].cell.customTemplate",
      "values": ["textTpl"],
      "metaInformation": "tableColumn"
    },
    {
      "name": "columns[1].hidden",
      "values": [false],
      "metaInformation": "tableColumn"
    },
    {
      "name": "columns[1].sequence",
      "values": [1],
      "metaInformation": "tableColumn"
    },
    {
      "name": "columns[2].cell.label",
      "values": ["{{ product.value }}"],
      "metaInformation": "tableColumn"
    },
    {
      "name": "columns[2].headers[0].label",
      "values": ["SKU"],
      "metaInformation": "tableColumn"
    },
    {
      "name": "columns[2].headers[1].label",
      "values": ["Value"],
      "metaInformation": "tableColumn"
    },
    {
      "name": "columns[2].sortable",
      "values": [true],
      "metaInformation": "tableColumn"
    },
    {
      "name": "columns[2].cell.customTemplate",
      "values": ["textTpl"],
      "metaInformation": "tableColumn"
    },
    {
      "name": "columns[2].hidden",
      "values": [false],
      "metaInformation": "tableColumn"
    },
    {
      "name": "columns[2].sequence",
      "values": [2],
      "metaInformation": "tableColumn"
    },
    {
      "name": "columns[3].cell.label",
      "values": ["{{ class }}"],
      "metaInformation": "tableColumn"
    },
    {
      "name": "columns[3].headers[0].label",
      "values": ["SKU"],
      "metaInformation": "tableColumn"
    },
    {
      "name": "columns[3].headers[1].label",
      "values": ["Classification"],
      "metaInformation": "tableColumn"
    },
    {
      "name": "columns[3].sortable",
      "values": [true],
      "metaInformation": "tableColumn"
    },
    {
      "name": "columns[3].cell.customTemplate",
      "values": ["textTpl"],
      "metaInformation": "tableColumn"
    },
    {
      "name": "columns[3].hidden",
      "values": [false],
      "metaInformation": "tableColumn"
    },
    {
      "name": "columns[3].sequence",
      "values": [3],
      "metaInformation": "tableColumn"
    },
    {
      "name": "columns[4].cell.label",
      "values": ["{{ location.locationIdentifier }}"],
      "metaInformation": "tableColumn"
    },
    {
      "name": "columns[4].headers[0].label",
      "values": ["Location"],
      "metaInformation": "tableColumn"
    },
    {
      "name": "columns[4].headers[1].label",
      "values": ["ID"],
      "metaInformation": "tableColumn"
    },
    {
      "name": "columns[4].sortable",
      "values": [false],
      "metaInformation": "tableColumn"
    },
    {
      "name": "columns[4].cell.customTemplate",
      "values": ["textTpl"],
      "metaInformation": "tableColumn"
    },
    {
      "name": "columns[4].hidden",
      "values": [false],
      "metaInformation": "tableColumn"
    },
    {
      "name": "columns[4].sequence",
      "values": [4],
      "metaInformation": "tableColumn"
    },
    {
      "name": "columns[5].cell.label",
      "values": ["{{ location.locationName }}"],
      "metaInformation": "tableColumn"
    },
    {
      "name": "columns[5].headers[0].label",
      "values": ["Location"],
      "metaInformation": "tableColumn"
    },
    {
      "name": "columns[5].headers[1].label",
      "values": ["Name"],
      "metaInformation": "tableColumn"
    },
    {
      "name": "columns[5].sortable",
      "values": [false],
      "metaInformation": "tableColumn"
    },
    {
      "name": "columns[5].cell.customTemplate",
      "values": ["textTpl"],
      "metaInformation": "tableColumn"
    },
    {
      "name": "columns[5].hidden",
      "values": [false],
      "metaInformation": "tableColumn"
    },
    {
      "name": "columns[5].sequence",
      "values": [5],
      "metaInformation": "tableColumn"
    },
    {
      "name": "columns[6].cell.label",
      "values": ["{{ location.locationType }}"],
      "metaInformation": "tableColumn"
    },
    {
      "name": "columns[6].headers[0].label",
      "values": ["Location"],
      "metaInformation": "tableColumn"
    },
    {
      "name": "columns[6].headers[1].label",
      "values": ["Type"],
      "metaInformation": "tableColumn"
    },
    {
      "name": "columns[6].sortable",
      "values": [false],
      "metaInformation": "tableColumn"
    },
    {
      "name": "columns[6].cell.customTemplate",
      "values": ["textTpl"],
      "metaInformation": "tableColumn"
    },
    {
      "name": "columns[6].hidden",
      "values": [false],
      "metaInformation": "tableColumn"
    },
    {
      "name": "columns[6].sequence",
      "values": [6],
      "metaInformation": "tableColumn"
    },
    {
      "name": "columns[7].cell.label",
      "values": ["{{ quantityBelowLowerThreshold }}"],
      "metaInformation": "tableColumn"
    },
    {
      "name": "columns[7].header.label",
      "values": ["Low quantity"],
      "metaInformation": "tableColumn"
    },
    {
      "name": "columns[7].sortable",
      "values": [true],
      "metaInformation": "tableColumn"
    },
    {
      "name": "columns[7].cell.customTemplate",
      "values": ["numberTpl"],
      "metaInformation": "tableColumn"
    },
    {
      "name": "columns[7].hidden",
      "values": [false],
      "metaInformation": "tableColumn"
    },
    {
      "name": "columns[7].sequence",
      "values": [7],
      "metaInformation": "tableColumn"
    },
    {
      "name": "columns[8].cell.label",
      "values": ["{{ daysOfSupply }}"],
      "metaInformation": "tableColumn"
    },
    {
      "name": "columns[8].header.label",
      "values": ["Days of Supply"],
      "metaInformation": "tableColumn"
    },
    {
      "name": "columns[8].sortable",
      "values": [true],
      "metaInformation": "tableColumn"
    },
    {
      "name": "columns[8].threshold",
      "values": [365],
      "metaInformation": "tableColumn"
    },
    {
      "name": "columns[8].cell.customTemplate",
      "values": ["numberTpl"],
      "metaInformation": "tableColumn"
    },
    {
      "name": "columns[8].cell.maxNumberBeforeNull",
      "values": [50000],
      "metaInformation": "tableColumn"
    },
    {
      "name": "columns[8].maxNumber",
      "values": [365],
      "metaInformation": "tableColumn"
    },
    {
      "name": "columns[8].hidden",
      "values": [false],
      "metaInformation": "tableColumn"
    },
    {
      "name": "columns[8].sequence",
      "values": [8],
      "metaInformation": "tableColumn"
    },
    {
      "name": "columns[9].cell.label",
      "values": ["{{ expectedLeadTime }}"],
      "metaInformation": "tableColumn"
    },
    {
      "name": "columns[9].headers[0].label",
      "values": ["Supply"],
      "metaInformation": "tableColumn"
    },
    {
      "name": "columns[9].headers[1].label",
      "values": ["Lead Time"],
      "metaInformation": "tableColumn"
    },
    {
      "name": "columns[9].sortable",
      "values": [true],
      "metaInformation": "tableColumn"
    },
    {
      "name": "columns[9].cell.customTemplate",
      "values": ["textTpl"],
      "metaInformation": "tableColumn"
    },
    {
      "name": "columns[9].hidden",
      "values": [false],
      "metaInformation": "tableColumn"
    },
    {
      "name": "columns[9].sequence",
      "values": [9],
      "metaInformation": "tableColumn"
    },
    {
      "name": "columns[10].cell.label",
      "values": ["{{ velocityCode }}"],
      "metaInformation": "tableColumn"
    },
    {
      "name": "columns[10].headers[0].label",
      "values": ["Supply"],
      "metaInformation": "tableColumn"
    },
    {
      "name": "columns[10].headers[1].label",
      "values": ["Velocity Code"],
      "metaInformation": "tableColumn"
    },
    {
      "name": "columns[10].sortable",
      "values": [true],
      "metaInformation": "tableColumn"
    },
    {
      "name": "columns[10].cell.customTemplate",
      "values": ["textTpl"],
      "metaInformation": "tableColumn"
    },
    {
      "name": "columns[10].hidden",
      "values": [false],
      "metaInformation": "tableColumn"
    },
    {
      "name": "columns[10].sequence",
      "values": [10],
      "metaInformation": "tableColumn"
    },
    {
      "name": "columns[11].cell.label",
      "values": ["{{ daysOfSupplyTarget }}"],
      "metaInformation": "tableColumn"
    },
    {
      "name": "columns[11].header.label",
      "values": ["Target days of supply"],
      "metaInformation": "tableColumn"
    },
    {
      "name": "columns[11].sortable",
      "values": [true],
      "metaInformation": "tableColumn"
    },
    {
      "name": "columns[11].cell.customTemplate",
      "values": ["numberTpl"],
      "metaInformation": "tableColumn"
    },
    {
      "name": "columns[11].maxNumber",
      "values": [365],
      "metaInformation": "tableColumn"
    },
    {
      "name": "columns[11].hidden",
      "values": [false],
      "metaInformation": "tableColumn"
    },
    {
      "name": "columns[11].sequence",
      "values": [11],
      "metaInformation": "tableColumn"
    },
    {
      "name": "icons[0].type",
      "values": ["resolution_room"],
      "metaInformation": "widgetOption"
    },
    {
      "name": "icons[0].options.resRoom.title",
      "values": ["Inventory approaching out of stock"],
      "metaInformation": "widgetOption"
    },
    {
      "name": "icons[0].options.resRoom.type",
      "values": ["approaching-out-of-stock-bundle"],
      "metaInformation": "widgetOption"
    },
    {
      "name": "icons[0].options.resRoom.area",
      "values": ["inventory-bundle"],
      "metaInformation": "widgetOption"
    },
    {
      "name": "widgetInitialized",
      "values": ["loadState", "refreshData"],
      "metaInformation": "eventSubscription"
    },
    {
      "name": "selectFirstRow",
      "values": ["true"],
      "metaInformation": "tableOption"
    },
    {
      "name": "enableRowSelect",
      "values": ["true"],
      "metaInformation": "tableOption"
    },
    {
      "name": "rowClicked",
      "values": ["drilldownRowData.row"],
      "metaInformation": "stateScope"
    },
    {
      "name": "transformation",
      "values": [
        "{ \"errors\": \"{{#? this.errors}}\", \"pageInfo\": \"{{this.data.inventoryApproachingOOS.pageInfo}}\", \"totalCount\": \"{{this.data.inventoryApproachingOOS.totalCount}}\", \"results\": { \"{{#each this.data.inventoryApproachingOOS.edges}}\": { \"cursor\": \"{{this.cursor}}\", \"id\": \"{{this.object.id}}\", \"product\": \"{{this.object.product}}\", \"location\": \"{{this.object.location}}\", \"quantityBelowLowerThreshold\": \"{{this.object.quantityBelowLowerThreshold}}\",  \"daysOfSupply\": \"{{this.object.daysOfSupply}}\", \"expectedLeadTime\": \"{{this.object.expectedLeadTime}}\", \"class\": \"{{this.object.class}}\", \"segment\": \"{{this.object.segment}}\", \"inventoryParentType\": \"{{this.object.inventoryParentType}}\", \"quantity\": \"{{this.object.quantity}}\", \"quantityUnits\": \"{{this.object.quantityUnits}}\", \"daysOfSupplyTarget\": \"{{this.object.daysOfSupplyTarget}}\",  \"velocityCode\": \"{{this.object.velocityCode}}\" } } }"
      ],
      "metaInformation": "widgetOption"
    }
  ],
  "userConfigurations": [{ "name": "chartType", "values": ["data_table"] }],
  "adminConfigurations": []
}

```

</details>

# Subscription

A subscription is the concept that ties widget definitions to a specific tenantId or offering. If a widget definition doesn’t have a corresponding subscription that says the tenantId can access it, then it will not show up on a page for that tenantId. There are only 4 main fields that are looked at for subscriptions: 

1. what widget definition is being subscribed to (_widgetDefinitionId_)
1. if the subscription is active or inactive (_state_)
1. what tenantId is subscribing to the widget definition (_tenantId_)
1. what overrides, if any, we want to apply to this widget definition for our tenantId (_subscriptionConfig_)

An example subscription file for the table card INVENTORY_APPROACHING_OOS_VIEW_ALL is as follows:

```
{
  "widgetDefinitionId": "INVENTORY_APPROACHING_OOS_VIEW_ALL",
  "state": "ACTIVE",
  "tenantId":"test_tenant_id",
  "subscriptionConfig": []
}

```

For more information on customizing widgets for an entire tenant via subscription overrides (with the subscriptionConfig property), please see [Customizing Widgets](https://github.com/IBM/intelligence-suite-user-interface/wiki/Customizing-widgets). 

# Entitlement

This concept refers to what the user can access based on their offeringId and tenantId. For example, if a widget definition is under tenantIdA and has a subscription, then any user under tenantIdA is entitled to it. 

# Widget Management Server 

Also referred to as "WMS". This is a RESTful microservice with meta-data storage of all layout and widget concepts. For more information, see [Widget Management API](https://github.com/IBM/intelligence-suite-user-interface/wiki/Widget-Management-API).

# Data explorer

This refers to the page that can be navigated to on the left navigation panel. The page shows all the data available to that tenant by business object (For example, "Inventory", "Product", etc.). A user can filter on the data, search for specific data elements and look at the attributes of that data on a detail page. For more information, see

- [Data explorer extensibility ](https://github.com/IBM/intelligence-suite-user-interface/wiki/Data-explorer-extensibility)
- [Data explorer queries](https://github.com/IBM/intelligence-suite-user-interface/wiki/Queries:-Data-explorer)


***


# Related Topics

* [Recommended: Loading data by using CSV files](https://github.com/IBM/intelligence-suite/wiki/Loading-data-by-using-CSV-files) It is recommended that you use a flat file simple canonical CSV format for your data loads, so that your data is easy to build, consume, and initially load. CSV files are the recommended method because they can be used to efficiently set up demo data, daily data integration, and automated data loads for production data.

* [Exploring the data model](https://github.com/IBM/intelligence-suite/wiki/Exploring-the-data-model) The data model demonstrates the relationships between the data objects used by the Intelligence Suite. The data that you load is used to populate the Control Tower dashboards and details pages.

* [Data Import 101 Tutorial](https://github.com/IBM/intelligence-suite/wiki/Tutorial-Data-Import-101)

    Learn to import bulk data by creating import rules and by uploading object files to IBM Cloud Object Storage.

* [Data Import 102 Tutorial](https://github.com/IBM/intelligence-suite-data-platform/wiki/Tutorial-Data-Import-102)

    Learn to import bulk CSV data by creating import rules with transform and by uploading CSV object files to IBM Cloud Object Storage.