# Overview
1. [Grab Widget Definition Information](#grab-widget-definition-information)
1. [Update Tenant Widget Definition Method](#update-tenant-widget-definition-method)
1. [Copy Then Branch Method](#copy-then-branch-method)
1. [Override Method](#override-method)

There may be times when a user would like to make a small change to an out-of-the-box widget definition for their particular tenant. For example, they would like to change a column name on a data table to another string. These are the options the user has: 

![customizing widgets flow chart](https://github.com/IBM/intelligence-suite-user-interface/blob/main/images/customizingWidgets1.png)


# Grab Widget Definition Information

Before we can make a change, we need to know if we are currently working with an “out of the box” widget definition (meaning its tenantId is all-tenants and every tenant has access to it) or its tenantId is our own tenantId. We can determine this with one simple GET request:   

`GET {{API_URL}}/api/v1/wms/widget_definitions/<Widget_Definition_ID>`

  The response will return the widget definition and we can look at the tenantId value. If it's our own, it’s a card for my tenantId. If it’s _all-tenants_ , it’s an out of the box widget.

# Update Tenant Widget Definition Method

If the widget definition has our own tenantId, then all we need to do is:

1. copy the entire response from the GET, make our own changes to it, and then 
2. make a PUT request:   `PUT {{API_URL}}/api/v1/wms/widget_definitions/<Widget_Definition_ID>` where the body is the updated widget definition.

# Copy Then Branch Method

If the change we want to make is very large and we don’t mind branching off of the all-tenants version, we can use the “copy and branch” method. For this method, we’ll copy over everything from the GET request, make our changes, then change the tenantId to our tenantId. When we’ve done that, we’ll create this new tenant version of the card by making two requests:  

1. Create new tenant-version of the widget definition - `POST {{API_URL}}/api/v1/wms/widget_definitions ` where the body is the updated widget definition. 
2. Then, subscribe our tenant to the newly created card -  `POST {{API_URL}}/api/v1/wms/subscriptions/subscribe  Subscription` where the body is:

```
{
  "widgetDefinitionId": "<WIDGET_DEFINITION_ID>",
  "state": "ACTIVE",
  "tenantId":"<TENANT_ID>",
  "subscriptionConfig": []
}

```

# Override Method

If the change we want to make is small or if we do not want to branch off of the all-tenants version, then we can make the change within a subscription using the subscriptionConfig property.

1. Create a subscription with the widget definition id and the tenant.
1. Make the property change in the subscriptionConfig property.
1. Make the request to create the subscription. - `POST {{API_URL}}/api/v1/wms/subscriptions/subscribe`

For example:

```
{
  "widgetDefinitionId": “<Widget_Definition_ID>”,
  "state": "ACTIVE",
  "tenantId":  <Tenant_ID>,
    "subscriptionConfig": [
        {
            `"name": "header.title",
            `"value": “New “header title
        }
     ]
}
```

If we want to make a change to any card on a work queue page, our **only** option is to use subscription overrides because all work queues share the same layout templates and widget definitions. Please see the [Overriding Work Queue cards](https://github.com/IBM/intelligence-suite-user-interface/wiki/Overriding-Work-Queue-Cards-for-Standard-Work-Queues) on overriding work queues widget definitions. 


***


# Related Topics

* [Recommended: Loading data by using CSV files](https://github.com/IBM/intelligence-suite/wiki/Loading-data-by-using-CSV-files) It is recommended that you use a flat file simple canonical CSV format for your data loads, so that your data is easy to build, consume, and initially load. CSV files are the recommended method because they can be used to efficiently set up demo data, daily data integration, and automated data loads for production data.

* [Exploring the data model](https://github.com/IBM/intelligence-suite/wiki/Exploring-the-data-model) The data model demonstrates the relationships between the data objects used by the Intelligence Suite. The data that you load is used to populate the Control Tower dashboards and details pages.

* [Data Import 101 Tutorial](https://github.com/IBM/intelligence-suite/wiki/Tutorial-Data-Import-101)

    Learn to import bulk data by creating import rules and by uploading object files to IBM Cloud Object Storage.

* [Data Import 102 Tutorial](https://github.com/IBM/intelligence-suite-data-platform/wiki/Tutorial-Data-Import-102)

    Learn to import bulk CSV data by creating import rules with transform and by uploading CSV object files to IBM Cloud Object Storage.