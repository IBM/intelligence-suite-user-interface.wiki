By default, map cards are centered on the United States. To change this, you can supply the latitude and longitude of a different coordinate to center the map there instead. 

Simply include the following in your map card's widget definition:

```

        {
            "name": "mapCenter.latitude",
            "values": [
                "134.354806"
            ],
            "metaInformation": "widgetOption"
        },
        {
            "name": "mapCenter.longitude",
            "values": [
                "-25.610111"
            ],
            "metaInformation": "widgetOption"
        },


```

For an example of a map card widget definition, see [plantLocationsDetailMap](https://github.com/IBM/intelligence-suite-supply-chain-solutions/blob/main/supply-chain-use-cases/renewable-energy-management/ui-dashboard-widgets/widget-plantLocationDetailsMap.json).



Furthermore, you can dynamically set the map center by substituting the values above to values provided by transformations just like any other widgets.

Say we have a transformation: 

```
"{"errors":"{{#? this.errors}}","totalCount":"{{this.data.businessObjects.totalCount}}","results": {"latitude": "{{this.object.locationCoordinates?.split(',')?.[1]}}", "longitude": "{{this.object.locationCoordinates?.split(',')?.[0]}}"}}}}"

```
then you can apply the values into the map settings like:

```

        {
            "name": "mapCenter.latitude",
            "values": [
                "{{latitude}}"
            ],
            "metaInformation": "widgetOption"
        },
        {
            "name": "mapCenter.longitude",
            "values": [
                "{{longitude}}"
            ],
            "metaInformation": "widgetOption"
        },


```