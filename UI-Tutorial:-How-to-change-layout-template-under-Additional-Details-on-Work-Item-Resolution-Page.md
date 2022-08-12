The layout template rendered under the "Additional Details" section of the Work Item Resolution page is by default the detail page of the associated business object of that work queue. For example, a work queue of type Inventory would render the Inventory detail page there. To change this to a different page, the following steps can be done:

1. Get layout template id of page to be shown there
2. Override the WORK_ITEM_ADDITIONAL_DETAILS_IFRAME widget property for your tenant id with the iframe path being the layout template id and the iframe query params being whatever params the layout template may need. 


# Example

For a tenant id, the additional details iframe will load the SEVERE_WEATHER_DETAILS_LAYOUT_TEMPLATE instead of the default one for the business object. 

```

POST {{API_URL}}/api/v1/wms/subscriptions/subscribe

{
    "tenantId": "<TENANT_ID>",
    "widgetDefinitionId": "WORK_ITEM_ADDITIONAL_DETAILS_IFRAME",
    "state": "ACTIVE",
    "subscriptionConfig": [
        {
            "name": "emergencyMaterialPlanning.iframe.path",
            "value": "/template/SEVERE_WEATHER_DETAILS_LAYOUT_TEMPLATE"
        },
        {
            "name": "emergencyMaterialPlanning.iframe.queryParams",
            "value": "weatherId={{ businessObjectId }}&disabledLayoutFeatures=ivAssistantEnabled,timestampEnabled"
        }
    ]
}

```