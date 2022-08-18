# Overview

A user might want their data to appear in different ways on the UI while writing up a widget definition. Using custom templates is a way to customize the appearance of widget values by passing template specific properties. These properties are consumed by a UI component called `Custom View Parser` that is responsible to render the correct template.

Various sections of a widget can benefit from custom templates. Example widget header, footer, table cell, etc. Instead of using `label` property to set plain text, a user can use `customTemplate` property to use any of the following templates. Each template requires user to pass in specific set of properties for it to work.

An example of customTemplate usage: 

```

"devConfigurations": [
        {
            "name": "item[8].customTemplate",
            "values": ["dateTpl"],
            "metaInformation": "gridOption",
        }
]

```

### Available custom template:
- [textTpl](https://github.com/IBM/intelligence-suite-user-interface/wiki/UI-Tutorial:-Customizing-value-format-within-widget#textTpl)
- [currencyTpl](https://github.com/IBM/intelligence-suite-user-interface/wiki/UI-Tutorial:-Customizing-value-format-within-widget#currencyTpl)
- [dateTpl](https://github.com/IBM/intelligence-suite-user-interface/wiki/UI-Tutorial:-Customizing-value-format-within-widget#dateTpl)
- [numberTpl](https://github.com/IBM/intelligence-suite-user-interface/wiki/UI-Tutorial:-Customizing-value-format-within-widget#numberTpl)
- [percentTpl](https://github.com/IBM/intelligence-suite-user-interface/wiki/UI-Tutorial:-Customizing-value-format-within-widget#percentTpl)
- [linkTpl](https://github.com/IBM/intelligence-suite-user-interface/wiki/UI-Tutorial:-Customizing-value-format-within-widget#linkTpl)
- [multilinkTpl](https://github.com/IBM/intelligence-suite-user-interface/wiki/UI-Tutorial:-Customizing-value-format-within-widget#multilinkTpl)
- [iconTpl](https://github.com/IBM/intelligence-suite-user-interface/wiki/UI-Tutorial:-Customizing-value-format-within-widget#iconTpl)
- [priorityTpl](https://github.com/IBM/intelligence-suite-user-interface/wiki/UI-Tutorial:-Customizing-value-format-within-widget#priorityTpl)
- [assigneeTpl](https://github.com/IBM/intelligence-suite-user-interface/wiki/UI-Tutorial:-Customizing-value-format-within-widget#assigneeTpl)

### Further Customization 
- [customtemplatekey and customtemplateoptions](https://github.com/IBM/intelligence-suite-user-interface/wiki/UI-Tutorial:-Customizing-value-format-within-widget#user-content-customtemplatekey-and-customtemplateoptions)

# textTpl
### Usage: 
This template is used by default, if `customTemplate` property isn't passed. 
### Expected properties:
`label`: set plain text

`letterCase`:
- `UPPER` - set text to upper case
- `LOWER` - set text to lower case
```
"devConfigurations": [
        {
            "name": "item[8].label",
            "values": ["displaying text"],
            "metaInformation": "gridOption",
        },
        {
            "name": "item[8].letterCase",
            "values": ["UPPER"],
            "metaInformation": "gridOption",
        }
]
```

# currencyTpl
### Usage:
This template can be used to display currency values. 
```
"devConfigurations": [
        {
            "name": "item[8].customTemplate",
            "values": ["currencyTpl"],
            "metaInformation": "gridOption",
        }
]
```
### Expected properties:
`label`: set plain text

`locale`: set user locale like `en-US`, `en-CA`

`currencyCode`: set currency code, `USD`, `CAD`

User will have to provide either a `locale` or a `currencyCode` for currency template. If both `locale` and `currencyCode` are provided, `currencyCode` will be used for currency formatting.

If both vales are not provided, the default `locale` will be `en-US`, and the default `currencyCode` will be `USD`

```
"devConfigurations": [
        {
            "name": "item[8].label",
            "values": ["123456.88"],
            "metaInformation": "gridOption",
        },
        {
            "name": "item[8].currencyCode",
            "values": ["CAD"],
            "metaInformation": "gridOption",
        }
]
```

# dateTpl
### Usage:
This template can be used to display date with specific format. 

```
"devConfigurations": [
        {
            "name": "item[8].customTemplate",
            "values": ["dateTpl"],
            "metaInformation": "gridOption",
        }
]
```
### Expected properties:
`label`: set plain text

`dateFormat`: set user locale. If not provided, the date format will be determined by the content of the date as follows:
* `YYYY-MM-DD` when the date does not include a time or the time corresponds to midnight (i.e. both hours and minutes are 0) regardless of UTC offset.
* `YYYY-MM-DD HH:mm` when the date includes a time other than midnight, but no UTC offset or an offset of 0.
* `YYYY-MM-DD HH:mm Z` when the date includes a time other than midnight and a non-zero UTC offset.

For more date formatting options refer to: https://momentjs.com/docs/, optional properties.

`localizeTime`: render the date in terms of the current user's timezone.

```
"devConfigurations": [
        {
            "name": "item[8].label",
            "values": ["2017-07-20T00:00:00.000+0000"],
            "metaInformation": "gridOption",
        },
        {
            "name": "item[8].dateFormat",
            "values": ["YY/MM/DD"],
            "metaInformation": "gridOption",
        },
        {
            "name": "item[8].localizeTime",
            "values": ["true"],
            "metaInformation": "gridOption",
        }
]
```

# numberTpl
This template can be used to display number values. 
```
"devConfigurations": [
        {
            "name": "item[8].customTemplate",
            "values": ["numberTpl"],
            "metaInformation": "gridOption",
        }
]
```
### Expected properties:
`label`: set plain text

`numberFormat`: This is a decimal representation option, specified by a string in the following format:
{minIntegerDigits}.{minFractionDigits}-{maxFractionDigits}.

minIntegerDigits: The minimum number of integer digits before the decimal point.
minFractionDigits: The minimum number of digits after the decimal point.
maxFractionDigits: The maximum number of digits after the decimal point.

By default we use the numberFormat `1.0-2`

`quantityUnit`: set number of quantity units of a value. The value of this option should be the field in the graphQL that gives the quantity Unit.

`maxNumberBeforeNull`: any number greater than the label will render as `--`. Example: If `maxNumberBeforeNull === 999`, then a value `100` will render as it is, but value `1000` or greater will render as `--`.

```
"devConfigurations": [
        {
            "name": "item[8].label",
            "values": ["15234.8799"],
            "metaInformation": "gridOption",
        },
        {
            "name": "item[8].numberFormat",
            "values": ["1.0-3"],
            "metaInformation": "gridOption",
        },
        {
            "name": "item[8].quantityUnit",
            "values": ["itemUnit"],
            "metaInformation": "gridOption",
        },
]
```
# percentTpl
This template can be used to display percent values.
```
"devConfigurations": [
        {
            "name": "item[0].customTemplate",
            "values": ["percentTpl"],
            "metaInformation": "gridOption",
        }
]
```
Expected properties:
label: set plain text
numberFormat: This is a decimal representation option, specified by a string in the following format: {minIntegerDigits}.{minFractionDigits}-{maxFractionDigits}.

minIntegerDigits: The minimum number of integer digits before the decimal point. 
minFractionDigits: The minimum number of digits after the decimal point. 
maxFractionDigits: The maximum number of digits after the decimal point.

By default we use the numberFormat 1.0-0.

```
"devConfigurations": [
        {
            "name": "item[0].customTemplate",
            "values": ["percentTpl"],
            "metaInformation": "gridOption",
        },
        {
            "name": "item[0].label",
            "values": [“0.25”],
            "metaInformation": "gridOption",
        }
        {
            "name": "item[0].numberFormat",
            "values": [“1.0-1”],
            "metaInformation": "gridOption",
        }
]
```

# linkTpl
### Usage: 
This template can be used if you want a clickable field (link) to appear. 
```
"devConfigurations": [
        {
            "name": "item[8].customTemplate",
            "values": ["linkTpl"],
            "metaInformation": "gridOption",
        }
]
```
### Expected properties:
`label`: set plain text 

`href.type`:  helps UI determine where to take the user on click. The values accepted for this property are:
- `LAYOUT`
- `LAYOUT_TEMPLATE`.
- `CUI_SHELL`
- `NEW_WINDOW`

`href.id`: ID of the layout or layout template that needs to be loaded on click.

`href.params`: any parameters that should be passed from the current view to the next one. You may pass multiple parameters separated by a comma.

`href.labelType`: by default we assume the type of label is textTpl, but you may choose to change it to any of the following supported types:
- `textTpl`
- `currencyTpl`
- `dateTpl`
- `numberTpl`

`href.labelOptions`: based on `href.labelType` property, you can pass additional properties that can help format the data as you would like. Supported values are:
- `letterCase` : can be used when `href.labelType` = `textTpl`
- `currencyCode`: can be used when `href.labelType` = `currencyTpl` 
- `dateFormat`: can be used when `href.labelType` = `dateTpl`
- `numberFormat`: can be used when `href.labelType` = `numberTpl`
- `quantityUnit`: can be used when `href.labelType` = `numberTpl`

`href.path`: 
- can be used when `href.type` == `CUI_SHELL`. This property configures the path to any other app under CUI Shell 
  navigation. For instance, if user wants to click on a SKU ID link within ICT that takes user to IV, then this 
  href.path will be set to `/inventory-hub/inventory/sku`
- can be used when `href.type == `NEW_WINDOW`. This property configures the path to an external url outside of the 
  CUI shell. The path must be specified with `http://` as apart of the url in order for the external url to pop up 
  in a new window correctly.


```
"devConfigurations": [
    {
      "name": "widget.footer.label",
      "values": ["View details"],
      "metaInformation": "widgetOption"
    },
    {
      "name": "widget.footer.href.type",
      "values": ["LAYOUT_TEMPLATE"],
      "metaInformation": "widgetOption"
    },
    {
      "name": "widget.footer.href.id",
      "values": ["DRILLDOWN_TEMPLATE"],
      "metaInformation": "widgetOption"
    },
    {
      "name": "widget.footer.href.params",
      "values": ["product={{ productId }}, order={{ orderId }}"],
      "metaInformation": "widgetOption"
    },
    {
      "name": "widget.footer.href.labelType",
      "values": ["textTpl"],
      "metaInformation": "widgetOption"
    },
    {
      "name": "widget.footer.href.letterCase",
      "values": ["UPPER"],
      "metaInformation": "widgetOption"
    },
    {
      "name": "columns[0].dataMapping",
      "values": [
         "product.partNumber"
       ],
      "metaInformation": "tableColumn"
    },
    {
      "name": "columns[0].label",
      "values": [
         "SKU ID"
       ],
       "metaInformation": "tableColumn"
    },
    {
       "name": "columns[0].customTemplate",
       "values": [
          "linkTpl"
       ],
       "metaInformation": "tableColumn"
    },
    {
       "name": "columns[0].href.type",
       "values": [
          "CUI_SHELL"
       ],
       "metaInformation": "tableColumn"
    },
    {
       "name": "columns[0].href.path",
       "values": [
          "/inventory-hub/inventory/sku"
        ],
       "metaInformation": "tableColumn"
    },
    {
       "name": "columns[0].href.params",
       "values": [
         "productId={{ product.partNumber }},UOM={{ quantityUnits }},productClass={{ class }},nodes={{ location.locationIdentifier }}"
        ],
        "metaInformation": "tableColumn"
    }
]
```

# multilinkTpl
### Usage:
This template can be used if you want multiple clickable fields(links) to appear.
```
"devConfigurations": [
        {
            "name": "item[8].customTemplate",
            "values": ["multiLinkTpl"],
            "metaInformation": "tableColumn",
        }
]
```
### Expected properties:
`multiLink`: All link properties must be passed into this array. The values accepted for this array are:
-`href.type`: please refer to linkTpl notes above to learn how to use this property
-`href.id`: please refer to linkTpl notes above to learn how to use this property
-`href.params`: please refer to linkTpl notes above to learn how to use this property
```
{
            "name": "columns[0].dataMapping",
            "values": [
                "partNumber"
            ],
            "metaInformation": "tableColumn",
            "sensitive": false,
            "readonly": false,
            "required": false
        },
        {
            "name": "columns[0].label",
            "values": [
                "Part number"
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
            "name": "columns[0].customTemplate",
            "values": [
                "multiLinkTpl"
            ],
            "metaInformation": "tableColumn",
            "sensitive": false,
            "readonly": false,
            "required": false
        },
        {
            "name": "columns[0].multiLink[0].href.type",
            "values": ["LAYOUT_TEMPLATE"],
            "metaInformation": "tableColumn"
        },
        {
            "name": "columns[0].multiLink[0].href.id",
            "values": ["BTO_DEFAULT_PARTS_SHORT_DETAIL_LAYOUT_TEMPLATE"],
            "metaInformation": "tableColumn"
        },
        {
            "name": "columns[0].multiLink[0].href.params",
            "values": ["selectedPartNumber={{partNumber}},selectedProductId={{id}}"],
            "metaInformation": "tableColumn"
        },
        {
            "name": "columns[0].multiLink[1].href.type",
            "values": ["LAYOUT_TEMPLATE"],
            "metaInformation": "tableColumn"
        },
        {
            "name": "columns[0].multiLink[1].href.id",
            "values": ["BTO_DEFAULT_PARTS_SHORT_DETAIL_LAYOUT_TEMPLATE"],
            "metaInformation": "tableColumn"
        },
        {
            "name": "columns[0].multiLink[1].href.params",
            "values": ["selectedPartNumber={{partNumber}},selectedProductId={{id}}"],
            "metaInformation": "tableColumn"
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
        }
]
```

# iconTpl
This template can be used to display icons.
 
```
"devConfigurations": [
        {
            "name": "item[8].customTemplate",
            "values": ["iconTpl"],
            "metaInformation": "gridOption",
        }
]
```
### Expected properties:
`label`: set plain text
 
`size`: set icon size, possible values are `sm` (16px), `md` (20px), `lg` (24px), `xlg` (32px)

`icon`: set icon type, eg. `arrow--right`

`id`: Optional - When using an icon in a data table for example, it may be necessary to set a unique id in order to distinguish from which icon events are emitted from.

```
"devConfigurations": [
        {
            "name": "item[8].label",
            "values": ["Next page"],
            "metaInformation": "gridOption",
        },
        {
            "name": "item[8].icon",
            "values": ["arrow--right"],
            "metaInformation": "gridOption",
        },
        {
            "name": "item[8].size",
            "values": ["sm"],
            "metaInformation": "gridOption",
        },
        {
            "name": "item[8].id",
            "values": ["abc-123"],
            "metaInformation": "gridOption",
        }
]
```

A list of icon/size combinations available in UIHub can be found [here](https://github.ibm.com/SC-Shared-Services/uihub-core-ui/blob/master/apps/main/src/app/icons.ts).

A list of available by carbon can be found [here](https://github.com/carbon-design-system/carbon/tree/3361b8046013eb95d4fc88107384d8202f6c2468/packages/icons/src/svg).


# priorityTpl
### Usage: 
Used to display coloured priority dot mark followed by priority number
### Expected properties:
`label`: priority level

```
"devConfigurations": [
        {
            "name": "item[8].label",
            "values": ["100"],
            "metaInformation": "gridOption",
        }
]
```

# assigneeTpl
### Usage: 
This template takes as input an IUI value and returns a string value depending on if the input IUI matches the current logged-in user's IUI. If they match, the template outputs `"{{firstName}} {{lastName}}"` of the current logged-in user. If they do not match, the output is `"Member"`. If the input IUI to the template is not present, the default value is `"Unassigned"`.
### Expected properties:
`label`: set plain text. This is an IUI string value

`userToken`: The current logged-in user's token. You do not need to know this value. In the widget definition, you simply can specify `{{token}}`, and the string interpolation will feed in the correct value, since the token is part of the exposed state. 

See the example below for how to use this template:
```
"devConfigurations": [
    {
      "name": "columns[5].cell.label",
      "values": ["samsmith@ibm.com"],
      "metaInformation": "tableColumn"
    },
    {
      "name": "columns[5].cell.userToken",
      "values": ["{{token}}"],
      "metaInformation": "tableColumn"
    },
]
```

# customTemplateKey and customTemplateOptions
### Usage:
- Used to select a template and it's set of properties. 
- The set of properties used is based on the value of customTemplateKey. 
- You can use any of the above templates. 
- You can use different templates as long as each set has the correct properties.
### Expected properties: 
```

"devConfigurations": [
   {
      "name": "item[8].customTemplateKey",
      "values": ["{{ Key 1 or Key 2 or Key 3 }}"],
      "metaInformation": "gridOption"
   },
   {
      "name": "item[8].customTemplateOptions[0].key",
      "values": ["Key 1"],
      "metaInformation": "gridOption"
   },
   {
      "name": "item[8].customTemplateOptions[0].customTemplate",
      "values": ["priorityTpl"],
      "metaInformation": "gridOption"
   },
   {
         "name": "item[8].label",
         "values": ["100"],
         "metaInformation": "gridOption", 
   },
   {
      "name": "item[8].customTemplateOptions[0].key",
      "values": ["Key 2"],
      "metaInformation": "gridOption"
   },
   {
      "name": "item[8].customTemplateOptions[0].customTemplate",
      "values": ["priorityTpl"],
      "metaInformation": "gridOption"
   },
   {
         "name": "item[8].label",
         "values": ["200"],
         "metaInformation": "gridOption", 
   },
   {
      "name": "item[8].customTemplateOptions[0].key",
      "values": ["Key 3"],
      "metaInformation": "gridOption"
   },
   {
      "name": "item[8].customTemplateOptions[0].customTemplate",
      "values": ["iconTpl"],
      "metaInformation": "gridOption"
   },
   {
       "name": "item[8].label",
       "values": ["Next page"],
       "metaInformation": "gridOption",
   },
   {
       "name": "item[8].icon",
       "values": ["arrow--right"],
       "metaInformation": "gridOption",
   },
   {
       "name": "item[8].size",
       "values": ["sm"],
       "metaInformation": "gridOption",
   },
   {
       "name": "item[8].id",
       "values": ["abc-123"],
       "metaInformation": "gridOption",
   }
]

```

# Related Topics

* [Recommended: Loading data by using CSV files](https://github.com/IBM/intelligence-suite/wiki/Loading-data-by-using-CSV-files) It is recommended that you use a flat file simple canonical CSV format for your data loads, so that your data is easy to build, consume, and initially load. CSV files are the recommended method because they can be used to efficiently set up demo data, daily data integration, and automated data loads for production data.

* [Exploring the data model](https://github.com/IBM/intelligence-suite/wiki/Exploring-the-data-model) The data model demonstrates the relationships between the data objects used by the Intelligence Suite. The data that you load is used to populate the Control Tower dashboards and details pages.

* [Data Import 101 Tutorial](https://github.com/IBM/intelligence-suite/wiki/Tutorial-Data-Import-101)

    Learn to import bulk data by creating import rules and by uploading object files to IBM Cloud Object Storage.

* [Data Import 102 Tutorial](https://github.com/IBM/intelligence-suite-data-platform/wiki/Tutorial-Data-Import-102)

    Learn to import bulk CSV data by creating import rules with transform and by uploading CSV object files to IBM Cloud Object Storage.