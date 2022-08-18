This page lists Widget Definition properties and provides a brief explanation of each one.  Since there are a lot of properties, this page is categorized by property groups.

# Contents
<ul><li><a href='#base-properties'>Base Properties</a></li><li><a href='#description'>Description Properties</a></li><li><a href='#UserConfigurations'>User Configuration Properties</a></li><li><a href='#AdminConfigurations'>Admin Configuration Properties</a></li><li><a href='#Headers-and-Footer-Properties'>Headers and Footer Properties</a></li><li><a href='#General-Properties'>General Properties</a></li><li><a href='#Event-Properties'>Event Properties</a></li><li><a href='#Data-query-Properties'>Data Query Properties</a></li><li><a href='#Table-widget-Properties'>Table Widget Properties</a></li><li><a href='#Summary-widget-Properties'>Summary Widget Properties</a></li><li><a href='#Grid-widget-Properties'>Grid Widget Properties</a></li><li><a href='#Chart-widget-Properties'>Chart Widget Properties</a></li><li><a href='#Other-Properties'>Other Properties</a></li></ul>

## Base Properties
<table><tr><td>Attribute</td><td>Required on Create</td><td>Data Type</td><td>Description</td></tr>
<tr><td>identifier</td><td>true</td><td>String</td><td>A unique identifier for the Widget Definition within the tenant<b></b></td></tr>
<tr><td>lastModifiedDate</td><td>false</td><td>Date</td><td>The timestamp in UTF, that the widget was last updated.  Cannot be set from an API.<b></b></td></tr>
<tr><td>lastModifiedBy</td><td>false</td><td>String</td><td>A unique identifier of the user that last updated the Widget Definition.  Cannot be set from an API.<b></b></td></tr>
<tr><td>description</td><td>false</td><td><a href='#description'>Object</a></td><td>On a get request, the description of the Widget Definition is returned in the users current language or default language of the Widget Definition.<b></b></td></tr>
<tr><td>offeringId</td><td>true</td><td>String</td><td>The offering identifier for the Widget Definition.  The value must be: SCO.<br><b>Possible Values: SCO</b></td></tr>
<tr><td>type</td><td>true</td><td>String</td><td>Intended usage for the Widget Definition.  For example, 'Dashboard' implies the Definition is used for dashboards only.<br><b>Possible Values: Dashboard, Explorer</b></td></tr>
<tr><td>descriptions</td><td>true</td><td><a href='#descriptions'>Object</a></td><td>An json object of language specific descriptions for the Widget Definition.  The name and description is used to identify the definition.  May be used in the future by visual dashboard builders.<b></b></td></tr>
<tr><td>adminConfigurations</td><td>false</td><td><a href='#adminConfigurations'>Array</a></td><td>An array of administrative configurations for the Widget Definition.  This section can be left empty.  This section will be populated based on override criteria set in a Widget Subscription document.<b></b></td></tr>
<tr><td>path</td><td>true</td><td>String</td><td>Not used but requires a value to be set.<b></b></td></tr>
<tr><td>createdDate</td><td>false</td><td>Date</td><td>The timestamp in UTF, that the widget was created.  Cannot be set from an API.<b></b></td></tr>
<tr><td>defaultLanguage</td><td>true</td><td>String</td><td>A 2 character default code, specifying the locale used by the Widget Definition.  Set to your target locale for the offering.<br><b>en</b></td></tr>
<tr><td>createdBy</td><td>false</td><td>String</td><td>A unique identifier of the user that created the Widget Definition.  Cannot be set from an API.<b></b></td></tr>
<tr><td>vendor</td><td>true</td><td>String</td><td>An identifier for the organization creating the Widget Definition.  Set to a customer or SI acronym.  This is an informational field used to identify customization assets.<b></b></td></tr>
<tr><td>userConfigurations</td><td>true</td><td><a href='#userConfigurations'>Array</a></td><td>An array of user configurations for the Widget Definition.  The intended use is to allow the end user to have a list of configurable options they can choose from to configure and personalize their Widget.  Chart type is very important for all widgets.  This defines what will be shown in the visual.  A table, KPI, summary, etc... <br><br>Possible Values: data_table, carbon_chart, summary, grid_details, active_filters, filter, page_title, combo_box_search<b></b></td></tr>
<tr><td>tenantId</td><td>true</td><td>String</td><td>Must be set to the value of your tenant Id GUID.<b></b></td></tr>
<tr><td>id</td><td>false</td><td>String</td><td>A Widget Definition unique id.  This value will be automatically generated on a POST request.<b></b></td></tr>
<tr><td>state</td><td>true</td><td>String</td><td>State of the widget. Useful to upgrading widgets.<br><b>INACTIVE, ACTIVE, DEPRECATED, MARK_FOR_DELETED</b></td></tr>
<tr><td>devConfigurations</td><td>true</td><td><a href='#devConfigurations'>Array</a></td><td>An array of functional configurations for the Widget Definition.  Use this section to specify most definition criteria for controlling the query, transformations and display.<b></b></td></tr>
</table>

<br>

## Description  
On a get request, the description of the Widget Definition is returned in the users current language or default language of the Widget Definition.<br>
<br><br>Example:

```json  
"description":{
  "name":"Custom Dashboard Active Filters",
  "description":"Custom Dashboard Active Filters",
  "language":"en"
}
```  


<br>

## Descriptions  
An json object of language specific descriptions for the Widget Definition.  The name and description is used to identify the definition.  May be used in the future by visual dashboard builders.<br>
<br><br>Example:

```json  
"descriptions":{
  "en":{
    "name":"Custom Dashboard Active Filters",
    "description":"Custom Dashboard Active Filters"
  }
}
```  


<br>

## UserConfigurations  
An array of user configurations for the Widget Definition.  The intended use is to allow the end user to have a list of configurable options they can choose from to configure and personalize their Widget.  Chart type is very important for all widgets.  This defines what will be shown in the visual.  A table, KPI, summary, etc... <br><br>Possible Values: data_table, carbon_chart, summary, grid_details, active_filters, filter, page_title, combo_box_search<br>
<br><br>Example:

```json  
"userConfigurations": [{
    "name": "chartType",
            "values": ["filter"],
    "description": {
        "name": "Select a visual to display the data",
                "language": "en",
                "description": "The type of visual display"
   }
}],
}
```  


<br>

## AdminConfigurations  
An array of administrative configurations for the Widget Definition.  This section can be left empty.  This section will be populated based on override criteria set in a Widget Subscription document.<br>

<br>

## DevConfigurations  
An array of functional configurations for the Widget Definition.  Use this section to specify most definition criteria for controlling the query, transformations and display.<br>
### Headers and Footer Properties
### Headers
<table><tr><td>Attribute</td><td>Meta Information</td><td>Data Type</td><td>Description</td></tr>
<tr><td>header.title</td><td>widgetOption</td><td>String</td><td>A displayable text string to add to the top of a Widget Definition. Use if you set header.type to text_header or metric_header.  A title can contain variables such as <b>Parts ({{ totalCountLabel }})</b>

```json  
{
  "name": "header.title",
  "metaInformation": "widgetOption",
  "values": ["Average days of supply"]
}
```  
</td></tr>
<tr><td>header.path</td><td>widgetOption</td><td>String</td><td>An optional link to a template page.  To link to a View All template such as MY_TEMPLATE, use value <b>/template/MY_TEMPLATE</b>.

```json  
{
  "name": "header.path",
  "metaInformation": "widgetOption",
  "values": ["\/template\/DEFAULT_INVENTORY_APPROACHING_OOS_VIEW_ALL_LAYOUT_TEMPLATE"]
}
```  
</td></tr>
<tr><td>header.type</td><td>widgetOption</td><td>String</td><td>The type of header to include at the top of the widget.  If not specified, a header will not be displayed<br><b>Possible Values: text_header, metric_header</b>

```json  
{
  "name": "header.type",
  "metaInformation": "widgetOption",
  "values": ["metric_header"]
}
```  
</td></tr>
<tr><td>header.value</td><td>widgetOption</td><td>String</td><td>A displayable text string to add to the top of a Widget Definition.  Can be used to show the total count of results in a widget.  Use if you set header.type to metric_header.

```json  
{
  "name": "header.value",
  "metaInformation": "widgetOption",
  "values": ["{{ aggregationResults[0].values[0]['numValue'] }}"]
}
```  
</td></tr>
<tr><td colspan="4">Total attributes: 4</td></tr>
</table>
<b>Icons</b>  
<table><tr><td>Attribute</td><td>Meta Information</td><td>Data Type</td><td>Description</td></tr>
<tr><td>icons[0].type</td><td>widgetOption</td><td>String</td><td>Specifies to place a menu in the widget. <br><b>Possible Values: kebab_menu</b>

```json  
{
  "name": "icons[0].type",
  "metaInformation": "widgetOption",
  "values": ["accordion"]
}
```  
</td></tr>
<tr><td>icons[0].options.referenceId</td><td>widgetOption</td><td>String</td><td>Used on data explorer pages to show the current filter within the widget.  The value is the name of the filter.

```json  
{
  "name": "icons[0].options.referenceId",
  "metaInformation": "widgetOption",
  "values": ["CARRIER_FILTER"]
}
```  
</td></tr>
<tr><td>icons[0].options[0]</td><td>widgetOption</td><td>String</td><td>Specifies a menu option to add.  Currently only 'move' is supported. icons[0].type and icons[0].options[0] should be used together.<br><b>Possible Values: move</b>

