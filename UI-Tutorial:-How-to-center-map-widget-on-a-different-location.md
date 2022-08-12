By default, map widgets are centered on the United States. To change this, you can supply the latitude and longitude of a different coordinate to center the map there instead. 

Simply include the following in your map widget definition:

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

For an example of a map widget definition, see [plantLocationsDetailMap](https://github.com/IBM/intelligence-suite-supply-chain-solutions/blob/main/supply-chain-use-cases/renewable-energy-management/ui-dashboard-widgets/widget-plantLocationDetailsMap.json).