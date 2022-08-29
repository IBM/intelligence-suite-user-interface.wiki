### Overview

An export feature can be enabled on a table widget to generate a CSV file with the widget's current data. 

With the kebab menu icon added to a widget definition, the `Export as CSV` kebab menu item can be surfaced by including the `export_csv` item as one of the kebab menu icon options.

### Configurations

```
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
     "export_csv"
  ],
  "metaInformation": "widgetOption"
},
```


### Visual Changes

Adding the configurations above to a table widget definition will result in a kebab menu displaying in the top-right corner of the table widget. The kebab menu will have an item for the export feature titled `Export as CSV`.

![Visual changes](https://github.com/IBM/intelligence-suite-user-interface/blob/main/images/tutorial_exportcsv1.png)

### Behavior

Clicking the newly surfaced `Export as CSV` menu item will initiate a download of a CSV file with the widget's current data.

![Behavior](https://github.com/IBM/intelligence-suite-user-interface/blob/main/images/tutorial_expostcsv2.gif)


# Related Topics

* [Recommended: Loading data by using CSV files](https://github.com/IBM/intelligence-suite/wiki/Loading-data-by-using-CSV-files) It is recommended that you use a flat file simple canonical CSV format for your data loads, so that your data is easy to build, consume, and initially load. CSV files are the recommended method because they can be used to efficiently set up demo data, daily data integration, and automated data loads for production data.

* [Exploring the data model](https://github.com/IBM/intelligence-suite/wiki/Exploring-the-data-model) The data model demonstrates the relationships between the data objects used by the Intelligence Suite. The data that you load is used to populate the Control Tower dashboards and details pages.

* [Data Import 101 Tutorial](https://github.com/IBM/intelligence-suite/wiki/Tutorial-Data-Import-101)

    Learn to import bulk data by creating import rules and by uploading object files to IBM Cloud Object Storage.

* [Data Import 102 Tutorial](https://github.com/IBM/intelligence-suite-data-platform/wiki/Tutorial-Data-Import-102)

    Learn to import bulk CSV data by creating import rules with transform and by uploading CSV object files to IBM Cloud Object Storage.