```json  
{
  "name": "icons[0].options[0]",
  "metaInformation": "widgetOption",
  "values": ["move"]
}
```  
</td></tr>
<tr><td>icons[0].options.referenceType</td><td>widgetOption</td><td>String</td><td>Used on data explorer pages to show the current filter within the widget.  This type referes to the referenceId.<br><b>Possible Values: widget_definition</b>

```json  
{
  "name": "icons[0].options.referenceType",
  "metaInformation": "widgetOption",
  "values": ["widget_definition"]
}
```  
</td></tr>
<tr><td colspan="4">Total attributes: 4</td></tr>
</table>
<b>Sub Header</b>  
<table><tr><td>Attribute</td><td>Meta Information</td><td>Data Type</td><td>Description</td></tr>
<tr><td>subheader.dateFormat</td><td>widgetOption</td><td>String</td><td>If a subheader uses the dateTpl, then you can specify a format such as <br>[{{ subTitle }} {{ dateRange }} as of] LT, DD MMM.</b>.

```json  
{
  "name": "subheader.dateFormat",
  "metaInformation": "widgetOption",
  "values": ["[expiring inventory from {{ dateRange }} {{ title }} as of] LT, DD MMM."]
}
```  
</td></tr>
<tr><td>subheader.viewId</td><td>widgetOption</td><td>String</td><td>Specifies the formatting template to use when displaying the sub header. Default is textTpl.<br><b>Possible Values: numberTpl, linkTpl, textTpl, dateTpl, currencyTpl, assigneeTpl, percentTpl</b>

```json  
{
  "name": "subheader.viewId",
  "metaInformation": "widgetOption",
  "values": ["textTpl"]
}
```  
</td></tr>
<tr><td>subheader.label</td><td>widgetOption</td><td>String</td><td>A label for the sub header is the value that will be displayed.  It can be a text string including variables.  For the current time use <b>{{ now }}</b>.

```json  
{
  "name": "subheader.label",
  "metaInformation": "widgetOption",
  "values": ["{{ selectedType }} Line {{ selectedId }}"]
}
```  
</td></tr>
<tr><td>subheader.filterData</td><td>widgetOption</td><td>String</td><td>Another optional header display field that can show text or a variable.  Used in cases where the widget shows applied filters.  Example: <b>{{ partsShortViewAll.appliedFilters }}</b>

```json  
{
  "name": "subheader.filterData",
  "metaInformation": "widgetOption",
  "values": ["{{ partsShortViewAll.appliedFilters }}"]
}
```  
</td></tr>
<tr><td>subheader.type</td><td>widgetOption</td><td>String</td><td>The type of sub header to include at the top of the widget.  If not specified, a sub header will not be displayed.<br><b>Possible Values: template</b>

```json  
{
  "name": "subheader.type",
  "metaInformation": "widgetOption",
  "values": ["template"]
}
```  
</td></tr>
<tr><td colspan="4">Total attributes: 5</td></tr>
</table>
<b>Footer</b>  
<table><tr><td>Attribute</td><td>Meta Information</td><td>Data Type</td><td>Description</td></tr>
<tr><td>widget.footer.href.labelOptions.icon</td><td>widgetOption</td><td>String</td><td>If an iconTpl is used, then this value specifies the name of the Carbon icon to display. Example <b>arrow--right</b>.

```json  
{
  "name": "widget.footer.href.labelOptions.icon",
  "metaInformation": "widgetOption",
  "values": ["arrow--right"]
}
```  
</td></tr>
<tr><td>widget.footer.customTemplate</td><td>widgetOption</td><td>String</td><td>Footer display template. Typically a link using the template linkTpl.  If a link, the type and id must be specified.<br><b>Possible Values: linkTpl, textTpl</b>

```json  
{
  "name": "widget.footer.customTemplate",
  "metaInformation": "widgetOption",
  "values": ["linkTpl"]
}
```  
</td></tr>
<tr><td>widget.footer.href.id</td><td>widgetOption</td><td>String</td><td>The entity to link to.  If widget.footer.href.type specifies LAYOUT_TEMPLATE, then the value here should be the LAYOUT_TEMPLATE identifier. For example <b>MY_TEMPLATE</b>

```json  
{
  "name": "widget.footer.href.id",
  "metaInformation": "widgetOption",
  "values": ["default_work_queues_layout"]
}
```  
</td></tr>
<tr><td>widget.footer.href.context</td><td>widgetOption</td><td>String</td><td>The context of the link.  The link can direct to a work queue, of layout template for example.<br><b>Possible Values: WORK_QUEUE, CUI_SHELL, LAYOUT_TEMPLATE, LAYOUT</b>

```json  
{
  "name": "widget.footer.href.context",
  "metaInformation": "widgetOption",
  "values": ["WORK_QUEUE"]
}
```  
</td></tr>
<tr><td>widget.footer.href.labelType</td><td>widgetOption</td><td>String</td><td>The type of footer visual.  Typically text or an icon.  The default is textTpl.<br><b>Possible Values: iconTpl, textTpl</b>

```json  
{
  "name": "widget.footer.href.labelType",
  "metaInformation": "widgetOption",
  "values": ["iconTpl"]
}
```  
</td></tr>
<tr><td>widget.footer.href.type</td><td>widgetOption</td><td>String</td><td>A key telling the system the type of entity you wish to link to.<br><b>Possible Values: LAYOUT_TEMPLATE</b>

```json  
{
  "name": "widget.footer.href.type",
  "metaInformation": "widgetOption",
  "values": ["LAYOUT_TEMPLATE"]
}
```  
</td></tr>
<tr><td>widget.footer.href.labelOptions.size</td><td>widgetOption</td><td>String</td><td>Specifies the size of the footer text.<br><b>Possible Values: sm, md, lg, xlg</b>

```json  
{
  "name": "widget.footer.href.labelOptions.size",
  "metaInformation": "widgetOption",
  "values": ["sm"]
}
```  
</td></tr>
<tr><td>widget.footer.label</td><td>widgetOption</td><td>String</td><td>A text label to display on the footer. Typically used to link to another page.

```json  
{
  "name": "widget.footer.label",
  "metaInformation": "widgetOption",
  "values": ["View all"]
}
```  
</td></tr>
<tr><td>showFooter</td><td>tableOption</td><td>Boolean</td><td>Display or hide the footer of the widget.<br><b>Possible Values: true, false</b>

```json  
{
  "name": "showFooter",
  "metaInformation": "tableOption",
  "values": [false]
}
```  
</td></tr>
<tr><td colspan="4">Total attributes: 9</td></tr>
</table>

### General Properties
This section lists common and general properties used in configuration of a widget.<br>
<table><tr><td>Attribute</td><td>Meta Information</td><td>Data Type</td><td>Description</td></tr>
<tr><td>state.empty.link.href.type</td><td>widgetOption</td><td>String</td><td>A URL, possibly to help text if there is no data found.<br><b>Possible Values: NEW_WINDOW, CUI_SHELL, LAYOUT_TEMPLATE, LAYOUT</b>

```json  
{
  "name": "state.empty.link.href.type",
  "metaInformation": "widgetOption",
  "values": ["NEW_WINDOW"]
}
```  
</td></tr>
<tr><td>pagination.enable</td><td>tableOption</td><td>Boolean</td><td>Specifies if the table widget can be paginated or not. Default false.<br><b>Possible Values: true, false</b>

```json  
{
  "name": "pagination.enable",
  "metaInformation": "tableOption",
  "values": [true]
}
```  
</td></tr>
<tr><td>pageLength</td><td>tableOption</td><td>Integer</td><td>Specifies if you want to increase the size of a result set.

```json  
{
  "name": "pageLength",
  "metaInformation": "tableOption",
  "values": ["10"]
}
```  
</td></tr>
<tr><td>resizeToContent</td><td>widgetOption</td><td>Boolean</td><td>Specifies if the widget should attempt to resize based on the content.<br><b>Possible Values: true, false</b>

```json  
{
  "name": "resizeToContent",
  "metaInformation": "widgetOption",
  "values": ["true"]
}
```  
</td></tr>
<tr><td>state.error.image</td><td>widgetOption</td><td>String</td><td>Image to display on error.  Recommended not to change.<br><b>Possible Values: systemError</b>

```json  
{
  "name": "state.error.image",
  "metaInformation": "widgetOption",
  "values": ["systemError"]
}
```  
</td></tr>
<tr><td>state.empty.body</td><td>widgetOption</td><td>String</td><td>Body text to display if no data is found for the widget.

```json  
{
  "name": "state.empty.body",
  "metaInformation": "widgetOption",
  "values": ["Star a work queue to see it here."]
}
```  
</td></tr>
<tr><td>state.empty.link.label</td><td>widgetOption</td><td>String</td><td>Text to display on a link if there is no data found. Use with state.empty.link.href.path

```json  
{
  "name": "state.empty.link.label",
  "metaInformation": "widgetOption",
  "values": ["Learn more"]
}
```  
</td></tr>
<tr><td>state.error.body</td><td>widgetOption</td><td>String</td><td>Body text to display on error.

```json  
{
  "name": "state.error.body",
  "metaInformation": "widgetOption",
  "values": ["Try searching again."]
}
```  
</td></tr>
<tr><td>state.empty.link.href.path</td><td>widgetOption</td><td>String</td><td>A URL, possibly to help text if there is no data found.

