# Widgets
1. [Data table](#data-table-widget)
1. [Summary](#summary-widget)
1. [Grid details](#grid-details)
1. [Tab Widget](#tab-widget)
1. [Filter Widget](#filter-widget)

# Data Table Widget

### Display:
![data table widget](https://media.github.ibm.com/user/110770/files/ab324880-2b41-11eb-9d0b-385a8ecaf578)

### Widget Properties:

### Chart-type: `data_table`  
defined in widget's userConfigurations and layout's displayProperties
for example:

in widget definition:
```
  "userConfigurations": [
    {
      "name": "chartType",
      "values": [
        "data_table"
      ]
    },
``` 
in layout template:

```
    "widgets": [
        {
            ...
            "displayProperties": {
                ...
                "chartType": "data_table"
            }
```

### Header title (outlined in green above) and linked value (outlined in orange above)
defined in widget's devConfigurations. If you don't want the header title to show a value that links to a different layout template, set header.title to a simple string value and header.type to "text_header'. If you'd like to include a linked metric as shown in the screenshot outlined in orange, follow this example:

```
      {
        "name": "header.type",
        "values": ["metric_header"],
        "metaInformation": "widgetOption"
      },
      {
        "name": "header.title",
        "values": ["Sales order lines with shortages"],
        "metaInformation": "widgetOption"
      },
      {
        "name": "header.value",
        "values": ["{{ metadata.totalCount }}"],
        "metaInformation": "widgetOption"
      },
      {
        "name": "header.path",
        "values": ["template/ICP_DEFAULT_SALES_ORDER_LINE_VIEW_ALL_LAYOUT_TEMPLATE"],
        "metaInformation": "widgetOption"
      },
```

### Data values (outlined in blue)
in order to display a value, you'll need to get data from infohub with a graphql query. To do this, add a devConfiguration attribute that specifies what query to use. In our case, "partsShort" will be the query we use to grab the data values. We will use "EDGES" to process the data like so:
```
    {
      "name": "queries[0].processor",
      "values": [
        "EDGES"
      ],
      "metaInformation": "infohub.processor"
    },
```

and we will set the actual query in its "fields", passing the query variables (in this case, "tenantId" separately like so 
```
    {
      "name": "queries[0].fields",
      "values": [
          "        "query orderLinesWithShortages( $tenantId: String) { businessObjects( simpleFilter: { type: OrderLine, tenantId: $tenantId }, advancedFilter: { AND: [ { GREATER_THAN: [ { SELECT: \"orderAllocations.quantityShort\", type: FLOAT }, { VALUE: \"0.0\", type: FLOAT } ] } }, hint: { viewId: \"orderflow\" }, cursorParams: { sort: { first: 15 } ) { totalCount edges { cursor object { ... on OrderLine { orderLineIdentifier requestedShipDate requestedDeliveryDate plannedShipDate plannedDeliveryDate product { id partNumber } order { buyer { name id organizationIdentifier } } orderAllocations { totalCount } value } } } } }"
"
"
      ],
      "metaInformation": "infohub.fields"
    },
    {
      "name": "queries[0].variables.tenantId",
      "values": [
        "{{ tenantId }}"
      ],
      "metaInformation": "infohub.variable.dynamic"
    }
```
We also need to _map_ that data; we do so by looking at the output of the query. We will set `columns` for however many values we want to display in the table. In this case, for "Order line", it is our first value to display (i.e. `columns[0]`) and the query returns a "OrderLine" with a orderLineIdentifier. So, we will set the dataMapping of that column to `orderLineIdentifier`. It shows up in the screenshot as the blue box. 

for example:
```
    {
      "name": "columns[0].dataMapping",
      "values": ["orderLineIdentifier"],
      "metaInformation": "tableColumn"
    },
    {
      "name": "columns[0].label",
      "values": ["Order line"],
      "metaInformation": "tableColumn"
    },
    {
      "name": "columns[0].customTemplate",
      "values": ["linkTpl"],
      "metaInformation": "tableColumn"
    },
    {
      "name": "columns[0].hidden",
      "values": [false],
      "metaInformation": "tableColumn"
    },
    {
      "name": "columns[0].sequence",
      "values": [0], // this value should match the column number
      "metaInformation": "tableColumn"
    },
``` 

### Labels (outlined in red above) 

The label is what is displayed to the user describing the value we want to show. "Order line" is the first column header (`columns[0]`). It's label above it will be set with `columns[0].label`. We will set the meta information to "tableColumn" here. It shows up in the screenshot as the red box.

For example: 
```
    {
      "name": "columns[0].label",
      "values": ["Order line"],
      "metaInformation": "tableColumn"
    },
```

### Linking from a column
In the screenshot, you can see that the first column values link out to a different layout template. To do this, we need to include `.href` on the column and set `href.type`, `href.id`, `href.params` (if the linked-to layout template needs params). 

For example:
```
    {
      "name": "columns[0].href.type",
      "values": ["LAYOUT_TEMPLATE"],
      "metaInformation": "tableColumn"
    },
    {
      "name": "columns[0].href.id",
      "values": ["ICP_DEFAULT_SALES_ORDER_LINE_DETAIL_LAYOUT_TEMPLATE"],
      "metaInformation": "tableColumn"
    },
    {
      "name": "columns[0].href.params",
      "values": ["selectedOrderLineIdentifier={{ orderLineIdentifier }}"],
      "metaInformation": "tableColumn"
    },
```

### Setting a footer link (outlined in purple)
You may want to add a footer link in your data table as shown in the screenshot. To do so, you'll need to set `showFooter` to true and include the `widget.footer.customTemplate`, `widget.footer.label`, `widget.footer.href.type` and `widget.footer.href.id` values. If you don't want to include a footer, you can omit those `widget.footer` attributes and simply set `showFooter` to false. 

for example:
```
   {
      "name": "showFooter",
      "values": [true],
      "metaInformation": "widgetOption"
    },
    {
      "name": "widget.footer.customTemplate",
      "values": ["linkTpl"],
      "metaInformation": "widgetOption"
    },
    {
      "name": "widget.footer.label",
      "values": ["View all"],
      "metaInformation": "widgetOption"
    },
    {
      "name": "widget.footer.href.type",
      "values": ["LAYOUT_TEMPLATE"],
      "metaInformation": "widgetOption"
    },
    {
      "name": "widget.footer.href.id",
      "values": ["ICP_DEFAULT_SALES_ORDER_LINE_VIEW_ALL_LAYOUT_TEMPLATE"],
      "metaInformation": "widgetOption"
    },
```

# Summary Widget

### Display:
![summary widget](https://media.github.ibm.com/user/110770/files/2f8c3100-1a98-11eb-9ae0-8f6d0ea82880)

### Widget Properties:

### Chart-type: `summary`  
defined in widget's userConfigurations and layout's displayProperties
for example:

in widget definition:
```
  "userConfigurations": [
    {
      "name": "chartType",
      "values": [
        "summary"
      ]
    },
``` 
in layout template:

```
    "widgets": [
        {
            ...
            "displayProperties": {
                ...
                "chartType": "summary"
            }
```

### Title (outlined in green above)
defined in widget's devConfigurations
for example:
```
    {
      "name": "header.title",
      "values": [
        "Summary"
      ],
      "metaInformation": "widgetOption"
    },
```

### Data values (outlined in blue)
in order to display a value, you'll need to get data from infohub with a graphql query. To do this, add a devConfiguration attribute that specifies what query to use. In our case, "Total quantity required" will be the first query. We will always use "OBJECT_AGGREGATIONS" to process the data like so:
```
    {
      "name": "queries[0].processor",
      "values": [
        "OBJECT_AGGREGATIONS"
      ],
      "metaInformation": "infohub.processor"
    },
```

and we will set the actual query in its "fields", passing the query variables (in this case, "tenantId" and "selectedProductId" separately like so 
```
    {
      "name": "queries[0].fields",
      "values": [
        "query totalQuantityRequired( $tenantId: String!, $selectedProductId: String! ) { businessObjects( hint: { viewId: \"productflow\" }, simpleFilter: { tenantId: $tenantId, type: OrderAllocation }, advancedFilter: { AND: [ { EQUALS: [ { SELECT: \"productItem.id\",  type: STRING }, { VALUE: $selectedProductId, type: STRING } ] } ] }, aggregationParams: { reduce: { expression: { fieldPath: \"quantityRequired\", operator: SUM, type: INT }, output: { resultAlias: \"totalQuantityRequired\", type: INT } } } ) { aggregationResults { values { name numValue } } } }"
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
      "name": "queries[0].variables.selectedProductId",
      "values": [
        "{{ selectedProductId }}"
      ],
      "metaInformation": "infohub.variable.dynamic"
    },
```
We also need to _map_ that data; we do so with "resultAlias" and by setting the item's name attribute. We will set `item` for however many values we want to display in the summary. In this case, for "Total quantity required", it is our first value to display (i.e. `item[0]`) and the query returns an aggregation with a resultAlias of `totalQuantityRequired`. So, we will set the name of that item to `totalQuantityRequired`. 

for example:
```
    {
      "name": "item[0].name",
      "values": [
        "totalQuantityRequired"
      ],
      "metaInformation": "gridOption"
    },
``` 

### Labels (outlined in red above) 

The label is what is displayed to the user describing the value we want to show. As with "Values" in our last step, "Total quantity required" is the first value we will display in the summary (`item[0]`). It's label above it will be set with `item[0].label`. For summary widget, we will set the meta information to "gridOption" here. 

For example: 
```
    {
      "name": "item[0].label",
      "values": [
        "Total quantity required"
      ],
      "metaInformation": "gridOption"
    },
```

# Grid Details

### Display:
![grid details widget](https://media.github.ibm.com/user/110770/files/17fb1200-2b45-11eb-9bbe-29a8eee6f54f)

### Widget Properties:

### Chart-type: `grid_details`  
defined in widget's userConfigurations and layout's displayProperties
for example:

in widget definition:
```
  "userConfigurations": [
    {
      "name": "chartType",
      "values": [
        "grid_details"
      ]
    },
``` 
in layout template:

```
    "widgets": [
        {
            ...
            "displayProperties": {
                ...
                "chartType": "grid_details"
            }
```

### Title (outlined in green above)
defined in widget's devConfigurations
for example:
```
    {
      "name": "header.type",
      "values": ["text_header"], // header is just text, no linking or metrics included
      "metaInformation": "widgetOption"
    },
    {
      "name": "header.title",
      "values": [
        "Details"
      ],
      "metaInformation": "widgetOption"
    },
```

### Data values (outlined in blue)
in order to display a value, you'll need to get data from infohub with a graphql query. To do this, add a devConfiguration attribute that specifies what query to use. In our case, "partViewDetails" will be the query we use to grab the data values. We will use "EDGES" to process the data like so:
```
    {
      "name": "queries[0].processor",
      "values": [
        "EDGES"
      ],
      "metaInformation": "infohub.processor"
    },
```

and we will set the actual query in its "fields", passing the query variables (in this case, "tenantId" and "selectedProductId" separately like so 
```
    {
      "name": "queries[0].fields",
      "values": [
                "query partViewDetails( $tenantId: String!, $selectedProductId: String! ) { businessObjects ( simpleFilter: { type: Product, tenantId: $tenantId }, advancedFilter: { EQUALS: [ { SELECT: \"id\", type: STRING }, { VALUE: $selectedProductId, type: STRING } ] }, hint: { viewId: \"productflow\" } ) { totalCount pageInfo { hasNextPage endCursor } edges { cursor object { ... on Product { partNumber name id description category { name } value shortageRevenue } } } } }"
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
      "name": "queries[0].variables.selectedProductId",
      "values": [
        "{{ selectedProductId }}"
      ],
      "metaInformation": "infohub.variable.dynamic"
    },
```
We also need to _map_ that data; we do so by looking at the output of the query. We will set `item` for however many values we want to display in the summary. In this case, for "Part number", it is our first value to display (i.e. `item[0]`) and the query returns a "Product" with a partNumber. So, we will set the name of that item to `partNumber`. It shows up in the screenshot as the blue box. For the second item ("name"), outlined in purple, we would use `item[1].name` and so on.

for example:
```
    {
      "name": "item[0].name",
      "values": ["partNumber"],
      "metaInformation": "gridOption"
    },
``` 

### Labels (outlined in red above) 

The label is what is displayed to the user describing the value we want to show. As with "Values" in our last step, "Part number" is the first value we will display in the grid details (`item[0]`). It's label above it will be set with `item[0].title`. For grid details widget, we will set the meta information to "gridOption" here. It shows up in the screenshot as the red box. For the second item ("Part name"), outlined in orange, we would use `item[1].title` and so on.

For example: 
```
    {
      "name": "item[0].title",
      "values": ["Part number"],
      "metaInformation": "gridOption"
    },
```

# Tab Widget

## Display

![Tab Widget UI](https://media.github.ibm.com/user/265454/files/04c3d180-259c-11eb-9adf-a089c2f084db)

## Utilization

Currently Tab Widget can only handle rendering data-table widgets inside of each tab. 

Using the image above for reference we will cover tab widget definition configuration setting and how they relate to what is displayed in the UI. We will start by talking about the userConfiguations.

To have a widget render as a tab widget you will need to set your chartType propery to tab_panel. As with all other widgets you if you want the widget to display set enabled to true, if you want the widget to take up the whole page set fullBodyWidget to true, and if you want the widget in the body set section to layout_body if you want the widget in a header set section to layout_header 

Example live userConfigurations:

```
  "userConfigurations": [
    {
      "name": "chartType",
      "values": ["tab_panel"]
    },
    {
      "name": "enabled",
      "values": [true]
    },
    {
      "name": "fullBodyWidget",
      "values": [false]
    },
    {
      "name": "section",
      "values": ["layout_body"]
    }
  ]
```

Now let's talk about the devConfigurations. This is where most of your changes will be made.

Tab widget needs to know the type of data processor the internal widgets are using. Currently all your internal widgets MOST use the same data processor. Since we can only render Data-table widgets we will MOST LIKELY be using EDGES

Example processor: 

```
    {
      "name": "data.service",
      "values": ["infohub"]
    },
    {
      "name": "queries[0].processor",
      "values": ["EDGES"], <----change this if needed
      "metaInformation": "infohub.processor"
    }
```

Now lets load our tabs with the correct widget definitons and labels. For every tab you will need 3 properties label, referenceId and referenceType 

Label changes the text highlighted in RED. ReferenceId changes what is rendered in the section highlight in GREEN. ReferenceId most reference an existing data-table widget definiton. ReferenceType tells the tab widget whether it is expecting a widget def or a layout template. Currently the only excepted value is "widget_definition"

Example Tab properties: 

```
    {
      "name": "tabs[0].label",
      "values": ["Inventory"], <----change this
      "metaInformation": "tabOption"
    },
    {
      "name": "tabs[0].referenceId",
      "values": ["ICP_SALES_ORDER_LINES_SHORTAGES_TABS_INVENTORY"], <----change this
      "metaInformation": "tabOption"
    },
    {
      "name": "tabs[0].referenceType",
      "values": ["widget_definition"], <----change this
      "metaInformation": "tabOption"
    }
```

For all tab widgets you will need a statescope property that stores your tab selection under a unique identifier when the tabSelected event occurs.

Example statescope:
```
    {
      "name": "tabSelected",
      "values": ["salesOrderLineShortages"], <----change this
      "metaInformation": "stateScope"
    }
```

Next we will talk about how to set up subscribales for tab widget.

## Subscribable State

Every time a tab is selected, the reference properties of that tab is published to subscribable state. The subscribable state published will be available under the action key.

### Action Key

`hubTabSelected`

### Published Paths

| Path                                   | Type   | Description             |
| -------------------------------------- | ------ | ----------------------- |
| hubTabSelected.referenceType | string | The type of reference document |
| hubTabSelected.referenceId | array  | The reference document id |

### Example

Given that selected tab provides `referenceType` "widget_definition" and `referenceId` "ICP_PARTS_SHORT_TABS_DEMAND_PLAN", the state published to the store would be available under the path `hubTab.referenceType` and `hubTab.referenceId` 

```javascript
// state
{
  "hubTabSelected": {
          "referenceType": "widget_definition",
          "referenceId": "ICP_PARTS_SHORT_TABS_DEMAND_PLAN"
  }
}
```

### Utilization

Using the example above as reference, to subscribe to changes in the tab's state, define a state subscription in your dependent widget definition's `devConfigurations` using the path of the state as the key and the actions to be taken. Multiple actions can be provided in the `values` array.

```javascript
{
  "name": "hubTab.referenceId",
  "values": ["refreshData"], <----change this if needed
  "metaInformation": "stateSubscription"
}
```
### Full Configuration Example:
```
"devConfigurations": [
    {
      "name": "data.service",
      "values": ["infohub"]
    },
    {
      "name": "queries[0].processor",
      "values": ["EDGES"],
      "metaInformation": "infohub.processor"
    },
    {
      "name": "tabSelected",
      "values": ["salesOrderLineShortages"],
      "metaInformation": "stateScope"
    },
    {
      "name": "salesOrderLineShortages.tabs.referenceId",
      "values": ["refreshData"],
      "metaInformation": "stateSubscription"
    },
    {
      "name": "xPos",
      "values": ["0"],
      "metaInformation": "widgetOption"
    },
    {
      "name": "yPos",
      "values": ["1"],
      "metaInformation": "widgetOption"
    },
    {
      "name": "colSpan",
      "values": ["2"],
      "metaInformation": "widgetOption"
    },
    {
      "name": "rowSpan",
      "values": ["40"],
      "metaInformation": "widgetOption"
    },
    {
      "name": "draggable",
      "values": ["true"],
      "metaInformation": "widgetOption"
    },
    {
      "name": "tabs[0].label",
      "values": ["Inventory"],
      "metaInformation": "tabOption"
    },
    {
      "name": "tabs[0].referenceId",
      "values": ["ICP_SALES_ORDER_LINES_SHORTAGES_TABS_INVENTORY"],
      "metaInformation": "tabOption"
    },
    {
      "name": "tabs[0].referenceType",
      "values": ["widget_definition"],
      "metaInformation": "tabOption"
    }
  ],
  "userConfigurations": [
    {
      "name": "chartType",
      "values": ["tab_panel"]
    },
    {
      "name": "enabled",
      "values": [true]
    },
    {
      "name": "fullBodyWidget",
      "values": [false]
    },
    {
      "name": "section",
      "values": ["layout_body"]
    }
  ]
```
# Filter Widget

## Image
![screenshot-ibm invisionapp com-2020 10 06-13_42_07](https://media.github.ibm.com/user/54484/files/de12be00-07d9-11eb-8542-d03b2e75ef3a)

// Other documentation here

## Subscribable State

Every time a new filter item is selected or deselected, the selection of that filter is published to subscribable state. The subscribable state published will be available under the action key, followed by the filter's `identifier` field, as defined within the widget definition.

### Published Paths

| Path                                   | Type   | Description             |
| -------------------------------------- | ------ | ----------------------- |
| hubFilter.{{ identifier }}.id | string | The identifier field    |
| hubFilter.{{ identifier }}.selectedValues | array  | List of selected values |

### Example

Given that the widget definition provided set the filter identifier to `fruits`, the state published to the store would be available under the path `hubFilter.fruits.selectedValues`.

```javascript
// state
{
  "hubFilter": {
    // filter identifier field
    "fruits": {
      "id": "fruits",
      "selectedValues": ["Apple", "Banana", "Orange"]
    }
  }
}
```

If a scope property is defined within your widget definition, the path would be available under the scope.

```javascript
//state
{
    // scope field
    "lowInStock": {
        "hubFilter": {
            // filter identifier field
            "fruits": {
                "id": "fruits",
                "selectedValues": ["Apple", "Banana", "Orange"]
            }
        }
    }
}
```

### Utilization

Using the example above as reference, to subscribe to changes in the filter's state, define a state subscription in your dependent widget definition's `devConfigurations` using the path of the state as the key and the actions to be taken. Multiple actions can be provided in the `values` array.

```javascript
{
  "name": "lowInStock.hubFilter.fruits.selectedValues",
  "values": ["refreshData"],
  "metaInformation": "stateSubscription"
}
```

To use the filter widget's subscribable state as the value of a dynamic `devConfiguration`, provide the state path under the `values` property of that `devConfiguration` using our string interpolation syntax.

```javascript
{
  "name": "queries[0].variables.fruits",
  "values": ["{{ lowInStock.hubFilter.fruits.selectedValues }}"],
  "metaInformation": "infohubVariable"
}
```


# Filter Widget

## Image
![screenshot-ibm invisionapp com-2020 10 06-13_42_07](https://media.github.ibm.com/user/54484/files/de12be00-07d9-11eb-8542-d03b2e75ef3a)

## Subscribable State

Every time a new filter item is selected or deselected, the selection of that filter is published to subscribable state. The subscribable state published will be available under the action key, followed by the filter's `identifier` field, as defined within the widget definition.

### Published Paths

| Path                                   | Type   | Description             |
| -------------------------------------- | ------ | ----------------------- |
| hubFilter.{{ identifier }}.id | string | The identifier field    |
| hubFilter.{{ identifier }}.selectedValues | array  | List of selected values |

### Example

Given that the widget definition provided set the filter identifier to `fruits`, the state published to the store would be available under the path `hubFilter.fruits.selectedValues`.

```javascript
// state
{
  "hubFilter": {
    // filter identifier field
    "fruits": {
      "id": "fruits",
      "selectedValues": ["Apple", "Banana", "Orange"]
    }
  }
}
```

If a scope property is defined within your widget definition, the path would be available under the scope.

```javascript
//state
{
    // scope field
    "lowInStock": {
        "hubFilter": {
            // filter identifier field
            "fruits": {
                "id": "fruits",
                "selectedValues": ["Apple", "Banana", "Orange"]
            }
        }
    }
}
```

### Utilization

Using the example above as reference, to subscribe to changes in the filter's state, define a state subscription in your dependent widget definition's `devConfigurations` using the path of the state as the key and the actions to be taken. Multiple actions can be provided in the `values` array.

```javascript
{
  "name": "lowInStock.hubFilter.fruits.selectedValues",
  "values": ["refreshData"],
  "metaInformation": "stateSubscription"
}
```

To use the filter widget's subscribable state as the value of a dynamic `devConfiguration`, provide the state path under the `values` property of that `devConfiguration` using our string interpolation syntax.

```javascript
{
  "name": "queries[0].variables.fruits",
  "values": ["{{ lowInStock.hubFilter.fruits.selectedValues }}"],
  "metaInformation": "infohubVariable"
}
```