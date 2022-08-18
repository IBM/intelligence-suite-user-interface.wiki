
UIHub layouts contain certain optional features that can be selectively disabled through the query parameter `disabledLayoutFeatures`. This behaviour may be desired for scenarios where an instance of UIHUb is embedded in an iframe and there would be duplication between the embedded instance and the hosting one. It is important to note, however, that the feature disabling relies on the query parameter and may not be persisted if any links are clicked. The current set of features that can be disabled is as follows:
| Feature | Configuration Flag |
| --- | --- |
| Watson Assistant | _ivAssistantEnabled_ |
| timestamp | _timestampEnabled_ |
| breadcrumb | _breadcrumbEnabled_ |

# Configuration

To disable one or more optional layout features, simply provide the features' configuration flags as a comma-separated list in the value of `disabledLayoutFeatures`. For example:
```
<uihub-url>?disabledLayoutFeatures=ivAssistantEnabled,timestampEnabled
```

***


# Related Topics

* [Recommended: Loading data by using CSV files](https://github.com/IBM/intelligence-suite/wiki/Loading-data-by-using-CSV-files) It is recommended that you use a flat file simple canonical CSV format for your data loads, so that your data is easy to build, consume, and initially load. CSV files are the recommended method because they can be used to efficiently set up demo data, daily data integration, and automated data loads for production data.

* [Exploring the data model](https://github.com/IBM/intelligence-suite/wiki/Exploring-the-data-model) The data model demonstrates the relationships between the data objects used by the Intelligence Suite. The data that you load is used to populate the Control Tower dashboards and details pages.

* [Data Import 101 Tutorial](https://github.com/IBM/intelligence-suite/wiki/Tutorial-Data-Import-101)

    Learn to import bulk data by creating import rules and by uploading object files to IBM Cloud Object Storage.

* [Data Import 102 Tutorial](https://github.com/IBM/intelligence-suite-data-platform/wiki/Tutorial-Data-Import-102)

    Learn to import bulk CSV data by creating import rules with transform and by uploading CSV object files to IBM Cloud Object Storage.