```json  
{
  "name": "state.empty.link.href.path",
  "metaInformation": "widgetOption",
  "values": ["https:\/\/www.ibm.com\/docs\/en\/sscis?topic=troubleshooting-no-data-display"]
}
```  
</td></tr>
<tr><td>draggable</td><td>widgetOption</td><td>Boolean</td><td>Specifies if the widget can be moved on the screen by the end user.<br><b>Possible Values: true, false</b>

```json  
{
  "name": "draggable",
  "metaInformation": "widgetOption",
  "values": [false]
}
```  
</td></tr>
<tr><td>state.empty.image</td><td>widgetOption</td><td>String</td><td>Image to display if there is no data.  Recommended not to change.<br><b>Possible Values: noResults</b>

```json  
{
  "name": "state.empty.image",
  "metaInformation": "widgetOption",
  "values": ["dataEmpty"]
}
```  
</td></tr>
<tr><td>chart.type</td><td>widgetOption</td><td>String</td><td>If chartType is set to `carbon_chart`, then this value specifies the specific chart type to use.<br><b>Possible Values: simpleBar, line, pie, donut, meterChart</b>

```json  
{
  "name": "chart.type",
  "metaInformation": "widgetOption",
  "values": ["simpleBar"]
}
```  
</td></tr>
<tr><td>state.empty.title</td><td>widgetOption</td><td>String</td><td>Title text to display if no data is found for the widget.

```json  
{
  "name": "state.empty.title",
  "metaInformation": "widgetOption",
  "values": ["You don't have any starred work queues yet"]
}
```  
</td></tr>
<tr><td>state.error.title</td><td>widgetOption</td><td>String</td><td>Title text to display on error.

```json  
{
  "name": "state.error.title",
  "metaInformation": "widgetOption",
  "values": ["Uh oh. Something's not right."]
}
```  
</td></tr>
<tr><td colspan="4">Total attributes: 14</td></tr>
</table>

### Event Properties

Events define a way for one widget to notify other widgets of changes of data. A stateScope will raise an event in the memory location specified.  A stateSubscription is a listener for changes at a specific location.<br>
<table><tr><td>Attribute</td><td>Meta Information</td><td>Data Type</td><td>Description</td></tr>
<tr><td>widgetInitialized</td><td>eventSubscription</td><td>String</td><td>This is a common attribute used in all Widget Definitions.  It is a listener to the load and refresh events.<br><b>Possible Values: loadState, refreshData, clearStates</b>

```json  
{
  "name": "widgetInitialized",
  "metaInformation": "eventSubscription",
  "values": ["loadState","refreshData"]
}
```  
</td></tr>
<tr><td>columnSorted</td><td>stateScope</td><td>String</td><td>This is a state scope event that applies to a table.  If the table column is sorted, a stateScope will emit an event to the web browser for all other widgets to listen to.<br><b>Possible Values: widgetInitialized, widgetDestroyed, pageChanged, filterSearched, filterChanged, searched, columnSorted, tabSelected, rowClicked, buttonClicked, persistData, comboBoxSearch, comboBoxTypeAhead</b>

```json  
{
  "name": "columnSorted",
  "metaInformation": "stateScope",
  "values": ["averageDaysOfSupply"]
}
```  
</td></tr>
<tr><td colspan="4">Total attributes: 2</td></tr>
</table>

### Data Query Properties 
A graph request contains a query and a set of variables written in JSON.  A metaInformation of 'infohub.variable.dynamicExpr' or 'infohub.variable.dynamic' implies this value will be passed into a graph query either as a Boolean or String.  A metaInformation of 'infohub.fields', implies the actual query part of the graph request, encoded as a string. <br>
<table><tr><td>Attribute</td><td>Meta Information</td><td>Data Type</td><td>Description</td></tr>
<tr><td>queries[0].variables.sortBy</td><td>infohub.variable.dynamic</td><td>String</td><td>Another example of passing in a sortBy variable into a graph request.  The value is taken from a in-browser memory location and fed to the request.

```json  
{
  "name": "queries[0].variables.sortBy",
  "metaInformation": "infohub.variable.dynamic",
  "values": ["{{ averageDaysOfSupply.sort.by }}"]
}
```  
</td></tr>
<tr><td>queries[0].variables.today</td><td>infohub.variable.dynamic</td><td>String</td><td>This is an example of how you can use the 'today' function. The variable $today must exist in your graph query as an input parameter.

```json  
{
  "name": "queries[1].variables.today",
  "metaInformation": "infohub.variable.dynamic",
  "values": ["{{ today }}"]
}
```  
</td></tr>
<tr><td>queries[0].variables.locationNameFilter</td><td>infohub.variable.dynamicExpr</td><td>String</td><td>This is an example of a boolean expression filter.  If you specify this expression, the graph query is required to have the input parameter of $locationNameFilter as a Boolean expression.

```json  
{
  "name": "queries[0].variables.locationNameFilter",
  "metaInformation": "infohub.variable.dynamicExpr",
  "values": ["{ \"EQUALS_ANY\": [ { \"SELECT\": \"location.locationName\", \"type\": \"STRING\" }, { \"VALUES\": {{ carrierFilter.appliedFilters.LocationName.ids }}, \"type\": \"STRING\"} ] }"]
}
```  
</td></tr>
<tr><td>queries[0].processor</td><td>infohub.processor</td><td>String</td><td>This value specifies the executed query should be treated as a graph query result.  Place this into all widgets with a graph query.<br><b>Possible Values: EDGES</b>

```json  
{
  "name": "queries[0].processor",
  "metaInformation": "infohub.processor",
  "values": ["AGGREGATIONS_WITH_EDGES"]
}
```  
</td></tr>
<tr><td>data.service</td><td>null</td><td>String</td><td>Specifies the backend service for query for data.<br><b>Possible Values: infohub</b>

```json  
{
  "name": "data.service",
  "metaInformation": "null",
  "values": ["infohub"]
}
```  
</td></tr>
<tr><td>queries[0].variables.cursorId</td><td>infohub.variable.dynamic</td><td>String</td><td>Required for a table widget that wants to page through results. The variable $cursorId must exist in your graph query as an input parameter.<br><b>Possible Values: {{ cursorId }}</b>

```json  
{
  "name": "queries[0].variables.cursorId",
  "metaInformation": "infohub.variable.dynamic",
  "values": ["{{ cursorId }}"]
}
```  
</td></tr>
<tr><td>transformation</td><td>widgetOption</td><td>String</td><td>Required on all widgets.  This is a specification for how the data result is transformed once received.  The result is transformed to a table or chart format.

```json  
{
  "name": "transformation",
  "metaInformation": "widgetOption",
  "values": ["{ \"errors\": \"{{#? this.errors}}\", \"pageInfo\": \"{{this.data.avgDaysList.pageInfo}}\", \"totalCount\": \"{{this.data.avgDaysList.totalCount}}\", \"avgDaysOfSupply\": \"{{this.data.avgDaysList.aggregationResults[0].values[0].numValue}}\", \"aggregationResults\": \"{{this.data.avgDaysList.aggregationResults}}\", \"results\": { \"{{#each this.data.avgDaysList.edges}}\": { \"cursor\": \"{{this.cursor}}\", \"daysOfSupply\": \"{{this.object.daysOfSupply}}\", \"id\": \"{{this.object.id}}\", \"product\": \"{{this.object.product}}\", \"location\": \"{{this.object.location}}\", \"expectedLeadTime\": \"{{this.object.expectedLeadTime}}\", \"class\": \"{{this.object.class}}\", \"segment\": \"{{this.object.segment}}\", \"inventoryParentType\": \"{{this.object.inventoryParentType}}\", \"quantityUnits\": \"{{this.object.quantityUnits}}\", \"daysOfSupplyTarget\": \"{{this.object.daysOfSupplyTarget}}\" } } }"]
}
```  
</td></tr>
<tr><td>queries[0].fields</td><td>infohub.fields</td><td>String</td><td>This is the query part of a graph request.

```json  
{
  "name": "queries[0].fields",
  "metaInformation": "infohub.fields",
  "values": ["query AvgDaysList( $tenantId: String $cursorId: String $pageLength: Int = 10 $locationFilter: BooleanExp = { CONSTANT_VALUE: true } $inventoryPlannerCodeFilter: BooleanExp = { CONSTANT_VALUE: true } $categoryFilter: BooleanExp = { CONSTANT_VALUE: true } $productStatusFilter: BooleanExp = { CONSTANT_VALUE: true } $sortBy: String = \"daysOfSupply\" $sortOrder: SortOrder = ASC) { avgDaysList:businessObjects( hint: {viewId: \"inventoryflow\"}, cursorParams: { after: $cursorId first: $pageLength sort: { fieldPath: $sortBy, order: $sortOrder } }, simpleFilter: { type: Inventory, tenantId: $tenantId }, advancedFilter: { AND: [ { LESS_THAN: [ { SELECT: \"daysOfSupply\", type: INT }, { VALUE: \"366\", type: INT } ] }, { EQUALS: [ { SELECT: \"inventoryType\", type: STRING }, { VALUE: \"PRODUCT\", type: STRING } ] } $locationFilter $inventoryPlannerCodeFilter $categoryFilter $productStatusFilter ] } aggregationParams: { reduce: { expression: { fieldPath: \"daysOfSupply\", operator: AVG, type: INT }, output: { resultAlias: \"FilteredInventoryDaysOfSupply\", type: INT } } }) { totalCount pageInfo { hasNextPage endCursor } edges { cursor object { ... on Inventory { daysOfSupply daysOfSupplyTarget id product { id partNumber name } location { id locationIdentifier locationName locationType } daysOfSupply expectedLeadTime class segment inventoryParentType quantityUnits } } } aggregationResultsTotalCount aggregationResults { dimensionValues { name value } values { name numValue } } } }"]
}
```  
</td></tr>
<tr><td>queries[0].variables.locationId</td><td>infohub.variable</td><td>String</td><td>Unlike an expression, 'infohub.variable' is a simple variable that is passed to a graph query.  The graph query is required to have the input parameter of locationId as a String.

