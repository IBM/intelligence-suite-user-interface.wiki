## Time phased Table Widget

This widget is the replacement for the time series data table. 
![Time phased table](https://github.com/IBM/intelligence-suite-user-interface/blob/main/images/tutorial_timePhasedTable1.png)

<details>
  <summary>Sample widget configuration</summary>

```json
    {
      "name": "resources[0].serviceName",
      "values": ["infohub"],
      "metaInformation": "resourceOption"
    },
    {
      "name": "resources[0].request.path",
      "values": [""],
      "metaInformation": "resourceOption"
    },
    {
      "name": "resources[0].request.method",
      "values": ["POST"],
      "metaInformation": "resourceOption"
    },
    {
      "name": "resources[0].request.body.variables",
      "values": [
        "{\"tenantId\":\"{{$session.tenantId}}\",\"today\":\"{{ $root.$time.today }}\",\"oneMonthFromToday\":\"{{ $root.$time.oneMonthFromToday }}\"}"
      ],
      "metaInformation": "resourceOption"
    },
    {
      "name": "resources[0].request.body.query",
      "values": [
        "query TimePhasedTableWidget($tenantId: String, $today: String, $oneMonthFromToday: String) { businessObjects(hint: {viewId: \"graph\"}, cursorParams: {sort: {fieldPath: \"updateReceived\", order: ASC}, first: 50}, simpleFilter: {tenantId: $tenantId, type: Inventory}) { totalCount edges { cursor object { id ... on Inventory { quantity product { id partNumber } location { locationIdentifier locationName id } demandPlansForThisInv: references(referenceCriteria: [{fieldName: \"product\", referencePath: \"product\"}, {fieldName: \"location\", referencePath: \"location\"}], cursorParams: {sort: {fieldPath: \"startDate\", order: ASC}}, simpleFilter: {type: DemandPlan}, advancedFilter: {AND: [ {LESS_THAN: [{SELECT: \"startDate\", type: STRING}, {VALUE: $oneMonthFromToday, type: STRING}]}, {GREATER_THAN: [{SELECT: \"startDate\", type: STRING}, {VALUE: $today, type: STRING}]}, {EQUALS: [{SELECT: \"planParentType\", type: STRING}, {VALUE: \"PLAN\", type: STRING}]}, ]}) { edges { object { ... on DemandPlan { id planParentType startDate quantity } } } } } } } } }"
      ],
      "metaInformation": "resourceOption"
    },
    {
      "name": "resources[0].request.headers.Content-Type",
      "values": ["application/json"],
      "metaInformation": "resourceOption"
    },
    {
      "name": "resources[0].request.headers.Authorization",
      "values": ["Bearer {{ $session.infohubToken }}"],
      "metaInformation": "resourceOption"
    },
    {
      "name": "resources[0].template",
      "values": [
        "{{function(){ var dayList = new Array(30).fill(null).map((date, i) => 'date' + (i + 2)); var res = $root.response.data.businessObjects.edges.map((entry) => { return { date0: entry.object.product.partNumber, date1: entry.object.location.locationName, }; }); $root.response.data.businessObjects.edges.map((edge, index) => { if (!edge.object.demandPlansForThisInv.edges.length) { dayList.forEach((day, i) => (res[index][day] = 0)); } else { var aggregation = edge.object.demandPlansForThisInv.edges.reduce( (agg, edge) => { agg[edge.object.startDate] ? (agg[edge.object.startDate] += edge.object.quantity) : (agg[edge.object.startDate] = edge.object.quantity); return agg; }, {} ); dayList.forEach((day, i) => { var keys = Object.keys(aggregation); res[index][day] = aggregation[keys[i]]? aggregation[keys[i]] : 0; }); } }); return { results: res }; } }}"
      ],
      "metaInformation": "resourceOption"
    },
    {
      "name": "columns",
      "values": [
        "{\"{{ #each new Array(32).fill('{{date').map((today, i)=> today + i) }}\": {\"header\": [{\"{{#if $index === 0}}\": {\"label\": \"Inventory ID\"}},{\"{{#elseif $index === 1}}\": {\"label\": \"Location\"}},{\"{{#else}}\": {\"label\": \"{{new Date(new Date($root.$time.today).setDate(new Date().getDate() + $index - 2)).toISOString().slice(0,10)}}\"}}],\"cell\": { \"label\": \"{{this}}}}\" },\"sequence\": \"{{$index}}\" }} "
      ],
      "metaInformation": "tableOption"
    },
    {
      "name": "widgetInitialized",
      "values": ["refreshData"],
      "metaInformation": "eventSubscription"
    },

```
</details>

The time phased data table is different from other data tables since its a transposed data table. As a result, we will need transformation to format the data in a particular way since transposed data table is not natively supported. Once we get the data from infohub we will need to use data transform this into a particular format such as:


<details>
  <summary>Time phased data from transformation</summary>

```json
{
  "results": [
    {
      "date0": "Supply plan",
      "date1": 0,
      "date2": 0,
      "date3": 0,
      "date4": 0,
      "date5": 0,
      "date6": 0,
      "date7": 0
    },
    {
      "date0": "Demand plan",
      "date1": 0,
      "date2": 0,
      "date3": 0,
      "date4": 0,
      "date5": 0,
      "date6": 0,
      "date7": 0
    }
  ]
}
```
</details>

where `dateX` is the values on the Xth column of the data table. The `dateX` can be any string values as long as you have a way to access them in the column transformation that we will talk about soon.
You can see an example transformation above under the `resources[0].template`

After the first transformation, we can now construct a format of data that can be interpolated and used for data table. With the above input,  we will need to write a second data transformation, an example can be found above under the `"name": "columns",`.

With the second transformation, we transformed data into something like this:

<details>
  <summary>Time phased data from second transformation</summary>

```json
[
  {
    "header": {
      "label": ""
    },
    "cell": {
      "label": "{{date0}}"
    },
    "sequence": 0
  },
  {
    "header": {
      "label": "{{new Date(new Date($root.$time.today).setDate(new Date($root.$time.today).getDate() + $index - 1)).toISOString().slice(0,10)}}"
    },
    "cell": {
      "label": "{{date1}}"
    },
    "sequence": 1
  },
  {
    "header": {
      "label": "{{new Date(new Date($root.$time.today).setDate(new Date($root.$time.today).getDate() + $index - 1)).toISOString().slice(0,10)}}"
    },
    "cell": {
      "label": "{{date2}}"
    },
    "sequence": 2
  }
]
```
</details>

This is essentially the same configuration of the data table widget. You can add more in the column transformation as needed, 
<details>
  <summary>More column configurations</summary>

```json
  {
    "header": {
      "label": "{{new Date(new Date($root.$time.today).setDate(new Date($root.$time.today).getDate() + $index - 1)).toISOString().slice(0,10)}}"
    },
    "cell": {
      "label": "{{date2}}",
      "customTemplate": "linkTpl",
      "href": {
            "type": "CUI_SHELL", 
            "path":"/inventory-hub/inventory/sku"
      },
    },
    "sequence": 2
  }

```
</details>

***


# Related Topics

* [Recommended: Loading data by using CSV files](https://github.com/IBM/intelligence-suite/wiki/Loading-data-by-using-CSV-files) It is recommended that you use a flat file simple canonical CSV format for your data loads, so that your data is easy to build, consume, and initially load. CSV files are the recommended method because they can be used to efficiently set up demo data, daily data integration, and automated data loads for production data.

* [Exploring the data model](https://github.com/IBM/intelligence-suite/wiki/Exploring-the-data-model) The data model demonstrates the relationships between the data objects used by the Intelligence Suite. The data that you load is used to populate the Control Tower dashboards and details pages.

* [Data Import 101 Tutorial](https://github.com/IBM/intelligence-suite/wiki/Tutorial-Data-Import-101)

    Learn to import bulk data by creating import rules and by uploading object files to IBM Cloud Object Storage.

* [Data Import 102 Tutorial](https://github.com/IBM/intelligence-suite-data-platform/wiki/Tutorial-Data-Import-102)

    Learn to import bulk CSV data by creating import rules with transform and by uploading CSV object files to IBM Cloud Object Storage.