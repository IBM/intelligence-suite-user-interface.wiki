Let's say that you have a list widget and you'd like to create a search bar in order to filter through a specific attribute. In this case, the search will be used to find EXACT matches with the data you've uploaded. 

By now, you should know how to add widgets to a layout and update widgets through our public endpoints.

### Here are your next steps:
1. Create a generic UIhub combo search box.
   - This will designate a location in the state-store so that when your user presses "enter", it will emit a "search" event and place whatever they searched into the store.
2. Edit your existing list to:
   - Subscribe to the state, refresh upon any changes.
   - Grab the input from the store, use it in a query whenever a search term is used in order to limit the scope of what it returns.

Luckily, UIhub makes this easy once you've gone through the steps.

## Step 1: combo search box

As a general rule, it's safe to use existing widgets as a base for new ones - and from there we will tweak the definition for our purposes. For this tutorial, I grabbed the base combo search widget from `GET https://api.ibm.com/supplychainui/run/na/api/v1/wms/widget_definitions/COMBO_BOX_SEARCH`

Be sure to change the ID of the widget definition, and create a new subscription as usual. 

From here, cleaning up, simplifying and expanding the combo search box is fast if you want to include 1 or multiple fields to search from. In this use case, you can ignore some of the more complex/specific features of the grabbed combo search box, since we simply want to save the search term to the state-store, and do nothing more.

First, in the copied version of the combo box: 
```{
            "name": "search",
            "values": [
                "clearStates"
            ],
            "metaInformation": "stateSubscription",
            "sensitive": false,
            "readonly": false,
            "required": false
        },
        {
            "name": "clearStates",
            "values": [
                "orderFilter",
                "orderLineFilter",
                "productFilter",
                "inventoryFilter",
                "shipmentFilter",
                "supplyPlanFilter",
                "demandPlanFilter",
                "organizationFilter"
            ],
            "metaInformation": "eventPayload",
```

This is in charge of designating which filters need to be cleared whenever the search event is activated. Depending on what you're filtering, you should restrict these values. In my case, I'll be filtering on shipment objects only - so I'll adjust accordingly.
```
        {
            "name": "clearStates",
            "values": [
                "shipmentFilter"
            ],
            "metaInformation": "eventPayload"
         }
```
### Note
You will also find `validTypes[i]`, and `hardCodedOptions[i]` scattered through the WMS definition, you'd want to strip those down as well to only include the object type you want. Each index is associated with whatever business object you set.
hardCodedOptions can be used to customize the message of the dropdown. In my case, I only changed the dropdown for shipments to be 

```
{
            "name": "hardCodedOptions[0].label",
            "values": [
                "Search Parcel \"{{comboBoxTypeAhead.typeAhead}}\" in Shipments"
            ],
            "metaInformation": "widgetOption",
            "sensitive": false,
            "readonly": false,
            "required": false
        },
```
As far as a simple search goes, you're basically done. No need to look at the query and transformation, as that is used for Data Explorer. If you must, you can tweak those as you please. However, refer to the original combo box search you copied to make sure you're not missing anything if something goes wrong. 

### Test the search widget
Add your widget to a layout and try searching. In order for the combo box to emit the event, you will need to type in your string, and then click on the little drop down that appears. Then:
Open redux dev tools -> UIHub state -> subscribable -> find object type, and you'll see the search string. **Remember this!**

You can edit the dropdown in the WMS file under the `hardCodedOptions` associated with your object. If something doesn't work, check the steps above and refer to the original combo search box again.

## Step 2: List widget
Now that we've created our search box and have a place to store the user input, we will update our existing list widget to update on changes to the state, and use the input in a query.

This is the starting query I'm going to use:
```
query shipmentsList(
    $tenantId: String!, 
    $cursorId: String, 
    $pageLength: Int, 
    $sortBy: String = "shipmentIdentifier", 
    $sortOrder: SortOrder = DESC
) {
  shipmentsList: businessObjects(
    simpleFilter: {tenantId: $tenantId, type: Shipment}, 
    hint: {viewId: "graph"}, 
    cursorParams: {after: $cursorId, first: $pageLength, 
      sort: {fieldPath: $sortBy, order: $sortOrder}
    }) {
    totalCount
    pageInfo {
      endCursor
      hasNextPage
    }
    edges {
      cursor
      object {
        ... on Shipment {
          id
          shipmentIdentifier
          shipmentType
          status
          statusByDate
          parcelTrackingNumber
        }
      }
    }
  }
}
```