```json  
{
  "name": "queries[1].variables.locationId",
  "metaInformation": "infohub.variable",
  "values": ["{{ locationId }}"]
}
```  
</td></tr>
<tr><td>queries[0].variables.nowDate</td><td>infohub.variable.dynamic</td><td>String</td><td>This is an example of how you can use the 'now' timestamp. The variable $nowDate must exist in your graph query as an input parameter.

```json  
{
  "name": "queries[0].variables.nowDate",
  "metaInformation": "infohub.variable.dynamic",
  "values": ["{{ now }}"]
}
```  
</td></tr>
<tr><td>queries[0].variables.tenantId</td><td>infohub.variable.dynamic</td><td>String</td><td>Every graph query is required to pass in the tenantId parameter. The variable $tenantId must exist in your graph query as an input parameter.<br><b>Possible Values: {{ tenantId }}</b>

```json  
{
  "name": "queries[0].variables.tenantId",
  "metaInformation": "infohub.variable.dynamic",
  "values": ["{{ tenantId }}"]
}
```  
</td></tr>
<tr><td colspan="4">Total attributes: 11</td></tr>
</table>

### Table Widget Properties 
A table is a specific type of visual set under 'userConfigurations' as a chartType of 'data_table'.  This configuration defines table columns. <br>
<table><tr><td>Attribute</td><td>Meta Information</td><td>Data Type</td><td>Description</td></tr>
<tr><td>columns[0].cell.customTemplateOptions[0].href.params</td><td>tableColumn</td><td>String</td><td>Sets parameters that are passed into a linkable object in a cell. This custom template/param is used only if the same cell has more than 1 field shown. 

```json  
{
  "name": "columns[0].cell.customTemplateOptions[0].href.params",
  "metaInformation": "tableColumn",
  "values": ["workQueueId={{id}}"]
}
```  
</td></tr>
<tr><td>columns[0].cell.dateFormat</td><td>tableColumn</td><td>String</td><td>A way to override and set a data format for a table cell.

```json  
{
  "name": "columns[2].cell.dateFormat",
  "metaInformation": "tableColumn",
  "values": ["DD MMM YYYY"]
}
```  
</td></tr>
<tr><td>columns[0].cell.customTemplate</td><td>tableColumn</td><td>String</td><td>Defines the format for the data in the cell.<br><b>Possible Values: numberTpl, linkTpl, textTpl, dateTpl, currencyTpl, assigneeTpl, percentTpl</b>

```json  
{
  "name": "columns[0].cell.customTemplate",
  "metaInformation": "tableColumn",
  "values": ["linkTpl"]
}
```  
</td></tr>
<tr><td>columns[0].cell.customTemplateOptions[0].customTemplate</td><td>tableColumn</td><td>String</td><td>Defines the format for the data in the cell.  This custom template is used only if the same cell has more than 1 field shown. <br><b>Possible Values: numberTpl, linkTpl, textTpl, dateTpl, currencyTpl, assigneeTpl, percentTpl</b>

```json  
{
  "name": "columns[0].cell.customTemplateOptions[0].customTemplate",
  "metaInformation": "tableColumn",
  "values": ["linkTpl"]
}
```  
</td></tr>
<tr><td>columns[0].cell.customTemplateOptions[0].key</td><td>tableColumn</td><td>null</td><td>null

```json  
{
  "name": "columns[0].cell.customTemplateOptions[0].key",
  "metaInformation": "tableColumn",
  "values": ["Shipment"]
}
```  
</td></tr>
<tr><td>columns[0].cell.label</td><td>tableColumn</td><td>String</td><td>A cell label is the value that will be displayed inside of the cell. A value of {{ product.partNumber}}, will read from the input JSON data, after transformation and print out the value of 'partNumber' in the cell.

```json  
{
  "name": "columns[0].cell.label",
  "metaInformation": "tableColumn",
  "values": ["{{ product.partNumber }}"]
}
```  
</td></tr>
<tr><td>selectableRow.enable</td><td>tableOption</td><td>Boolean</td><td>If true, this allows the rows in a table to be selected by the end user.  For this to be used, your data query must return a unique value for 'Id' in the result. <br><b>Possible Values: true, false</b>

```json  
{
  "name": "selectableRow.enable",
  "metaInformation": "tableOption",
  "values": [false]
}
```  
</td></tr>
<tr><td>horizontalScroll.enable</td><td>tableOption</td><td>Boolean</td><td>If true, the table will have a horizontal scroll bar.<br><b>Possible Values: true, false</b>

```json  
{
  "name": "horizontalScroll.enable",
  "metaInformation": "tableOption",
  "values": [true]
}
```  
</td></tr>
<tr><td>stripes</td><td>tableOption</td><td>Boolean</td><td>Specify true if you want the table to have a striped row by row look.<br><b>Possible Values: true, false</b>

```json  
{
  "name": "stripes",
  "metaInformation": "tableOption",
  "values": [false]
}
```  
</td></tr>
<tr><td>columns[0].currencyCode</td><td>tableColumn</td><td>String</td><td>If the table cell is a currencyTpl, this variable will set the currency values currency.

```json  
{
  "name": "columns[10].currencyCode",
  "metaInformation": "tableColumn",
  "values": ["{{ valueCurrency }}"]
}
```  
</td></tr>
<tr><td>columns[0].cell.href.type</td><td>tableColumn</td><td>String</td><td>The type of linkable object in the cell. The cell can link to several different objects in the system.<br><b>Possible Values: WORK_QUEUE, CUI_SHELL, LAYOUT_TEMPLATE, LAYOUT</b>

```json  
{
  "name": "columns[0].cell.href.type",
  "metaInformation": "tableColumn",
  "values": ["LAYOUT_TEMPLATE"]
}
```  
</td></tr>
<tr><td>columns[0].sortable</td><td>tableColumn</td><td>Boolean</td><td>Specifies if the column in can be sorted by the user.<br><b>Possible Values: true, false</b>

```json  
{
  "name": "columns[0].sortable",
  "metaInformation": "tableColumn",
  "values": [false]
}
```  
</td></tr>
<tr><td>selectFirstRow</td><td>tableOption</td><td>Boolean</td><td>If 'selectableRow.enable' is enabled, this property will select the first row of the table.<br><b>Possible Values: true, false</b>

```json  
{
  "name": "selectFirstRow",
  "metaInformation": "tableOption",
  "values": [false]
}
```  
</td></tr>
<tr><td>columns[0].maxNumber</td><td>tableColumn</td><td>null</td><td>null

```json  
{
  "name": "columns[5].maxNumber",
  "metaInformation": "tableColumn",
  "values": [365]
}
```  
</td></tr>
<tr><td>columns[0].cell.customTemplateOptions[0].label</td><td>tableColumn</td><td>String</td><td>Defines the text to display in the cell (or portion of the cell).  This custom template is used only if the same cell has more than 1 field shown. 

```json  
{
  "name": "columns[0].cell.customTemplateOptions[0].label",
  "metaInformation": "tableColumn",
  "values": ["{{ logicalName }}"]
}
```  
</td></tr>
<tr><td>columns[0].cell.size</td><td>tableColumn</td><td>String</td><td>Defines how big the specific cell is. <br><b>Possible Values: sm, md, lg, xlg</b>

```json  
{
  "name": "columns[3].cell.size",
  "metaInformation": "tableColumn",
  "values": ["lg"]
}
```  
</td></tr>
<tr><td>columns[0].cell.customTemplateOptions[0].href.id</td><td>tableColumn</td><td>String</td><td>If a customTemplate is set to 'linkTpl, this attribute can be used to set the linkable element name.  The name is based on the type set. This custom param is used only if the same cell has more than 1 field shown.

```json  
{
  "name": "columns[0].cell.customTemplateOptions[0].href.id",
  "metaInformation": "tableColumn",
  "values": ["SHIPMENT_WORK_QUEUES_ISSUES_VIEW_ALL_LAYOUT_TEMPLATE"]
}
```  
</td></tr>
<tr><td>columns[0].cell.customTemplateOptions[0].href.type</td><td>tableColumn</td><td>String</td><td>The type of linkable object in the cell. The cell can link to several different objects in the system.  This custom param is used only if the same cell has more than 1 field shown.<br><b>Possible Values: WORK_QUEUE, CUI_SHELL, LAYOUT_TEMPLATE, LAYOUT</b>

```json  
{
  "name": "columns[0].cell.customTemplateOptions[0].href.type",
  "metaInformation": "tableColumn",
  "values": ["LAYOUT_TEMPLATE"]
}
```  
</td></tr>
<tr><td>pageInput.enable</td><td>tableOption</td><td>Boolean</td><td>If true, the table will allow the end user to select the page of results they wish to view. <br><b>Possible Values: true, false</b>

```json  
{
  "name": "pageInput.enable",
  "metaInformation": "tableOption",
  "values": [true]
}
```  
</td></tr>
<tr><td>columns[0].cell.icon</td><td>tableColumn</td><td>String</td><td>A carbon named icon to show inside a cell.

