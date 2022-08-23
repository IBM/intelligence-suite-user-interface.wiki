Welcome to the intelligence-suite-user-interface wiki! The intention of this wiki is to provide you with tutorials on how to construct the different UI pages and widgets that are available. 

# Overview

A dashboard is a page that displays a variety of information and UI components, which we refer to as widgets, to users. There are several different types of _widgets_ that display information in various forms such as a data table, chart widget, and so on. These dashboards will present in the UI as tabs. For example, in the screenshot below, you will see several different dashboards: Overview, Supply, Inventory and Shipments. They are based on _layout templates_ that can be created or modified via API calls. You can customize the layout template’s definition in order to specify what the user sees when they access the dashboard. 

For a dashboard, once the user accesses the tab for the first time, a personal user _layout_ is created based on the layout template. This layout holds information such as where the widgets are placed on the page. When creating a detail page or any other page that does not show up as a tab, no user layout is created. Instead, there will just be a layout template. For a more in depth explanation on the concepts involved, please visit this wiki page on [Terminology and Concepts](https://github.com/IBM/intelligence-suite-user-interface/wiki/Terminology-and-Concepts). 
![Overview](https://github.com/IBM/intelligence-suite-user-interface/blob/main/images/home1.png)

# Tutorial content
* [UI Tutorial 1: New tab](UI-Tutorial-1%3A-New-tab)
* [UI Tutorial 2: Donut chart](UI-Tutorial-2%3A-Donut-chart)
* [UI Tutorial 3: Bar chart](UI-Tutorial-3%3A-Bar-chart)
* [UI Tutorial 4: Meter chart](UI-Tutorial-4%3A-Meter-chart)
* [UI Tutorial 5: Add filters](UI-Tutorial-5%3A-Add-filters)
* [UI Tutorial 6: Add new filters](UI-Tutorial-6%3A-Add-new-filters)
* [UI Tutorial 7: Metric widget](UI-Tutorial-7%3A-Metric-widget)
* [UI Tutorial 8: List widget](UI-Tutorial-8%3A-List-widget)
* [UI Tutorial 9: Modify detail page](UI-Tutorial-9%3A-Modify-detail-page)
* [UI Tutorial: Adding attribute search to a page](UI-Tutorial%3A-Adding-attribute-search-to-a-page)
* [UI Tutorial: Add links to Ids](UI-Tutorial%3A-Add-links-to-Ids)
* [UI Tutorial: Custom UI Data Templates](UI-Tutorial%3A-Custom-UI-Data-Templates)
* [UI Tutorial: Customizing value format within a widget](UI-Tutorial%3A-Customizing-value-format-within-widget)
* [UI Tutorial: Custom UI Data Templates](UI-Tutorial%3A-Custom-UI-Data-Templates)
* [UI Tutorial: How to center map widget on a different location](UI-Tutorial%3A-How-to-center-map-widget-on-a-different-location)
* [UI Tutorial: How to change layout template under Additional Details on Work Item Resolution page](UI-Tutorial%3A-How-to-change-layout-template-under-Additional-Details-on-Work-Item-Resolution-Page)
* [UI Tutorial: How to remove a widget from a page](UI-Tutorial%3A-How-to-remove-a-widget-from-a-page)
* [UI Tutorial: How to use transformations within a widget definition to customize a card](UI-Tutorial%3A-How-to-use-transformations-within-a-widget-definition-to-customize-a-card)
* [UI Tutorial: Time Phased Table Widget](UI-Tutorial%3A-Time-Phased-Table-Widget)
* [UI Tutorial: Using alternate data sources in a widget](UI-Tutorial%3A-Using-alternate-data-sources-in-a-widget)
* [UI Tutorial: Working with date and time information](UI-Tutorial%3A-Working-with-Date-and-Time-Information)
* [UI Tutorial: Export table widget data as CSV file](UI-Tutorial%3A-Export-table-widget-data-as-CSV-file)
* [UI Tutorial: Data table and iframe widget interaction](UI-Tutorial%3A-Data-table-and-iframe-widget-interaction)

# Builder content
* [Card builder](Card-builder)
* [Dashboard builder](Dashboard-builder)

# Data explorer content
* [Data explorer extensibility](Data-explorer-extensibility)
* [Data explorer queries](Queries%3A-Data-explorer)

# Work queues content
* [Overriding work queue widgets for Standard Work Queues](Overriding-Work-Queue-Widgets-for-Standard-Work-Queues)
* [Overriding work queue widgets for Lightweight Work Queues](Overriding-Work-Queue-Widgets-for-Lightweight-Work-Queues)
* [Work queues queries](Queries%3A-Work-queues)

# UIHub and WMS documentation
* [Customizing widgets](Customizing-widgets)
* [Layout optional features](Layout-optional-features)
* [Terminology and Concepts](Terminology-and-Concepts)
* [Troubleshooting IH queries from UI](Troubleshooting-IH-queries-from-UI)
* [User management](User-management)
* [Widget Definition Properties](Widget-Definition-Properties)
* [Widget and Layout States](Widget-and-Layout-States)
* [Widget Management API](Widget-Management-API)
* [Widget Types](Widget-Types)

# Related Topics

* [Recommended: Loading data by using CSV files](https://github.com/IBM/intelligence-suite/wiki/Loading-data-by-using-CSV-files) It is recommended that you use a flat file simple canonical CSV format for your data loads, so that your data is easy to build, consume, and initially load. CSV files are the recommended method because they can be used to efficiently set up demo data, daily data integration, and automated data loads for production data.

* [Exploring the data model](https://github.com/IBM/intelligence-suite/wiki/Exploring-the-data-model) The data model demonstrates the relationships between the data objects used by the Intelligence Suite. The data that you load is used to populate the Control Tower dashboards and details pages.

* [Data Import 101 Tutorial](https://github.com/IBM/intelligence-suite/wiki/Tutorial-Data-Import-101)

    Learn to import bulk data by creating import rules and by uploading object files to IBM Cloud Object Storage.

* [Data Import 102 Tutorial](https://github.com/IBM/intelligence-suite-data-platform/wiki/Tutorial-Data-Import-102)

    Learn to import bulk CSV data by creating import rules with transform and by uploading CSV object files to IBM Cloud Object Storage.