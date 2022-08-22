### Summary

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