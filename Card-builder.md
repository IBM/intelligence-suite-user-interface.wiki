# Overview
1. [What is Card builder?](https://github.com/IBM/intelligence-suite-user-interface/wiki/Card-builder#what-is-card-builder)
1. [My cards - Create new card](https://github.com/IBM/intelligence-suite-user-interface/wiki/Card-builder#my-cards---create-new-card)
1. [About Queries section](https://github.com/IBM/intelligence-suite-user-interface/wiki/Card-builder#about-queries-section)
1. [About Columns section](https://github.com/IBM/intelligence-suite-user-interface/wiki/Card-builder#about-columns-section)
1. [Samples - create card from sample](https://github.com/IBM/intelligence-suite-user-interface/wiki/Card-builder#samples---create-card-from-sample)

# What is Card builder?

Card builder gives the user the ability to create widgets through the UI instead of by making backend calls. To create cards via API calls, see [Widget Management API](https://github.com/IBM/intelligence-suite-user-interface/wiki/Widget-Management-API). It can be found under “Builder” on the left navigation. Once navigated to, you are taking to the Card library which shows you any cards you’ve already created (under “My cards”) or any samples available to you from which you can create cards from (“Samples”). Cards are meant to be placed on Dashboards and so are a part of [Dashboard builder](https://github.com/IBM/intelligence-suite-user-interface/wiki/Dashboard-builder).

![Card builder overview](https://github.com/IBM/intelligence-suite-user-interface/blob/main/images/card_builder_overview.png)


# My cards - Create new card

![Create new card](https://github.com/IBM/intelligence-suite-user-interface/blob/main/images/card_builder_create_card.png)

To create a new card, a user can select the option. The user is then taken to a builder screen. The left side will reflect any updates made from the menus on the right.

 The first tab allows the user to:  

- Add a card name (will not be visible on the card) - required	
- Add a card id (will not be visible on the card) - required
- Description (will not be visible on the card)
- Change type (table card, value card, etc.)
- Change width/height or allow widget to resize the content

The second tab allows the user to:

- Configure a query from which to grab data from  - required
- Configure which columns will be shown  

The third tab allows the user to:

- Add card title (visible on card)
- Add a footer link
- Enable pagination
- Enable horizontal scroll 


# About Queries section

Once you click “Add” on the queries section, you are taken to a GraphiQL editor. For more information on GraphQL queries, please see: [setting up GraphQL](https://github.ibm.com/SC-Shared-Services/planning/wiki/Tutorial-GraphQL-Introspection#steps). Every query requires a transformation that is applied to the query. A sample one will be present initially. For more information on this property, please see [UI Tutorial: How to use transformations within a widget definition to customize a card](https://github.com/IBM/intelligence-suite-user-interface/wiki/UI-Tutorial:-How-to-use-transformations-within-a-widget-definition-to-customize-a-card). Multiple queries can be added if need be. 

![Query](https://github.com/IBM/intelligence-suite-user-interface/blob/main/images/card_builder_query1.png)
![Transformation](https://github.com/IBM/intelligence-suite-user-interface/blob/main/images/card_builder_transform.png)

# About Columns section

After a query is added, what columns to show can be configured. A list of possible attributes from the transformation to show will be displayed and any can be selected. 

![Columns](https://github.com/IBM/intelligence-suite-user-interface/blob/main/images/card_builder_columns.png)

Once the user is satisfied with the card, they can hit “save” and exit to see their newly created card under “My cards”. It can be modified again at any time by clicking on it from the “My cards” page. 

![My cards](https://github.com/IBM/intelligence-suite-user-interface/blob/main/images/card_builder_my_cards.png)

# Samples - create card from sample

![Card from sample 1](https://github.com/IBM/intelligence-suite-user-interface/blob/main/images/card_builder_from_sample_1.png)

To create a card from a sample, simply select the copy button the card you want to duplicate on the right side of the table. This will open up the card in the editor, allow for any changes. Once saved, it will create a new card under “My cards”. 

![Create card from sample 2](https://github.com/IBM/intelligence-suite-user-interface/blob/main/images/card_builder_from_sample_2.png)

# Related Topics

* [Recommended: Loading data by using CSV files](https://github.com/IBM/intelligence-suite/wiki/Loading-data-by-using-CSV-files) It is recommended that you use a flat file simple canonical CSV format for your data loads, so that your data is easy to build, consume, and initially load. CSV files are the recommended method because they can be used to efficiently set up demo data, daily data integration, and automated data loads for production data.

* [Exploring the data model](https://github.com/IBM/intelligence-suite/wiki/Exploring-the-data-model) The data model demonstrates the relationships between the data objects used by the Intelligence Suite. The data that you load is used to populate the Control Tower dashboards and details pages.

* [Data Import 101 Tutorial](https://github.com/IBM/intelligence-suite/wiki/Tutorial-Data-Import-101)

    Learn to import bulk data by creating import rules and by uploading object files to IBM Cloud Object Storage.

* [Data Import 102 Tutorial](https://github.com/IBM/intelligence-suite-data-platform/wiki/Tutorial-Data-Import-102)

    Learn to import bulk CSV data by creating import rules with transform and by uploading CSV object files to IBM Cloud Object Storage.

