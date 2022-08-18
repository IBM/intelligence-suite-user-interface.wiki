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

# Related Topics

* [Recommended: Loading data by using CSV files](https://github.com/IBM/intelligence-suite/wiki/Loading-data-by-using-CSV-files) It is recommended that you use a flat file simple canonical CSV format for your data loads, so that your data is easy to build, consume, and initially load. CSV files are the recommended method because they can be used to efficiently set up demo data, daily data integration, and automated data loads for production data.

* [Exploring the data model](https://github.com/IBM/intelligence-suite/wiki/Exploring-the-data-model) The data model demonstrates the relationships between the data objects used by the Intelligence Suite. The data that you load is used to populate the Control Tower dashboards and details pages.

* [Data Import 101 Tutorial](https://github.com/IBM/intelligence-suite/wiki/Tutorial-Data-Import-101)

    Learn to import bulk data by creating import rules and by uploading object files to IBM Cloud Object Storage.

* [Data Import 102 Tutorial](https://github.com/IBM/intelligence-suite-data-platform/wiki/Tutorial-Data-Import-102)

    Learn to import bulk CSV data by creating import rules with transform and by uploading CSV object files to IBM Cloud Object Storage.