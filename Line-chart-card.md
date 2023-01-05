# Overview
1. [What is a Line chart?](https://github.com/IBM/intelligence-suite-user-interface/wiki/Line-chart-card#what-is-a-line-chart?)
1. [My cards - Create new card](https://github.com/IBM/intelligence-suite-user-interface/wiki/Line-chart-card#my-cards---create-new-card)
1. [Samples - create line chart card from sample](https://github.com/IBM/intelligence-suite-user-interface/wiki/Line-chart-card#samples---create-line-chart-card-from-sample)
1. [Required line chart card properties](https://github.com/IBM/intelligence-suite-user-interface/wiki/Line-chart-card#Required-Line-chart-card-properties)
1. [Line chart card property: Queries](https://github.com/IBM/intelligence-suite-user-interface/wiki/Line-chart-card#line-chart-card-property-queries)
1. [Line chart card property: Values](https://github.com/IBM/intelligence-suite-user-interface/wiki/Line-chart-card#line-chart-card-property-values)

# What is a Line chart card?

A line chart card displays data in data groups which can be plotted at regular intervals connected by lines. You can use line visualizations to show trends over time and compare several data sets.
<img width="1540" alt="Screenshot 2022-10-17 at 10 42 46 AM" src="https://media.github.ibm.com/user/387503/files/9a131480-4e08-11ed-85a8-4456f19d5b6d">
<img width="1542" alt="Screenshot 2022-10-17 at 10 42 59 AM" src="https://media.github.ibm.com/user/387503/files/9a131480-4e08-11ed-9b41-632fbe03b33b">
<img width="1541" alt="Screenshot 2022-10-17 at 10 43 10 AM" src="https://media.github.ibm.com/user/387503/files/9aabab00-4e08-11ed-9b56-4403f455c1b7">


# My cards - create new card

step1: From the my cards tab, click "Create new card". 
<!-- img width="1792" alt="Screenshot 2022-10-17 at 10 46 13 AM" src="https://media.github.ibm.com/user/387503/files/52d95380-4e09-11ed-9e1a-34da2441c71d">

step2: On the next page, under "Properties", select "Chart card" from the list of available card types. 
<!--- img width="1792" alt="Screenshot 2022-10-17 at 10 47 47 AM" src="https://media.github.ibm.com/user/387503/files/54a31700-4e09-11ed-828d-675d48214c5b" --->
<!--- img width="1792" alt="Screenshot 2022-10-17 at 10 48 09 AM" src="https://media.github.ibm.com/user/387503/files/54a31700-4e09-11ed-915a-223311923f8c" --->

# Samples - create line chart card from sample

From the Samples tab, press the "Copy" button on the right for any card that has a card type of "Line". 
<img width="1514" alt="Screenshot 2022-10-17 at 10 53 04 AM" src="https://media.github.ibm.com/user/387503/files/eca10080-4e09-11ed-991b-a88d59f7c033">

# Required Line chart card properties

The required properties for the creation of a Line chart card are:

- Card name - same as any other card (the name that appears in the card library)
- Query
- Data groups
- Dimensions - same as any other card (width/height)

# Line chart card property: Queries

**QUERY**

For a line chart card, any attribute coming back from a query can be displayed.

Example query:

<details>

```
query orders($tenantId: String) {
  orderLineChart: businessObjects(
    simpleFilter: {tenantId: $tenantId, type: Order}
    hint: {viewId: "orderflow"}
    cursorParams: {first: 10, sort: {fieldPath: "plannedShipDate", order: ASC}}
    aggregationParams: {dimension: {fieldPath: "plannedShipDate", type: STRING}, reduce: {expression: {fieldPath: "quantity", operator: SUM, type: INT}, output: {resultAlias: "buyers", type: INT}}}
  ) {
    totalCount
    pageInfo {
      endCursor
      hasNextPage
    }
    edges {
      object {
        id
        ... on Order {
          buyer {
            id
            name
          }
          quantity
          plannedShipDate
        }
      }
    }
    aggregationResultsTotalCount
    aggregationResults {
      dimensionValues {
        name
        value
      }
      values {
        name
        value
      }
    }
  }
}


```

</details>

Example query variables:

<details>

```
{"tenantId": "{{ tenantId }}"}

```

</details>

<--- img width="1792" alt="Screenshot 2022-10-18 at 10 37 59 AM" src="https://media.github.ibm.com/user/387503/files/1c670b80-4ed1-11ed-8e7b-ceb39b66c17b"--->


**TRANSFORMATION**

The transformation can be simple for this type of card. The attribute to be shown must match what comes back from data. This attribute will be chosen in the "Data groups" section. Any calculation can be done on the data coming back at this point. In the following example, 'orderLineChart' is added to the group coming back from the query.

Example transformation:

<details>

```

{
	"errors": "{{ #? this.errors }}",
	"totalCount": "{{ this.data.orderLineChart.aggregationResultsTotalCount }}",
	"pageInfo": "{}",
	"results": {
		"{{ #each this.data.orderLineChart.aggregationResults }}": {
			"group": "orderLineChart",
			"x-axis-key": "{{new Date(this.dimensionValues[0].value).toDateString()}}",
			"y-axis-key": "{{this.values[0].value}}",
			"tooltipsConfig": {
				"name": "{{this.dimensionValues[0].name}}"
			}
		}
	}
}
```

</details> 

<--- img width="1792" alt="Screenshot 2022-10-18 at 10 38 16 AM" src="https://media.github.ibm.com/user/387503/files/22f58300-4ed1-11ed-8c78-8af19d3dcfdd"--->

# Line chart card property: Data groups

The Data groups of the Line card property determines what gets displayed on the card.
<img width="1545" alt="Screenshot 2022-10-17 at 11 01 29 AM" src="https://media.github.ibm.com/user/387503/files/30e0d080-4e0b-11ed-8704-30f65bced61f">
<img width="1667" alt="Screenshot 2022-10-17 at 11 02 01 AM" src="https://media.github.ibm.com/user/387503/files/30483a00-4e0b-11ed-98ae-e58463c7ce80">
<img width="1667" alt="Screenshot 2022-10-17 at 11 02 09 AM" src="https://media.github.ibm.com/user/387503/files/30e0d080-4e0b-11ed-944a-3ec97f80c453">

