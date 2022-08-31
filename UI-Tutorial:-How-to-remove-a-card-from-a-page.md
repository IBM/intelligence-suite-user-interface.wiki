# Overview
1. [Approach A: Remove via subscription override](#approach-a-remove-via-subscription-override)
1. [Approach B: Remove via layout template update](#approach-b-remove-via-layout-template-update)

# Approach A: Remove via subscription override

1. Get layout template id (can grab from url after template). For example, if the url is `https://www.supply-chain.ibm.com/supply-chain-intelligence/dashboard?cuiURL=%2Ftemplate%2FDEFAULT_INVENTORY_DETAIL_LAYOUT_TEMPLATE%3FinventoryId%3Df66d5d8b-c484-41ca-95e8-a2f0a9d7c0` then the template is `DEFAULT_INVENTORY_DETAIL_LAYOUT_TEMPLATE`. 

2. Make GET request on layout template. Example: `GET https://api.ibm.com/supplychainui/run/na/api/v1/wms/layout_templates/DEFAULT_INVENTORY_DETAIL_LAYOUT_TEMPLATE`.

3. Find widget definition id of the card you want to hide. For example, let's say I want to hide the "Inbound number of open orders summary widget". Its widget definition id is `INVENTORY_DETAILS_INBOUND_NUMBER_OF_OPEN_ORDERS_KPI`. 

4. Create subscription for your tenant id for this widget. Make an api call: `POST https://api.ibm.com/supplychainui/run/na/api/v1/wms/subscriptions/subscribe` with the following body:

```

{
  "widgetDefinitionId": "INVENTORY_DETAILS_INBOUND_NUMBER_OF_OPEN_ORDERS_KPI",
  "state": "ACTIVE",
  "tenantId":"<TENANT_ID>",
  "subscriptionConfig": [
            {
                "name": "enabled",
                "value": "false"
            }
        ]
}

```

5. If you get a 400 error with "A subscription already exists for the widget definition", then there is already a tenant subscription for this widget. You will need to update the existing subscription as follows.

A.) You can find the existing subscription by making a request to `GET {{API_URL}}/api/v1/wms/subscriptions?tenantId=<TENANT_ID>`.  What will be returned is all of subscriptions for widgets that this tenant has. 

B.) In the results of that GET request, search for the widget definition id you are looking to override and then copy the id. For example, if this is one of the results, then the "id" is the one that is needed:

```

    {
        "id": "<SUBSCRIPTION_ID>", <<<----- this id is needed for the PUT request to update
        "tenantId": "<TENANT_ID>",
        "createdDate": "2022-03-03T02:03:56.926Z",
        "lastModifiedDate": "2022-03-03T02:03:56.926Z",
        "widgetDefinitionId": "INVENTORY_DETAILS_INBOUND_NUMBER_OF_OPEN_ORDERS_KPI",
        "offeringId": "SCO",
        "state": "ACTIVE",
        "subscriptionConfig": [  <----- if there's any existing subscription overrides, copy them
           {
            "name": "existingSubscriptionConfig1",
            "value": "test"
           }
         ]
    },

```

C.) Make the request `PUT {{API_URL}}/api/v1/wms/subscriptions/<SUBSCRIPTION_ID>`. The body should be something like:

```
{
  "widgetDefinitionId": "INVENTORY_DETAILS_INBOUND_NUMBER_OF_OPEN_ORDERS_KPI",
  "state": "ACTIVE",
  "tenantId":"<TENANT_ID>",
  "subscriptionConfig": [
           {
            "name": "existingSubscriptionConfig1", <--- if there's any existing subscription overrides from previous step
            "value": "test"
           }, 
           {
                "name": "enabled",
                "value": "false"
           }
        ]
}

```

6. Refresh the page and the card should no longer show up on the page for any users of this tenant. 

Before:

![Remove card from page](https://github.com/IBM/intelligence-suite-user-interface/blob/main/images/tutorial_removeWidgetFromPage1.png)



After:


![Remove widget from page 2](https://github.com/IBM/intelligence-suite-user-interface/blob/main/images/tutorial_removeWidgetFromPage2.png)


***

# Approach B: Remove via layout template update

1. Make a request to `GET {{API_URL}}/api/v1/wms/layout_templates/<LAYOUT_TEMPLATE_ID>/widgets` and find the widget definition id of the card to be removed, copy that id (not the widgetDefinitionId, just id). 

example:

```

        {
            "offeringId": "SCO",
            "tenantId": "<TENANT_ID>",
            "id": "3d0d4baa-1f11-11ed-86c9-eb481207b12d", <--- this is the id of the widget
            "layoutId": "<LAYOUT_TEMPLATE_ID>",
            "sequence": 6.0,
            "widgetDefinitionId": "<WIDGET_DEFINITION_ID>",
            "name": "Widget name",
            "creator": "Creator_Id",
            "createdDate": "2022-08-18T16:17:21.754Z",
            "parentWidgetId": null,
            "widgetProperties": {},
            "displayProperties": {
                "colSpan": "3",
                "rowSpan": "30",
                "xPos": "0",
                "yPos": "0",
                "chartType": "carbon_chart",
                "fullBodyWidget": "false",
                "enabled": "true",
                "section": "widget_section"
            }
        }

```

2. Then `DELETE {{API_URL}}/api/v1/wms/layout_templates/DEFAULT_INVENTORY_DETAIL_LAYOUT_TEMPLATE_test/widgets/<widget_id>`

3. Refreshing the layout template should show that the card has been removed completely.