```json  
{
  "name": "columns[3].cell.icon",
  "metaInformation": "tableColumn",
  "values": ["arrow--up-right"]
}
```  
</td></tr>
<tr><td>columns[0].header.label</td><td>tableColumn</td><td>String</td><td>Used to specify the name of the column's header. A visible string in the column header.

```json  
{
  "name": "columns[0].header.label",
  "metaInformation": "tableColumn",
  "values": ["SKU ID"]
}
```  
</td></tr>
<tr><td>columns[0].cell.tooltip</td><td>tableColumn</td><td>String</td><td>Used to specify a tooltip for the column on mouse hover.

```json  
{
  "name": "columns[5].cell.tooltip",
  "metaInformation": "tableColumn",
  "values": ["{{ detailedDescription }}"]
}
```  
</td></tr>
<tr><td>columns[0].hidden</td><td>tableColumn</td><td>Boolean</td><td>Used to specify if the column is hidden.  Default of false.<br><b>Possible Values: true, false</b>

```json  
{
  "name": "columns[0].hidden",
  "metaInformation": "tableColumn",
  "values": [false]
}
```  
</td></tr>
<tr><td>columns[0].cell.href.id</td><td>tableColumn</td><td>String</td><td>If a customTemplate is set to 'linkTpl, this attribute can be used to set the linkable element name.

```json  
{
  "name": "columns[0].cell.href.id",
  "metaInformation": "tableColumn",
  "values": ["DEFAULT_INVENTORY_DETAIL_LAYOUT_TEMPLATE"]
}
```  
</td></tr>
<tr><td>columns[0].cell.href.params</td><td>tableColumn</td><td>String</td><td>Sets parameters that are passed into a linkable object in a cell. 

```json  
{
  "name": "columns[0].cell.href.params",
  "metaInformation": "tableColumn",
  "values": ["inventoryId={{ id }},hiddenLayoutSections=queue"]
}
```  
</td></tr>
<tr><td>columns[0].cell.customTemplateOptions[0].href.context</td><td>widgetOption</td><td>String</td><td>The context of the link.  The link can direct to a work queue, of layout template for example. This custom template/param is used only if the same cell has more than 1 field shown.<br><b>Possible Values: WORK_QUEUE, CUI_SHELL, LAYOUT_TEMPLATE, LAYOUT</b>

```json  
{
  "name": "columns[0].cell.customTemplateOptions[0].href.context",
  "metaInformation": "widgetOption",
  "values": ["WORK_QUEUE"]
}
```  
</td></tr>
<tr><td>columns[0].cell.styleOptions.tooltipPlacement</td><td>tableColumn</td><td>String</td><td>The placement for a tooltip inside a cell. <br><b>Possible Values: right, left, bottom, top</b>

```json  
{
  "name": "columns[5].cell.styleOptions.tooltipPlacement",
  "metaInformation": "tableColumn",
  "values": ["left"]
}
```  
</td></tr>
<tr><td>columns[0].headers[0].label</td><td>tableColumn</td><td>String</td><td>A header label is text that will be displayed inside of the cell heading.

```json  
{
  "name": "columns[0].headers[0].label",
  "metaInformation": "tableColumn",
  "values": ["Product"]
}
```  
</td></tr>
<tr><td>stickyTableHeader</td><td>tableOption</td><td>Boolean</td><td>If true, the table header will stay in place as the results are scrolled vertically. <br><b>Possible Values: true, false</b>

```json  
{
  "name": "stickyTableHeader",
  "metaInformation": "tableOption",
  "values": [false]
}
```  
</td></tr>
<tr><td>columns[0].cell.customTemplateKey</td><td>tableColumn</td><td>null</td><td>null

```json  
{
  "name": "columns[0].cell.customTemplateKey",
  "metaInformation": "tableColumn",
  "values": ["{{ primaryBusinessObjectType }}"]
}
```  
</td></tr>
<tr><td>columns[0].sequence</td><td>tableColumn</td><td>Double</td><td>A sequence defining the order of the table column.

```json  
{
  "name": "columns[0].sequence",
  "metaInformation": "tableColumn",
  "values": [0]
}
```  
</td></tr>
<tr><td>columns[0].threshold</td><td>tableColumn</td><td>null</td><td>null

```json  
{
  "name": "columns[9].threshold",
  "metaInformation": "tableColumn",
  "values": [365]
}
```  
</td></tr>
<tr><td colspan="4">Total attributes: 32</td></tr>
</table>

### Summary Widget Properties 
The summary widget shows 1 or more KPIs.<br>
<table><tr><td>Attribute</td><td>Meta Information</td><td>Data Type</td><td>Description</td></tr>
<tr><td>items[0].value.label</td><td>detailOption</td><td>null</td><td>null

```json  
{
  "name": "items[0].value.label",
  "metaInformation": "detailOption",
  "values": ["{{ salesOrderId }}"]
}
```  
</td></tr>
<tr><td>items[0].units.direction</td><td>gridOption</td><td>String</td><td>The direction metrics flow on a summary widget. Does the content flow top to bottom first or left to right.<br><b>Possible Values: vertical, horizontal</b>

```json  
{
  "name": "items[0].units.direction",
  "metaInformation": "gridOption",
  "values": ["horizontal"]
}
```  
</td></tr>
<tr><td>items[0].count.href.labelType</td><td>gridOption</td><td>String</td><td>Defines the format for the data in the KPI.<br><b>Possible Values: numberTpl, linkTpl, textTpl, dateTpl, currencyTpl, assigneeTpl, percentTpl</b>

```json  
{
  "name": "items[0].count.href.labelType",
  "metaInformation": "gridOption",
  "values": ["numberTpl"]
}
```  
</td></tr>
<tr><td>items[0].count.href.id</td><td>gridOption</td><td>String</td><td>The Id that relates to the href.type the link so navigate to.

```json  
{
  "name": "items[0].count.href.id",
  "metaInformation": "gridOption",
  "values": ["AVERAGE_DAYS_OF_SUPPLY_LAYOUT_TEMPLATE"]
}
```  
</td></tr>
<tr><td>items[0].count.label</td><td>gridOption</td><td>String</td><td>The output value to display in the KPI.

```json  
{
  "name": "items[0].count.label",
  "metaInformation": "gridOption",
  "values": ["{{ pastduedeliveries }}"]
}
```  
</td></tr>
<tr><td>items[0].count.href.type</td><td>gridOption</td><td>String</td><td>The type of link.  For examples, does the link reference a layout or a layout template.<br><b>Possible Values: NEW_WINDOW, CUI_SHELL, LAYOUT_TEMPLATE, LAYOUT</b>

```json  
{
  "name": "items[0].count.href.type",
  "metaInformation": "gridOption",
  "values": ["LAYOUT_TEMPLATE"]
}
```  
</td></tr>
<tr><td>items[0].count.customTemplate</td><td>gridOption</td><td>String</td><td>Defines the format for the data in the KPI.<br><b>Possible Values: numberTpl, linkTpl, textTpl, dateTpl, currencyTpl, assigneeTpl, percentTpl</b>

```json  
{
  "name": "items[0].count.customTemplate",
  "metaInformation": "gridOption",
  "values": ["linkTpl"]
}
```  
</td></tr>
<tr><td>items[0].key.label</td><td>detailOption</td><td>null</td><td>null

```json  
{
  "name": "items[0].key.label",
  "metaInformation": "detailOption",
  "values": ["Sales Order ID"]
}
```  
</td></tr>
<tr><td>items[0].heading.label</td><td>gridOption</td><td>null</td><td>null

```json  
{
  "name": "items[0].heading.label",
  "metaInformation": "gridOption",
  "values": ["Past due deliveries"]
}
```  
</td></tr>
<tr><td>items[0].heading.tooltip</td><td>gridOption</td><td>String</td><td>A text tip to display at the top of the widget.

```json  
{
  "name": "items[1].heading.tooltip",
  "metaInformation": "gridOption",
  "values": ["Inventory where the days of supply value is above a specified threshold."]
}
```  
</td></tr>
<tr><td>items[0].units.label</td><td>gridOption</td><td>String</td><td>The unit the label is in.  For example, 'kg' or 'Orders' or 'Releases'.

```json  
{
  "name": "items[0].units.label",
  "metaInformation": "gridOption",
  "values": ["{{valueCurrency}}"]
}
```  
</td></tr>
<tr><td colspan="4">Total attributes: 11</td></tr>
</table>

### Grid Widget Properties 
The grid widget shows 1 or more pieces of information.  Typically textual information.<br>
<table><tr><td>Attribute</td><td>Meta Information</td><td>Data Type</td><td>Description</td></tr>
<tr><td>item[0].title</td><td>gridOption</td><td>String</td><td>A textual name to describe the item.

```json  
{
  "name": "item[0].title",
  "metaInformation": "gridOption",
  "values": ["Organization name"]
}
```  
</td></tr>
<tr><td>item[0].currencyCode</td><td>gridOption</td><td>String</td><td>A reference to the data set defining the currency of the value shown, if customTemplate is a currencyTpl.

```json  
{
  "name": "item[4].currencyCode",
  "metaInformation": "gridOption",
  "values": ["valueCurrency"]
}
```  
</td></tr>
<tr><td>item[0].customTemplate</td><td>gridOption</td><td>String</td><td>Defines the format for the data in the item.<br><b>Possible Values: numberTpl, linkTpl, textTpl, dateTpl, currencyTpl, assigneeTpl, percentTpl</b>

```json  
{
  "name": "item[17].customTemplate",
  "metaInformation": "gridOption",
  "values": ["dateTpl"]
}
```  
</td></tr>
<tr><td>item[0].name</td><td>gridOption</td><td>String</td><td>The output value if the item.

