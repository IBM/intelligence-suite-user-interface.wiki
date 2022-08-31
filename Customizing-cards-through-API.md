# Summary

A user can customize any card through card builder or through API calls. This page outlines the different approaches to do so. 

# Overview
1. [Grab Widget Definition Information](#grab-widget-definition-information)
1. [Update Tenant Widget Definition Method](#update-tenant-widget-definition-method)
1. [Copy Then Branch Method](#copy-then-branch-method)
1. [Override Method](#override-method)
1. [Changing empty or error state](#changing-empty-or-error-state)

There may be times when a user would like to make a small change to an out-of-the-box widget definition for their particular tenant. For example, they would like to change a column name on a data table to another string. These are the options the user has: 

![customizing widgets flow chart](https://github.com/IBM/intelligence-suite-user-interface/blob/main/images/customizingWidgets1.png)

Creating a card through card builder is the equivalent of doing the "Copy Then Branch" method (if creating from a sample).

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


# Changing empty or error state

If the user wants to change the default empty or error state of a card, the widget definition will need to be updated via API call. See [Configuring empty or error states of a card or layout](https://github.com/IBM/intelligence-suite-user-interface/wiki/Configuring-empty-or-error-states-of-a-card-or-layout).