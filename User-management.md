This page is a work in progress. 

# Overview
1. [What is User Management?](https://github.com/IBM/intelligence-suite-user-interface/wiki/User-management#what-is-user-management)
1. [Add a user](https://github.com/IBM/intelligence-suite-user-interface/wiki/User-management#Add-a-user)
1. [Search for a user](https://github.com/IBM/intelligence-suite-user-interface/wiki/User-management#search-for-a-user)
1. [Filter users](https://github.com/IBM/intelligence-suite-user-interface/wiki/User-management#filter-users)
1. [Modifying user](https://github.com/IBM/intelligence-suite-user-interface/wiki/User-management#modifying-user)

# What is User Management?

The user management page, which can be navigated to from the left nav panel under “Management”,  gives the user the ability to view, modify, search for, filter, add or remove users in their organization. The name, email, and access groups of the users in their organization are displayed on the page. 

![Overview](https://github.com/IBM/intelligence-suite-user-interface/blob/main/images/user_management_overview.png)

# Add a user

Clicking on the “Add user” button on the right side of the table will take the user to the add user screen. This page will ask for the person’s first name, last name, email address and which access groups they should be added to. 

![Add user](https://github.com/IBM/intelligence-suite-user-interface/blob/main/images/user_management_add_user.png)

# Search for a user

Typing within the “Search for users” search box will start a type ahead search by the user’s name or email. 
![Search user](https://github.com/IBM/intelligence-suite-user-interface/blob/main/images/user_management_search_user.png)

# Filter users

Clicking on the filter button next to “Add user” will allow for filtering by access group. Select the ones that apply and hitting “Apply” will filter the table of users by that access group. “Clear filters” button will remove all applied filters. 

![Filter user](https://github.com/IBM/intelligence-suite-user-interface/blob/main/images/user_management_filter_user.png)
![active filter](https://github.com/IBM/intelligence-suite-user-interface/blob/main/images/user_management_active_filter.png)


# Modifying user

The three vertical dots on the right side of every row of users shows a pop up menu of three actions - Edit user’s access group, Remove user from org, Delete user from account. “Edit access group” will navigate to the edit user page. “Remove user from org” will cause a pop up message asking for confirmation.

![modify user 1](https://github.com/IBM/intelligence-suite-user-interface/blob/main/images/user_management_modify_1.png)
![Modify user 2](https://github.com/IBM/intelligence-suite-user-interface/blob/main/images/user_management_modify_2.png)
![Modify user 3](https://github.com/IBM/intelligence-suite-user-interface/blob/main/images/user_management_modify_3.png)

***


# Related Topics

* [Recommended: Loading data by using CSV files](https://github.com/IBM/intelligence-suite/wiki/Loading-data-by-using-CSV-files) It is recommended that you use a flat file simple canonical CSV format for your data loads, so that your data is easy to build, consume, and initially load. CSV files are the recommended method because they can be used to efficiently set up demo data, daily data integration, and automated data loads for production data.

* [Exploring the data model](https://github.com/IBM/intelligence-suite/wiki/Exploring-the-data-model) The data model demonstrates the relationships between the data objects used by the Intelligence Suite. The data that you load is used to populate the Control Tower dashboards and details pages.

* [Data Import 101 Tutorial](https://github.com/IBM/intelligence-suite/wiki/Tutorial-Data-Import-101)

    Learn to import bulk data by creating import rules and by uploading object files to IBM Cloud Object Storage.

* [Data Import 102 Tutorial](https://github.com/IBM/intelligence-suite-data-platform/wiki/Tutorial-Data-Import-102)

    Learn to import bulk CSV data by creating import rules with transform and by uploading CSV object files to IBM Cloud Object Storage.