
| Type | Chart type | Value format | Link to example |
| --- | --- | --- | --- |
| Data table / List | `data_table` | `columns` | [List widget tutorial](https://github.com/IBM/intelligence-suite-user-interface/wiki/UI-Tutorial-8:-List-widget) |
| Metrics | `summary` | `item` | [Inventory dashboard summary](https://github.com/IBM/intelligence-suite-supply-chain-solutions/blob/main/supply-chain-use-cases/inventory/stockout/ui-dashboard-widgets/widget-dashboardMetricsSummaryWidget.json) |
| Grid details | `grid_details` | `item` | [Plant location grid details widget](https://github.com/IBM/intelligence-suite-supply-chain-solutions/blob/main/supply-chain-use-cases/renewable-energy-management/ui-dashboard-widgets/widget-plantLocationGridDetailsWidget.json) |
| Active filters | `active_filters` | N/A | [Add new filters tutorial](https://github.com/IBM/intelligence-suite-user-interface/wiki/UI-Tutorial-6:-Add-new-filters#step-2-create-a-new-active-filter-widget-custom_dashboard_active_filters) |
| Filter options | `filter` | `filter.fields` | [Add filters tutorial](https://github.com/IBM/intelligence-suite-user-interface/wiki/UI-Tutorial-5:-Add-filters) |
| Tab panel | `tab_panel` | `tabs` | [Shipment tabs inbound](https://github.com/IBM/intelligence-suite-supply-chain-solutions/blob/main/supply-chain-use-cases/shipment/visibility/ui-detail-page-widgets/widget-shipmentTabsInboundListWidget.json) |
| Time series | `time_series_chart_v2` | `supplyDemandChart` | [Inventory time series](https://github.com/IBM/intelligence-suite-supply-chain-solutions/blob/main/supply-chain-use-cases/inventory/stockout/ui-dashboard-widgets/widget-inventoryTimeSeriesWidget.json) |
| Map | `map` | `dataStreamOptions` | [Plant location details map](https://github.com/IBM/intelligence-suite-supply-chain-solutions/blob/main/supply-chain-use-cases/renewable-energy-management/ui-dashboard-widgets/widget-plantLocationDetailsMap.json) |
| Starred work queues | `work_queue_table` | `columns` | [Plant dashboard starred work queues](https://github.com/IBM/intelligence-suite-supply-chain-solutions/blob/main/supply-chain-use-cases/renewable-energy-management/ui-dashboard-widgets/widget-plantDashboardStarredWorkQueues.json) |
| Bar chart | `carbon_chart` | N/A | [Bar chart tutorial](https://github.com/IBM/intelligence-suite-user-interface/wiki/UI-Tutorial-3:-Bar-chart) |
| Meter chart | `meterChart` | N/A | [Meter chart tutorial](https://github.com/IBM/intelligence-suite-user-interface/wiki/UI-Tutorial-4:-Meter-chart) |
| Donut chart | `carbon_chart` | N/A | [Donut chart tutorial](https://github.com/IBM/intelligence-suite-user-interface/wiki/UI-Tutorial-2:-Donut-chart) |
| Time phased table | `data_table` | `columns` | [Time phased table tutorial](https://github.com/IBM/intelligence-suite-user-interface/wiki/UI-Tutorial:-Time-Phased-Table-Widget) |
| Processor | `processor` | N/A | [Inventory detail processor](https://github.com/IBM/intelligence-suite-supply-chain-solutions/blob/main/supply-chain-use-cases/inventory/stockout/ui-dashboard-widgets/widget-inventoryDetailProcessorWidget.json) |
| Title | `page_title` | `title` | [Shipment title header](https://github.com/IBM/intelligence-suite-supply-chain-solutions/blob/main/supply-chain-use-cases/inventory/stockout/ui-dashboard-widgets/widget-shipmentTitleHeaderWidget.json) |

# Common Properties


# Widget Screenshots

Data table

![Data table](https://github.com/IBM/intelligence-suite-user-interface/blob/main/images/widgetType_table.png)

Metrics

![metrics](https://github.com/IBM/intelligence-suite-user-interface/blob/main/images/widgetType_metrics.png)

Grid details 

![Grid details](https://github.com/IBM/intelligence-suite-user-interface/blob/main/images/widgetType_gridDetails.png)

Active filters

![Active Filters](https://github.com/IBM/intelligence-suite-user-interface/blob/main/images/widgetType_activeFilters.png)

Filter options

![filter options](https://github.com/IBM/intelligence-suite-user-interface/blob/main/images/widgetType_filterOptions.png)


tab panel

![tab panel](https://github.com/IBM/intelligence-suite-user-interface/blob/main/images/widgetType_tabPanel.png)


time series

![time series](https://github.com/IBM/intelligence-suite-user-interface/blob/main/images/widgetType_timeSeries.png)

map

![map](https://github.com/IBM/intelligence-suite-user-interface/blob/main/images/widgetType_map.png)


starred work queues

![starred work queues](https://github.com/IBM/intelligence-suite-user-interface/blob/main/images/widgetType_starredWorkQueues.png)

bar chart

![bar chart](https://github.com/IBM/intelligence-suite-user-interface/blob/main/images/widgetType_barChart.png)

meter chart

![image](https://user-images.githubusercontent.com/6119806/176471865-1ecd5d33-4f61-4c2c-a5f9-5203340edee5.png)

donut chart

![image](https://user-images.githubusercontent.com/6119806/176471877-a804971e-3070-495b-a7d3-24044d945e60.png)

time phased table

![Time phased table](https://github.com/IBM/intelligence-suite-user-interface/blob/main/images/widgetType_timePhasedTable.png)

processor

The processor widget is hidden and does not show up on the page.

Title 

![title](https://github.com/IBM/intelligence-suite-user-interface/blob/main/images/widgetType_titleWidget.png)


***


# Related Topics

* [Recommended: Loading data by using CSV files](https://github.com/IBM/intelligence-suite/wiki/Loading-data-by-using-CSV-files) It is recommended that you use a flat file simple canonical CSV format for your data loads, so that your data is easy to build, consume, and initially load. CSV files are the recommended method because they can be used to efficiently set up demo data, daily data integration, and automated data loads for production data.

* [Exploring the data model](https://github.com/IBM/intelligence-suite/wiki/Exploring-the-data-model) The data model demonstrates the relationships between the data objects used by the Intelligence Suite. The data that you load is used to populate the Control Tower dashboards and details pages.

* [Data Import 101 Tutorial](https://github.com/IBM/intelligence-suite/wiki/Tutorial-Data-Import-101)

    Learn to import bulk data by creating import rules and by uploading object files to IBM Cloud Object Storage.

* [Data Import 102 Tutorial](https://github.com/IBM/intelligence-suite-data-platform/wiki/Tutorial-Data-Import-102)

    Learn to import bulk CSV data by creating import rules with transform and by uploading CSV object files to IBM Cloud Object Storage.