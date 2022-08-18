Assuming you have a list displaying rows of data, you can easily turn any of those columns into a hotlink, which you can use to drill down into other pages for more specific information. This is useful when paired up with an object ID.

There are two different types of implementations:
1. Hot-link that always takes you to a specific page.
2. Based on some attribute, take the user to a page. 
     - (Example, if an order is an OUTBOUND order, send the user to the outbound order page. Otherwise, send them to the INBOUND order page)

## Hot-link for only one page:

If you have the current column set up as a textTpl, like so:

```
    {
      "name": "columns[0].cell.label",
      "values": ["{{ shipmentIdentifier }}"],
      "metaInformation": "tableColumn"
    },
    {
      "name": "columns[0].header.label",
      "values": ["Shipment Identifier"],
      "metaInformation": "tableColumn"
    },
    {
      "name": "columns[0].sortable",
      "values": [false],
      "metaInformation": "tableColumn"
    },
    {
      "name": "columns[0].cell.customTemplate",
      "values": ["textTpl"],
      "metaInformation": "tableColumn"
    },
    {
      "name": "columns[0].hidden",
      "values": [false],
      "metaInformation": "tableColumn"
    },
    {
      "name": "columns[0].sequence",
      "values": [0],
      "metaInformation": "tableColumn"
    },
```

We can just change this to a hotlink by changing its customTemplate to linkTpl, and supplying additional options that it needs to navigate.
<details>
<summary>Code Example</summary>

```
{
      "name": "columns[1].cell.label",
      "values": ["{{ shipmentIdentifier }}"],
      "metaInformation": "tableColumn"
    },
    {
      "name": "columns[0].header.label",
      "values": ["Shipment identifier"],
      "metaInformation": "tableColumn"
    },
    {
      "name": "columns[0].sortable",
      "values": ["true"],
      "metaInformation": "tableColumn"
    },
    {
      "name": "columns[0].cell.customTemplate",
      "values": ["linkTpl"],
      "metaInformation": "tableColumn"
    },
    {
      "name": "columns[0].cell.href.type",
      "values": ["LAYOUT_TEMPLATE"],
      "metaInformation": "tableColumn"
    },
    {
      "name": "columns[0].cell.href.id",
      "values": ["DEFAULT_SHIPMENT_DETAIL_INBOUND_LAYOUT_TEMPLATE"],
      "metaInformation": "tableColumn"
    },
    {
      "name": "columns[0].cell.href.params",
      "values": ["shipmentId={{ id }}"],
      "metaInformation": "tableColumn"
    },
    {
      "name": "columns[0].hidden",
      "values": [false],
      "metaInformation": "tableColumn"
    },
    {
      "name": "columns[0].sequence",
      "values": [0],
      "metaInformation": "tableColumn"
    },
```

</details>

| key         | Value                                                                             |
|-------------|-----------------------------------------------------------------------------------|
| href.type   | Type of endpoint you're reaching. Could be a LAYOUT_TEMPLATE or a generic link.   |
| href.id     | Layout template id that you wish to hotlink this to when href is clicked.         |
| href.params | Params needed for the page to display content correctly and make the right calls. You can grab these variables from your queries or your state |

## Hot-link based on attribute:

For this, you just need to supply additional options to utilize UIHub's feature to display different template depending on a value. 
We'll set up two different custom template, both linkTpls but with different endpoints.

<details>
<summary>Code example</summary>

