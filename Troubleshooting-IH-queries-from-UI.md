## Overview
As an application developer, support team member, SI, or end-user of SCIS you might need to troubleshoot and debug SCIS Dashboard issues. Most of the SICS CT Dashboard widgets are based on IH queries. UIHub platform supports graphQL queries to pull data from IH to feed to UI components such as metrics, data tables, and charts to name a few. The end user's data already persisted in form of event data in InfoHub, can be used in the application by querying the database. In this tutorial, you will learn how to troubleshoot a variety of basic queries used in your dashboard using the developer tools and InfoHub's graph endpoint.

## What you will learn
At the end of this tutorial, you will have learned:
* How to use developer tools to grab an IH query associated with a widget.
* How to run the extracted query against the IH graph endpoint.
* How to troubleshoot and modify queries to get the desired result and do a thorough problem determination.

## Pre-reqs
1. If you are new to graphql, please complete the [graphql.com tutorials](https://www.graphql.com/tutorials/) until you feel comfortable with graphql API basics.
2. Read through how to add [JWT-Authentication](JWT-Authentication) to your HTTP requests to InfoHub REST and Graph APIs, and be sure to pass this auth header in each request covered in this tutorial.  **NOTE:  If you fail to pass this auth header you will get a 401 from InfoHub APIs.**

## Steps
#### 1. Complete all pre-reqs and logon to the [SCIS](https://www.supply-chain.ibm.com/supply-chain-intelligence/ts/home) using the account you need to troubleshoot/debug.
#### 2. Navigate to the [GraphiQL visual editor](https://graphql.infohub.na.supply-chain.ibm.com/).
#### 3. To be able to use GraphiQL, consider using a browser extension to add the Authorization headers as follows :

https://mybrowseraddon.com/modify-header-value.html or any other of your choice
#### 4. Set the following headers for your requests to the above GraphiQL endpoint : 

![image](https://media.github.ibm.com/user/217555/files/d8cbbe00-7156-11ec-85a4-3685c5bfe468)
 - `x-ibm-client-id` is your IH tenant Id
 - `Authorization` is the bearer token that you can extract from your browser by logging into your org using your credentials. Once logged in open the developer tools in your browser by opening the developer tools :

![image](https://media.github.ibm.com/user/217555/files/a02ee300-715c-11ec-96fb-5a7f52e6fd86)

It will open up a panel like this, where you need to navigate to the Network tab and search for `graph`:

![image](https://media.github.ibm.com/user/217555/files/d751c400-715d-11ec-8536-68f396a4dbf9)

Click on the graph requests and look for `authorization` request header to capture Bearer token:

![image](https://media.github.ibm.com/user/217555/files/0832f880-7160-11ec-99ed-56b4007fa892)

Use this authorization token (valid for 15mins) to update your header.

#### 5. Input the following sample query into the left side of the editor to validate if your headers are sent correctly with each request. Replace the tenantId below with your other tenantId:
```
query {
    businessObjects(
        simpleFilter: 
        {
            tenantId: "PUT YOUR TENANTID HERE!", 
            type: Product
        },
        cursorParams: {
            first: 50
        }, 
        hint: {
            viewId: "graph"
        }, 
    ) {
    totalCount
    pageInfo {
        hasNextPage
    }
    edges {
        object {
        id
        ... on Product {
            partNumber
            description
            createReceived
            productType
            createReceived
            value
            updateReceived
            valueCurrency
            sourceLink
            name
            globalIdentifiers {
             name
             value
            }

            category {
              name
              id
            }
          }
        } 
    }
    }
} 
```
#### 6. Click the run button on the left-top side of the editor. This will run the query and retrieve the results stored for this query. 
![image](https://media.github.ibm.com/user/217555/files/1da42480-7158-11ec-8fd7-6837743c61d5)

The response shows the following result on the right side of the editor:
```
{
  "data": {
    "businessObjects": {
      "totalCount": 125,
      "pageInfo": {
        "hasNextPage": true
      },
      "edges": [
        {
          "object": {
            "id": "de084299-2184-4e21-8f99-334c1e3bce1d",
            "partNumber": "FM400042114",
            "description": "Three Cheese Spinach Artichoke Dip",
            "createReceived": "2021-08-26T11:55:36+0000",
            "productType": "PRODUCT",
            "value": 11,
            "updateReceived": "2021-12-07T19:59:04.062293553Z",
            "valueCurrency": "USD",
            "sourceLink": null,
            "name": "Three Cheese Spinach Artichoke Dip",
            "globalIdentifiers": [
              {
                "name": "sterlingSupplyChain.globalId",
                "value": "FM400042114"
              }
            ],
            "category": {
              "name": "Food Manufacturer Finished Goods",
              "id": "c674f09c-7fc9-40c5-8781-8f7645b22781"
            }
          }
        },
        {
          "object": {
            "id": "ca8fcbb6-d7f2-4215-a8d8-99187cc82da6",
            "partNumber": "FM400042115",
            "description": "Salisbury Steak with Gravy",
            "createReceived": "2021-08-26T11:55:36+0000",
            "productType": "PRODUCT",
            "value": 7,
            "updateReceived": "2021-12-07T19:59:32.326355338Z",
            "valueCurrency": "USD",
            "sourceLink": null,
            "name": "Salisbury Steak with Gravy",
            "globalIdentifiers": [
              {
                "name": "sterlingSupplyChain.globalId",
                "value": "FM400042115"
              }
            ],
            "category": {
              "name": "Food Manufacturer Finished Goods",
              "id": "c674f09c-7fc9-40c5-8781-8f7645b22781"
            }
          }
        }
        . . .
      ]
    }
  }
}
```
_NOTE: this is a live system.  The exact response you see may vary from the above screenshot as new events are constantly being fired._

#### 7. Next, let's grab a query for a particular KPI/Metric/widget/filter and try to troubleshoot in case it is showing incorrect results.
For this let's consider the following `Estimated Late Inbound Shipment` metric and grab its network call.

![image](https://media.github.ibm.com/user/217555/files/9dd08700-7164-11ec-8f73-7c249f965b76)

#### 8. Go to the `Payload` tab to grab the query by right-clicking and selecting `copy string contents` and paste this query in the left side of the grapiQL editor.

![image](https://media.github.ibm.com/user/217555/files/14ba4f80-7166-11ec-89c6-90e790003810)

Also, copy the variables by clicking on the `copy object` option. Then paste it in the `Query variables` section in your graphiQL.

![image](https://media.github.ibm.com/user/217555/files/6c0cef80-7167-11ec-82ec-830f0bae3a37)

Once you follow the above steps your editor would look like this :

![image](https://media.github.ibm.com/user/217555/files/1a189980-7168-11ec-8365-9892bfa5ebfd)

#### 9. Click on the run button to execute the query and check the results.

![image](https://media.github.ibm.com/user/217555/files/4cc29200-7168-11ec-9791-bf2217a6b683)

#### 10. You may now go ahead and modify/update the extracted query or variables in the graphiQL editor to perform your problem analysis/troubleshoot. Once you have identified the issue in a particular query for a widget, you can update your widget definition with the new query or you may alternately report it to SCIS team in case it is one of the out of box experience widgets. 

See [this GraphQL documentation page](https://graphql.org/learn/serving-over-http/) for a more concise and authoritative description of using graphql over HTTP.


