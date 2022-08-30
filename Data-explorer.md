# Overview 

1. [What is Data Explorer?](https://github.com/IBM/intelligence-suite-user-interface/wiki/Data-explorer#what-is-data-explorer)
1. [Filter data](https://github.com/IBM/intelligence-suite-user-interface/wiki/Data-explorer#filter-data)
1. [Search by id](https://github.com/IBM/intelligence-suite-user-interface/wiki/Data-explorer#search-by-id)
1. [Search by term](https://github.com/IBM/intelligence-suite-user-interface/wiki/Data-explorer#search-by-term) 
1. [View detail pages](https://github.com/IBM/intelligence-suite-user-interface/wiki/Data-explorer#view-detail-pages)

# What is Data Explorer?

  Data explorer gives the user the ability to view all their data in one place by business object type. Once the user navigates to it via the left navigation panel under “Control Tower”, they will see a search bar and several tabs showing the data for this tenant. The user can filter on any individual tab, drill down on an id to view a detail page, and search for specific data on this page. Note that not all types of data may have a corresponding detail page.

![Overview](https://github.com/IBM/intelligence-suite-user-interface/blob/main/images/data_explorer_overview.png)

# Filter data

![Select filter](https://github.com/IBM/intelligence-suite-user-interface/blob/main/images/data_explorer_select_filter.png)

  A user can filter on any tab by selecting the filter icon on the top right of the data table. Here, the user can search for a term to filter on or open up any of the categories to see up to 50 options at a time. Once the user has selected the filters they want, they can click “apply” and see the currently active filters right above the data table for that tab. Note that these filters only affect the currently selected tab. 

![Filters applied](https://github.com/IBM/intelligence-suite-user-interface/blob/main/images/data_explorer_filters_applied.png)

# Search by id

 To conduct a search by id, the user must place the entire ID string in the search box and then select either “Search <ID> in Order IDs” or “Search <ID> in Shipment IDs”. This will start an exact match string against either the Order/Orderline objects or the Shipment objects. After selecting either option, the user will see any relevant results. To remove a search, a user can click on the X within the search box or clear all the text within the search box and hit "ENTER".

![search by id order dropdown](https://github.com/IBM/intelligence-suite-user-interface/blob/main/images/data_explorer_search_dropdown_id.png)

![Order id search](https://github.com/IBM/intelligence-suite-user-interface/blob/main/images/data_explorer_order_id_search.png)

![Shipment id search](https://github.com/IBM/intelligence-suite-user-interface/blob/main/images/data_explorer_shipment_id_search.png)

# Search by term  

To conduct a search by term, the user can start typing in the search box. This kind of search is supported by typeahead and searches across all the object types. Once the text matches certain results, they will show up underneath the search box. The user can then select the result that matches what they’re looking for. Once selected, the user will see any object types (tabs) that have matches.  To remove a search, a user can click on the X within the search box or clear all the text within the search box and hit "ENTER".

![search typeahead](https://github.com/IBM/intelligence-suite-user-interface/blob/main/images/data_explorer_search_typeahead.png)

![search term results](https://github.com/IBM/intelligence-suite-user-interface/blob/main/images/data_explorer_search_term_results.png)

# View detail pages

 If the user desires to see more information for a particular row in the data table, the user can click on the link in the id column of any tab. This will take the user to a detail page specific to that object type. 

![View detail page](https://github.com/IBM/intelligence-suite-user-interface/blob/main/images/data_explorer_detail_page.png)

***


# Related Topics

* [Recommended: Loading data by using CSV files](https://github.com/IBM/intelligence-suite/wiki/Loading-data-by-using-CSV-files) It is recommended that you use a flat file simple canonical CSV format for your data loads, so that your data is easy to build, consume, and initially load. CSV files are the recommended method because they can be used to efficiently set up demo data, daily data integration, and automated data loads for production data.

* [Exploring the data model](https://github.com/IBM/intelligence-suite/wiki/Exploring-the-data-model) The data model demonstrates the relationships between the data objects used by the Intelligence Suite. The data that you load is used to populate the Control Tower dashboards and details pages.

* [Data Import 101 Tutorial](https://github.com/IBM/intelligence-suite/wiki/Tutorial-Data-Import-101)

    Learn to import bulk data by creating import rules and by uploading object files to IBM Cloud Object Storage.

* [Data Import 102 Tutorial](https://github.com/IBM/intelligence-suite-data-platform/wiki/Tutorial-Data-Import-102)

    Learn to import bulk CSV data by creating import rules with transform and by uploading CSV object files to IBM Cloud Object Storage.