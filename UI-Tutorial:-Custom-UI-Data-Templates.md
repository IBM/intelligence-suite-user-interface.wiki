# Overview
1. [Use case: Include with widget definition](#use-case-include-with-widget-definition)
1. [Use case: With subscription overrides](#use-case-with-subscription-overrides)
1. [Available custom templates](#available-custom-templates)

## Use case: Include with widget definition

A user might want their data to appear in different ways on the UI while writing up a widget definition. Custom templates is a way for CUI to allow users to customize the appearance of their widget by passing template specific properties. These properties are consumed by a UI component called `Custom View Parser` that is responsible to render the correct template.

Various sections of a widget can benefit from custom templates. Example widget header, footer, table cell, etc. Instead of using `label` property to set plain text, a user can use `customTemplate` property to use any of the following templates. Each template requires user to pass in specific set of properties for it to work.

An example of customTemplate usage: 
```
"devConfigurations": [
  {
    "name": "item[8].customTemplate",
    "values": ["dateTpl"],
    "metaInformation": "gridOption"
  }
]
```

## Use case: With subscription overrides

If there is a case where there should be a tenant-level override for a widget definition that requires the use of a custom template, then it's important to note that both the customTemplate and the original attribute value must be included. For example, if I want to override the 11th column's formatting, I would need to have the following properties in my subscriptionConfig:

```

 {
            "name": "columns[11].cell.customTemplate",
            "value": "dateTpl"
        },
                {
            "name": "columns[11].cell.label",
            "value": "{{ updateReceived }}"
        }
```
instead of just:

```
        {
            "name": "columns[11].cell.customTemplate",
            "value": "dateTpl"
        }

``` 

This is due to the fact that the custom template formatter requires both the type of template and data to apply it on in order to work. For more information on using subscription overrides, please refer to [Override method](https://github.com/IBM/intelligence-suite-user-interface/wiki/Customizing-widgets#override-method). 




### Available custom templates

- [textTpl](#textTpl)
- [currencyTpl](#currencyTpl)
- [dateTpl](#dateTpl)
- [numberTpl](https://github.ibm.com/SC-Shared-Services/planning-UIHub/wiki/Custom-UI-templates-(using-Custom-View-Parser)#numberTpl)
- [percentTpl](https://github.ibm.com/SC-Shared-Services/planning-UIHub/wiki/Custom-UI-templates-(using-Custom-View-Parser)#percentTpl)
- [linkTpl](https://github.ibm.com/SC-Shared-Services/planning-UIHub/wiki/Custom-UI-templates-(using-Custom-View-Parser)#linkTpl)
- [multilinkTpl](https://github.ibm.com/SC-Shared-Services/planning-UIHub/wiki/Custom-UI-templates-(using-Custom-View-Parser)#multilinkTpl)
- [iconTpl](https://github.ibm.com/SC-Shared-Services/planning-UIHub/wiki/Custom-UI-templates-(using-Custom-View-Parser)#iconTpl)
- [priorityTpl](https://github.ibm.com/SC-Shared-Services/planning-UIHub/wiki/Custom-UI-templates-(using-Custom-View-Parser)#priorityTpl)
- [assigneeTpl](https://github.ibm.com/SC-Shared-Services/planning-UIHub/wiki/Custom-UI-templates-(using-Custom-View-Parser)#assigneeTpl)

### Further customization 

- [customtemplatekey and customtemplateoptions](https://github.ibm.com/SC-Shared-Services/planning-UIHub/wiki/Custom-UI-templates-(using-Custom-View-Parser)#user-content-customtemplatekey-and-customtemplateoptions)

## textTpl

### Usage
 
This template is used by default, if `customTemplate` property isn't passed.

### Expected properties

`label`: set plain text

`letterCase`:
- `UPPER` - set text to upper case
- `LOWER` - set text to lower case

```
"devConfigurations": [
  {
    "name": "item[8].label",
    "values": ["displaying text"],
    "metaInformation": "gridOption"
  },
  {
    "name": "item[8].letterCase",
    "values": ["UPPER"],
    "metaInformation": "gridOption"
  }
]
```

## currencyTpl

### Usage

This template can be used to display currency values.

```
"devConfigurations": [
  {
    "name": "item[8].customTemplate",
    "values": ["currencyTpl"],
    "metaInformation": "gridOption"
  }
]
```

### Expected properties

`label`: set plain text

`currencyCode`: The ISO 4217 three-letter currency code, e.g. `USD`, `CAD`, etc. The default `currencyCode` is `USD`.

```
"devConfigurations": [
  {
    "name": "item[8].label",
    "values": ["123456.88"],
    "metaInformation": "gridOption"
  },
  {
    "name": "item[8].currencyCode",
    "values": ["CAD"],
    "metaInformation": "gridOption"
  }
]
```

## dateTpl

### Usage

This template can be used to display dates using specific formats to display date and/or time.

```
"devConfigurations": [
  {
    "name": "item[8].customTemplate",
    "values": ["dateTpl"],
    "metaInformation": "gridOption"
  }
]
```

### Expected properties

`label`: set plain text

`dateFormat`: Stringified date format object (which covers both date and time), refer to https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Intl/DateTimeFormat/DateTimeFormat#parameters -> `options`. If not provided, the formatter will default to `{ year: 'numeric', month: 'numeric', day: 'numeric' }` (e.g. January 2nd, 2022 would be en-US: "1/2/2022", en-GB: "02/01/2022", de-DE: "2.1.2022", ko: "2022. 1. 2.", and so on).

`localizeTime`: render the date in terms of the current user's timezone.

```
"devConfigurations": [
  {
    "name": "item[8].label",
    "values": ["2017-07-20T00:00:00.000+00:00"],
    "metaInformation": "gridOption"
  },
  {
    "name": "item[8].dateFormat",
    "values": [
      "{\"year\":\"numeric\",\"month\":\"long\",\"day\":\"numeric\",\"hour\":\"numeric\",\"minute\":\"numeric\"}"
    ],
    "metaInformation": "gridOption"
  },
  {
    "name": "item[8].localizeTime",
    "values": ["true"],
    "metaInformation": "gridOption"
  }
]
```

## numberTpl

This template can be used to display number values.

```
"devConfigurations": [
  {
    "name": "item[8].customTemplate",
    "values": ["numberTpl"],
    "metaInformation": "gridOption"
  }
]
```

### Expected properties

`label`: set plain text

`numberFormat`: Stringified number format object, refer to https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Intl/NumberFormat/NumberFormat#parameters -> `options` (ignore the properties specific to currency, percent, unit, etc.). The default format is:

```
{
  minimumIntegerDigits: 1, // The minimum number of integer digits before the decimal point.
  minimumFractionDigits: 0, // The minimum number of digits after the decimal point.
  maximumFractionDigits: 2 // The maximum number of digits after the decimal point.
}
```

`quantityUnit`: set number of quantity units of a value. The value of this option should be the field in the graphQL that gives the quantity Unit.

`maxNumberBeforeNull`: any number greater than the label will render as `--`. Example: If `maxNumberBeforeNull === 999`, then a value `100` will render as it is, but value `1000` or greater will render as `--`.

```
"devConfigurations": [
  {
    "name": "item[8].label",
    "values": ["15234.8799"],
    "metaInformation": "gridOption"
  },
  {
    "name": "item[8].numberFormat",
    "values": [
      "{\"minimumIntegerDigits\":1,\"minimumFractionDigits\":0,\"maximumFractionDigits\":3}"
    ],
    "metaInformation": "gridOption"
  },
  {
    "name": "item[8].quantityUnit",
    "values": ["itemUnit"],
    "metaInformation": "gridOption"
  }
]
```

## percentTpl

This template can be used to display percent values.

```
"devConfigurations": [
  {
    "name": "item[0].customTemplate",
    "values": ["percentTpl"],
    "metaInformation": "gridOption"
  }
]
```

### Expected properties

`label`: set plain text

`numberFormat`: Stringified number format object, refer to https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Intl/NumberFormat/NumberFormat#parameters -> `options` (ignore the properties specific to currency, unit, etc.). The default format is:

```
{
  minimumIntegerDigits: 1, // The minimum number of integer digits before the decimal point.
  minimumFractionDigits: 0, // The minimum number of digits after the decimal point.
  maximumFractionDigits: 0 // The maximum number of digits after the decimal point.
}
```

```
"devConfigurations": [
  {
    "name": "item[0].customTemplate",
    "values": ["percentTpl"],
    "metaInformation": "gridOption"
  },
  {
    "name": "item[0].label",
    "values": [“0.25”],
    "metaInformation": "gridOption"
  },
  {
    "name": "item[0].numberFormat",
    "values": [
      "{\"minimumIntegerDigits\":1,\"minimumFractionDigits\":0,\"maximumFractionDigits\":1}"
    ],
    "metaInformation": "gridOption"
  }
]
```

## linkTpl

### Usage

This template can be used if you want a clickable field (link) to appear.

```
"devConfigurations": [
  {
    "name": "item[8].customTemplate",
    "values": ["linkTpl"],
    "metaInformation": "gridOption"
  }
]
```

### Expected properties

`label`: set plain text 

`href.type`:  helps UI determine where to take the user on click. The values accepted for this property are:
- `LAYOUT`
- `LAYOUT_TEMPLATE`.
- `CUI_SHELL`
- `NEW_WINDOW`

`href.id`: ID of the layout or layout template that needs to be loaded on click.

`href.params`: any parameters that should be passed from the current view to the next one. You may pass multiple parameters separated by a comma. if param value is undefined, null or empty then by default we assume the type of label is textTpl.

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

## multilinkTpl

### Usage

This template can be used if you want multiple clickable fields(links) to appear.

```
"devConfigurations": [
  {
    "name": "item[8].customTemplate",
    "values": ["multiLinkTpl"],
    "metaInformation": "tableColumn"
  }
]
```

### Expected properties

`multiLink`: All link properties must be passed into this array. The values accepted for this array are:
-`href.type`: please refer to linkTpl notes above to learn how to use this property
-`href.id`: please refer to linkTpl notes above to learn how to use this property
-`href.params`: please refer to linkTpl notes above to learn how to use this property

```
"devConfigurations": [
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
    "values": [
      "LAYOUT_TEMPLATE"
    ],
    "metaInformation": "tableColumn"
  },
  {
    "name": "columns[0].multiLink[0].href.id",
    "values": [
      "BTO_DEFAULT_PARTS_SHORT_DETAIL_LAYOUT_TEMPLATE"
    ],
    "metaInformation": "tableColumn"
  },
  {
    "name": "columns[0].multiLink[0].href.params",
    "values": [
      "selectedPartNumber={{partNumber}},selectedProductId={{id}}"
    ],
    "metaInformation": "tableColumn"
  },
  {
    "name": "columns[0].multiLink[1].href.type",
    "values": [
      "LAYOUT_TEMPLATE"
    ],
    "metaInformation": "tableColumn"
  },
  {
    "name": "columns[0].multiLink[1].href.id",
    "values": [
      "BTO_DEFAULT_PARTS_SHORT_DETAIL_LAYOUT_TEMPLATE"
    ],
    "metaInformation": "tableColumn"
  },
  {
    "name": "columns[0].multiLink[1].href.params",
    "values": [
      "selectedPartNumber={{partNumber}},selectedProductId={{id}}"
    ],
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

## iconTpl

This template can be used to display icons.

```
"devConfigurations": [
  {
    "name": "item[8].customTemplate",
    "values": ["iconTpl"],
    "metaInformation": "gridOption"
  }
]
```

### Expected properties

`label`: set plain text
 
`size`: set icon size, possible values are `sm` (16px), `md` (20px), `lg` (24px), `xlg` (32px)

`icon`: set icon type, eg. `arrow--right`

`id`: Optional - When using an icon in a data table for example, it may be necessary to set a unique id in order to distinguish from which icon events are emitted from.

```
"devConfigurations": [
  {
    "name": "item[8].label",
    "values": ["Next page"],
    "metaInformation": "gridOption"
  },
  {
    "name": "item[8].icon",
    "values": ["arrow--right"],
    "metaInformation": "gridOption"
  },
  {
    "name": "item[8].size",
    "values": ["sm"],
    "metaInformation": "gridOption"
  },
  {
    "name": "item[8].id",
    "values": ["abc-123"],
    "metaInformation": "gridOption"
  }
]
```

A list of icon/size combinations available in UIHub can be found [here](https://github.ibm.com/SC-Shared-Services/uihub-core-ui/blob/master/apps/main/src/app/icons.ts).

A list of available by carbon can be found [here](https://github.com/carbon-design-system/carbon/tree/3361b8046013eb95d4fc88107384d8202f6c2468/packages/icons/src/svg).


## priorityTpl

### Usage

Used to display coloured priority dot mark followed by priority number

### Expected properties

`label`: priority level

```
"devConfigurations": [
  {
    "name": "item[8].label",
    "values": ["100"],
    "metaInformation": "gridOption"
  }
]
```

## assigneeTpl

### Usage

This template takes as input an IUI value and returns a string value depending on if the input IUI matches the current logged-in user's IUI. If they match, the template outputs `"{{firstName}} {{lastName}}"` of the current logged-in user. If they do not match, the output is `"Member"`. If the input IUI to the template is not present, the default value is `"Unassigned"`.

### Expected properties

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
  }
]
```

## customTemplateKey and customTemplateOptions

### Usage

- Used to select a template and it's set of properties.
- The set of properties used is based on the value of customTemplateKey.
- You can use any of the above templates.
- You can use different templates as long as each set has the correct properties.

### Expected properties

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
    "metaInformation": "gridOption"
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
    "metaInformation": "gridOption"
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
    "metaInformation": "gridOption"
  },
  {
    "name": "item[8].icon",
    "values": ["arrow--right"],
    "metaInformation": "gridOption"
  },
  {
    "name": "item[8].size",
    "values": ["sm"],
    "metaInformation": "gridOption"
  },
  {
    "name": "item[8].id",
    "values": ["abc-123"],
    "metaInformation": "gridOption"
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