```json  
{
  "name": "item[0].name",
  "metaInformation": "gridOption",
  "values": ["organizationName"]
}
```  
</td></tr>
<tr><td>direction</td><td>gridOption</td><td>String</td><td>The direction metrics flow on a grid_details widget. Does the content flow top to bottom first or left to right.<br><b>Possible Values: vertical, horizontal</b>

```json  
{
  "name": "direction",
  "metaInformation": "gridOption",
  "values": ["horizontal"]
}
```  
</td></tr>
<tr><td>columnCount</td><td>gridOption</td><td>String</td><td>The number of vertical columns to show on a grid_details widget, given that the grid direction is set to <b>vertical</b>.<br><b>Default Value: 3</b>

```json  
{
  "name": "columnCount",
  "metaInformation": "gridOption",
  "values": ["4"]
}
```  
</td></tr>
<tr><td>innerColumnWidth</td><td>gridOption</td><td>String</td><td>The relative widths of title and name values in each grid_widget column (in percentage), given that the grid direction is set to <b>vertical</b>. Ensure that both of these width values sum to a 100.<br><b>Default Value: 50 (title) 50 (name)</b>

```json  
{
   "name": "innerColumnWidth.title",
   "metaInformation": "gridOption",
   "values": ["40"]
},
{
   "name": "innerColumnWidth.name",
   "metaInformation": "gridOption",
   "values": ["60"]
},
```  
</td></tr>
<tr><td>item[0].quantityUnit</td><td>gridOption</td><td>String</td><td>Displays a unit quantity.  If you are showing a number, this field is the quantity of at number.

```json  
{
  "name": "item[5].quantityUnit",
  "metaInformation": "gridOption",
  "values": ["quantityUnits"]
}
```  
</td></tr>
<tr><td colspan="4">Total attributes: 6</td></tr>
</table>

### Chart Widget Properties 
Chart widgets delegate to Carbon Charts.  Each supported chart has a set of input properties and criteria that can be set.<br>
<table><tr><td>Attribute</td><td>Meta Information</td><td>Data Type</td><td>Description</td></tr>
<tr><td>chart.options.axes.left.title</td><td>widgetOption</td><td>String</td><td>A textual string that shows on the left axis of a chart.

```json  
{
  "name": "chart.options.axes.left.title",
  "metaInformation": "widgetOption",
  "values": ["SUM"]
}
```  
</td></tr>
<tr><td>chart.options.axes.bottom.mapsTo</td><td>widgetOption</td><td>String</td><td>A mapping between the bottom axis of the chart and a value in the result set.

```json  
{
  "name": "chart.options.axes.bottom.mapsTo",
  "metaInformation": "widgetOption",
  "values": ["group"]
}
```  
</td></tr>
<tr><td>chart.options.axes.bottom.title</td><td>widgetOption</td><td>String</td><td>A textual string that shows on the bottom axis of a chart.

```json  
{
  "name": "chart.options.axes.bottom.title",
  "metaInformation": "widgetOption",
  "values": ["Supplier ID"]
}
```  
</td></tr>
<tr><td>chart.options.axes.left.mapsTo</td><td>widgetOption</td><td>String</td><td>A mapping between the left axis of the chart and a value in the result set.

```json  
{
  "name": "chart.options.axes.left.mapsTo",
  "metaInformation": "widgetOption",
  "values": ["value"]
}
```  
</td></tr>
<tr><td>chart.options.axes.bottom.scaleType</td><td>widgetOption</td><td>String</td><td>Defines what to show on the bottom of a chart.  If showing a text label, use label.  For numbers use linear.<br><b>Possible Values: label, time, linear</b>

```json  
{
  "name": "chart.options.axes.bottom.scaleType",
  "metaInformation": "widgetOption",
  "values": ["labels"]
}
```  
</td></tr>
<tr><td>chart.options.tooltip.showTotal</td><td>widgetOption</td><td>null</td><td>null

```json  
{
  "name": "chart.options.tooltip.showTotal",
  "metaInformation": "widgetOption",
  "values": ["true"]
}
```  
</td></tr>
<tr><td>chart.options.title</td><td>widgetOption</td><td>String</td><td>In general, any property the Carbon chart accepts can be passed to it using this syntax.  See the Carbon input properties..

```json  
{
  "name": "chart.options.title",
  "metaInformation": "widgetOption",
  "values": ["Past due order line revenue by supplier"]
}
```  
</td></tr>
<tr><td colspan="4">Total attributes: 7</td></tr>
</table>

### Other Properties 
These properties are not documented yet.<br>
<table><tr><td>Attribute</td><td>Meta Information</td><td>Data Type</td><td>Description</td></tr>
<tr><td>enableDropdown</td><td>widgetOption</td><td>null</td><td>null

```json  
{
  "name": "enableDropdown",
  "metaInformation": "widgetOption",
  "values": ["true"]
}
```  
</td></tr>
<tr><td>lineChartOptions.axes.left.scaleType</td><td>supplyDemandChartOption</td><td>null</td><td>null

```json  
{
  "name": "lineChartOptions.axes.left.scaleType",
  "metaInformation": "supplyDemandChartOption",
  "values": ["linear"]
}
```  
</td></tr>
<tr><td>size</td><td>tableOption</td><td>null</td><td>null

```json  
{
  "name": "size",
  "metaInformation": "tableOption",
  "values": ["md"]
}
```  
</td></tr>
<tr><td>defaultTypeAhead</td><td>widgetOption</td><td>null</td><td>null

```json  
{
  "name": "defaultTypeAhead",
  "metaInformation": "widgetOption",
  "values": ["{ \"OR\": [ { \"EQUALS\": [ { \"SELECT\": \"name\", \"type\": \"STRING\" }, { \"VALUE\": \"{{ comboBoxTypeAhead.typeAhead }}\", \"type\": \"STRING\" } ] }, { \"EQUALS\": [ { \"SELECT\": \"locationIdentifier\", \"type\": \"STRING\" }, { \"VALUE\": \"{{ comboBoxTypeAhead.typeAhead }}\", \"type\": \"STRING\" }] }, { \"EQUALS\": [ { \"SELECT\": \"category.name\", \"type\": \"STRING\" }, { \"VALUE\": \"{{ comboBoxTypeAhead.typeAhead }}\", \"type\": \"STRING\" }] }, { \"EQUALS\": [ { \"SELECT\": \"plannerCode\", \"type\": \"STRING\" }, { \"VALUE\": \"{{ comboBoxTypeAhead.typeAhead }}\", \"type\": \"STRING\" }] }, { \"EQUALS\": [ { \"SELECT\": \"product.category.name\", \"type\": \"STRING\" }, { \"VALUE\": \"{{ comboBoxTypeAhead.typeAhead }}\", \"type\": \"STRING\" }] }, { \"EQUALS\": [ { \"SELECT\": \"organizationIdentifier\", \"type\": \"STRING\" }, { \"VALUE\": \"{{ comboBoxTypeAhead.typeAhead }}\", \"type\": \"STRING\" }] }, { \"EQUALS\": [ { \"SELECT\": \"location.locationName\", \"type\": \"STRING\" }, { \"VALUE\": \"{{ comboBoxTypeAhead.typeAhead }}\", \"type\": \"STRING\" }] }, { \"EQUALS\": [ { \"SELECT\": \"location.locationIdentifier\", \"type\": \"STRING\" }, { \"VALUE\": \"{{ comboBoxTypeAhead.typeAhead }}\", \"type\": \"STRING\" }] }, { \"EQUALS\": [ { \"SELECT\": \"order.buyer.name\", \"type\": \"STRING\" }, { \"VALUE\": \"{{ comboBoxTypeAhead.typeAhead }}\", \"type\": \"STRING\" }] }, { \"EQUALS\": [ { \"SELECT\": \"order.buyer.organizationIdentifier\", \"type\": \"STRING\" }, { \"VALUE\": \"{{ comboBoxTypeAhead.typeAhead }}\", \"type\": \"STRING\" }] }, { \"EQUALS\": [ { \"SELECT\": \"order.vendor.name\", \"type\": \"STRING\" }, { \"VALUE\": \"{{ comboBoxTypeAhead.typeAhead }}\", \"type\": \"STRING\" }] }, { \"EQUALS\": [ { \"SELECT\": \"order.vendor.organizationIdentifier\", \"type\": \"STRING\" }, { \"VALUE\": \"{{ comboBoxTypeAhead.typeAhead }}\", \"type\": \"STRING\" }] }, { \"EQUALS\": [ { \"SELECT\": \"order.shipFromInstructionLocation.locationName\", \"type\": \"STRING\" }, { \"VALUE\": \"{{ comboBoxTypeAhead.typeAhead }}\", \"type\": \"STRING\" }] }, { \"EQUALS\": [ { \"SELECT\": \"order.shipFromInstructionLocation.locationIdentifier\", \"type\": \"STRING\" }, { \"VALUE\": \"{{ comboBoxTypeAhead.typeAhead }}\", \"type\": \"STRING\" }] }, { \"EQUALS\": [ { \"SELECT\": \"order.shipToLocation.locationName\", \"type\": \"STRING\" }, { \"VALUE\": \"{{ comboBoxTypeAhead.typeAhead }}\", \"type\": \"STRING\" }] }, { \"EQUALS\": [ { \"SELECT\": \"order.shipToLocation.locationIdentifier\", \"type\": \"STRING\" }, { \"VALUE\": \"{{ comboBoxTypeAhead.typeAhead }}\", \"type\": \"STRING\" }] }, { \"EQUALS\": [ { \"SELECT\": \"vendor.name\", \"type\": \"STRING\" }, { \"VALUE\": \"{{ comboBoxTypeAhead.typeAhead }}\", \"type\": \"STRING\" }] }, { \"EQUALS\": [ { \"SELECT\": \"vendor.organizationIdentifier\", \"type\": \"STRING\" }, { \"VALUE\": \"{{ comboBoxTypeAhead.typeAhead }}\", \"type\": \"STRING\" }] }, { \"EQUALS\": [ { \"SELECT\": \"carrier.name\", \"type\": \"STRING\" }, { \"VALUE\": \"{{ comboBoxTypeAhead.typeAhead }}\", \"type\": \"STRING\" }] }, { \"EQUALS\": [ { \"SELECT\": \"carrier.organizationIdentifier\", \"type\": \"STRING\" }, { \"VALUE\": \"{{ comboBoxTypeAhead.typeAhead }}\", \"type\": \"STRING\" }] }, { \"EQUALS\": [ { \"SELECT\": \"shipFromInstructionLocation.locationName\", \"type\": \"STRING\" }, { \"VALUE\": \"{{ comboBoxTypeAhead.typeAhead }}\", \"type\": \"STRING\" }] }, { \"EQUALS\": [ { \"SELECT\": \"shipFromInstructionLocation.locationIdentifier\", \"type\": \"STRING\" }, { \"VALUE\": \"{{ comboBoxTypeAhead.typeAhead }}\", \"type\": \"STRING\" }] }, { \"EQUALS\": [ { \"SELECT\": \"shipToLocation.locationIdentifier\", \"type\": \"STRING\" }, { \"VALUE\": \"{{ comboBoxTypeAhead.typeAhead }}\", \"type\": \"STRING\" }] }, { \"EQUALS\": [ { \"SELECT\": \"shipToLocation.locationName\", \"type\": \"STRING\" }, { \"VALUE\": \"{{ comboBoxTypeAhead.typeAhead }}\", \"type\": \"STRING\" } ] } ] }"]
}
```  
</td></tr>
<tr><td>filter.title</td><td>filterOption</td><td>null</td><td>null

