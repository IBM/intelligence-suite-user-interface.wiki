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


# Related Topics

* [Recommended: Loading data by using CSV files](https://github.com/IBM/intelligence-suite/wiki/Loading-data-by-using-CSV-files) It is recommended that you use a flat file simple canonical CSV format for your data loads, so that your data is easy to build, consume, and initially load. CSV files are the recommended method because they can be used to efficiently set up demo data, daily data integration, and automated data loads for production data.

* [Exploring the data model](https://github.com/IBM/intelligence-suite/wiki/Exploring-the-data-model) The data model demonstrates the relationships between the data objects used by the Intelligence Suite. The data that you load is used to populate the Control Tower dashboards and details pages.

* [Data Import 101 Tutorial](https://github.com/IBM/intelligence-suite/wiki/Tutorial-Data-Import-101)

    Learn to import bulk data by creating import rules and by uploading object files to IBM Cloud Object Storage.

* [Data Import 102 Tutorial](https://github.com/IBM/intelligence-suite-data-platform/wiki/Tutorial-Data-Import-102)

    Learn to import bulk CSV data by creating import rules with transform and by uploading CSV object files to IBM Cloud Object Storage.