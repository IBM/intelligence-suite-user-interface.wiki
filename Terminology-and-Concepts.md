NOTE: THIS PAGE IS A WORK IN PROGRESS. 

# Overview
1. [Layout template](#Layout-template)
1. [Layout](#Layout)
1. [Widget](#Widget)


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


<details>
<summary> Example configuration of the Inventory tab with 1 widget </summary>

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

A layout refers to the user-specific configurations of a page based off of a layout template. For example, on the Dashboards left navigation tab, each tab is a user layout ("Overview", "Inventory", etc.) so that, if a user moves the widgets there around, they will see that specific widget placement persisted for themselves alone. 

# Widget

Each page is made up of one or more widgets. These widgets display information to the user in a variety of different formats. 


Subscription

A subscription is the concept that ties widget definitions to a specific tenantId or offering. If a widget definition doesn’t have a corresponding subscription that says the tenantId can access it, then it will not show up on a page for that tenantId. An example subscription file is as follows:



Entitlement