As you can see, this will just return all of the shipments objects we can find for this tenant. I'll change this query to restrict the returned objects to only be those with a matching `parcelTrackingNumber` with whatever the user searches.

It's pretty simple from here: We'll make a boolean expression that defaults to true, and use that in the advanced filter. If no boolean expression is given, it'll return all objects - otherwise the passed boolean expression will be used to filter results.

```
query shipmentsList(
    $tenantId: String!, 
    $cursorId: String, 
    $pageLength: Int, 
    $sortBy: String = \"shipmentIdentifier\", 
    $sortOrder: SortOrder = DESC, 
    $parcelSearch: BooleanExp = { CONSTANT_VALUE: true }
) { 
   shipmentsList: businessObjects( 
      simpleFilter: { tenantId: $tenantId, type: Shipment }, 
      advancedFilter:{ AND:[ $parcelSearch ] } 
      hint: {viewId: \"graph\"}, 
      cursorParams: { 
         after: $cursorId, first: $pageLength, 
         sort: { fieldPath: $sortBy, order: $sortOrder}}
) {
  totalCount
    pageInfo {
      endCursor
      hasNextPage
    }
    edges {
      cursor
      object {
        ... on Shipment {
          id
          shipmentIdentifier
          shipmentType
          status
          statusByDate
          parcelTrackingNumber
        }
      }
    }
  }
}
```

Note how easy it is to expand to more objects to search through. It will be as simple as adding another filter, and adding that into the advancedFilter - however you should change the operator from an `AND` to an `OR`. In the combo box, you'd increase the number of valid objects and set them up the same way you've set up your single object. You can always go back to the original combo box you copied for more details.


Now, use the new query in your wms definition. There are a few other changes you must now add inside the dev configurations:

```
{
            "name": "checkProperties",
            "values": [
                "queries[0].variables.{{variable you want. For example, parcel search}}"
            ],
            "metaInformation": "widgetOption",
}
```

You then need to set the actual boolean expression that will be passed in. In my case, I want the `parcelTrackingNumber` of this shipment object to EQUAL the value the user typed in. Your expression could be anything you want. 
```
{
            "name": "queries[0].variables.parcelSearch",
            "values": [
                "{ \"EQUALS_ANY\": [ { \"SELECT\": \"parcelTrackingNumber\", \"type\": \"STRING\" }, { \"VALUES\": \"{{ search.Shipment.searchString }}\", \"type\": \"STRING\"} ] }"
            ],
            "metaInformation": "infohub.variable.dynamicExpr",
},
```
Keep in mind that the variable I'm passing in is {{ search.Shipment.searchString }}. This is the location where the combo search box has saved the user's input in the state.

Now, we'll refresh the widget whenever the search event is fired by the combo search box.
```
{
            "name": "search",
            "values": [
                "refreshData"
            ],
            "metaInformation": "stateSubscription",
        },
```

This should be all of the changes needed in order for our list to update and filter based on our boolean expression.

# Related Topics

* [Recommended: Loading data by using CSV files](https://github.com/IBM/intelligence-suite/wiki/Loading-data-by-using-CSV-files) It is recommended that you use a flat file simple canonical CSV format for your data loads, so that your data is easy to build, consume, and initially load. CSV files are the recommended method because they can be used to efficiently set up demo data, daily data integration, and automated data loads for production data.

* [Exploring the data model](https://github.com/IBM/intelligence-suite/wiki/Exploring-the-data-model) The data model demonstrates the relationships between the data objects used by the Intelligence Suite. The data that you load is used to populate the Control Tower dashboards and details pages.

* [Data Import 101 Tutorial](https://github.com/IBM/intelligence-suite/wiki/Tutorial-Data-Import-101)

    Learn to import bulk data by creating import rules and by uploading object files to IBM Cloud Object Storage.

* [Data Import 102 Tutorial](https://github.com/IBM/intelligence-suite-data-platform/wiki/Tutorial-Data-Import-102)

    Learn to import bulk CSV data by creating import rules with transform and by uploading CSV object files to IBM Cloud Object Storage.