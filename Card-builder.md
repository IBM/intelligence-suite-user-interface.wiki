# Overview
1. [What is Card builder?](https://github.com/IBM/intelligence-suite-user-interface/wiki/Card-builder#what-is-card-builder)
1. [My cards - Create new card](https://github.com/IBM/intelligence-suite-user-interface/wiki/Card-builder#my-cards---create-new-card)
1. [About Queries section](https://github.com/IBM/intelligence-suite-user-interface/wiki/Card-builder#about-queries-section)
1. [About Columns section](https://github.com/IBM/intelligence-suite-user-interface/wiki/Card-builder#about-columns-section)
1. [Samples - create card from sample](https://github.com/IBM/intelligence-suite-user-interface/wiki/Card-builder#samples---create-card-from-sample)

# What is Card builder?

Card builder enables creation of cards through the application UI instead of by making API calls. To create cards via API calls, see [Widget Management API](https://developer.ibm.com/apis/catalog/scintellsuite--supply-chain-intelligence-suite/api/API--scintellsuite--widget-management-service/). The card builder can be found under “Builder” on the left navigation which opens to the Card library. Card Library shows you any cards your organization has already created (under “My cards”) or any samples available from which you can duplicate and create your own cards from (under “Samples”). Cards are meant to be placed on Dashboards using the [Dashboard builder](https://github.com/IBM/intelligence-suite-user-interface/wiki/Dashboard-builder).

![Card builder overview](https://github.com/IBM/intelligence-suite-user-interface/blob/main/images/card_builder_overview.png)


# My cards - Create new card

![Create new card](https://github.com/IBM/intelligence-suite-user-interface/blob/main/images/card_builder_create_card.png)

To create a new card, a user can select the option. The user is then taken to a builder screen. The left side will reflect any updates made from the menus on the right.

 The first tab allows the user to:  

- Add a card name (will not be visible on the card) - required	
- Add a card id (will not be visible on the card) - required
- Add a description (will not be visible on the card)
- Change type (table card, value card, etc.)
- Change width/height or allow card to resize the content

The second tab allows the user to:

- Configure a query from which to grab data from  - required
- Configure which columns will be shown  

The third tab allows the user to:

- Add card title (visible on card)
- Add a footer link
- Enable pagination
- Enable horizontal scroll 


# About Queries section

Once you click “Add” on the queries section, you are taken to a GraphiQL editor where you can define a query that will retrieve the data to display in the card. Creating a good query is the most complex aspect of a card definition. For more information on GraphQL queries, see: [Tutorial: Query 101](https://github.com/IBM/intelligence-suite/wiki/Tutorial-Query-101 ) (some steps, such as setting up a JWT are not needed for builders). Often it is easiest to find an existing card that is similar to the one you want to create, and then copy and modify that query in your new card. Once the query is populated, the triangular play button in the GraphiQl interface will execute the query against the data in your organization and show the result on the right hand side. Adjust your query as needed until the data your card need is displayed.
![Query](https://github.com/IBM/intelligence-suite-user-interface/blob/main/images/card_builder_query1.png)

A transformation normalizes the output of your query so that it can be displayed in your card. Every query requires a transformation that is applied to the query, and a sample one will be present initially. For more information on this property, please see [UI Tutorial: How to use transformations within a widget definition to customize a card](https://github.com/IBM/intelligence-suite-user-interface/wiki/UI-Tutorial:-How-to-use-transformations-within-a-widget-definition-to-customize-a-card). Multiple queries can be added if need be. Note: that when adding multiple queries and multiple transformations, that the displayed attributes **must** be included in the second transformation. If there are previously selected columns when there was only a single query, the column selection must be reconfigured. 

![Transformation](https://github.com/IBM/intelligence-suite-user-interface/blob/main/images/card_builder_transform.png)

# About Columns section

After a query is added, what columns to show can be configured. A list of possible attributes from the transformation to show will be displayed and any can be selected under "Available". 

![Columns](https://github.com/IBM/intelligence-suite-user-interface/blob/main/images/card_builder_columns.png)

After selecting which columns to show under "Available", going to "Selected" allows the user to format the column label and cell type.

![](https://github.com/IBM/intelligence-suite-user-interface/blob/main/images/card_builder_columns_selected.png)

Clicking on the "edit" button next to the attribute will show the label value. By default, the label matches the column attribute. This can be changed by changing the text under "Label (optional)". 

![](https://github.com/IBM/intelligence-suite-user-interface/blob/main/images/card_builder_columns_label.png)

The user can also change what type of data is shown in the column. Under Cell - "Value", the user can see what the value of that column is, this cannot be changed. Under "template", the user can change what type of value the column's cells are. For example, the user can change the column to present as a percent.

![](https://github.com/IBM/intelligence-suite-user-interface/blob/main/images/card_builder_columns_template.png)

Once the user is satisfied with the card, they can hit “save” and exit to see their newly created card under “My cards”. It can be modified again at any time by clicking on it from the “My cards” page. 

![My cards](https://github.com/IBM/intelligence-suite-user-interface/blob/main/images/card_builder_my_cards.png)

# Samples - create card from sample

![Card from sample 1](https://github.com/IBM/intelligence-suite-user-interface/blob/main/images/card_builder_from_sample_1.png)

To create a card from a sample, simply select the copy button the card you want to duplicate on the right side of the table. This will open up the card in the editor, allow for any changes. Once saved, it will create a new card under “My cards”. 

![Create card from sample 2](https://github.com/IBM/intelligence-suite-user-interface/blob/main/images/card_builder_from_sample_2.png)

