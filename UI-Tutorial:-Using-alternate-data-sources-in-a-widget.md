## Overview

If you would like a widget to make requests from other sources, or you would like to make a GraphQL mutation instead of a simple GET, you can use the `resource` properties in the widget definition. 

The resource configuration properties are a list of properties that define the requests a widget will make. The responses from each of these requests can be accumulated and manipulated to yield a final output that a widget will consume to display information on a page. 

The request of each resource runs in series.

# Resource configuration properties

| Property Path | Required | Description 
| ----------- | ---------- |---------- | 
| [resources[x].serviceName](https://github.com/IBM/intelligence-suite-user-interface/wiki/UI-Tutorial:-Using-alternate-data-sources-in-a-widget#service-name) | yes | the key the resource is registered under via GUUT | Implemented |
| [resources[x].triggers](https://github.com/IBM/intelligence-suite-user-interface/wiki/UI-Tutorial:-Using-alternate-data-sources-in-a-widget#triggers) | no* | a list of events which trigger this resource request. Currently supported events: `widgetInitialized`, `buttonClicked`. If no trigger is set, it will run every time the widget's data is refreshed. | Implemented |
| [resources[x].template](https://github.com/IBM/intelligence-suite-user-interface/wiki/UI-Tutorial:-Using-alternate-data-sources-in-a-widget#template) | yes* | the transformation to be run on the response data of this request | Implemented |
| [resources[x].condition](https://github.com/IBM/intelligence-suite-user-interface/wiki/UI-Tutorial:-Using-alternate-data-sources-in-a-widget#condition) | no | a condition to be satisfied before making resource request | Implemented |
| [resources[x].onSuccess](https://github.com/IBM/intelligence-suite-user-interface/wiki/UI-Tutorial:-Using-alternate-data-sources-in-a-widget#on-success-callbacks) | no | a list of actions to trigger on a successful request | Implemented |
| [resources[x].onFailure](https://github.com/IBM/intelligence-suite-user-interface/wiki/UI-Tutorial:-Using-alternate-data-sources-in-a-widget#on-failure-callbacks) | no | a list of actions to trigger on a failed request | Implemented |
| [resources[x].request.path](https://github.com/IBM/intelligence-suite-user-interface/wiki/UI-Tutorial:-Using-alternate-data-sources-in-a-widget#request-path) | yes | the path to the resource on the web server | Implemented |
| [resources[x].request.method](https://github.com/IBM/intelligence-suite-user-interface/wiki/UI-Tutorial:-Using-alternate-data-sources-in-a-widget#request-method) | yes | the action to be performed for a given resource | Implemented |
| [resources[x].request.body](https://github.com/IBM/intelligence-suite-user-interface/wiki/UI-Tutorial:-Using-alternate-data-sources-in-a-widget#request-body) | no | the action to be performed for a given resource | Implemented |
| [resources[x].request.headers](https://github.com/IBM/intelligence-suite-user-interface/wiki/UI-Tutorial:-Using-alternate-data-sources-in-a-widget#request-headers) | yes | headers to be added to the request | Implemented |
| [resources[x].request.params](https://github.com/IBM/intelligence-suite-user-interface/wiki/UI-Tutorial:-Using-alternate-data-sources-in-a-widget#request-params) | no | any parameters to be added to as context of the request | Implemented |

`*` **template** is only required for the last resource that would trigger in a list as the final format of the data needs a specific structure

## Usage Notes

Each property can use interpolation to dynamically populate values via the double curly brace`{{ }}` delimiters. Interpolation can be as simple as a substitution to as complex as inline javascript.

#### Examples of valid values

* ✅ `{{ a }}`
* ✅ `Hello {{ a }}`
* ✅ `{{ (a + b) > c }}`
* ✅ `{{ a.map((arg) => arg + 1) }}`
* ✅ `{{ a || b }}` 



## Property Overview

### Service Name

The resource service name is the name of the service instance of an organization registered in GUUT.

```
// ex. an organization returned from GuuT
{
  id: '',
  name: '',
  serviceInstances: {
    infohub: {       // service name
      id: '',
      crn: '',
      serviceUrl: ''
    },
    bts: {           // service name
      id: '',
      crn: '',
      serviceUrl: ''
    }
  }
}
```

### Triggers

A list of event ids that trigger this resource request. Currently, two events can be fired by a widget that the resource service can listen to: `widgetInitialized`, and `buttonClicked`.

- `widgetInitialized` runs whenever the page first loads a widget. Will only run once.
- `buttonClicked` is an event you can optionally set your button to trigger like so:
```
{
      "name": "button.onClickType",
      "values": ["BUTTON_CLICKED"],
      "metaInformation": "widgetOption"
},
{
      "name": "buttonClicked",
      "values": ["refreshData"],
      "metaInformation": "eventSubscription"
}

```
This will occur whenever the user clicks the widget button.

### Template

The transformation to be run on the response data of the resource request (the resultant will be referred to as **output**). If a template is not provided the raw data from the response will be used as the **output**.

Note that for a series of requests, the last request _must_ include a template as Widget Components expect a particular data structure. The **output** of the last template transformation in a series of requests is the sole **output** that will be read by a widget.

During data fetching, data from previous requests can referenced using the key `$requests[x]`. Each request contains two properties:
- `response` is the raw network response
- `output` is the transformed response (if the resource specified a template), otherwise it is the same as `response`

This can be leveraged to generate a final data structure that uses data from multiple resource **outputs**.

#### Examples

##### A template that references data from a previous request
```
{
  "name": "resources[1].template",
  "values": [
    "{ 
      \"results\": \"{{ $requests[0].response.events.map((event) => ({ ...event, biz_location: response.locations.find((location) => event.biz_location_id === location.id) })) }}\" }"
  ],
  "metaInformation": "resourceOption"
}
```
- event data from the first resource request is being referenced via `$requests[0].response`
- `response` is the the response data return from the current resource request

### Condition

An expression to be satisfied in order for the resource request to be made. Conditions can be made using the current state of the application as well as the any resource requests that were made prior to the resource a condition. 

#### Examples

##### Make resource request 1 if the **output** of resource request 0 contained an array property `events` with at least one index.
```
{
  "name": "resources[1].condition",
  "values": [ 
    "{{ $requests[0].response.events.length > 0 }}"
  ],
  "metaInformation": "resourceOption"
}
```

### On Success and On Failure Callbacks
![on success](https://github.com/IBM/intelligence-suite-user-interface/blob/main/images/tutorial_alternateSources1.png)

Whenever a resource request is completed it will either return with a successful response, or a non-successful response (depending on what happened. Error, unavailable service, etc). In the widget definition, you can define additional events to fire upon a successful or unsuccessful response. Each event can be supplied with a payload in order to customize the output. In the example on the bottom of the wiki, we can fire an event to show the gui banner.

Important caveat to consider: If you declare a variable using the output of resource[i] in the template, you will have access to it from resource[i+1] and so on. You wont be able to define a variable in resource[i] and use it in the onSuccess message of the same resource. You'll need to set up a new resource to utilize the new variable. Variables will also be reset when a widget refreshes, so if you intend on using the banner to display specific data, you'd want to have a resource to set up a variable, and another resource to use it in the onSuccess/onFailure. For an example of this, scroll to the bottom of the wiki for a full example.   

Currently supported events:
`showSuccessBanner`
`showFailureBanner`

#### Example

```

{
      "name": "resources[0].onSuccess[0].action",
      "values": ["showSuccessBanner"],
      "metaInformation": "resourceOption"
    },
    {
      "name": "resources[0].onSuccess[0].payload.msg",
      "values": ["A successful banner message"],
      "metaInformation": "resourceOption"
    },
    {
      "name": "resources[0].onFailure[0].action",
      "values": ["showFailureBanner"],
      "metaInformation": "resourceOption"
    },
    {
      "name": "resources[0].onFailure[0].payload.msg",
      "values": ["Failure banner message"],
      "metaInformation": "resourceOption"
    },

```


### Request Path

the path to the resource on the web server


#### Examples

```
{
  "name": "resources[0].request.path",
  "values": [
    "/ift/api/outbound/v2/events"
  ],
  "metaInformation": "resourceOption"
}
```

### Request Method

The request method; currently only support GET and POST


#### Examples

```
{
  "name": "resources[0].request.method",
  "values": [
    "GET"
  ],
  "metaInformation": "resourceOption"
}
```

### Request Body

The body of a request. The body can be specified via one or multiple configurations.

#### Examples

##### A single configuration for body
```
{
  "name": "resources[0].request.body",
  "values": [
    "{ \"color\": \"blue\", \"size\": \"large\" }"
  ],
  "metaInformation": "resourceOption"
}
```

##### Multiple configurations for body
```
{
  "name": "resources[0].request.body.color",
  "values": [
    "blue"
  ],
  "metaInformation": "resourceOption"
},
{
  "name": "resources[0].request.body.size",
  "values": [
    "large"
  ],
  "metaInformation": "resourceOption"
}
```

### Request Headers

The headers that append to the request. The headers can be specified via one or multiple configurations.

#### Examples

##### A single configuration for headers
```
{
  "name":"resources[0].request.headers",
  "values":[
    "{ \"Authorization\": \"Bearer {{ $session.btsToken }}\" }"
  ],
  "metaInformation":"resourceOption"
}
```

##### Multiple configurations for headers
```
{
  "name":"resources[0].request.headers.Authorization",
  "values":[
    "Bearer {{ $session.btsToken }}"
  ],
  "metaInformation":"resourceOption"
},
{
  "name":"resources[0].request.headers.x-ibm-client-id",
  "values":[
    "{{ $renderViewData.organization.serviceInstances.bts.id }}"
  ],
  "metaInformation":"resourceOption"
}
```
### Request Params

The params that append to the request. The params can be specified via one or multiple configurations.

#### Examples

##### A single configuration for params
```
{
  "name":"resources[0].request.params",
  "values":[
    "{ \"org_id[]\": \"{{ $renderViewData.organization.serviceInstances.bts.id.split('_')[1] }}\", \"limit\": \"20\" }"
  ],
  "metaInformation":"resourceOption"
}
```

###### Multiple configurations for params
```
{
  "name":"resources[0].request.params.orgId%5B%5D",
  "values":[
    "{{ $renderViewData.organization.serviceInstances.bts.id.split('_')[1] }}"
  ],
  "metaInformation":"resourceOption"
},
{
  "name":"resources[0].request.params.limit",
  "values":[
    "20"
  ],
  "metaInformation":"resourceOption"
}
```
**Note: Empty brackets must be encoded in `name` property to get passed parser.**

---
### Example of a button that uses implemented features: 

<details>
  <summary>Click to expand!</summary>

  ```

{
  "offeringId": "SCO",
  "id": "BUTTON_TEST_TWO",
  "state": "ACTIVE",
  "identifier": "BUTTON_TEST_TWO",
  "type": "Dashboard_Widget",
  "tenantId": "<TENANT_ID>",
  "createdDate": "2022-02-22T14:53:40.550Z",
  "createdBy": "samsmith@ibm.com",
  "lastModifiedDate": "2022-02-22T14:55:43.506Z",
  "lastModifiedBy": "samsmith@ibm.com",
  "path": "/api",
  "vendor": "IBM",
  "defaultLanguage": "en",
  "version": 1,
  "descriptions": {
    "en": {
      "name": "TEST BUTTON",
      "language": "en",
      "description": "TEST BUTTON"
    }
  },
  "devConfigurations": [
    {
      "name": "button.onClickType",
      "values": ["BUTTON_CLICKED"],
      "metaInformation": "widgetOption"
    },
    {
      "name": "resources[0].serviceName",
      "values": ["bts"],
      "metaInformation": "resourceOption"
    },
    {
      "name": "resources[0].request.path",
      "values": ["/ift/api/outbound/v2/events"],
      "metaInformation": "resourceOption"
    },
    {
      "name": "resources[0].request.method",
      "values": ["GET"],
      "metaInformation": "resourceOption"
    },
    {
      "name": "resources[0].request.params",
      "values": [
        "{ \"org_id[]\": \"{{ $renderViewData.organization.serviceInstances.bts.id.split('_')[1] }}\", \"limit\": \"20\" }"
      ],
      "metaInformation": "resourceOption"
    },
    {
      "name": "resources[0].request.headers.Authorization",
      "values": ["Bearer {{ $session.btsToken }}"],
      "metaInformation": "resourceOption"
    },
    {
      "name": "resources[0].triggers",
      "values": ["widgetInitialized"],
      "metaInformation": "resourceOption"
    },
    {
      "name": "resources[0].onSuccess[0].action",
      "values": ["showSuccessBanner"],
      "metaInformation": "resourceOption"
    },
    {
      "name": "resources[0].onSuccess[0].payload.msg",
      "values": ["GET successful"],
      "metaInformation": "resourceOption"
    },
    {
      "name": "resources[0].onFailure[0].action",
      "values": ["showFailureBanner"],
      "metaInformation": "resourceOption"
    },
    {
      "name": "resources[0].onFailure[0].payload.msg",
      "values": ["Test failure banner message"],
      "metaInformation": "resourceOption"
    },
    {
      "name": "resources[1].serviceName",
      "values": ["bts"],
      "metaInformation": "resourceOption"
    },
    {
      "name": "resources[1].triggers",
      "values": ["widgetInitialized"],
      "metaInformation": "resourceOption"
    },
    {
      "name": "resources[1].condition",
      "values": ["{{ $requests[0].response.events.length > 0 }}"],
      "metaInformation": "resourceOption"
    },
    {
      "name": "resources[1].request.path",
      "values": ["/ift/api/outbound/v2/locations"],
      "metaInformation": "resourceOption"
    },
    {
      "name": "resources[1].request.method",
      "values": ["GET"],
      "metaInformation": "resourceOption"
    },

    {
      "name": "resources[1].request.headers.Authorization",
      "values": ["Bearer {{ $session.btsToken }}"],
      "metaInformation": "resourceOption"
    },
    {
      "name": "resources[1].template",
      "values": [
        "{ \"disabled\": \"{{ !!(response.locations.id && response.locations.party_name) }}\", \"party_name_button\": \"{{ response.locations[0].party_name }}\"}"
      ],
      "metaInformation": "resourceOption"
    },
    {
      "name": "resources[2].serviceName",
      "values": ["bts"],
      "metaInformation": "resourceOption"
    },
    {
      "name": "resources[2].triggers",
      "values": ["buttonClicked"],
      "metaInformation": "resourceOption"
    },
    {
      "name": "resources[2].request.path",
      "values": ["/ift/api/outbound/v2/events"],
      "metaInformation": "resourceOption"
    },
    {
      "name": "resources[2].request.method",
      "values": ["GET"],
      "metaInformation": "resourceOption"
    },
    {
      "name": "resources[2].request.params",
      "values": [
        "{ \"org_id[]\": \"{{ $renderViewData.organization.serviceInstances.bts.id.split('_')[1] }}\", \"limit\": \"20\" }"
      ],
      "metaInformation": "resourceOption"
    },
    {
      "name": "resources[2].request.headers.Authorization",
      "values": ["Bearer {{ $session.btsToken }}"],
      "metaInformation": "resourceOption"
    },
    {
      "name": "resources[3].serviceName",
      "values": ["bts"],
      "metaInformation": "resourceOption"
    },
    {
      "name": "resources[3].triggers",
      "values": ["buttonClicked"],
      "metaInformation": "resourceOption"
    },
    {
      "name": "resources[3].condition",
      "values": ["{{ $requests[2].response.events.length > 0 }}"],
      "metaInformation": "resourceOption"
    },
    {
      "name": "resources[3].request.path",
      "values": ["/ift/api/outbound/v2/locations"],
      "metaInformation": "resourceOption"
    },
    {
      "name": "resources[3].request.method",
      "values": ["POST"],
      "metaInformation": "resourceOption"
    },
    {
      "name": "resources[3].request.params",
      "values": [
        "{\"org_id\": [ \"{{ $requests[2].response.events[0].org_id }}\"],\"location_id\": [\"urn:ibm:ift:location:loc:0715756.0002195\"],\"party_name\": \"dan party\",\"party_role_code\": [\"FARM\"],\"limit\": 500,\"start\": \"c3RhcnQ=\"}"
      ],
      "metaInformation": "resourceOption"
    },
    {
      "name": "resources[3].request.headers.Authorization",
      "values": ["Bearer {{ $session.btsToken }}"],
      "metaInformation": "resourceOption"
    },
    {
      "name": "resources[3].template",
      "values": [
        "{ \"disabled\": \"{{ !!($requests[2].response.events.length > 0) }}\"}"
      ],
      "metaInformation": "resourceOption"
    },
    {
      "name": "resources[3].onSuccess[0].action",
      "values": ["showSuccessBanner", "widgetInitialized"],
      "metaInformation": "resourceOption"
    },
    {
      "name": "resources[3].onSuccess[0].payload.msg",
      "values": [
        "POST successful disabled: {{ $requests[2].response.events.length > 0 }}"
      ],
      "metaInformation": "resourceOption"
    },
    {
      "name": "resources[3].onFailure[0].action",
      "values": ["showFailureBanner"],
      "metaInformation": "resourceOption"
    },
    {
      "name": "resources[3].onFailure[0].payload.msg",
      "values": ["POST uh oh..."],
      "metaInformation": "resourceOption"
    },
    {
      "name": "button.text",
      "values": ["Test button disabled: {{ disabled }}"],
      "metaInformation": "widgetOption"
    },
    {
      "name": "disabled",
      "values": ["{{ disabled }}"],
      "metaInformation": "widgetOption"
    },
    {
      "name": "widgetInitialized",
      "values": ["refreshData"],
      "metaInformation": "eventSubscription"
    },
    {
      "name": "buttonClicked",
      "values": ["refreshData"],
      "metaInformation": "eventSubscription"
    }
  ],
  "userConfigurations": [
    {
      "name": "chartType",
      "values": ["button"]
    }
  ],
  "adminConfigurations": []
}



```
</details>

![](https://github.com/IBM/intelligence-suite-user-interface/blob/main/images/tutorial_alternateSources2.png)

on click: 

![](https://github.com/IBM/intelligence-suite-user-interface/blob/main/images/tutorial_alternateSources3.png)

[Link to demo video](https://ibm.box.com/s/qtp2ucxbx3jr0ic55kvtg35nh7swq33a)


### Example of a button that makes a GraphQL mutation, and features a footer: 

![](https://github.com/IBM/intelligence-suite-user-interface/blob/main/images/tutorial_alternateSources4.png)

<details>
  <summary>Click to expand!</summary>

  ```
{
    "offeringId": "SCO",
    "id": "BUTTON_TEST_GRAPH",
    "state": "ACTIVE",
    "identifier": "BUTTON_TEST_GRAPH",
    "type": "Dashboard_Widget",
    "tenantId": "{{tenant id}}",
    "createdDate": "2022-02-22T14:53:40.550Z",
    "createdBy": "samsmith@ibm.com",
    "lastModifiedDate": "2022-03-10T16:10:43.999Z",
    "lastModifiedBy": "samsmith@ibm.com",
    "path": "/api",
    "vendor": "IBM",
    "defaultLanguage": "en",
    "version": 1,
    "descriptions": {
        "en": {
        "name": "TEST BUTTON GRAPHQL",
        "language": "en",
        "description": "Test button making a graphql mutation and query"
        }
    },
    "devConfigurations": [
        {
            "name": "button.onClickType",
            "values": [
                "BUTTON_CLICKED"
            ],
            "metaInformation": "widgetOption"
        },
        {
            "name": "button.onClickPayload",
            "values": [
                "{\"buttonAction\": \"requestResource\"}"
            ],
            "metaInformation": "widgetOption"
        },
        {
            "name": "resources[0].serviceName",
            "values": [
                "infohub"
            ],
            "metaInformation": "resourceOption"
        },
        {
            "name": "resources[0].request.path",
            "values": [
                ""
            ],
            "metaInformation": "resourceOption"
        },
        {
            "name": "resources[0].request.method",
            "values": [
                "POST"
            ],
            "metaInformation": "resourceOption"
        },
        {
            "name": "resources[0].request.body.operationName",
            "values": ["test"],
            "metaInformation": "resourceOption"
        },
        {
            "name": "resources[0].request.body.variables",
            "values": ["{\"tenantId\": \"{{$session.tenantId}}\"}"],
            "metaInformation": "resourceOption"
        },
        {
            "name": "resources[0].request.body.query",
            "values": ["mutation test($tenantId: String!) {upsertOrder(orderEvent: {tenantId: $tenantId, timestampEventOccurred: \"2020-03-09T10:37:07+0800\", eventDetails: {businessObject: {orderLines: [{product: {localIdentifiers: [{name: \"product_identifier\", value: \"5251452\", order: 1}, {name: \"product_identifier:VN\", value: \"5251452\", order: 2}]}, orderLineNumber: \"1\", value: 24, valueCurrency: \"USD\", productValue: 3, taxPercentage: 0, quantity: 8, quantityUnits: \"EA\", description: \"Large V-Neck Jersey T-Shirt Black\"}, {product: {localIdentifiers: [{name: \"product_identifier\", value: \"5816002\", order: 1}, {name: \"product_identifier:VN\", value: \"5816002\", order: 2}]}, orderLineNumber: \"2\", value: 900, valueCurrency: \"USD\", productValue: 75, taxPercentage: 0, quantity: 12, quantityUnits: \"EA\", description: \"Large Tall Contrast Raglan Tee Blue-White\"}], quantity: 20, totalValue: 924, orderValueCurrency: \"USD\", lineCount: 2, localIdentifiers: [{name: \"purchaseOrderNumber\", value: \"MPOI1\", order: 1}], globalIdentifiers: [{name: \"buyer_edi_id.seller_edi_id.orderReference\", value: \"AX67890:PROTOS:MPOI1\"}]}}})}"],
            "metaInformation": "resourceOption"
        },
        {
            "name": "resources[0].request.headers.Content-Type",
            "values": [
                "application/json"
            ],
            "metaInformation": "resourceOption"
        },
        {
            "name": "resources[0].request.headers.Authorization",
            "values": [
                "Bearer {{ $session.infohubToken }}"
            ],
            "metaInformation": "resourceOption"
        },
        {
            "name": "resources[0].triggers",
            "values": [
                "buttonClicked"
            ],
            "metaInformation": "resourceOption"
        },
        {
            "name": "resources[0].onSuccess[0].action",
            "values": [
                "showSuccessBanner"
            ],
            "metaInformation": "resourceOption"
        },
        {
            "name": "resources[0].onSuccess[0].payload.msg",
            "values": [
                "Mutation successful"
            ],
            "metaInformation": "resourceOption"
        },
        {
            "name": "resources[0].onFailure[0].action",
            "values": [
                "showFailureBanner"
            ],
            "metaInformation": "resourceOption"
        },

        {
            "name": "resources[0].onFailure[0].payload.msg",
            "values": [
                "Test failure banner message"
            ],
            "metaInformation": "resourceOption"
        },
        {
            "name": "resources[0].template",
            "values": [
                "{ \"results\": \"{{ $requests[0].response.data }}\", \"totalCount\":\"1\" }"
            ],
            "metaInformation": "resourceOption"
        },
        {
            "name": "button.text",
            "values": [
                "Test button"
            ],
            "metaInformation": "widgetOption"
        },
        {
            "name": "disabled",
            "values": [
                "false"
            ],
            "metaInformation": "widgetOption"
        },
        {
            "name": "buttonClicked",
            "values": [
                "refreshData"
            ],
            "metaInformation": "eventSubscription"
        },
        {
            "name": "footerText",
            "values": [
                "Note: This is a button"
            ],
            "metaInformation": "widgetOption"
        }
    ],
    "userConfigurations": [
        {
            "name": "chartType",
            "values": [
                "button"
            ]
        }
    ],
    "adminConfigurations": []
}
```
</details>


***


# Related Topics

* [Recommended: Loading data by using CSV files](https://github.com/IBM/intelligence-suite/wiki/Loading-data-by-using-CSV-files) It is recommended that you use a flat file simple canonical CSV format for your data loads, so that your data is easy to build, consume, and initially load. CSV files are the recommended method because they can be used to efficiently set up demo data, daily data integration, and automated data loads for production data.

* [Exploring the data model](https://github.com/IBM/intelligence-suite/wiki/Exploring-the-data-model) The data model demonstrates the relationships between the data objects used by the Intelligence Suite. The data that you load is used to populate the Control Tower dashboards and details pages.

* [Data Import 101 Tutorial](https://github.com/IBM/intelligence-suite/wiki/Tutorial-Data-Import-101)

    Learn to import bulk data by creating import rules and by uploading object files to IBM Cloud Object Storage.

* [Data Import 102 Tutorial](https://github.com/IBM/intelligence-suite-data-platform/wiki/Tutorial-Data-Import-102)

    Learn to import bulk CSV data by creating import rules with transform and by uploading CSV object files to IBM Cloud Object Storage.