```
        {
            "name": "columns[0].cell.label",
            "values": [
                "{{ shipmentIdentifier }}"
            ],
            "metaInformation": "tableColumn",
            "sensitive": false,
            "readonly": false,
            "required": false
        },
        {
            "name": "columns[0].cell.customTemplateKey",
            "values": [
                "{{ shipmentType }}"
            ],
            "metaInformation": "tableColumn",
            "sensitive": false,
            "readonly": false,
            "required": false
        },
        {
            "name": "columns[0].header.label",
            "values": [
                "Shipment identifier"
            ],
            "metaInformation": "tableColumn",
            "sensitive": false,
            "readonly": false,
            "required": false
        },
        {
            "name": "columns[0].sortable",
            "values": [
                "true"
            ],
            "metaInformation": "tableColumn",
            "sensitive": false,
            "readonly": false,
            "required": false
        },
        {
            "name": "columns[0].cell.customTemplateOptions[0].customTemplate",
            "values": [
                "linkTpl"
            ],
            "metaInformation": "tableColumn",
            "sensitive": false,
            "readonly": false,
            "required": false
        },
        {
            "name": "columns[0].cell.customTemplateOptions[0].key",
            "values": [
                "INBOUND"
            ],
            "metaInformation": "tableColumn",
            "sensitive": false,
            "readonly": false,
            "required": false
        },
        {
            "name": "columns[0].cell.customTemplateOptions[0].href.type",
            "values": [
                "LAYOUT_TEMPLATE"
            ],
            "metaInformation": "tableColumn",
            "sensitive": false,
            "readonly": false,
            "required": false
        },
        {
            "name": "columns[0].cell.customTemplateOptions[0].href.id",
            "values": [
                "DEFAULT_SHIPMENT_DETAIL_INBOUND_LAYOUT_TEMPLATE"
            ],
            "metaInformation": "tableColumn",
            "sensitive": false,
            "readonly": false,
            "required": false
        },
        {
            "name": "columns[0].cell.customTemplateOptions[0].href.params",
            "values": [
                "shipmentId={{ id }},hiddenLayoutSections=queue"
            ],
            "metaInformation": "tableColumn",
            "sensitive": false,
            "readonly": false,
            "required": false
        },
        {
            "name": "columns[0].cell.customTemplateOptions[1].customTemplate",
            "values": [
                "linkTpl"
            ],
            "metaInformation": "tableColumn",
            "sensitive": false,
            "readonly": false,
            "required": false
        },
        {
            "name": "columns[0].cell.customTemplateOptions[1].key",
            "values": [
                "OUTBOUND"
            ],
            "metaInformation": "tableColumn",
            "sensitive": false,
            "readonly": false,
            "required": false
        },
        {
            "name": "columns[0].cell.customTemplateOptions[1].href.type",
            "values": [
                "LAYOUT_TEMPLATE"
            ],
            "metaInformation": "tableColumn",
            "sensitive": false,
            "readonly": false,
            "required": false
        },
        {
            "name": "columns[0].cell.customTemplateOptions[1].href.id",
            "values": [
                "DEFAULT_SHIPMENT_DETAIL_OUTBOUND_LAYOUT_TEMPLATE"
            ],
            "metaInformation": "tableColumn",
            "sensitive": false,
            "readonly": false,
            "required": false
        },
        {
            "name": "columns[0].cell.customTemplateOptions[1].href.params",
            "values": [
                "shipmentId={{ id }},hiddenLayoutSections=queue"
            ],
            "metaInformation": "tableColumn",
            "sensitive": false,
            "readonly": false,
            "required": false
        },
        {
            "name": "columns[0].hidden",
            "values": [
                "false"
            ],
            "metaInformation": "tableColumn",
            "sensitive": false,
            "readonly": false,
            "required": false
        },
        {
            "name": "columns[0].sequence",
            "values": [
                "0"
            ],
            "metaInformation": "tableColumn",
            "sensitive": false,
            "readonly": false,
            "required": false
        },

```

</details>


| key                                     | Value                                                                                                                                           |
|-----------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------|
| customTemplateKey                       | Variable that will be matched with a key in order to determine which template to display                                                        |
| customTemplateOptions[i].customTemplate | For custom template I, this is the template you want to send the user to when clicked.                                                                                 |
| customTemplateOptions[i].key            | Value that the customTemplateKey must equal in order to use customTemplate[i]                                                                   |
| customTemplateOptions[i].href.type      | Type of the page that the link will send the user to.                                                                                           |
| customTemplateOptions[i].href.id        | Layout template id that you wish this template to hotlink to.                                                                                   |
| href.params                             | Params needed for the page to display content correctly and make the right calls. You can grab these variables from your queries or your state. |


# Related Topics

* [Recommended: Loading data by using CSV files](https://github.com/IBM/intelligence-suite/wiki/Loading-data-by-using-CSV-files) It is recommended that you use a flat file simple canonical CSV format for your data loads, so that your data is easy to build, consume, and initially load. CSV files are the recommended method because they can be used to efficiently set up demo data, daily data integration, and automated data loads for production data.

* [Exploring the data model](https://github.com/IBM/intelligence-suite/wiki/Exploring-the-data-model) The data model demonstrates the relationships between the data objects used by the Intelligence Suite. The data that you load is used to populate the Control Tower dashboards and details pages.

* [Data Import 101 Tutorial](https://github.com/IBM/intelligence-suite/wiki/Tutorial-Data-Import-101)

    Learn to import bulk data by creating import rules and by uploading object files to IBM Cloud Object Storage.

* [Data Import 102 Tutorial](https://github.com/IBM/intelligence-suite-data-platform/wiki/Tutorial-Data-Import-102)

    Learn to import bulk CSV data by creating import rules with transform and by uploading CSV object files to IBM Cloud Object Storage.