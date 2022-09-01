This page is a work in progress. 

# Overview
1. [What is the transformation property?](https://github.com/IBM/intelligence-suite-user-interface/wiki/About-card-transformation-property#what-is-the-transformation-property)
1. [Use case 1: Show certain data attributes as-is](https://github.com/IBM/intelligence-suite-user-interface/wiki/Card-builder#my-cards---create-new-card)
1. [Use case 2: Perform calculations on data attributes](https://github.com/IBM/intelligence-suite-user-interface/wiki/Card-builder#about-queries-section)
1. [Widget type specifications](https://github.com/IBM/intelligence-suite-user-interface/wiki/Card-builder#about-columns-section)
1. [Special case: multiple queries with dependencies](https://github.com/IBM/intelligence-suite-user-interface/wiki/Card-builder#samples---create-card-from-sample)

# What is the transformation property? 

Every card with a query must have a corresponding transformation property. The query grabs the data needed and the transformation is then applied to that query to shape the data in a way the user desires. The property uses the [selectTransform library](https://selecttransform.github.io/site/transform.html) as a basis and resembles the following form:

```

{
  "errors": ...,
  "totalCount": ...
   "pageInfo": ...
   "results: ...
}

```

The user inputs the transformation on the Queries section under "Transform". 

![](https://github.com/IBM/intelligence-suite-user-interface/raw/main/images/card_builder_transform.png)