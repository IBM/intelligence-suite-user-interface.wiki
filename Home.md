Welcome to the intelligence-suite-user-interface wiki! The intention of this wiki is to provide you with tutorials on how to construct the different UI pages and widgets that are available. 

# Overview

Data is visualized to users in cards. There are several different types of cards that display information in various forms such as a table, chart, and so on. Cards can be created using the Card Builder (LINK). In the screenshot below, a bar chart card (“Past due order line value by supplier”), a grid details card (“Shipments in transit” and “Supply order lines due for receipt today”), and data table cards (“Supply inventory with excess stock”, “Supply inventory approaching out of stock”) are shown.  
Cards are grouped and arranged in layout templates which then appear in the application as dashboard tabs or as detail pages within the data explorer or work queue details. Layout templates can be designed to display as a dashboard tab using the Dashboard builder. For a more in depth explanation on the concepts involved, please visit this wiki page on [Terminology and Concepts](https://github.com/IBM/intelligence-suite-user-interface/wiki/Terminology-and-Concepts).

In addition to the functionality surfaced in builders, advanced capabilities are available to developers through the WMS APIs. Extending the data explorer or work queue pages are also done through WMS API calls. 

![Overview](https://github.com/IBM/intelligence-suite-user-interface/blob/main/images/home1.png)

# Builder content
* [Card builder](Card-builder)
* [Dashboard builder](Dashboard-builder)

# Data explorer content
* [Data explorer overview](Data-explorer)
* [Data explorer extensibility](Data-explorer-extensibility)
* [Data explorer queries](Queries%3A-Data-explorer)

# Work queues content
* [Overriding work queue cards for Standard Work Queues](Overriding-Work-Queue-Cards-for-Standard-Work-Queues)
* [Overriding work queue cards for Lightweight Work Queues](Overriding-Work-Queue-Cards-for-Lightweight-Work-Queues)
* [Work queues queries](Queries%3A-Work-queues)

# Overall Understanding
* [Customizing widgets](Customizing-cards)
* [Layout optional features](Layout-optional-features)
* [Terminology and Concepts](Terminology-and-Concepts)
* [Widget Definition Properties](Widget-Definition-Properties)
* [Card and Layout States](Card-and-Layout-States)
* [Widget Management API](Widget-Management-API)
* [Card Types](Card-Types)
* [Troubleshooting IH queries from UI](Troubleshooting-IH-queries-from-UI)
* [User management](User-management)

# Walkthrough: Creating cards through Builders
* [UI Tutorial 7: Metric widget](UI-Tutorial-7%3A-Metric-widget)
* [UI Tutorial 8: List widget](UI-Tutorial-8%3A-List-widget)
* [UI Tutorial: How to use transformations within a widget definition to customize a card](UI-Tutorial%3A-How-to-use-transformations-within-a-widget-definition-to-customize-a-card)

# Walkthrough: Creating cards through API
* [UI Tutorial 1: New tab](UI-Tutorial-1%3A-New-tab)
* [UI Tutorial 2: Donut chart](UI-Tutorial-2%3A-Donut-chart)
* [UI Tutorial 3: Bar chart](UI-Tutorial-3%3A-Bar-chart)
* [UI Tutorial 4: Meter chart](UI-Tutorial-4%3A-Meter-chart)
* [UI Tutorial 5: Add filters](UI-Tutorial-5%3A-Add-filters)
* [UI Tutorial 6: Add new filters](UI-Tutorial-6%3A-Add-new-filters)
* [UI Tutorial 9: Modify detail page](UI-Tutorial-9%3A-Modify-detail-page)
* [UI Tutorial: Time Phased Table Widget](UI-Tutorial%3A-Time-Phased-Table-Widget)

# Advanced Tutorials
* [UI Tutorial: Adding attribute search to a page](UI-Tutorial%3A-Adding-attribute-search-to-a-page)
* [UI Tutorial: Add links to Ids](UI-Tutorial%3A-Add-links-to-Ids)
* [UI Tutorial: Custom UI Data Templates](UI-Tutorial%3A-Custom-UI-Data-Templates)
* [UI Tutorial: Customizing value format within a widget](UI-Tutorial%3A-Customizing-value-format-within-widget)
* [UI Tutorial: Custom UI Data Templates](UI-Tutorial%3A-Custom-UI-Data-Templates)
* [UI Tutorial: How to center map widget on a different location](UI-Tutorial%3A-How-to-center-map-widget-on-a-different-location)
* [UI Tutorial: Data table and iframe widget interaction](UI-Tutorial%3A-Data-table-and-iframe-widget-interaction)
* [UI Tutorial: How to change layout template under Additional Details on Work Item Resolution page](UI-Tutorial%3A-How-to-change-layout-template-under-Additional-Details-on-Work-Item-Resolution-Page)
* [UI Tutorial: How to remove a widget from a page](UI-Tutorial%3A-How-to-remove-a-widget-from-a-page)
* [UI Tutorial: Using alternate data sources in a widget](UI-Tutorial%3A-Using-alternate-data-sources-in-a-widget)
* [UI Tutorial: Working with date and time information](UI-Tutorial%3A-Working-with-Date-and-Time-Information)
* [UI Tutorial: Export table widget data as CSV file](UI-Tutorial%3A-Export-table-widget-data-as-CSV-file)


# Related Topics

* [Recommended: Loading data by using CSV files](https://github.com/IBM/intelligence-suite/wiki/Loading-data-by-using-CSV-files) It is recommended that you use a flat file simple canonical CSV format for your data loads, so that your data is easy to build, consume, and initially load. CSV files are the recommended method because they can be used to efficiently set up demo data, daily data integration, and automated data loads for production data.

* [Exploring the data model](https://github.com/IBM/intelligence-suite/wiki/Exploring-the-data-model) The data model demonstrates the relationships between the data objects used by the Intelligence Suite. The data that you load is used to populate the Control Tower dashboards and details pages.

* [Data Import 101 Tutorial](https://github.com/IBM/intelligence-suite/wiki/Tutorial-Data-Import-101)

    Learn to import bulk data by creating import rules and by uploading object files to IBM Cloud Object Storage.

* [Data Import 102 Tutorial](https://github.com/IBM/intelligence-suite-data-platform/wiki/Tutorial-Data-Import-102)

    Learn to import bulk CSV data by creating import rules with transform and by uploading CSV object files to IBM Cloud Object Storage.