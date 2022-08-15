# Overview


# Process: Remove via subscription override

1. Get layout template id (can grab from url after template). For example, if the url is `https://www.supply-chain.ibm.com/supply-chain-intelligence/dashboard?cuiURL=%2Ftemplate%2FDEFAULT_INVENTORY_DETAIL_LAYOUT_TEMPLATE%3FinventoryId%3Df66d5d8b-c484-41ca-95e8-a2f0a9d7c0` then the template is `DEFAULT_INVENTORY_DETAIL_LAYOUT_TEMPLATE`. 

2. Make GET request on layout template. Example: `GET https://api.ibm.com/supplychainui/run/na/api/v1/wms/layout_templates/DEFAULT_INVENTORY_DETAIL_LAYOUT_TEMPLATE`.

3. Find widget definition id of widget you want to hide. For example, let's say I want to hide the "Inbound number of open orders summary widget". It's widget definition id is `INVENTORY_DETAILS_INBOUND_NUMBER_OF_OPEN_ORDERS_KPI`. 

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

5. Refresh the page and the widget should no longer show up on the page for any users of this tenant. 

Before:

![Screen Shot 2022-08-15 at 9 45 28 AM](https://user-images.githubusercontent.com/6119806/184647855-fadb3c0a-af79-427f-ac4d-ddf11dbae1b3.png)



After:

![Screen Shot 2022-08-15 at 9 45 50 AM](https://user-images.githubusercontent.com/6119806/184647859-c6132366-cda6-4164-b54b-366567768795.png)