```json  
{
  "name": "filter.title",
  "metaInformation": "filterOption",
  "values": ["Filters"]
}
```  
</td></tr>
<tr><td>hardCodedOptions[0].matchingString</td><td>widgetOption</td><td>null</td><td>null

```json  
{
  "name": "hardCodedOptions[0].matchingString",
  "metaInformation": "widgetOption",
  "values": [" {{comboBoxTypeAhead.typeAhead}}"]
}
```  
</td></tr>
<tr><td>viewAllLinkNavPath.path</td><td>widgetOption</td><td>null</td><td>null

```json  
{
  "name": "viewAllLinkNavPath.path",
  "metaInformation": "widgetOption",
  "values": ["\/inventory-hub\/inventory\/sku"]
}
```  
</td></tr>
<tr><td>lineChartOptions.axes.left.thresholds</td><td>supplyDemandChartOption</td><td>null</td><td>null

```json  
{
  "name": "lineChartOptions.axes.left.thresholds",
  "metaInformation": "supplyDemandChartOption",
  "values": ["null"]
}
```  
</td></tr>
<tr><td>title</td><td>widgetOption</td><td>null</td><td>null

```json  
{
  "name": "title",
  "metaInformation": "widgetOption",
  "values": ["Carrier ID {{ organizationIdentifier }}"]
}
```  
</td></tr>
<tr><td>lineChartOptions.axes.bottom.scaleType</td><td>supplyDemandChartOption</td><td>null</td><td>null

```json  
{
  "name": "lineChartOptions.axes.bottom.scaleType",
  "metaInformation": "supplyDemandChartOption",
  "values": ["time"]
}
```  
</td></tr>
<tr><td>checkProperties</td><td>widgetOption</td><td>null</td><td>null

```json  
{
  "name": "checkProperties",
  "metaInformation": "widgetOption",
  "values": ["queries[0].variables.locationNameFilter","queries[0].variables.locationIDFilter","queries[0].variables.planParentTypeFilter","queries[0].variables.planTypeFilter","queries[0].variables.planningCycleFilter","queries[0].variables.productCategoryFilter"]
}
```  
</td></tr>
<tr><td>supplyDemandTableHeader[0]</td><td>supplyDemandChartOption</td><td>null</td><td>null

```json  
{
  "name": "supplyDemandTableHeader[0]",
  "metaInformation": "supplyDemandChartOption",
  "values": ["Supply plan"]
}
```  
</td></tr>
<tr><td>lineChartOptions.curve</td><td>supplyDemandChartOption</td><td>null</td><td>null

```json  
{
  "name": "lineChartOptions.curve",
  "metaInformation": "supplyDemandChartOption",
  "values": ["curveMonotoneX"]
}
```  
</td></tr>
<tr><td>lineChartOptions.tooltip.showTotal</td><td>supplyDemandChartOption</td><td>null</td><td>null

```json  
{
  "name": "lineChartOptions.tooltip.showTotal",
  "metaInformation": "supplyDemandChartOption",
  "values": ["false"]
}
```  
</td></tr>
<tr><td>setTypeAhead</td><td>widgetOption</td><td>null</td><td>null

```json  
{
  "name": "setTypeAhead",
  "metaInformation": "widgetOption",
  "values": ["false"]
}
```  
</td></tr>
<tr><td>configureState.buttonClicked</td><td>eventSubscription</td><td>null</td><td>null

```json  
{
  "name": "configureState.buttonClicked",
  "metaInformation": "eventSubscription",
  "values": ["open"]
}
```  
</td></tr>
<tr><td>supplyDemandChart[0].label</td><td>supplyDemandChartOption</td><td>null</td><td>null

```json  
{
  "name": "supplyDemandChart[0].label",
  "metaInformation": "supplyDemandChartOption",
  "values": ["Qty"]
}
```  
</td></tr>
<tr><td>filter.placeholders.search</td><td>filterOption</td><td>null</td><td>null

```json  
{
  "name": "filter.placeholders.search",
  "metaInformation": "filterOption",
  "values": ["Search for filter"]
}
```  
</td></tr>
<tr><td>daysToDisplay</td><td>supplyDemandChartOption</td><td>null</td><td>null

```json  
{
  "name": "daysToDisplay",
  "metaInformation": "supplyDemandChartOption",
  "values": ["30"]
}
```  
</td></tr>
<tr><td>supplyDemandChart[0].name</td><td>supplyDemandChartOption</td><td>null</td><td>null

```json  
{
  "name": "supplyDemandChart[0].name",
  "metaInformation": "supplyDemandChartOption",
  "values": ["Qty"]
}
```  
</td></tr>
<tr><td>tabs[0].referenceType</td><td>tabOption</td><td>null</td><td>null

```json  
{
  "name": "tabs[0].referenceType",
  "metaInformation": "tabOption",
  "values": ["widget_definition"]
}
```  
</td></tr>
<tr><td>filter.fields[0].label</td><td>filterOption</td><td>null</td><td>null

```json  
{
  "name": "filter.fields[0].label",
  "metaInformation": "filterOption",
  "values": ["Brand"]
}
```  
</td></tr>
<tr><td>filter.fields[0].multiSelect</td><td>filterOption</td><td>null</td><td>null

```json  
{
  "name": "filter.fields[0].multiSelect",
  "metaInformation": "filterOption",
  "values": ["true"]
}
```  
</td></tr>
<tr><td>tabs[0].referenceId</td><td>tabOption</td><td>null</td><td>null

```json  
{
  "name": "tabs[0].referenceId",
  "metaInformation": "tabOption",
  "values": ["CARRIER_SHIPMENTS_TABS_INBOUND"]
}
```  
</td></tr>
<tr><td>filter.selections</td><td>filterOption</td><td>null</td><td>null

```json  
{
  "name": "filter.selections",
  "metaInformation": "filterOption",
  "values": ["{{shortParts.appliedFilters}}"]
}
```  
</td></tr>
<tr><td>showStarredQueues</td><td>tableOption</td><td>null</td><td>null

```json  
{
  "name": "showStarredQueues",
  "metaInformation": "tableOption",
  "values": [true]
}
```  
</td></tr>
<tr><td>hardCodedOptions[0].objectType</td><td>widgetOption</td><td>null</td><td>null

```json  
{
  "name": "hardCodedOptions[0].objectType",
  "metaInformation": "widgetOption",
  "values": ["Order","OrderLine"]
}
```  
</td></tr>
<tr><td>filter.placeholders.tags</td><td>filterOption</td><td>null</td><td>null

```json  
{
  "name": "filter.placeholders.tags",
  "metaInformation": "filterOption",
  "values": ["No filters selected"]
}
```  
</td></tr>
<tr><td>userPreferences</td><td>widgetOption</td><td>null</td><td>null

```json  
{
  "name": "userPreferences",
  "metaInformation": "widgetOption",
  "values": ["{{ userPreferences }}"]
}
```  
</td></tr>
<tr><td>multiLevelHeaders.maxNumberOfHeaderRows</td><td>tableOption</td><td>null</td><td>null

```json  
{
  "name": "multiLevelHeaders.maxNumberOfHeaderRows",
  "metaInformation": "tableOption",
  "values": [2]
}
```  
</td></tr>
<tr><td>csvExport.enable</td><td>widgetOption</td><td>null</td><td>null

```json  
{
  "name": "csvExport.enable",
  "metaInformation": "widgetOption",
  "values": ["true"]
}
```  
</td></tr>
<tr><td>filter.saveFilterSelections</td><td>filterOption</td><td>null</td><td>null

```json  
{
  "name": "filter.saveFilterSelections",
  "metaInformation": "filterOption",
  "values": ["true"]
}
```  
</td></tr>
<tr><td>viewAllLinkParams[0].path</td><td>widgetOption</td><td>null</td><td>null

```json  
{
  "name": "viewAllLinkParams[0].path",
  "metaInformation": "widgetOption",
  "values": ["productId={{ partNumber }}"]
}
```  
</td></tr>
<tr><td>filter.fields[0].id</td><td>filterOption</td><td>null</td><td>null

```json  
{
  "name": "filter.fields[0].id",
  "metaInformation": "filterOption",
  "values": ["Brand"]
}
```  
</td></tr>
<tr><td>hardCodedOptions[0].label</td><td>widgetOption</td><td>null</td><td>null

```json  
{
  "name": "hardCodedOptions[0].label",
  "metaInformation": "widgetOption",
  "values": ["Search \"{{comboBoxTypeAhead.typeAhead}}\" in Order IDs"]
}
```  
</td></tr>
<tr><td>configurable</td><td>tableOption</td><td>null</td><td>null

```json  
{
  "name": "configurable",
  "metaInformation": "tableOption",
  "values": [false]
}
```  
</td></tr>
<tr><td>lineChartOptions.axes.bottom.includeZero</td><td>supplyDemandChartOption</td><td>null</td><td>null

```json  
{
  "name": "lineChartOptions.axes.bottom.includeZero",
  "metaInformation": "supplyDemandChartOption",
  "values": ["false"]
}
```  
</td></tr>
<tr><td>filter.fields[0].required</td><td>filterOption</td><td>null</td><td>null

```json  
{
  "name": "filter.fields[0].required",
  "metaInformation": "filterOption",
  "values": ["false"]
}
```  
</td></tr>
<tr><td>hardCodedOptions[0].matchedFields</td><td>widgetOption</td><td>null</td><td>null

```json  
{
  "name": "hardCodedOptions[0].matchedFields",
  "metaInformation": "widgetOption",
  "values": ["[\"order.orderIdentifier\", \"orderIdentifier\"]"]
}
```  
</td></tr>
<tr><td>validTypes[0]</td><td>widgetOption</td><td>null</td><td>null

```json  
{
  "name": "validTypes[0]",
  "metaInformation": "widgetOption",
  "values": ["Organization"]
}
```  
</td></tr>
<tr><td>defaultDisplayingLegends[0]</td><td>widgetOption</td><td>null</td><td>null

```json  
{
  "name": "defaultDisplayingLegends[0]",
  "metaInformation": "widgetOption",
  "values": ["On hand inventory"]
}
```  
</td></tr>
<tr><td>defaultQuery</td><td>widgetOption</td><td>null</td><td>null

```json  
{
  "name": "defaultQuery",
  "metaInformation": "widgetOption",
  "values": ["query DemandPlanSearchResults($tenantId: String, $searchFieldsForString: SearchFieldsForStringInput, $cursorId: String, $pageLength: Int = 20, $sortBy: String = \"id\", $sortOrder: SortOrder = DESC) { demandPlanSearchResults: businessObjects(hint: {viewId: \"graph\"}, simpleFilter: {type: DemandPlan, tenantId: $tenantId, searchFieldsForString: $searchFieldsForString }, cursorParams: {first: $pageLength, after: $cursorId, sort: { fieldPath: $sortBy, order: $sortOrder } }) { totalCount pageInfo { hasNextPage endCursor } edges { cursor object { ... on DemandPlan { planType planParentType planningCycle startDate duration quantity quantityUnits product { category { name } id name partNumber status plannerCode } location { locationName locationIdentifier  } } } } } }"]
}
```  
</td></tr>
<tr><td>tabsMapping</td><td>widgetOption</td><td>null</td><td>null

```json  
{
  "name": "tabsMapping",
  "metaInformation": "widgetOption",
  "values": ["[ { \"businessObj\": \"Inventory\", \"widgetId\": \"INVENTORY_SEARCH_RESULTS\" }, { \"businessObj\": \"Shipment\", \"widgetId\": \"SHIPMENT_SEARCH_RESULTS\" }, { \"businessObj\": \"Order\", \"widgetId\": \"ORDER_SEARCH_RESULTS\" }, { \"businessObj\": \"OrderLine\", \"widgetId\": \"ORDERLINE_SEARCH_RESULTS\" }, { \"businessObj\": \"DemandPlan\", \"widgetId\": \"DEMANDPLAN_SEARCH_RESULTS\" }, { \"businessObj\": \"SupplyPlan\", \"widgetId\": \"SUPPLYPLAN_SEARCH_RESULTS\" }, { \"businessObj\": \"Product\", \"widgetId\": \"PRODUCT_SEARCH_RESULTS\" }, { \"businessObj\": \"Organization\", \"widgetId\": \"ORGANIZATION_SEARCH_RESULTS\" } ]"]
}
```  
</td></tr>
<tr><td>lineChartOptions.axes.left.mapsTo</td><td>supplyDemandChartOption</td><td>null</td><td>null

```json  
{
  "name": "lineChartOptions.axes.left.mapsTo",
  "metaInformation": "supplyDemandChartOption",
  "values": ["value"]
}
```  
</td></tr>
<tr><td>hardCodedOptions[0].queryResult</td><td>widgetOption</td><td>null</td><td>null

```json  
{
  "name": "hardCodedOptions[0].queryResult",
  "metaInformation": "widgetOption",
  "values": ["orderOccurrenceFrequenciesByType"]
}
```  
</td></tr>
<tr><td>lineChartOptions.axes.bottom.mapsTo</td><td>supplyDemandChartOption</td><td>null</td><td>null

```json  
{
  "name": "lineChartOptions.axes.bottom.mapsTo",
  "metaInformation": "supplyDemandChartOption",
  "values": ["date"]
}
```  
</td></tr>
<tr><td>clearStates</td><td>eventPayload</td><td>null</td><td>null

```json  
{
  "name": "clearStates",
  "metaInformation": "eventPayload",
  "values": ["partsShortViewAll","lineShortagesViewAll"]
}
```  
</td></tr>
<tr><td>data.scope</td><td>null</td><td>null</td><td>null

```json  
{
  "name": "data.scope",
  "metaInformation": "null",
  "values": ["shortParts.appliedFilters"]
}
```  
</td></tr>
<tr><td colspan="4">Total attributes: 48</td></tr>
</table>


# Widget display properties

The display properties defined within a widget entity control the placement and size of a widget within your layout.



### section

The section property is used to indicate which area of the layout to place the widget in.

| Section     | Key              | Description   |
| :---        | :---             | :---          | 
| Title       | layout_title     | A section to display the page context |
| Header      | layout_header    | A section to display any page controls |
| Subheader   | layout_subheader | A section to display any page subcontrols | 
| Body        | layout_body      | Widgets in the body are rendered within a [grid](https://github.com/tiberiuzuld/angular-gridster2) which can be moved with proper configurations | 
| Hidden      | layout_hidden    | A section that hides widgets from view -- logic within the widgets will execute if configured to do so | 
| Wildcard    | * (anything)     | Define your own section key -- will create an accordion with that section | 

### xPos
The horizontal position of a widget (0 - 3 when using the default gridster configuration); only compatible with the Body section 

### yPos
The vertical position of a widget (no limit when using gridster configuration); only compatible with the Body section 

### colSpan
The number of columns a widget spans; the number of columns changes depending on the width of the viewport (vp). Widgets should be configured with using the maximum number of columns as a basis.

| Breakpoint           | Columns |         
| :---                 | :---    | 
| vp >= 1056px         | 4       | 
| 1056px < vp >= 672px | 2       | 
| vp < 672px           | 1       |

Note: If a custom layout configuration is provided, then the rule is that the number of columns at each breakpoint is half the previous breakpoint rounded down.

### rowSpan
The number of rows a widget spans; with the default configuration, each row is 16px.

A simple rule of thumb to follow is that the `height of a widget (in px) = (rowSpan - 1)*16`. So if you want a widget to be 160px your `rowSpan` value should be `11`. One is subtracted from the `rowSpan` to account for the margin between widgets. Read more [here](https://github.com/tiberiuzuld/angular-gridster2/issues/224).

***


# Related Topics

* [Recommended: Loading data by using CSV files](https://github.com/IBM/intelligence-suite/wiki/Loading-data-by-using-CSV-files) It is recommended that you use a flat file simple canonical CSV format for your data loads, so that your data is easy to build, consume, and initially load. CSV files are the recommended method because they can be used to efficiently set up demo data, daily data integration, and automated data loads for production data.

* [Exploring the data model](https://github.com/IBM/intelligence-suite/wiki/Exploring-the-data-model) The data model demonstrates the relationships between the data objects used by the Intelligence Suite. The data that you load is used to populate the Control Tower dashboards and details pages.

* [Data Import 101 Tutorial](https://github.com/IBM/intelligence-suite/wiki/Tutorial-Data-Import-101)

    Learn to import bulk data by creating import rules and by uploading object files to IBM Cloud Object Storage.

* [Data Import 102 Tutorial](https://github.com/IBM/intelligence-suite-data-platform/wiki/Tutorial-Data-Import-102)

    Learn to import bulk CSV data by creating import rules with transform and by uploading CSV object files to IBM Cloud Object Storage.