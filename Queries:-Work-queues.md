# Work queue items tabs page

This wiki will keep a track of all queries for Work queue items tabs page. This includes all the widgets and corresponding information - Filters, Queries, and widget screenshots.  

Our current widgets pages :

1. [Self assign a work item](#self-assign)

2. [Assign to another user by id](#assign-other)

3. [Item list tabs queries](#item-list-tabs-queries)

4. [Additional queries for dev around work items](#additional-queries)

## Self assign

<details>  
  
<summary> Self assign - Joyce's version</summary>  
- GraphQL

```GraphQL
mutation assignToMe($tenantId: String!, $userAssigned:ID, $workItemID:ID ) {  
  upsertWorkItem( 
    workItemEvent: {
      tenantId: $tenantId
      timestampEventOccurred : "2021-04-30T19:22:54.723Z"
       eventDetails:{            
        businessObject:{        
          id:$workItemID,       
          userAssigned: $userAssigned
        }
      }
    }
  )
}

```

- Query Params

```javascript
{
  "workQueueID": "25e1cf05-1c7e-4bbb-a747-73e2121ea5ef",
  "tenantId": "452a8f27-8a93-4bf5-bf25-543b69eb3188",
  "workItemID": "99509634-4c88-44b6-9240-1f35316c596b",
  "userAssigned": "me"
}

```
[query](https://data.infohub.shared-services-wdc.np.wce.ibm.com/?query=mutation%20assignToMe(%24tenantId%3A%20String!%2C%20%24userAssigned%3AID%2C%24workItemID%3AID)%20%7B%20%23call%20it%20assignToMe%20%0A%20%20upsertWorkItem(%20%0A%20%20%20%20workItemEvent%3A%20%7B%0A%20%20%20%20%20%20tenantId%3A%20%24tenantId%0A%20%20%20%20%20%20timestampEventOccurred%20%3A%20%222021-04-30T19%3A22%3A54.723Z%22%0A%20%20%20%20%20%20%20eventDetails%3A%7B%20%20%20%20%20%20%20%20%20%20%20%20%0A%20%20%20%20%20%20%20%20businessObject%3A%7B%20%20%20%20%20%20%20%20%23remove%20globalId%20%0A%20%20%20%20%20%20%20%20%20%20id%3A%24workItemID%2C%20%20%20%20%20%20%20%23pass%20in%20workItemID%20since%20we%20need%20to%20know%20which%20work%20item%20we%27re%20changing%0A%20%20%20%20%20%20%20%20%20%20userAssigned%3A%20%24userAssigned%0A%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%7D%0A%20%20%20%20%7D%0A%20%20)%0A%7D&variables=%7B%0A%20%20%22workQueueID%22%3A%20%2225e1cf05-1c7e-4bbb-a747-73e2121ea5ef%22%2C%0A%20%20%22tenantId%22%3A%20%22452a8f27-8a93-4bf5-bf25-543b69eb3188%22%2C%0A%20%20%22workItemID%22%3A%20%2299509634-4c88-44b6-9240-1f35316c596b%22%2C%0A%20%20%22userAssigned%22%3A%20%22me%22%0A%7D)

</details>

<details>  
  
<summary> Self assign when work item does not exist - Manik's version</summary>  

In this case, create a work item and self-assign as well (will work for open tab when work item does not exist):
- GraphQL

```GraphQL
# Work Item does not exist - so mutation will create work item along with user assignment
mutation($tenantId: String!, $workQueueID: String,
  $boType: BusinessObjectType!, $boID: ID, 
  $globalId: String!, 
  $userAssigned:ID
) {
  upsertWorkItem( 
    workItemEvent: {
      tenantId: $tenantId
      timestampEventOccurred : "2021-04-30T19:22:54.723Z"
      eventDetails:{
        businessObject:{
          globalIdentifiers: {
            name: "WorkItemId"
            value: $globalId
          }
          businessObject: {
            id: $boID
            type: $boType
          }
          sourceId: $workQueueID
          sourceType: "WorkQueue"
          userAssigned: $userAssigned
        }
      }
    }
  )
}

```

- Query Params

```javascript
{
  "tenantId": "61fd309f-1270-4053-9594-49ff945c5bda",
  "workQueueID": "25e1cf05-1c7e-4bbb-a747-73e2121ea5ef",
  "globalId": "25e1cf05-1c7e-4bbb-a747-73e2121ea5ef_9084ad6f-3ce6-419a-8830-c7570042d234_Sheng1_2021-04-30T19:22:54.723Z",
  "boType": "Inventory",
  "boID": "9084ad6f-3ce6-419a-8830-c7570042d234",
  "userAssigned": "Sheng 1"
}

```
[query](https://data.infohub.shared-services-wdc.np.wce.ibm.com/?query=%23%20Work%20Item%20does%20not%20exist%20-%20so%20mutation%20will%20create%20work%20item%20along%20with%20user%20assignment%0Amutation(%24tenantId%3A%20String!%2C%20%24workQueueID%3A%20String%2C%0A%20%20%24boType%3A%20BusinessObjectType!%2C%20%24boID%3A%20ID%2C%20%0A%20%20%24globalId%3A%20String!%2C%20%0A%20%20%24userAssigned%3AID%0A)%20%7B%0A%20%20upsertWorkItem(%20%0A%20%20%20%20workItemEvent%3A%20%7B%0A%20%20%20%20%20%20tenantId%3A%20%24tenantId%0A%20%20%20%20%20%20timestampEventOccurred%20%3A%20%222021-04-30T19%3A22%3A54.723Z%22%0A%20%20%20%20%20%20eventDetails%3A%7B%0A%20%20%20%20%20%20%20%20businessObject%3A%7B%0A%20%20%20%20%20%20%20%20%20%20globalIdentifiers%3A%20%7B%0A%20%20%20%20%20%20%20%20%20%20%20%20name%3A%20%22WorkItemId%22%0A%20%20%20%20%20%20%20%20%20%20%20%20value%3A%20%24globalId%0A%20%20%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%20%20%20%20businessObject%3A%20%7B%0A%20%20%20%20%20%20%20%20%20%20%20%20id%3A%20%24boID%0A%20%20%20%20%20%20%20%20%20%20%20%20type%3A%20%24boType%0A%20%20%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%20%20%20%20sourceId%3A%20%24workQueueID%0A%20%20%20%20%20%20%20%20%20%20sourceType%3A%20%22WorkQueue%22%0A%20%20%20%20%20%20%20%20%20%20userAssigned%3A%20%24userAssigned%0A%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%7D%0A%20%20%20%20%7D%0A%20%20)%0A%7D&variables=%0A%7B%0A%20%20%22tenantId%22%3A%20%2261fd309f-1270-4053-9594-49ff945c5bda%22%2C%0A%20%20%22workQueueID%22%3A%20%2225e1cf05-1c7e-4bbb-a747-73e2121ea5ef%22%2C%0A%20%20%22globalId%22%3A%20%2225e1cf05-1c7e-4bbb-a747-73e2121ea5ef_9084ad6f-3ce6-419a-8830-c7570042d234_Sheng1_2021-04-30T19%3A22%3A54.723Z%22%2C%0A%20%20%22boType%22%3A%20%22Inventory%22%2C%0A%20%20%22boID%22%3A%20%229084ad6f-3ce6-419a-8830-c7570042d234%22%2C%0A%20%20%22userAssigned%22%3A%20%22Sheng%201%22%0A%7D)

</details>

<details>  
  
<summary> Self assign when work item exists - Manik's version</summary>  

In this case, work item already exists and we need to assign to self (will work for all tabs + open tab when work item exists):
- GraphQL

```GraphQL
# Work Item exists - so mutation will update the user 
 # - no user assigned
 # - some other user is assigned
mutation ($tenantId: String!, $workItemID: ID, $userAssigned: ID) {
  upsertWorkItem(
    workItemEvent: {
      tenantId: $tenantId, 
      timestampEventOccurred: "2021-04-30T19:22:54.723Z", 
      eventDetails: {
        businessObject: {
          id: $workItemID, 
          userAssigned: $userAssigned
        }
      }
    }
  )
}

```

- Query Params

```javascript
{
  "tenantId": "61fd309f-1270-4053-9594-49ff945c5bda",
  "workItemID" :"471a1704-aed4-4ec0-9a2a-d5eb454dd602",
  "userAssigned": "Manik"
}
```
[query](https://data.infohub.shared-services-wdc.np.wce.ibm.com/?query=%23%20Work%20Item%20exists%20-%20so%20mutation%20will%20update%20the%20user%20%0A%20%23%20-%20no%20user%20assigned%0A%20%23%20-%20some%20other%20user%20is%20assigned%0Amutation%20(%24tenantId%3A%20String!%2C%20%24workItemID%3A%20ID%2C%20%24userAssigned%3A%20ID)%20%7B%0A%20%20upsertWorkItem(%0A%20%20%20%20workItemEvent%3A%20%7B%0A%20%20%20%20%20%20tenantId%3A%20%24tenantId%2C%20%0A%20%20%20%20%20%20timestampEventOccurred%3A%20%222021-04-30T19%3A22%3A54.723Z%22%2C%20%0A%20%20%20%20%20%20eventDetails%3A%20%7B%0A%20%20%20%20%20%20%20%20businessObject%3A%20%7B%0A%20%20%20%20%20%20%20%20%20%20id%3A%20%24workItemID%2C%20%0A%20%20%20%20%20%20%20%20%20%20userAssigned%3A%20%24userAssigned%0A%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%7D%0A%20%20%20%20%7D%0A%20%20)%0A%7D&variables=%7B%0A%20%20%22tenantId%22%3A%20%2261fd309f-1270-4053-9594-49ff945c5bda%22%2C%0A%20%20%22workItemID%22%20%3A%22471a1704-aed4-4ec0-9a2a-d5eb454dd602%22%2C%0A%20%20%22userAssigned%22%3A%20%22Manik%22%0A%7D)

</details>

## Assign-other

<details>  
  
<summary>Assign-other </summary>  
- GraphQL

```GraphQL
mutation assignToOther($tenantId: String!, $userAssigned:ID,$workItemID:ID) { #call it assignToMe 
  upsertWorkItem( 
    workItemEvent: {
      tenantId: $tenantId
      timestampEventOccurred : "2021-04-30T19:22:54.723Z"
       eventDetails:{            
        businessObject:{        #remove globalId 
          id:$workItemID,       #pass in workItemID since we need to know which work item we're changing
          userAssigned: $userAssigned
        }
      }
    }
  )
}


```

- Query Params

```javascript
{
  "tenantId": "452a8f27-8a93-4bf5-bf25-543b69eb3188",
  "workItemID": "99509634-4c88-44b6-9240-1f35316c596b",
  "userAssigned": "Someone else"
}  
  
  
```
[query](https://data.infohub.shared-services-wdc.np.wce.ibm.com/?query=mutation%20assignToOther(%24tenantId%3A%20String!%2C%20%24userAssigned%3AID%2C%24workItemID%3AID)%20%7B%20%23call%20it%20assignToMe%20%0A%20%20upsertWorkItem(%20%0A%20%20%20%20workItemEvent%3A%20%7B%0A%20%20%20%20%20%20tenantId%3A%20%24tenantId%0A%20%20%20%20%20%20timestampEventOccurred%20%3A%20%222021-04-30T19%3A22%3A54.723Z%22%0A%20%20%20%20%20%20%20eventDetails%3A%7B%20%20%20%20%20%20%20%20%20%20%20%20%0A%20%20%20%20%20%20%20%20businessObject%3A%7B%20%20%20%20%20%20%20%20%23remove%20globalId%20%0A%20%20%20%20%20%20%20%20%20%20id%3A%24workItemID%2C%20%20%20%20%20%20%20%23pass%20in%20workItemID%20since%20we%20need%20to%20know%20which%20work%20item%20we%27re%20changing%0A%20%20%20%20%20%20%20%20%20%20userAssigned%3A%20%24userAssigned%0A%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%7D%0A%20%20%20%20%7D%0A%20%20)%0A%7D&variables=%7B%0A%20%20%22tenantId%22%3A%20%22452a8f27-8a93-4bf5-bf25-543b69eb3188%22%2C%0A%20%20%22workItemID%22%3A%20%2299509634-4c88-44b6-9240-1f35316c596b%22%2C%0A%20%20%22userAssigned%22%3A%20%22me%22%0A%7D&operationName=assignToOther)

</details>

## Item list tabs queries

<details>  

<summary> Open WQ items - sample query for Approaching OOS (old version) </summary>  

- GraphQL

```GraphQL

query OpenWorkQueuesIssue($tenantId: String, $workQueueID: String, $cursorId: String, $pageLength: Int = 10, $sortBy: String = "id", $sortOrder: SortOrder = DESC) {
  openWorkQueuesIssues: businessObjects(
    simpleFilter: {type: Inventory, tenantId: $tenantId},
    hint:{viewId:"graph"},
    cursorParams: {first: $pageLength, after: $cursorId, sort: {fieldPath: $sortBy, order: $sortOrder}},
    advancedFilter: {
      AND: [
        {
          GREATER_THAN: [
            {
              SELECT: "quantityBelowLowerThreshold" type: FLOAT
            }
            {
              VALUE: "0" type: FLOAT
            }
          ]
        }
         {
          GREATER_THAN: [
            {
              SELECT: "quantity" type: FLOAT
            }
            {
              VALUE: "0" type: FLOAT
            }
          ]
        }
         {
          EQUALS: [
            {
              SELECT: "inventoryType" type: STRING
            }
            {
              VALUE: "PRODUCT" type: STRING
            }
          ]
        }
        {
          NOT: [
            {
              AND: [
                 {EQUALS: [{SELECT: "workItems.sourceId", type: STRING}, {VALUE: $workQueueID, type: STRING}]}
                 {EXISTS: [{SELECT: "workItems.userAssigned", type: STRING}]}
                 {UNEQUALS: [{SELECT: "workItems.status", type: STRING},{VALUE: "closed", type: STRING}]}
              ]
            }
          ]
        }       
     ]     

    }
  ) {
    totalCount
    pageInfo {
      hasNextPage
      endCursor
    }
    edges {
      object {
        ... on Inventory {
          tenantId
          id
          quantity
          quantityBelowLowerThreshold
          
          workItems(
             advancedFilter: {
              AND: [
                {EQUALS: [{SELECT: "sourceId", type: STRING}, {VALUE: $workQueueID, type: STRING}]}
                {UNEQUALS: [{SELECT: "status", type: STRING}, {VALUE: "closed", type: STRING}]}

              ]
            }
            cursorParams: {
              first: 20
            }
           
          )
          {
            totalCount
            edges {
              object {
                id
                type
                sourceId
                status
                userAssigned
              }
            }
          }
        }
      }
    }
  }
}

```

- Query Params

```javascript
{
  "workQueueID": "25e1cf05-1c7e-4bbb-a747-73e2121ea5ef",
  "tenantId": "452a8f27-8a93-4bf5-bf25-543b69eb3188",
  "sortOrder": "DESC"
}
```
[query](https://data.infohub.shared-services-wdc.np.wce.ibm.com/?query=%0A%0A%23%20Have%20open%20WItems%0A%23%20%22id%22%3A%20%22dca86bcf-7b72-48f3-b6b4-50bd9dacd987%22%20%20%20%20-%20Unassigned%20Open%20Workitem%0A%23%20%22id%22%3A%20%227929b89c-89ce-47dd-a9ce-c0d1a8dc8864%22%20%20%20%20-%20Unassigned%20Open%20Workitem%20%0A%23%20%22id%22%3A%20%229ecb06d2-fd09-4ce9-8c1f-3df5c961779e%22%20%20%20%20-%20Unassigned%20Open%20Workitem%0A%0A%23%20Have%20no%20Work%20items%0A%23%208d6a0037-f545-4087-a12e-e18d94bf83fb%20-%20no%20WQ%20items%20yet%20created%20for%20this%20BO%0A%23%20d0592adf-bc6a-419a-be86-e703185c6520%20-%201%20WQ%20Item%20created%20in%20the%20past%2C%20but%20closed%20%0A%0Aquery%20OpenWorkQueuesIssue(%24tenantId%3A%20String%2C%20%24workQueueID%3A%20String%2C%20%24cursorId%3A%20String%2C%20%24pageLength%3A%20Int%20%3D%2010%2C%20%24sortBy%3A%20String%20%3D%20%22id%22%2C%20%24sortOrder%3A%20SortOrder%20%3D%20DESC)%20%7B%0A%20%20openWorkQueuesIssues%3A%20businessObjects(%0A%20%20%20%20simpleFilter%3A%20%7Btype%3A%20Inventory%2C%20tenantId%3A%20%24tenantId%7D%2C%0A%20%20%20%20hint%3A%7BviewId%3A%22graph%22%7D%2C%0A%20%20%20%20cursorParams%3A%20%7Bfirst%3A%20%24pageLength%2C%20after%3A%20%24cursorId%2C%20sort%3A%20%7BfieldPath%3A%20%24sortBy%2C%20order%3A%20%24sortOrder%7D%7D%2C%0A%20%20%20%20advancedFilter%3A%20%7B%0A%20%20%20%20%20%20AND%3A%20%5B%0A%20%20%20%20%20%20%20%20%7B%0A%20%20%20%20%20%20%20%20%20%20GREATER_THAN%3A%20%5B%0A%20%20%20%20%20%20%20%20%20%20%20%20%7B%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20SELECT%3A%20%22quantityBelowLowerThreshold%22%20type%3A%20FLOAT%0A%20%20%20%20%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%20%20%20%20%20%20%7B%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20VALUE%3A%20%220%22%20type%3A%20FLOAT%0A%20%20%20%20%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%20%20%20%20%5D%0A%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%20%20%20%7B%0A%20%20%20%20%20%20%20%20%20%20GREATER_THAN%3A%20%5B%0A%20%20%20%20%20%20%20%20%20%20%20%20%7B%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20SELECT%3A%20%22quantity%22%20type%3A%20FLOAT%0A%20%20%20%20%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%20%20%20%20%20%20%7B%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20VALUE%3A%20%220%22%20type%3A%20FLOAT%0A%20%20%20%20%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%20%20%20%20%5D%0A%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%20%20%20%7B%0A%20%20%20%20%20%20%20%20%20%20EQUALS%3A%20%5B%0A%20%20%20%20%20%20%20%20%20%20%20%20%7B%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20SELECT%3A%20%22inventoryType%22%20type%3A%20STRING%0A%20%20%20%20%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%20%20%20%20%20%20%7B%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20VALUE%3A%20%22PRODUCT%22%20type%3A%20STRING%0A%20%20%20%20%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%20%20%20%20%5D%0A%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%20%20%7B%0A%20%20%20%20%20%20%20%20%20%20NOT%3A%20%5B%0A%20%20%20%20%20%20%20%20%20%20%20%20%7B%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20AND%3A%20%5B%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%7BEQUALS%3A%20%5B%7BSELECT%3A%20%22workItems.sourceId%22%2C%20type%3A%20STRING%7D%2C%20%7BVALUE%3A%20%24workQueueID%2C%20type%3A%20STRING%7D%5D%7D%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%7BEXISTS%3A%20%5B%7BSELECT%3A%20%22workItems.userAssigned%22%2C%20type%3A%20STRING%7D%5D%7D%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%7BUNEQUALS%3A%20%5B%7BSELECT%3A%20%22workItems.status%22%2C%20type%3A%20STRING%7D%2C%7BVALUE%3A%20%22closed%22%2C%20type%3A%20STRING%7D%5D%7D%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%5D%0A%20%20%20%20%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%20%20%20%20%5D%0A%20%20%20%20%20%20%20%20%7D%20%20%20%20%20%20%20%0A%20%20%20%20%20%5D%20%20%20%20%20%0A%0A%20%20%20%20%7D%0A%20%20)%20%7B%0A%20%20%20%20totalCount%0A%20%20%20%20pageInfo%20%7B%0A%20%20%20%20%20%20hasNextPage%0A%20%20%20%20%20%20endCursor%0A%20%20%20%20%7D%0A%20%20%20%20edges%20%7B%0A%20%20%20%20%20%20object%20%7B%0A%20%20%20%20%20%20%20%20...%20on%20Inventory%20%7B%0A%20%20%20%20%20%20%20%20%20%20tenantId%0A%20%20%20%20%20%20%20%20%20%20id%0A%20%20%20%20%20%20%20%20%20%20quantity%0A%20%20%20%20%20%20%20%20%20%20quantityBelowLowerThreshold%0A%20%20%20%20%20%20%20%20%20%20%0A%20%20%20%20%20%20%20%20%20%20workItems(%0A%20%20%20%20%20%20%20%20%20%20%20%20%20advancedFilter%3A%20%7B%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20AND%3A%20%5B%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%7BEQUALS%3A%20%5B%7BSELECT%3A%20%22sourceId%22%2C%20type%3A%20STRING%7D%2C%20%7BVALUE%3A%20%24workQueueID%2C%20type%3A%20STRING%7D%5D%7D%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%7BUNEQUALS%3A%20%5B%7BSELECT%3A%20%22status%22%2C%20type%3A%20STRING%7D%2C%20%7BVALUE%3A%20%22closed%22%2C%20type%3A%20STRING%7D%5D%7D%0A%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%5D%0A%20%20%20%20%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%20%20%20%20%20%20cursorParams%3A%20%7B%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20first%3A%2020%0A%20%20%20%20%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%20%20%20%20%20%0A%20%20%20%20%20%20%20%20%20%20)%0A%20%20%20%20%20%20%20%20%20%20%7B%0A%20%20%20%20%20%20%20%20%20%20%20%20totalCount%0A%20%20%20%20%20%20%20%20%20%20%20%20edges%20%7B%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20object%20%7B%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20id%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20type%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20sourceId%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20status%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20userAssigned%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%7D%0A%20%20%20%20%7D%0A%20%20%7D%0A%7D&operationName=OpenWorkQueuesIssue&variables=%7B%0A%20%20%22workQueueID%22%3A%20%2225e1cf05-1c7e-4bbb-a747-73e2121ea5ef%22%2C%0A%20%20%22tenantId%22%3A%20%22452a8f27-8a93-4bf5-bf25-543b69eb3188%22%2C%0A%20%20%22sortOrder%22%3A%20%22DESC%22%0A%7D)

</details>

<details>
<summary> Open WQ items - sample query for Approaching OOS  (current version) </summary>  

- GraphQL

```GraphQL
query WorkItemsOpen(
  $tenantId: String
  $workQueueId: String
  $type: BusinessObjectType!
  $hint: Hint
  $cursorId: String = ""
  $pageLength: Int = 10
  $sortBy: String = "id"
  $sortOrder: SortOrder = DESC
  $workQueueFilter: BooleanExp = { CONSTANT_VALUE: true }
  $statusFilter: BooleanExp = { CONSTANT_VALUE: true }
) {
  workItemsOpens: businessObjects(
    hint: $hint
    simpleFilter: { type: $type, tenantId: $tenantId }
    cursorParams: {
      first: $pageLength
      after: $cursorId
      sort: { fieldPath: $sortBy, order: $sortOrder }
    }
    advancedFilter: {
      AND: [
        $workQueueFilter
        $statusFilter
        {
          OR: [
            {
              EQUALS: [
                { SELECT: "workItems.sourceId", type: STRING }
                { VALUE: $workQueueId, type: STRING }
              ]
            }
            { NOT: [{ EXISTS: [{ SELECT: "workItems.id", type: STRING }] }] }
          ]
        }
      ]
    }
  ) {
    totalCount
    pageInfo {
      hasNextPage
      endCursor
    }
    edges {
      object {
        id
        ... on Inventory {
          product {
            partNumber
            name
            plannerCode
            category {
              name
            }
          }
          location {
            locationIdentifier
            locationName
          }
          quantity
          quantityUnits
          quantityLowerThreshold
          plannerCode
          quantityBelowLowerThreshold
        }
        ... on Inventory {
          workItems(
            cursorParams: { first: 1 }
            advancedFilter: {
              AND: [
                {
                  EQUALS: [
                    { SELECT: "sourceId", type: STRING }
                    { VALUE: $workQueueId, type: STRING }
                  ]
                }
                {
                  OR: [
                    {
                      UNEQUALS: [
                        { SELECT: "status", type: STRING }
                        { VALUE: "closed", type: STRING }
                      ]
                    }
                    { NOT: { EXISTS: [{ SELECT: "status", type: STRING }] } }
                  ]
                }
              ]
            }
          ) {
            edges {
              object {
                id
                ... on WorkItem {
                  userAssigned
                  status
                  additionalInfo {
                    name
                    value
                  }
                }
              }
            }
          }
        }
      }
    }
  }
}
```

- Query Params

```javascript
{
  "cursorId": "",
  "pageLength": 10,
  "sortBy": "quantityBelowLowerThreshold",
  "sortOrder": "DESC",
  "workQueueFilter": {
    "AND": [
      {
        "GREATER_THAN": [
          {
            "type": "FLOAT",
            "SELECT": "quantityBelowLowerThreshold"
          },
          {
            "VALUE": "0",
            "type": "FLOAT"
          }
        ]
      },
      {
        "GREATER_THAN": [
          {
            "type": "FLOAT",
            "SELECT": "quantity"
          },
          {
            "VALUE": "0",
            "type": "FLOAT"
          }
        ]
      },
      {
        "EQUALS": [
          {
            "type": "STRING",
            "SELECT": "inventoryType"
          },
          {
            "VALUE": "PRODUCT",
            "type": "STRING"
          }
        ]
      }
    ]
  },
  "statusFilter": {
    "CONSTANT_VALUE": true
  },
  "tenantId": "a5de4a1b-d963-4158-9776-2c56786a7e2a",
  "workQueueId": "437fdb02-be75-4f0f-aa1b-4f52555d2d12",
  "type": "Inventory",
  "hint": {
    "viewId": "graph"
  }
}
```
[query](https://data.infohub.shared-services-wdc.np.wce.ibm.com/?query=query%20WorkItemsOpen(%0A%20%20%24tenantId%3A%20String%0A%20%20%24workQueueId%3A%20String%0A%20%20%24type%3A%20BusinessObjectType!%0A%20%20%24hint%3A%20Hint%0A%20%20%24cursorId%3A%20String%20%3D%20%22%22%0A%20%20%24pageLength%3A%20Int%20%3D%2010%0A%20%20%24sortBy%3A%20String%20%3D%20%22id%22%0A%20%20%24sortOrder%3A%20SortOrder%20%3D%20DESC%0A%20%20%24workQueueFilter%3A%20BooleanExp%20%3D%20%7B%20CONSTANT_VALUE%3A%20true%20%7D%0A%20%20%24statusFilter%3A%20BooleanExp%20%3D%20%7B%20CONSTANT_VALUE%3A%20true%20%7D%0A)%20%7B%0A%20%20workItemsOpens%3A%20businessObjects(%0A%20%20%20%20hint%3A%20%24hint%0A%20%20%20%20simpleFilter%3A%20%7B%20type%3A%20%24type%2C%20tenantId%3A%20%24tenantId%20%7D%0A%20%20%20%20cursorParams%3A%20%7B%0A%20%20%20%20%20%20first%3A%20%24pageLength%0A%20%20%20%20%20%20after%3A%20%24cursorId%0A%20%20%20%20%20%20sort%3A%20%7B%20fieldPath%3A%20%24sortBy%2C%20order%3A%20%24sortOrder%20%7D%0A%20%20%20%20%7D%0A%20%20%20%20advancedFilter%3A%20%7B%0A%20%20%20%20%20%20AND%3A%20%5B%0A%20%20%20%20%20%20%20%20%24workQueueFilter%0A%20%20%20%20%20%20%20%20%24statusFilter%0A%20%20%20%20%20%20%20%20%7B%0A%20%20%20%20%20%20%20%20%20%20OR%3A%20%5B%0A%20%20%20%20%20%20%20%20%20%20%20%20%7B%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20EQUALS%3A%20%5B%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%7B%20SELECT%3A%20%22workItems.sourceId%22%2C%20type%3A%20STRING%20%7D%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%7B%20VALUE%3A%20%24workQueueId%2C%20type%3A%20STRING%20%7D%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%5D%0A%20%20%20%20%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%20%20%20%20%20%20%7B%20NOT%3A%20%5B%7B%20EXISTS%3A%20%5B%7B%20SELECT%3A%20%22workItems.id%22%2C%20type%3A%20STRING%20%7D%5D%20%7D%5D%20%7D%0A%20%20%20%20%20%20%20%20%20%20%5D%0A%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%5D%0A%20%20%20%20%7D%0A%20%20)%20%7B%0A%20%20%20%20totalCount%0A%20%20%20%20pageInfo%20%7B%0A%20%20%20%20%20%20hasNextPage%0A%20%20%20%20%20%20endCursor%0A%20%20%20%20%7D%0A%20%20%20%20edges%20%7B%0A%20%20%20%20%20%20object%20%7B%0A%20%20%20%20%20%20%20%20id%0A%20%20%20%20%20%20%20%20...%20on%20Inventory%20%7B%0A%20%20%20%20%20%20%20%20%20%20product%20%7B%0A%20%20%20%20%20%20%20%20%20%20%20%20partNumber%0A%20%20%20%20%20%20%20%20%20%20%20%20name%0A%20%20%20%20%20%20%20%20%20%20%20%20plannerCode%0A%20%20%20%20%20%20%20%20%20%20%20%20category%20%7B%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20name%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20__typename%0A%20%20%20%20%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%20%20%20%20%20%20__typename%0A%20%20%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%20%20%20%20location%20%7B%0A%20%20%20%20%20%20%20%20%20%20%20%20locationIdentifier%0A%20%20%20%20%20%20%20%20%20%20%20%20locationName%0A%20%20%20%20%20%20%20%20%20%20%20%20__typename%0A%20%20%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%20%20%20%20quantity%0A%20%20%20%20%20%20%20%20%20%20quantityUnits%0A%20%20%20%20%20%20%20%20%20%20quantityLowerThreshold%0A%20%20%20%20%20%20%20%20%20%20plannerCode%0A%20%20%20%20%20%20%20%20%20%20quantityBelowLowerThreshold%0A%20%20%20%20%20%20%20%20%20%20__typename%0A%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%20%20...%20on%20Inventory%20%7B%0A%20%20%20%20%20%20%20%20%20%20workItems(%0A%20%20%20%20%20%20%20%20%20%20%20%20cursorParams%3A%20%7B%20first%3A%201%20%7D%0A%20%20%20%20%20%20%20%20%20%20%20%20advancedFilter%3A%20%7B%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20AND%3A%20%5B%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%7B%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20EQUALS%3A%20%5B%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%7B%20SELECT%3A%20%22sourceId%22%2C%20type%3A%20STRING%20%7D%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%7B%20VALUE%3A%20%24workQueueId%2C%20type%3A%20STRING%20%7D%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%5D%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%7B%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20OR%3A%20%5B%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%7B%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20UNEQUALS%3A%20%5B%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%7B%20SELECT%3A%20%22status%22%2C%20type%3A%20STRING%20%7D%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%7B%20VALUE%3A%20%22closed%22%2C%20type%3A%20STRING%20%7D%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%5D%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%7B%20NOT%3A%20%7B%20EXISTS%3A%20%5B%7B%20SELECT%3A%20%22status%22%2C%20type%3A%20STRING%20%7D%5D%20%7D%20%7D%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%5D%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%5D%0A%20%20%20%20%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%20%20%20%20)%20%7B%0A%20%20%20%20%20%20%20%20%20%20%20%20edges%20%7B%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20object%20%7B%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20id%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20...%20on%20WorkItem%20%7B%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20userAssigned%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20status%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20additionalInfo%20%7B%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20name%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20value%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%7D%0A%20%20%20%20%7D%0A%20%20%7D%0A%7D&operationName=WorkItemsOpen&variables=%7B%0A%20%20%22cursorId%22%3A%20%22%22%2C%0A%20%20%22pageLength%22%3A%2010%2C%0A%20%20%22sortBy%22%3A%20%22quantityBelowLowerThreshold%22%2C%0A%20%20%22sortOrder%22%3A%20%22DESC%22%2C%0A%20%20%22workQueueFilter%22%3A%20%7B%0A%20%20%20%20%22AND%22%3A%20%5B%0A%20%20%20%20%20%20%7B%0A%20%20%20%20%20%20%20%20%22GREATER_THAN%22%3A%20%5B%0A%20%20%20%20%20%20%20%20%20%20%7B%0A%20%20%20%20%20%20%20%20%20%20%20%20%22type%22%3A%20%22FLOAT%22%2C%0A%20%20%20%20%20%20%20%20%20%20%20%20%22SELECT%22%3A%20%22quantityBelowLowerThreshold%22%0A%20%20%20%20%20%20%20%20%20%20%7D%2C%0A%20%20%20%20%20%20%20%20%20%20%7B%0A%20%20%20%20%20%20%20%20%20%20%20%20%22VALUE%22%3A%20%220%22%2C%0A%20%20%20%20%20%20%20%20%20%20%20%20%22type%22%3A%20%22FLOAT%22%0A%20%20%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%20%20%5D%0A%20%20%20%20%20%20%7D%2C%0A%20%20%20%20%20%20%7B%0A%20%20%20%20%20%20%20%20%22GREATER_THAN%22%3A%20%5B%0A%20%20%20%20%20%20%20%20%20%20%7B%0A%20%20%20%20%20%20%20%20%20%20%20%20%22type%22%3A%20%22FLOAT%22%2C%0A%20%20%20%20%20%20%20%20%20%20%20%20%22SELECT%22%3A%20%22quantity%22%0A%20%20%20%20%20%20%20%20%20%20%7D%2C%0A%20%20%20%20%20%20%20%20%20%20%7B%0A%20%20%20%20%20%20%20%20%20%20%20%20%22VALUE%22%3A%20%220%22%2C%0A%20%20%20%20%20%20%20%20%20%20%20%20%22type%22%3A%20%22FLOAT%22%0A%20%20%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%20%20%5D%0A%20%20%20%20%20%20%7D%2C%0A%20%20%20%20%20%20%7B%0A%20%20%20%20%20%20%20%20%22EQUALS%22%3A%20%5B%0A%20%20%20%20%20%20%20%20%20%20%7B%0A%20%20%20%20%20%20%20%20%20%20%20%20%22type%22%3A%20%22STRING%22%2C%0A%20%20%20%20%20%20%20%20%20%20%20%20%22SELECT%22%3A%20%22inventoryType%22%0A%20%20%20%20%20%20%20%20%20%20%7D%2C%0A%20%20%20%20%20%20%20%20%20%20%7B%0A%20%20%20%20%20%20%20%20%20%20%20%20%22VALUE%22%3A%20%22PRODUCT%22%2C%0A%20%20%20%20%20%20%20%20%20%20%20%20%22type%22%3A%20%22STRING%22%0A%20%20%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%20%20%5D%0A%20%20%20%20%20%20%7D%0A%20%20%20%20%5D%0A%20%20%7D%2C%0A%20%20%22statusFilter%22%3A%20%7B%0A%20%20%20%20%22CONSTANT_VALUE%22%3A%20true%0A%20%20%7D%2C%0A%20%20%22tenantId%22%3A%20%22a5de4a1b-d963-4158-9776-2c56786a7e2a%22%2C%0A%20%20%22workQueueId%22%3A%20%22437fdb02-be75-4f0f-aa1b-4f52555d2d12%22%2C%0A%20%20%22type%22%3A%20%22Inventory%22%2C%0A%20%20%22hint%22%3A%20%7B%0A%20%20%20%20%22viewId%22%3A%20%22graph%22%0A%20%20%7D%0A%7D)

</details>

<details>
<summary> Work Item Statuses Filter </summary>  

- GraphQL

```GraphQL
query WorkItemStatusFilter($tenantId: String!, $workQueueId: String!) {
  statusFilter: businessObjects(
    simpleFilter: {
      fieldNameForDistinctValues: "status"
      type: WorkItem
      tenantId: $tenantId
    }
    advancedFilter: {
      AND: [
        {
          EQUALS: [
            { SELECT: "sourceId", type: STRING }
            { VALUE: $workQueueId, type: STRING }
          ]
        }
        {
          UNEQUALS: [
            { SELECT: "status", type: STRING }
            { VALUE: "closed", type: STRING }
          ]
        }
      ]
    }
    cursorParams: { first: 50, sort: { fieldPath: "status", order: ASC } }
  ) {
    edges {
      object {
        ... on WorkItem {
          status
          userAssigned
        }
      }
    }
  }
}
```

- Query Params

```javascript
{
  "tenantId": "a5de4a1b-d963-4158-9776-2c56786a7e2a",
  "workQueueId": "437fdb02-be75-4f0f-aa1b-4f52555d2d12"
}
```
[query](https://data.infohub.shared-services-wdc.np.wce.ibm.com/?query=query%20WorkItemStatusFilter(%24tenantId%3A%20String!%2C%20%24workQueueId%3A%20String!)%20%7B%0A%20%20statusFilter%3A%20businessObjects(%0A%20%20%20%20simpleFilter%3A%20%7B%0A%20%20%20%20%20%20fieldNameForDistinctValues%3A%20%22status%22%0A%20%20%20%20%20%20type%3A%20WorkItem%0A%20%20%20%20%20%20tenantId%3A%20%24tenantId%0A%20%20%20%20%7D%0A%20%20%20%20advancedFilter%3A%20%7B%0A%20%20%20%20%20%20AND%3A%20%5B%0A%20%20%20%20%20%20%20%20%7B%0A%20%20%20%20%20%20%20%20%20%20EQUALS%3A%20%5B%0A%20%20%20%20%20%20%20%20%20%20%20%20%7B%20SELECT%3A%20%22sourceId%22%2C%20type%3A%20STRING%20%7D%0A%20%20%20%20%20%20%20%20%20%20%20%20%7B%20VALUE%3A%20%24workQueueId%2C%20type%3A%20STRING%20%7D%0A%20%20%20%20%20%20%20%20%20%20%5D%0A%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%20%20%7B%0A%20%20%20%20%20%20%20%20%20%20UNEQUALS%3A%20%5B%0A%20%20%20%20%20%20%20%20%20%20%20%20%7B%20SELECT%3A%20%22status%22%2C%20type%3A%20STRING%20%7D%0A%20%20%20%20%20%20%20%20%20%20%20%20%7B%20VALUE%3A%20%22closed%22%2C%20type%3A%20STRING%20%7D%0A%20%20%20%20%20%20%20%20%20%20%5D%0A%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%5D%0A%20%20%20%20%7D%0A%20%20%20%20cursorParams%3A%20%7B%20first%3A%2050%2C%20sort%3A%20%7B%20fieldPath%3A%20%22status%22%2C%20order%3A%20ASC%20%7D%20%7D%0A%20%20)%20%7B%0A%20%20%20%20edges%20%7B%0A%20%20%20%20%20%20object%20%7B%0A%20%20%20%20%20%20%20%20...%20on%20WorkItem%20%7B%0A%20%20%20%20%20%20%20%20%20%20status%0A%20%20%20%20%20%20%20%20%20%20userAssigned%0A%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%7D%0A%20%20%20%20%7D%0A%20%20%7D%0A%7D&operationName=WorkItemStatusFilter&variables=%7B%0A%20%20%22tenantId%22%3A%20%22a5de4a1b-d963-4158-9776-2c56786a7e2a%22%2C%0A%20%20%22workQueueId%22%3A%20%22437fdb02-be75-4f0f-aa1b-4f52555d2d12%22%0A%7D)

</details>

<details>
<summary> Work queue definition </summary>  

- GraphQL

```GraphQL
query WorkQueueDefinition(
  $tenantId: String
  $workQueueId: String
  $sortBy: String = "priority"
  $sortOrder: SortOrder = DESC
) {
  workQueues: businessObjects(
    simpleFilter: { type: WorkQueueDefinition, tenantId: $tenantId }
    advancedFilter: {
      EQUALS: [
        { SELECT: "id", type: STRING }
        { VALUE: $workQueueId, type: STRING }
      ]
    }
    hint: { viewId: "graph" }
    cursorParams: { first: 50, sort: { fieldPath: $sortBy, order: $sortOrder } }
  ) {
    totalCount
    pageInfo {
      hasNextPage
      endCursor
    }
    edges {
      cursor
      object {
        ... on WorkQueueDefinition {
          id
          logicalName
          name
          priority
          description
          simpleFilter
          advancedFilter
          hint
          primaryBusinessObjectTypes
          defaultFieldsForSelect
          defaultCursorParams
          additionalInfoSortField1 {
            fieldName
            fieldType
          }
          additionalInfoSortField2 {
            fieldName
            fieldType
          }
          additionalInfoSortField3 {
            fieldName
            fieldType
          }
        }
      }
    }
  }
}
```

- Query Params

```javascript
{
  "sortBy": "priority",
  "sortOrder": "DESC",
  "tenantId": "a5de4a1b-d963-4158-9776-2c56786a7e2a",
  "workQueueId": "437fdb02-be75-4f0f-aa1b-4f52555d2d12"
}
```
[query](https://data.infohub.shared-services-wdc.np.wce.ibm.com/?query=query%20WorkQueueDefinition(%0A%20%20%24tenantId%3A%20String%0A%20%20%24workQueueId%3A%20String%0A%20%20%24sortBy%3A%20String%20%3D%20%22priority%22%0A%20%20%24sortOrder%3A%20SortOrder%20%3D%20DESC%0A)%20%7B%0A%20%20workQueues%3A%20businessObjects(%0A%20%20%20%20simpleFilter%3A%20%7B%20type%3A%20WorkQueueDefinition%2C%20tenantId%3A%20%24tenantId%20%7D%0A%20%20%20%20advancedFilter%3A%20%7B%0A%20%20%20%20%20%20EQUALS%3A%20%5B%0A%20%20%20%20%20%20%20%20%7B%20SELECT%3A%20%22id%22%2C%20type%3A%20STRING%20%7D%0A%20%20%20%20%20%20%20%20%7B%20VALUE%3A%20%24workQueueId%2C%20type%3A%20STRING%20%7D%0A%20%20%20%20%20%20%5D%0A%20%20%20%20%7D%0A%20%20%20%20hint%3A%20%7B%20viewId%3A%20%22graph%22%20%7D%0A%20%20%20%20cursorParams%3A%20%7B%20first%3A%2050%2C%20sort%3A%20%7B%20fieldPath%3A%20%24sortBy%2C%20order%3A%20%24sortOrder%20%7D%20%7D%0A%20%20)%20%7B%0A%20%20%20%20totalCount%0A%20%20%20%20pageInfo%20%7B%0A%20%20%20%20%20%20hasNextPage%0A%20%20%20%20%20%20endCursor%0A%20%20%20%20%7D%0A%20%20%20%20edges%20%7B%0A%20%20%20%20%20%20cursor%0A%20%20%20%20%20%20object%20%7B%0A%20%20%20%20%20%20%20%20...%20on%20WorkQueueDefinition%20%7B%0A%20%20%20%20%20%20%20%20%20%20id%0A%20%20%20%20%20%20%20%20%20%20logicalName%0A%20%20%20%20%20%20%20%20%20%20name%0A%20%20%20%20%20%20%20%20%20%20priority%0A%20%20%20%20%20%20%20%20%20%20description%0A%20%20%20%20%20%20%20%20%20%20simpleFilter%0A%20%20%20%20%20%20%20%20%20%20advancedFilter%0A%20%20%20%20%20%20%20%20%20%20hint%0A%20%20%20%20%20%20%20%20%20%20primaryBusinessObjectTypes%0A%20%20%20%20%20%20%20%20%20%20defaultFieldsForSelect%0A%20%20%20%20%20%20%20%20%20%20defaultCursorParams%0A%20%20%20%20%20%20%20%20%20%20additionalInfoSortField1%20%7B%0A%20%20%20%20%20%20%20%20%20%20%20%20fieldName%0A%20%20%20%20%20%20%20%20%20%20%20%20fieldType%0A%20%20%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%20%20%20%20additionalInfoSortField2%20%7B%0A%20%20%20%20%20%20%20%20%20%20%20%20fieldName%0A%20%20%20%20%20%20%20%20%20%20%20%20fieldType%0A%20%20%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%20%20%20%20additionalInfoSortField3%20%7B%0A%20%20%20%20%20%20%20%20%20%20%20%20fieldName%0A%20%20%20%20%20%20%20%20%20%20%20%20fieldType%0A%20%20%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%7D%0A%20%20%20%20%7D%0A%20%20%7D%0A%7D&operationName=WorkQueueDefinition&variables=%7B%0A%20%20%22sortBy%22%3A%20%22priority%22%2C%0A%20%20%22sortOrder%22%3A%20%22DESC%22%2C%0A%20%20%22tenantId%22%3A%20%22a5de4a1b-d963-4158-9776-2c56786a7e2a%22%2C%0A%20%20%22workQueueId%22%3A%20%22437fdb02-be75-4f0f-aa1b-4f52555d2d12%22%0A%7D)

</details>

<details>
<summary> Work Item Statuses </summary>  

- GraphQL

```GraphQL
query WorkItemStatuses($tenantId: String, $workItemsIds: [String]) {
  workItemsStatuses: businessObjects(
    simpleFilter: { type: WorkItem, tenantId: $tenantId }
    advancedFilter: {
      EQUALS_ANY: [
        { SELECT: "id", type: STRING }
        { VALUES: $workItemsIds, type: STRING }
      ]
    }
    cursorParams: { first: 50 }
  ) {
    totalCount
    edges {
      object {
        ... on WorkItem {
          businessObject {
            id
          }
          id
          status
          userAssigned
        }
      }
    }
  }
}
```

- Query Params

```javascript
{
  "tenantId": "a5de4a1b-d963-4158-9776-2c56786a7e2a",
  "workItemsIds": [
    "0f392b03-63b8-4416-a727-b7ea1ef4c2d8",
    "038e30d4-745d-41df-89f4-8bc025b3ff06",
    "038e30d4-745d-41df-89f4-8bc025b3ff06",
    "169e9013-56c2-4575-a625-a699113babe6",
    "d02764cf-a8d8-4c2a-acd8-b02f06e9e40f",
    "0c0f29f8-2dd6-4376-9525-e39f2654238d"
  ]
}
```
[query](https://data.infohub.shared-services-wdc.np.wce.ibm.com/?query=query%20WorkItemStatuses(%24tenantId%3A%20String%2C%20%24workItemsIds%3A%20%5BString%5D)%20%7B%0A%20%20workItemsStatuses%3A%20businessObjects(%0A%20%20%20%20simpleFilter%3A%20%7B%20type%3A%20WorkItem%2C%20tenantId%3A%20%24tenantId%20%7D%0A%20%20%20%20advancedFilter%3A%20%7B%0A%20%20%20%20%20%20EQUALS_ANY%3A%20%5B%0A%20%20%20%20%20%20%20%20%7B%20SELECT%3A%20%22id%22%2C%20type%3A%20STRING%20%7D%0A%20%20%20%20%20%20%20%20%7B%20VALUES%3A%20%24workItemsIds%2C%20type%3A%20STRING%20%7D%0A%20%20%20%20%20%20%5D%0A%20%20%20%20%7D%0A%20%20%20%20cursorParams%3A%20%7B%20first%3A%2050%20%7D%0A%20%20)%20%7B%0A%20%20%20%20totalCount%0A%20%20%20%20edges%20%7B%0A%20%20%20%20%20%20object%20%7B%0A%20%20%20%20%20%20%20%20...%20on%20WorkItem%20%7B%0A%20%20%20%20%20%20%20%20%20%20businessObject%20%7B%0A%20%20%20%20%20%20%20%20%20%20%20%20id%0A%20%20%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%20%20%20%20id%0A%20%20%20%20%20%20%20%20%20%20status%0A%20%20%20%20%20%20%20%20%20%20userAssigned%0A%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%7D%0A%20%20%20%20%7D%0A%20%20%7D%0A%7D&operationName=WorkItemStatuses&variables=%7B%0A%20%20%22tenantId%22%3A%20%22a5de4a1b-d963-4158-9776-2c56786a7e2a%22%2C%0A%20%20%22workItemsIds%22%3A%20%5B%0A%20%20%20%20%220f392b03-63b8-4416-a727-b7ea1ef4c2d8%22%2C%0A%20%20%20%20%22038e30d4-745d-41df-89f4-8bc025b3ff06%22%2C%0A%20%20%20%20%22038e30d4-745d-41df-89f4-8bc025b3ff06%22%2C%0A%20%20%20%20%22169e9013-56c2-4575-a625-a699113babe6%22%2C%0A%20%20%20%20%22d02764cf-a8d8-4c2a-acd8-b02f06e9e40f%22%2C%0A%20%20%20%20%220c0f29f8-2dd6-4376-9525-e39f2654238d%22%0A%20%20%5D%0A%7D)

</details>

<details>
<summary> Default Work Items Open (Use in BTS) </summary>  

- GraphQL

```GraphQL
query WorkItemsOpen(
  $tenantId: String!
  $workQueueId: String!
  $hint: Hint
  $cursorId: String = ""
  $statusFilter: BooleanExp = { CONSTANT_VALUE: true }
  $pageLength: Int = 10
  $sortBy: String = "additionalInfo[name='Product'].value"
  $sortOrder: SortOrder = DESC
) {
  workItemsOpens: businessObjects(
    simpleFilter: { type: WorkItem, tenantId: $tenantId }
    hint: $hint
    cursorParams: {
      first: $pageLength
      after: $cursorId
      sort: { fieldPath: $sortBy, order: $sortOrder }
    }
    advancedFilter: {
      AND: [
        {
          EQUALS: [
            { SELECT: "sourceId", type: STRING }
            { VALUE: $workQueueId, type: STRING }
          ]
        }
        {
          OR: [
            {
              NOT: [
                {
                  EQUALS_ANY: [
                    { SELECT: "status", type: STRING }
                    { VALUES: ["closed"], type: STRING }
                  ]
                }
              ]
            }
            { NOT: { EXISTS: [{ SELECT: "status", type: STRING }] } }
          ]
        }
        $statusFilter
      ]
    }
  ) {
    totalCount
    pageInfo {
      hasNextPage
      endCursor
    }
    edges {
      object {
        ... on WorkItem {
          id
          sourceId
          sourceType
          status
          userAssigned
          additionalInfo {
            name
            value
          }
        }
      }
    }
  }
}
```
</details>

<details>  
<summary> In progress WQ items</summary>  

- GraphQL

```GraphQL

query inProgressWorkQueueItems($tenantId: String!, $workQueueID: String!) {
  inProgressWorkQueueItems: businessObjects(simpleFilter: {type: WorkItem, tenantId: $tenantId}, 
    advancedFilter: {AND: [
      {EQUALS: [{SELECT: "sourceType", type: STRING}, {VALUE: "WorkQueueDefinition", type: STRING}]}, 
      {EQUALS: [{SELECT: "sourceId", type: STRING}, {VALUE: $workQueueID, type: STRING}]}, 
      {EXISTS: [{SELECT: "userAssigned", type: STRING}]},
      {NOT: [{EQUALS_ANY: [{SELECT: "status", type: STRING}, {VALUES: ["resolutionPending", "closed"], type: STRING}]}]}
    ]
    }
  ) {
    totalCount
    pageInfo {
      hasNextPage
      endCursor
    }
    edges {
      object {
        ... on WorkItem {
          id
          businessObject {
            id
            type
          }
          sourceId
          sourceType
          status
          userAssigned
          endDate
        }
      }
    }
  }
}


```

- Query Params

```javascript
{
  "tenantId": "452a8f27-8a93-4bf5-bf25-543b69eb3188",
  "workQueueID": "25e1cf05-1c7e-4bbb-a747-73e2121ea5ef"
}
```
[query](https://data.infohub.shared-services-wdc.np.wce.ibm.com/?query=query%20inProgressWorkQueueItems(%24tenantId%3A%20String!%2C%20%24workQueueID%3A%20String!)%20%7B%0A%20%20inProgressWorkQueueItems%3A%20businessObjects(simpleFilter%3A%20%7Btype%3A%20WorkItem%2C%20tenantId%3A%20%24tenantId%7D%2C%20%0A%20%20%20%20advancedFilter%3A%20%7BAND%3A%20%5B%0A%20%20%20%20%20%20%7BEQUALS%3A%20%5B%7BSELECT%3A%20%22sourceType%22%2C%20type%3A%20STRING%7D%2C%20%7BVALUE%3A%20%22WorkQueueDefinition%22%2C%20type%3A%20STRING%7D%5D%7D%2C%20%0A%20%20%20%20%20%20%7BEQUALS%3A%20%5B%7BSELECT%3A%20%22sourceId%22%2C%20type%3A%20STRING%7D%2C%20%7BVALUE%3A%20%24workQueueID%2C%20type%3A%20STRING%7D%5D%7D%2C%20%0A%20%20%20%20%20%20%7BEXISTS%3A%20%5B%7BSELECT%3A%20%22userAssigned%22%2C%20type%3A%20STRING%7D%5D%7D%2C%0A%20%20%20%20%20%20%7BNOT%3A%20%5B%7BEQUALS_ANY%3A%20%5B%7BSELECT%3A%20%22status%22%2C%20type%3A%20STRING%7D%2C%20%7BVALUES%3A%20%5B%22resolutionPending%22%2C%20%22closed%22%5D%2C%20type%3A%20STRING%7D%5D%7D%5D%7D%0A%20%20%20%20%5D%0A%20%20%20%20%7D%0A%20%20)%20%7B%0A%20%20%20%20totalCount%0A%20%20%20%20pageInfo%20%7B%0A%20%20%20%20%20%20hasNextPage%0A%20%20%20%20%20%20endCursor%0A%20%20%20%20%7D%0A%20%20%20%20edges%20%7B%0A%20%20%20%20%20%20object%20%7B%0A%20%20%20%20%20%20%20%20...%20on%20WorkItem%20%7B%0A%20%20%20%20%20%20%20%20%20%20id%0A%20%20%20%20%20%20%20%20%20%20businessObject%20%7B%0A%20%20%20%20%20%20%20%20%20%20%20%20id%0A%20%20%20%20%20%20%20%20%20%20%20%20type%0A%20%20%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%20%20%20%20sourceId%0A%20%20%20%20%20%20%20%20%20%20sourceType%0A%20%20%20%20%20%20%20%20%20%20status%0A%20%20%20%20%20%20%20%20%20%20userAssigned%0A%20%20%20%20%20%20%20%20%20%20endDate%0A%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%7D%0A%20%20%20%20%7D%0A%20%20%7D%0A%7D%0A&variables=%7B%0A%20%20%22tenantId%22%3A%20%22452a8f27-8a93-4bf5-bf25-543b69eb3188%22%2C%0A%20%20%22workQueueID%22%3A%20%2225e1cf05-1c7e-4bbb-a747-73e2121ea5ef%22%0A%7D&operationName=inProgressWorkQueueItems)

</details>

<details>  
  
<summary> Pending WQ items</summary>  

- GraphQL

```GraphQL

query pendingWorkQueueItems($tenantId: String!, $workQueueID: String!) {
  pendingWorkQueueItems: businessObjects(simpleFilter: {type: WorkItem, tenantId: $tenantId}, advancedFilter: {AND: [{EQUALS: [{SELECT: "sourceType", type: STRING}, {VALUE: "WorkQueueDefinition", type: STRING}]}, {EQUALS: [{SELECT: "sourceId", type: STRING}, {VALUE: $workQueueID, type: STRING}]}, {EXISTS: [{SELECT: "userAssigned", type: STRING}]}, {EQUALS_ANY: [{SELECT: "status", type: STRING}, {VALUES: ["resolutionPending"], type: STRING}]}]}) {
    totalCount
    pageInfo {
      hasNextPage
      endCursor
    }
    edges {
      object {
        ... on WorkItem {
          id
          businessObject {
            id
            type
          }
          sourceId
          sourceType
          status
          userAssigned
          endDate
        }
      }
    }
  }
}


```

- Query Params

```javascript
{
  "tenantId": "452a8f27-8a93-4bf5-bf25-543b69eb3188",
  "workQueueID": "25e1cf05-1c7e-4bbb-a747-73e2121ea5ef"
}
```
[query](https://data.infohub.shared-services-wdc.np.wce.ibm.com/?query=query%20pendingWorkQueueItems(%24tenantId%3A%20String!%2C%20%24workQueueID%3A%20String!)%20%7B%0A%20%20pendingWorkQueueItems%3A%20businessObjects(simpleFilter%3A%20%7Btype%3A%20WorkItem%2C%20tenantId%3A%20%24tenantId%7D%2C%20advancedFilter%3A%20%7BAND%3A%20%5B%7BEQUALS%3A%20%5B%7BSELECT%3A%20%22sourceType%22%2C%20type%3A%20STRING%7D%2C%20%7BVALUE%3A%20%22WorkQueueDefinition%22%2C%20type%3A%20STRING%7D%5D%7D%2C%20%7BEQUALS%3A%20%5B%7BSELECT%3A%20%22sourceId%22%2C%20type%3A%20STRING%7D%2C%20%7BVALUE%3A%20%24workQueueID%2C%20type%3A%20STRING%7D%5D%7D%2C%20%7BEXISTS%3A%20%5B%7BSELECT%3A%20%22userAssigned%22%2C%20type%3A%20STRING%7D%5D%7D%2C%20%7BEQUALS_ANY%3A%20%5B%7BSELECT%3A%20%22status%22%2C%20type%3A%20STRING%7D%2C%20%7BVALUES%3A%20%5B%22resolutionPending%22%5D%2C%20type%3A%20STRING%7D%5D%7D%5D%7D)%20%7B%0A%20%20%20%20totalCount%0A%20%20%20%20pageInfo%20%7B%0A%20%20%20%20%20%20hasNextPage%0A%20%20%20%20%20%20endCursor%0A%20%20%20%20%7D%0A%20%20%20%20edges%20%7B%0A%20%20%20%20%20%20object%20%7B%0A%20%20%20%20%20%20%20%20...%20on%20WorkItem%20%7B%0A%20%20%20%20%20%20%20%20%20%20id%0A%20%20%20%20%20%20%20%20%20%20businessObject%20%7B%0A%20%20%20%20%20%20%20%20%20%20%20%20id%0A%20%20%20%20%20%20%20%20%20%20%20%20type%0A%20%20%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%20%20%20%20sourceId%0A%20%20%20%20%20%20%20%20%20%20sourceType%0A%20%20%20%20%20%20%20%20%20%20status%0A%20%20%20%20%20%20%20%20%20%20userAssigned%0A%20%20%20%20%20%20%20%20%20%20endDate%0A%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%7D%0A%20%20%20%20%7D%0A%20%20%7D%0A%7D%0A&variables=%7B%0A%20%20%22tenantId%22%3A%20%22452a8f27-8a93-4bf5-bf25-543b69eb3188%22%2C%0A%20%20%22workQueueID%22%3A%20%2225e1cf05-1c7e-4bbb-a747-73e2121ea5ef%22%0A%7D&operationName=pendingWorkQueueItems)

</details>

<details>  
  
<summary> Closed WQ items</summary>  

- GraphQL

```GraphQL

query closedWorkQueueItems($tenantId: String!, $workQueueID: String!) {
  closedWorkQueueItems: businessObjects(simpleFilter: {type: WorkItem, tenantId: $tenantId}, advancedFilter: {AND: [{EQUALS: [{SELECT: "sourceType", type: STRING}, {VALUE: "WorkQueueDefinition", type: STRING}]}, {EQUALS: [{SELECT: "sourceId", type: STRING}, {VALUE: $workQueueID, type: STRING}]}, {EQUALS_ANY: [{SELECT: "status", type: STRING}, {VALUES: ["closed"], type: STRING}]}]}) {
    totalCount
    pageInfo {
      hasNextPage
      endCursor
    }
    edges {
      object {
        ... on WorkItem {
          id
          businessObject {
            id
            type
          }
          sourceId
          sourceType
          status
          userAssigned
          endDate
        }
      }
    }
  }
}

```

- Query Params

```javascript
{
  "workQueueID": "25e1cf05-1c7e-4bbb-a747-73e2121ea5ef",
  "tenantId": "452a8f27-8a93-4bf5-bf25-543b69eb3188"
}
```
[query](https://data.infohub.shared-services-wdc.np.wce.ibm.com/?query=query%20closedWorkQueueItems(%24tenantId%3A%20String!%2C%20%24workQueueID%3A%20String!)%20%7B%0A%20%20closedWorkQueueItems%3A%20businessObjects(simpleFilter%3A%20%7Btype%3A%20WorkItem%2C%20tenantId%3A%20%24tenantId%7D%2C%20advancedFilter%3A%20%7BAND%3A%20%5B%7BEQUALS%3A%20%5B%7BSELECT%3A%20%22sourceType%22%2C%20type%3A%20STRING%7D%2C%20%7BVALUE%3A%20%22WorkQueueDefinition%22%2C%20type%3A%20STRING%7D%5D%7D%2C%20%7BEQUALS%3A%20%5B%7BSELECT%3A%20%22sourceId%22%2C%20type%3A%20STRING%7D%2C%20%7BVALUE%3A%20%24workQueueID%2C%20type%3A%20STRING%7D%5D%7D%2C%20%7BEQUALS_ANY%3A%20%5B%7BSELECT%3A%20%22status%22%2C%20type%3A%20STRING%7D%2C%20%7BVALUES%3A%20%5B%22closed%22%5D%2C%20type%3A%20STRING%7D%5D%7D%5D%7D)%20%7B%0A%20%20%20%20totalCount%0A%20%20%20%20pageInfo%20%7B%0A%20%20%20%20%20%20hasNextPage%0A%20%20%20%20%20%20endCursor%0A%20%20%20%20%7D%0A%20%20%20%20edges%20%7B%0A%20%20%20%20%20%20object%20%7B%0A%20%20%20%20%20%20%20%20...%20on%20WorkItem%20%7B%0A%20%20%20%20%20%20%20%20%20%20id%0A%20%20%20%20%20%20%20%20%20%20businessObject%20%7B%0A%20%20%20%20%20%20%20%20%20%20%20%20id%0A%20%20%20%20%20%20%20%20%20%20%20%20type%0A%20%20%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%20%20%20%20sourceId%0A%20%20%20%20%20%20%20%20%20%20sourceType%0A%20%20%20%20%20%20%20%20%20%20status%0A%20%20%20%20%20%20%20%20%20%20userAssigned%0A%20%20%20%20%20%20%20%20%20%20endDate%0A%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%7D%0A%20%20%20%20%7D%0A%20%20%7D%0A%7D%0A&variables=%7B%0A%20%20%22workQueueID%22%3A%20%2225e1cf05-1c7e-4bbb-a747-73e2121ea5ef%22%2C%0A%20%20%22tenantId%22%3A%20%22452a8f27-8a93-4bf5-bf25-543b69eb3188%22%0A%7D&operationName=closedWorkQueueItems)

</details>

## Additional queries

<details>  
  
<summary>Create work item without user assignment </summary>  
This will help devs to create work items without assigning to the user - to test UI functionality for work item assignment from open tab.
Once you create work item using this query it will show up in the Open tab with no assignment
- GraphQL

```GraphQL
# Work Item does not exist - so mutation will create work item and no user assignment - null
mutation($tenantId: String!, $workQueueID: String,
  $boType: BusinessObjectType!, $boID: ID, 
  $globalId: String!, 
  # $userAssigned:ID
) {
  upsertWorkItem( 
    workItemEvent: {
      tenantId: $tenantId
      timestampEventOccurred : "2021-04-30T19:22:54.723Z"
      eventDetails:{
        businessObject:{
          globalIdentifiers: {
            name: "WorkItemId"
            value: $globalId
          }
          businessObject: {
            id: $boID
            type: $boType
          }
          sourceId: $workQueueID
          sourceType: "WorkQueue"
          # userAssigned: $userAssigned
        }
      }
    }
  )
}


```

- Query Params

```javascript
{
  "tenantId": "61fd309f-1270-4053-9594-49ff945c5bda",
  "workQueueID": "25e1cf05-1c7e-4bbb-a747-73e2121ea5ef",
  "globalId": "25e1cf05-1c7e-4bbb-a747-73e2121ea5ef_9084ad6f-3ce6-419a-8830-c7570042d234_Sheng1_2021-04-30T19:22:54.723Z",
  "boType": "Inventory",
  "boID": "9084ad6f-3ce6-419a-8830-c7570042d234"
} 
```
[query](https://data.infohub.shared-services-wdc.np.wce.ibm.com/?query=%23%20Work%20Item%20does%20not%20exist%20-%20so%20mutation%20will%20create%20work%20item%20and%20no%20user%20assignment%20-%20null%0Amutation(%24tenantId%3A%20String!%2C%20%24workQueueID%3A%20String%2C%0A%20%20%24boType%3A%20BusinessObjectType!%2C%20%24boID%3A%20ID%2C%20%0A%20%20%24globalId%3A%20String!%2C%20%0A%20%20%23%20%24userAssigned%3AID%0A)%20%7B%0A%20%20upsertWorkItem(%20%0A%20%20%20%20workItemEvent%3A%20%7B%0A%20%20%20%20%20%20tenantId%3A%20%24tenantId%0A%20%20%20%20%20%20timestampEventOccurred%20%3A%20%222021-04-30T19%3A22%3A54.723Z%22%0A%20%20%20%20%20%20eventDetails%3A%7B%0A%20%20%20%20%20%20%20%20businessObject%3A%7B%0A%20%20%20%20%20%20%20%20%20%20globalIdentifiers%3A%20%7B%0A%20%20%20%20%20%20%20%20%20%20%20%20name%3A%20%22WorkItemId%22%0A%20%20%20%20%20%20%20%20%20%20%20%20value%3A%20%24globalId%0A%20%20%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%20%20%20%20businessObject%3A%20%7B%0A%20%20%20%20%20%20%20%20%20%20%20%20id%3A%20%24boID%0A%20%20%20%20%20%20%20%20%20%20%20%20type%3A%20%24boType%0A%20%20%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%20%20%20%20sourceId%3A%20%24workQueueID%0A%20%20%20%20%20%20%20%20%20%20sourceType%3A%20%22WorkQueue%22%0A%20%20%20%20%20%20%20%20%20%20%23%20userAssigned%3A%20%24userAssigned%0A%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%7D%0A%20%20%20%20%7D%0A%20%20)%0A%7D&variables=%0A%7B%0A%20%20%22tenantId%22%3A%20%2261fd309f-1270-4053-9594-49ff945c5bda%22%2C%0A%20%20%22workQueueID%22%3A%20%2225e1cf05-1c7e-4bbb-a747-73e2121ea5ef%22%2C%0A%20%20%22globalId%22%3A%20%2225e1cf05-1c7e-4bbb-a747-73e2121ea5ef_9084ad6f-3ce6-419a-8830-c7570042d234_Sheng1_2021-04-30T19%3A22%3A54.723Z%22%2C%0A%20%20%22boType%22%3A%20%22Inventory%22%2C%0A%20%20%22boID%22%3A%20%229084ad6f-3ce6-419a-8830-c7570042d234%22%0A%7D)

</details>

<details>  
  
<summary> Get all BOs appraching OOS & corresponding work items created with these BOs for approaching OOS WQ</summary>  

Note, for this use case to work, you will have to create WQ items associated with :
- BOs for your tenant which are approaching OOS
- WQs which your tenant is subscribed to

- GraphQL

```GraphQL
query InventoryAppraochingOOS($tenantId: String) {
  businessObjects(simpleFilter: {tenantId: $tenantId, type: Inventory},
    cursorParams:{first: 50},
    hint: {viewId: "graph"}, 
    advancedFilter: {AND: [
      {GREATER_THAN: [{SELECT: "quantity", type: FLOAT}, {VALUE: "0", type: FLOAT}]}, 
      {EQUALS: [{SELECT: "inventoryType", type: STRING}, {VALUE: "PRODUCT", type: STRING}]}, 
      {GREATER_THAN: [{SELECT: "quantityBelowLowerThreshold", type: FLOAT}, {VALUE: "0", type: FLOAT}]}]
    }
  ) {
    totalCount
    edges {
      object {
        ... on Inventory {
          id
          quantity
          quantityBelowLowerThreshold
          product {
            name
          }
          location {
            locationName
          }
          workItems {
            totalCount
            edges {
              object {
                ... on WorkItem {
                  id
                  globalIdentifiers {
                    name
                    value
                  }
                  actionDefinition {
                    id
                  }
                  additionalInfo {
                    name
                    value
                  }
                  sourceId
                  status
                  userAssigned
                }
              }
            }
          }
        }
      }
    }
  }
}

```

- Query Params

```javascript
{
  "tenantId": "61fd309f-1270-4053-9594-49ff945c5bda"
}
```
[query](https://data.infohub.shared-services-wdc.np.wce.ibm.com/?query=query%20InventoryAppraochingOOS(%24tenantId%3A%20String)%20%7B%0A%20%20businessObjects(simpleFilter%3A%20%7BtenantId%3A%20%24tenantId%2C%20type%3A%20Inventory%7D%2C%0A%20%20%20%20cursorParams%3A%7Bfirst%3A%2050%7D%2C%0A%20%20%20%20hint%3A%20%7BviewId%3A%20%22graph%22%7D%2C%20%0A%20%20%20%20advancedFilter%3A%20%7BAND%3A%20%5B%0A%20%20%20%20%20%20%7BGREATER_THAN%3A%20%5B%7BSELECT%3A%20%22quantity%22%2C%20type%3A%20FLOAT%7D%2C%20%7BVALUE%3A%20%220%22%2C%20type%3A%20FLOAT%7D%5D%7D%2C%20%0A%20%20%20%20%20%20%7BEQUALS%3A%20%5B%7BSELECT%3A%20%22inventoryType%22%2C%20type%3A%20STRING%7D%2C%20%7BVALUE%3A%20%22PRODUCT%22%2C%20type%3A%20STRING%7D%5D%7D%2C%20%0A%20%20%20%20%20%20%7BGREATER_THAN%3A%20%5B%7BSELECT%3A%20%22quantityBelowLowerThreshold%22%2C%20type%3A%20FLOAT%7D%2C%20%7BVALUE%3A%20%220%22%2C%20type%3A%20FLOAT%7D%5D%7D%5D%0A%20%20%20%20%7D%0A%20%20)%20%7B%0A%20%20%20%20totalCount%0A%20%20%20%20edges%20%7B%0A%20%20%20%20%20%20object%20%7B%0A%20%20%20%20%20%20%20%20...%20on%20Inventory%20%7B%0A%20%20%20%20%20%20%20%20%20%20id%0A%20%20%20%20%20%20%20%20%20%20quantity%0A%20%20%20%20%20%20%20%20%20%20quantityBelowLowerThreshold%0A%20%20%20%20%20%20%20%20%20%20product%20%7B%0A%20%20%20%20%20%20%20%20%20%20%20%20name%0A%20%20%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%20%20%20%20location%20%7B%0A%20%20%20%20%20%20%20%20%20%20%20%20locationName%0A%20%20%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%20%20%20%20workItems%20%7B%0A%20%20%20%20%20%20%20%20%20%20%20%20totalCount%0A%20%20%20%20%20%20%20%20%20%20%20%20edges%20%7B%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20object%20%7B%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20...%20on%20WorkItem%20%7B%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20id%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20globalIdentifiers%20%7B%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20name%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20value%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20actionDefinition%20%7B%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20id%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20additionalInfo%20%7B%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20name%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20value%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20sourceId%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20status%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20userAssigned%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%7D%0A%20%20%20%20%7D%0A%20%20%7D%0A%7D%0A&operationName=InventoryAppraochingOOS&variables=%7B%0A%20%20%22tenantId%22%3A%20%2261fd309f-1270-4053-9594-49ff945c5bda%22%0A%7D)

</details>

<details>  
  
<summary> Get all work items created for a tenant + WQ combination</summary>  

- GraphQL

```GraphQL
query workItemsForWorkQueue($tenantId: String, 
   $workQueueID: String
) {
  businessObjects(simpleFilter: {tenantId: $tenantId, type: WorkItem},
    hint: {viewId: "graph"}, 
    cursorParams:{first: 50},
    advancedFilter: {AND: [
      {EQUALS: [{SELECT: "sourceId", type: STRING}, {VALUE: $workQueueID, type: STRING}]}
    ]
    }
  ) {
    totalCount
    edges {
      object {
        ... on WorkItem {
          id
          tenantId
          type
          businessObject {
            id
          }
          globalIdentifiers {
            name
            value
          }
          actionDefinition {
            id
          }
          additionalInfo {
            name
            value
          }
          sourceId
          sourceType
          status
          userAssigned
          priority
        }
      }
    }
  }
}

```

- Query Params

```javascript
{
  "tenantId": "61fd309f-1270-4053-9594-49ff945c5bda",
  "workQueueID": "25e1cf05-1c7e-4bbb-a747-73e2121ea5ef"
}
```
[query](https://data.infohub.shared-services-wdc.np.wce.ibm.com/?query=query%20workItemsForWorkQueue(%24tenantId%3A%20String%2C%20%0A%20%20%20%24workQueueID%3A%20String%0A)%20%7B%0A%20%20businessObjects(simpleFilter%3A%20%7BtenantId%3A%20%24tenantId%2C%20type%3A%20WorkItem%7D%2C%0A%20%20%20%20hint%3A%20%7BviewId%3A%20%22graph%22%7D%2C%20%0A%20%20%20%20cursorParams%3A%7Bfirst%3A%2050%7D%2C%0A%20%20%20%20advancedFilter%3A%20%7BAND%3A%20%5B%0A%20%20%20%20%20%20%7BEQUALS%3A%20%5B%7BSELECT%3A%20%22sourceId%22%2C%20type%3A%20STRING%7D%2C%20%7BVALUE%3A%20%24workQueueID%2C%20type%3A%20STRING%7D%5D%7D%0A%20%20%20%20%5D%0A%20%20%20%20%7D%0A%20%20)%20%7B%0A%20%20%20%20totalCount%0A%20%20%20%20edges%20%7B%0A%20%20%20%20%20%20object%20%7B%0A%20%20%20%20%20%20%20%20...%20on%20WorkItem%20%7B%0A%20%20%20%20%20%20%20%20%20%20id%0A%20%20%20%20%20%20%20%20%20%20tenantId%0A%20%20%20%20%20%20%20%20%20%20type%0A%20%20%20%20%20%20%20%20%20%20businessObject%20%7B%0A%20%20%20%20%20%20%20%20%20%20%20%20id%0A%20%20%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%20%20%20%20globalIdentifiers%20%7B%0A%20%20%20%20%20%20%20%20%20%20%20%20name%0A%20%20%20%20%20%20%20%20%20%20%20%20value%0A%20%20%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%20%20%20%20actionDefinition%20%7B%0A%20%20%20%20%20%20%20%20%20%20%20%20id%0A%20%20%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%20%20%20%20additionalInfo%20%7B%0A%20%20%20%20%20%20%20%20%20%20%20%20name%0A%20%20%20%20%20%20%20%20%20%20%20%20value%0A%20%20%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%20%20%20%20sourceId%0A%20%20%20%20%20%20%20%20%20%20sourceType%0A%20%20%20%20%20%20%20%20%20%20status%0A%20%20%20%20%20%20%20%20%20%20userAssigned%0A%20%20%20%20%20%20%20%20%20%20priority%0A%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%7D%0A%20%20%20%20%7D%0A%20%20%7D%0A%7D%0A&operationName=workItemsForWorkQueue&variables=%7B%0A%20%20%22tenantId%22%3A%20%2261fd309f-1270-4053-9594-49ff945c5bda%22%2C%0A%20%20%22workQueueID%22%3A%20%2225e1cf05-1c7e-4bbb-a747-73e2121ea5ef%22%0A%7D)

</details>


<details>  
  
<summary> Get all work items event store for a tenant</summary>  

- GraphQL

```GraphQL
#  Event store query to track creation of Work item
query ($tenantID: String!) {
    businessObjectEvents(
        simpleFilter: { 
            businessObject:{
            tenantId: $tenantID
            type: WorkItem
            },
            tenantId: $tenantID
        },
        cursorParams: { 
            sort:{order: DESC, fieldPath:"timestampEventReceived"}
        first: 50# Maximum number of items to return
        }
    ) {
        totalCount
        pageInfo {
        endCursor
        hasNextPage
        }
        edges {
        object {
            eventCode
            infoHubObjectId
            timestampEventReceived
            objectType
            tenantId
            eventDetails {
                rule {
                id
                name
            }
          eventSource {
            type
          }
            ... on BusinessObjectEventDetails {
                businessObject {
                id
                type
                ... on WorkItemEvent {
                    createReceived
                  	id
                  	userAssigned
                    globalIdentifiers {
                        name
                        value
                    }
                    } 
                    }
                } 
            }
            }
        }
        }
    }


```

- Query Params

```javascript
{
  "tenantID": "61fd309f-1270-4053-9594-49ff945c5bda"
}
```
[query](https://data.infohub.shared-services-wdc.np.wce.ibm.com/?query=%23%20%20Event%20store%20query%20to%20track%20creation%20of%20Work%20item%0Aquery%20(%24tenantID%3A%20String!)%20%7B%0A%20%20%20%20businessObjectEvents(%0A%20%20%20%20%20%20%20%20simpleFilter%3A%20%7B%20%0A%20%20%20%20%20%20%20%20%20%20%20%20businessObject%3A%7B%0A%20%20%20%20%20%20%20%20%20%20%20%20tenantId%3A%20%24tenantID%0A%20%20%20%20%20%20%20%20%20%20%20%20type%3A%20WorkItem%0A%20%20%20%20%20%20%20%20%20%20%20%20%7D%2C%0A%20%20%20%20%20%20%20%20%20%20%20%20tenantId%3A%20%24tenantID%0A%20%20%20%20%20%20%20%20%7D%2C%0A%20%20%20%20%20%20%20%20cursorParams%3A%20%7B%20%0A%20%20%20%20%20%20%20%20%20%20%20%20sort%3A%7Border%3A%20DESC%2C%20fieldPath%3A%22timestampEventReceived%22%7D%0A%20%20%20%20%20%20%20%20first%3A%2050%23%20Maximum%20number%20of%20items%20to%20return%0A%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20)%20%7B%0A%20%20%20%20%20%20%20%20totalCount%0A%20%20%20%20%20%20%20%20pageInfo%20%7B%0A%20%20%20%20%20%20%20%20endCursor%0A%20%20%20%20%20%20%20%20hasNextPage%0A%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%20%20edges%20%7B%0A%20%20%20%20%20%20%20%20object%20%7B%0A%20%20%20%20%20%20%20%20%20%20%20%20eventCode%0A%20%20%20%20%20%20%20%20%20%20%20%20infoHubObjectId%0A%20%20%20%20%20%20%20%20%20%20%20%20timestampEventReceived%0A%20%20%20%20%20%20%20%20%20%20%20%20objectType%0A%20%20%20%20%20%20%20%20%20%20%20%20tenantId%0A%20%20%20%20%20%20%20%20%20%20%20%20eventDetails%20%7B%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20rule%20%7B%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20id%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20name%0A%20%20%20%20%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%20%20%20%20eventSource%20%7B%0A%20%20%20%20%20%20%20%20%20%20%20%20type%0A%20%20%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%20%20%20%20%20%20...%20on%20BusinessObjectEventDetails%20%7B%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20businessObject%20%7B%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20id%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20type%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20...%20on%20WorkItemEvent%20%7B%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20createReceived%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%09id%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%09userAssigned%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20globalIdentifiers%20%7B%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20name%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20value%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%7D%20%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%7D%20%0A%20%20%20%20%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%7D%0A&variables=%7B%0A%20%20%22tenantID%22%3A%20%2261fd309f-1270-4053-9594-49ff945c5bda%22%0A%7D)

</details>

Work item resolution page queries

This wiki will keep a track of all queries for WQ resolution detail page. This includes all the widgets and corresponding information - Filters, Queries, and widget screenshots.  

Our current widgets pages :

1. [Work Item Resolution](#work-item-resolution)
2. [Business Object by ID](#business-object-by-id-business-object-processor)
3. [Notes Widget](#notes-widget)
4. [Activity Log Widget](#activity-log-widget)
5. [Work Queue / Item by ID](#work-item-by-id)

## Work Item Resolution

<details>  
  
<summary> Work Item Details Processor</summary>

- GraphQL

```GraphQL

query WorkQueue($tenantId: String, $workQueueId: String) {
  workqueueDefinition: businessObjects(hint: {viewId: "graph"}, simpleFilter: {tenantId: $tenantId, type: WorkQueueDefinition}, advancedFilter: {AND: [{EQUALS: [{SELECT: "id", type: STRING}, {VALUE: $workQueueId, type: STRING}]}]}) {
    totalCount
    edges {
      object {
        ... on WorkQueueDefinition {
          id
          logicalName
          name
          applicableActionDefinitions {
            edges {
              object {
                name
                id
                shortDescription
                shortDescriptionInfo
              }
            }
          }
          columnsForWorkItemTitle
          defaultFieldsForSelect
          primaryBusinessObjectTypes
          advancedFilter
          simpleFilter
        }
      }
    }
  }
}

```

- Query Params

```javascript

{
  "tenantId": "a5de4a1b-d963-4158-9776-2c56786a7e2a",
  "workQueueId": "437fdb02-be75-4f0f-aa1b-4f52555d2d12"
}

```
[query](https://data.infohub.shared-services-wdc.np.wce.ibm.com/?query=query%20WorkQueue(%24tenantId%3A%20String%2C%20%24workQueueId%3A%20String)%20%7B%0A%20%20workqueueDefinition%3A%20businessObjects(hint%3A%20%7BviewId%3A%20%22graph%22%7D%2C%20simpleFilter%3A%20%7BtenantId%3A%20%24tenantId%2C%20type%3A%20WorkQueueDefinition%7D%2C%20advancedFilter%3A%20%7BAND%3A%20%5B%7BEQUALS%3A%20%5B%7BSELECT%3A%20%22id%22%2C%20type%3A%20STRING%7D%2C%20%7BVALUE%3A%20%24workQueueId%2C%20type%3A%20STRING%7D%5D%7D%5D%7D)%20%7B%0A%20%20%20%20totalCount%0A%20%20%20%20edges%20%7B%0A%20%20%20%20%20%20object%20%7B%0A%20%20%20%20%20%20%20%20...%20on%20WorkQueueDefinition%20%7B%0A%20%20%20%20%20%20%20%20%20%20id%0A%20%20%20%20%20%20%20%20%20%20logicalName%0A%20%20%20%20%20%20%20%20%20%20name%0A%20%20%20%20%20%20%20%20%20%20applicableActionDefinitions%20%7B%0A%20%20%20%20%20%20%20%20%20%20%20%20edges%20%7B%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20object%20%7B%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20name%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20id%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20shortDescription%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20shortDescriptionInfo%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%20%20%20%20columnsForWorkItemTitle%0A%20%20%20%20%20%20%20%20%20%20defaultFieldsForSelect%0A%20%20%20%20%20%20%20%20%20%20primaryBusinessObjectTypes%0A%20%20%20%20%20%20%20%20%20%20advancedFilter%0A%20%20%20%20%20%20%20%20%20%20simpleFilter%0A%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%7D%0A%20%20%20%20%7D%0A%20%20%7D%0A%7D%0A&variables=%7B%0A%09%09%22tenantId%22%3A%20%22a5de4a1b-d963-4158-9776-2c56786a7e2a%22%2C%0A%09%09%22workQueueId%22%3A%20%22437fdb02-be75-4f0f-aa1b-4f52555d2d12%22%0A%7D&operationName=WorkQueue)

</details>

<details>
<summary>Work Item by Id</summary>

- Query (Sample for Inventory based Work Item)

```graphQL

query WorkItem($tenantId: String, $workItemId: String) {
  workItem: businessObjects(
    simpleFilter: {type: WorkItem, tenantId: $tenantId}
    advancedFilter: {EQUALS: [{SELECT: "id", type: STRING}, {VALUE: $workItemId, type: STRING}]}
    hint: {viewId: "graph"}
    cursorParams: {first: 1}
  ) {
    totalCount
    pageInfo {
      hasNextPage
      endCursor
      __typename
    }
    edges {
      object {
        ... on WorkItem {
          userAssigned
          status
          additionalInfo {
            name
            value
            __typename
          }
          __typename
        }
        ... on WorkItem {
          id
          Inventory: businessObject {
            id
            ... on Inventory {
              product {
                name
                partNumber
                plannerCode
                category {
                  name
                  __typename
                }
                __typename
              }
              location {
                locationName
                locationIdentifier
                __typename
              }
              quantity
              quantityUnits
              quantityLowerThreshold
              plannerCode
              quantityBelowLowerThreshold
              __typename
            }
            __typename
          }
          __typename
        }
        __typename
      }
      __typename
    }
    __typename
  }
}

```

- Query Params

```javascript

{
  "tenantId": "a5de4a1b-d963-4158-9776-2c56786a7e2a",
  "workItemId": "4b917875-7cfa-446e-b2b1-a05b14b9f6fa"
}
```

[Query](https://data.infohub.shared-services-wdc.np.wce.ibm.com/?query=query%20WorkItem(%24tenantId%3A%20String%2C%20%24workItemId%3A%20String)%20%7B%0A%20%20workItem%3A%20businessObjects(%0A%20%20%20%20simpleFilter%3A%20%7Btype%3A%20WorkItem%2C%20tenantId%3A%20%24tenantId%7D%0A%20%20%20%20advancedFilter%3A%20%7BEQUALS%3A%20%5B%7BSELECT%3A%20%22id%22%2C%20type%3A%20STRING%7D%2C%20%7BVALUE%3A%20%24workItemId%2C%20type%3A%20STRING%7D%5D%7D%0A%20%20%20%20hint%3A%20%7BviewId%3A%20%22graph%22%7D%0A%20%20%20%20cursorParams%3A%20%7Bfirst%3A%201%7D%0A%20%20)%20%7B%0A%20%20%20%20totalCount%0A%20%20%20%20pageInfo%20%7B%0A%20%20%20%20%20%20hasNextPage%0A%20%20%20%20%20%20endCursor%0A%20%20%20%20%20%20__typename%0A%20%20%20%20%7D%0A%20%20%20%20edges%20%7B%0A%20%20%20%20%20%20object%20%7B%0A%20%20%20%20%20%20%20%20...%20on%20WorkItem%20%7B%0A%20%20%20%20%20%20%20%20%20%20userAssigned%0A%20%20%20%20%20%20%20%20%20%20status%0A%20%20%20%20%20%20%20%20%20%20additionalInfo%20%7B%0A%20%20%20%20%20%20%20%20%20%20%20%20name%0A%20%20%20%20%20%20%20%20%20%20%20%20value%0A%20%20%20%20%20%20%20%20%20%20%20%20__typename%0A%20%20%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%20%20%20%20__typename%0A%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%20%20...%20on%20WorkItem%20%7B%0A%20%20%20%20%20%20%20%20%20%20id%0A%20%20%20%20%20%20%20%20%20%20Inventory%3A%20businessObject%20%7B%0A%20%20%20%20%20%20%20%20%20%20%20%20id%0A%20%20%20%20%20%20%20%20%20%20%20%20...%20on%20Inventory%20%7B%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20product%20%7B%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20name%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20partNumber%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20plannerCode%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20category%20%7B%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20name%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20__typename%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20__typename%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20location%20%7B%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20locationName%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20locationIdentifier%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20__typename%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20quantity%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20quantityUnits%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20quantityLowerThreshold%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20plannerCode%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20quantityBelowLowerThreshold%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20__typename%0A%20%20%20%20%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%20%20%20%20%20%20__typename%0A%20%20%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%20%20%20%20__typename%0A%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%20%20__typename%0A%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20__typename%0A%20%20%20%20%7D%0A%20%20%20%20__typename%0A%20%20%7D%0A%7D%0A&variables=%7B%0A%20%20%22tenantId%22%3A%20%22a5de4a1b-d963-4158-9776-2c56786a7e2a%22%2C%0A%20%20%22workItemId%22%3A%20%224b917875-7cfa-446e-b2b1-a05b14b9f6fa%22%0A%7D&operationName=WorkItem)


</details>

<details>
<summary>Work Item Status</summary>

- Query

```graphQL

query WorkItemStatus($tenantId: String, $workItemId: String = "") {
  workItem: businessObjects(simpleFilter: {type: WorkItem, tenantId: $tenantId}, advancedFilter: {EQUALS: [{SELECT: "id", type: STRING}, {VALUE: $workItemId, type: STRING}]}, hint: {viewId: "graph"}, cursorParams: {first: 1}) {
    edges {
      object {
        ... on WorkItem {
          status
          userAssigned
        }
      }
    }
  }
}
```

- Query Params

```javascript

{
  "tenantId": "a5de4a1b-d963-4158-9776-2c56786a7e2a",
  "workItemId": "4b917875-7cfa-446e-b2b1-a05b14b9f6fa"
}
```

[Query](https://data.infohub.shared-services-wdc.np.wce.ibm.com/?query=query%20WorkItemStatus(%24tenantId%3A%20String%2C%20%24workItemId%3A%20String%20%3D%20%22%22)%20%7B%0A%20%20workItem%3A%20businessObjects(simpleFilter%3A%20%7Btype%3A%20WorkItem%2C%20tenantId%3A%20%24tenantId%7D%2C%20advancedFilter%3A%20%7BEQUALS%3A%20%5B%7BSELECT%3A%20%22id%22%2C%20type%3A%20STRING%7D%2C%20%7BVALUE%3A%20%24workItemId%2C%20type%3A%20STRING%7D%5D%7D%2C%20hint%3A%20%7BviewId%3A%20%22graph%22%7D%2C%20cursorParams%3A%20%7Bfirst%3A%201%7D)%20%7B%0A%20%20%20%20edges%20%7B%0A%20%20%20%20%20%20object%20%7B%0A%20%20%20%20%20%20%20%20...%20on%20WorkItem%20%7B%0A%20%20%20%20%20%20%20%20%20%20status%0A%20%20%20%20%20%20%20%20%20%20userAssigned%0A%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%7D%0A%20%20%20%20%7D%0A%20%20%7D%0A%7D%0A&variables=%7B%0A%09%09%22tenantId%22%3A%20%22a5de4a1b-d963-4158-9776-2c56786a7e2a%22%2C%0A%09%09%22workItemId%22%3A%20%224b917875-7cfa-446e-b2b1-a05b14b9f6fa%22%0A%7D&operationName=WorkItemStatus)

</details>

<details>
<summary>Action Definition</summary>

- Query

```graphQL

query ActionDefinition($tenantId: String, $actionId: String) {
  actionDefinition: businessObjects(simpleFilter: {type: ActionDefinition, tenantId: $tenantId}, hint: {viewId: "graph"}, advancedFilter: {AND: [{EQUALS: [{SELECT: "id", type: STRING}, {VALUE: $actionId, type: STRING}]}]}) {
    totalCount
    edges {
      object {
        ... on ActionDefinition {
          id
          description
          descriptionContentType
          externalWorkflowDefinition {
            id
          }
        }
      }
    }
  }
}

```

- Query Params

```javascript

{
  "actionId": "64ab1482-f325-463f-821d-10607f4cd683",
  "tenantId": "a5de4a1b-d963-4158-9776-2c56786a7e2a"
}
```

[Query](https://data.infohub.shared-services-wdc.np.wce.ibm.com/?query=query%20ActionDefinition(%24tenantId%3A%20String%2C%20%24actionId%3A%20String)%20%7B%0A%20%20actionDefinition%3A%20businessObjects(simpleFilter%3A%20%7Btype%3A%20ActionDefinition%2C%20tenantId%3A%20%24tenantId%7D%2C%20hint%3A%20%7BviewId%3A%20%22graph%22%7D%2C%20advancedFilter%3A%20%7BAND%3A%20%5B%7BEQUALS%3A%20%5B%7BSELECT%3A%20%22id%22%2C%20type%3A%20STRING%7D%2C%20%7BVALUE%3A%20%24actionId%2C%20type%3A%20STRING%7D%5D%7D%5D%7D)%20%7B%0A%20%20%20%20totalCount%0A%20%20%20%20edges%20%7B%0A%20%20%20%20%20%20object%20%7B%0A%20%20%20%20%20%20%20%20...%20on%20ActionDefinition%20%7B%0A%20%20%20%20%20%20%20%20%20%20id%0A%20%20%20%20%20%20%20%20%20%20description%0A%20%20%20%20%20%20%20%20%20%20descriptionContentType%0A%20%20%20%20%20%20%20%20%20%20externalWorkflowDefinition%20%7B%0A%20%20%20%20%20%20%20%20%20%20%20%20id%0A%20%20%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%7D%0A%20%20%20%20%7D%0A%20%20%7D%0A%7D%0A&variables=%7B%0A%09%09%22actionId%22%3A%20%2264ab1482-f325-463f-821d-10607f4cd683%22%2C%0A%09%09%22tenantId%22%3A%20%22a5de4a1b-d963-4158-9776-2c56786a7e2a%22%0A%7D&operationName=ActionDefinition)

</details>

## Business Object by ID (Business Object Processor)

<details>  
  
<summary> Inventory Business Object by ID</summary>  

- Filters

```
Fields to query : product.partNumber, location.locationIdentifier
Advanced Filter: inventory.id
```
 
[query](https://data.infohub.shared-services-wdc.np.wce.ibm.com/?query=%0A%20%20%0Aquery%20InventoryItem(%24tenantId%3A%20String%2C%0A%20%20%20%24inventoryId%3A%20String%0A)%20%7B%0A%20%20inventoryItem%3A%20businessObjects(hint%3A%20%7BviewId%3A%20%22graph%22%7D%2C%20%0A%20%20%20%20simpleFilter%3A%20%7BtenantId%3A%20%24tenantId%2C%20type%3A%20Inventory%7D%2C%20%0A%20%20%20advancedFilter%3A%20%7BEQUALS%3A%20%5B%7BSELECT%3A%20%22id%22%2C%20type%3A%20STRING%7D%2C%20%7BVALUE%3A%20%24inventoryId%2C%20type%3A%20STRING%7D%5D%7D%0A%20%20)%20%7B%0A%20%20%20%20totalCount%0A%20%20%20%20pageInfo%20%7B%0A%20%20%20%20%20%20endCursor%0A%20%20%20%20%20%20hasNextPage%0A%20%20%20%20%7D%0A%20%20%20%20edges%20%7B%0A%20%20%20%20%20object%20%7B%0A%20%20%20%20%20%20%20%20...%20on%20Inventory%20%7B%0A%20%20%20%20%20%20%20%20%20%20id%0A%20%20%20%20%20%20%20%20%20%20product%7B%0A%20%20%20%20%20%20%20%20%20%20%20%20id%0A%20%20%20%20%20%20%20%20%20%20%20%20partNumber%0A%20%20%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%20%20%20%20location%7B%0A%20%20%20%20%20%20%20%20%20%20%20%20locationIdentifier%0A%20%20%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%20%20%0A%20%20%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%7D%0A%20%20%20%20%7D%0A%20%20%7D%0A%0A&variables=%7B%0A%20%20%22tenantId%22%3A%20%22452a8f27-8a93-4bf5-bf25-543b69eb3188%22%2C%0A%20%20%22inventoryId%22%3A%20%22900b33a9-36cf-473b-ba83-eadd4048e1b9%22%0A%7D&operationName=InventoryItem)

- GraphQL

```GraphQL
query InventoryItem($tenantId: String,
   $inventoryId: String
) {
  inventoryItem: businessObjects(hint: {viewId: "graph"}, 
    simpleFilter: {tenantId: $tenantId, type: Inventory}, 
   advancedFilter: {EQUALS: [{SELECT: "id", type: STRING}, {VALUE: $inventoryId, type: STRING}]}
  ) {
    totalCount
    pageInfo {
      endCursor
      hasNextPage
    }
    edges {
     object {
        ... on Inventory {
          id
          product{
            id
            partNumber
          }
          location{
            locationIdentifier
          }
        
          }
        }
    }
    }
  }
	
```

- Query Params

```javascript
{
  "tenantId": "452a8f27-8a93-4bf5-bf25-543b69eb3188",
  "inventoryId": "900b33a9-36cf-473b-ba83-eadd4048e1b9"
}
```

</details>

<details>
<summary> Shipment Business Object by ID</summary>  

- Filters

```
Fields to query: shipmentIdentifer
Advanced Filter: shipment.id
```
 
[query](https://data.infohub.shared-services-wdc.np.wce.ibm.com/?query=%0A%20%20%0Aquery%20shipmentItem(%24tenantId%3A%20String%2C%0A%20%20%20%24shipmentId%3A%20String%0A)%20%7B%0A%20%20shipmentItem%3A%20businessObjects(hint%3A%20%7BviewId%3A%20%22graph%22%7D%2C%20%0A%20%20%20%20simpleFilter%3A%20%7BtenantId%3A%20%24tenantId%2C%20type%3A%20Shipment%7D%2C%20%0A%20%20%20advancedFilter%3A%20%7BEQUALS%3A%20%5B%7BSELECT%3A%20%22id%22%2C%20type%3A%20STRING%7D%2C%20%7BVALUE%3A%20%24shipmentId%2C%20type%3A%20STRING%7D%5D%7D%0A%20%20)%20%7B%0A%20%20%20%20totalCount%0A%20%20%20%20pageInfo%20%7B%0A%20%20%20%20%20%20endCursor%0A%20%20%20%20%20%20hasNextPage%0A%20%20%20%20%7D%0A%20%20%20%20edges%20%7B%0A%20%20%20%20%20object%20%7B%0A%20%20%20%20%20%20%20%20...%20on%20Shipment%20%7B%0A%20%20%20%20%20%20%20%20%20%20id%0A%20%20%20%20%20%20%20%20%20%20shipmentIdentifier%0A%20%20%20%20%20%20%20%20%0A%20%20%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%7D%0A%20%20%20%20%7D%0A%20%20%7D%0A%0A&variables=%7B%0A%20%20%22tenantId%22%3A%20%22452a8f27-8a93-4bf5-bf25-543b69eb3188%22%2C%0A%20%20%22shipmentId%22%3A%20%221076d816-6e72-4c59-9fdc-311eb356e92f%22%0A%7D&operationName=shipmentItem)

- GraphQL

```GraphQL

query shipmentItem($tenantId: String,
   $shipmentId: String
) {
  shipmentItem: businessObjects(hint: {viewId: "graph"}, 
    simpleFilter: {tenantId: $tenantId, type: Shipment}, 
   advancedFilter: {EQUALS: [{SELECT: "id", type: STRING}, {VALUE: $shipmentId, type: STRING}]}
  ) {
    totalCount
    pageInfo {
      endCursor
      hasNextPage
    }
    edges {
     object {
        ... on Shipment {
          id
          shipmentIdentifier
        
          }
        }
    }
    }
  }

	
```

- Query Params

```javascript
{
  "tenantId": "452a8f27-8a93-4bf5-bf25-543b69eb3188",
  "shipmentId": "1076d816-6e72-4c59-9fdc-311eb356e92f"
}
```
</details>

## Notes Widget

<details>
<summary>Notes Widget Query</summary>

- GraphQL

```GraphQL

query WorkItemNotes($tenantId: String!, $businessObjectId: String!, $workQueueId: String!, $sortBy: String = "updateReceived", $sortOrder: SortOrder = DESC, $pageLength: Int = 50) {
  workItemNotes: businessObjects(simpleFilter: {tenantId: $tenantId, type: Note}, advancedFilter: {AND: [{EQUALS: [{SELECT: "businessObject.id", type: STRING}, {VALUE: $businessObjectId, type: STRING}]}, {EQUALS: [{SELECT: "tags.value", type: STRING}, {VALUE: $workQueueId, type: STRING}]}]}, cursorParams: {first: $pageLength, sort: {fieldPath: $sortBy, order: $sortOrder}}) {
    totalCount
    pageInfo {
      hasNextPage
      endCursor
    }
    edges {
      cursor
      object {
        ... on Note {
          id
          userId
          tenantId
          type
          isPrivate
          content
          contentType
          createReceived
          updateReceived
          tags {
            name
            value
          }
          localIdentifiers {
            name
            value
          }
          globalIdentifiers {
            name
            value
          }
          businessObject {
            id
            type
          }
        }
      }
    }
  }
}


```

- Query Params

```javascript

{
  "tenantId":"452a8f27-8a93-4bf5-bf25-543b69eb3188",
  "businessObjectId":"9f02534e-a40e-413e-93c5-c11362ab093f",
  "workQueueId":"25e1cf05-1c7e-4bbb-a747-73e2121ea5ef",
  "sortOrder":"DESC"
}
```

[Query](https://data.infohub.shared-services-wdc.np.wce.ibm.com/?query=query%20WorkItemNotes(%24tenantId%3A%20String!%2C%20%24businessObjectId%3A%20String!%2C%20%24workQueueId%3A%20String!%2C%20%24sortBy%3A%20String%20%3D%20%22updateReceived%22%2C%20%24sortOrder%3A%20SortOrder%20%3D%20DESC%2C%20%24pageLength%3A%20Int%20%3D%2050)%20%7B%0A%20%20workItemNotes%3A%20businessObjects(simpleFilter%3A%20%7BtenantId%3A%20%24tenantId%2C%20type%3A%20Note%7D%2C%20advancedFilter%3A%20%7BAND%3A%20%5B%7BEQUALS%3A%20%5B%7BSELECT%3A%20%22businessObject.id%22%2C%20type%3A%20STRING%7D%2C%20%7BVALUE%3A%20%24businessObjectId%2C%20type%3A%20STRING%7D%5D%7D%2C%20%7BEQUALS%3A%20%5B%7BSELECT%3A%20%22tags.value%22%2C%20type%3A%20STRING%7D%2C%20%7BVALUE%3A%20%24workQueueId%2C%20type%3A%20STRING%7D%5D%7D%5D%7D%2C%20cursorParams%3A%20%7Bfirst%3A%20%24pageLength%2C%20sort%3A%20%7BfieldPath%3A%20%24sortBy%2C%20order%3A%20%24sortOrder%7D%7D)%20%7B%0A%20%20%20%20totalCount%0A%20%20%20%20pageInfo%20%7B%0A%20%20%20%20%20%20hasNextPage%0A%20%20%20%20%20%20endCursor%0A%20%20%20%20%7D%0A%20%20%20%20edges%20%7B%0A%20%20%20%20%20%20cursor%0A%20%20%20%20%20%20object%20%7B%0A%20%20%20%20%20%20%20%20...%20on%20Note%20%7B%0A%20%20%20%20%20%20%20%20%20%20id%0A%20%20%20%20%20%20%20%20%20%20userId%0A%20%20%20%20%20%20%20%20%20%20tenantId%0A%20%20%20%20%20%20%20%20%20%20type%0A%20%20%20%20%20%20%20%20%20%20isPrivate%0A%20%20%20%20%20%20%20%20%20%20content%0A%20%20%20%20%20%20%20%20%20%20contentType%0A%20%20%20%20%20%20%20%20%20%20createReceived%0A%20%20%20%20%20%20%20%20%20%20updateReceived%0A%20%20%20%20%20%20%20%20%20%20tags%20%7B%0A%20%20%20%20%20%20%20%20%20%20%20%20name%0A%20%20%20%20%20%20%20%20%20%20%20%20value%0A%20%20%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%20%20%20%20localIdentifiers%20%7B%0A%20%20%20%20%20%20%20%20%20%20%20%20name%0A%20%20%20%20%20%20%20%20%20%20%20%20value%0A%20%20%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%20%20%20%20globalIdentifiers%20%7B%0A%20%20%20%20%20%20%20%20%20%20%20%20name%0A%20%20%20%20%20%20%20%20%20%20%20%20value%0A%20%20%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%20%20%20%20businessObject%20%7B%0A%20%20%20%20%20%20%20%20%20%20%20%20id%0A%20%20%20%20%20%20%20%20%20%20%20%20type%0A%20%20%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%7D%0A%20%20%20%20%7D%0A%20%20%7D%0A%7D%0A&variables=%7B%0A%20%20%22tenantId%22%3A%22452a8f27-8a93-4bf5-bf25-543b69eb3188%22%2C%0A%20%20%22businessObjectId%22%3A%229f02534e-a40e-413e-93c5-c11362ab093f%22%2C%0A%20%20%22workQueueId%22%3A%2225e1cf05-1c7e-4bbb-a747-73e2121ea5ef%22%2C%0A%20%20%22sortOrder%22%3A%22DESC%22%0A%7D)
</details>

## Activity Log Widget

<details>
<summary>Activity Log Widget Query</summary>

- GraphQL

```GraphQL

query workItemActivityLogViewAll($tenantId: String!, $workItemId: String!, $cursorId: String, $pageLength: Int) {
  workItemActivityLogViewAll: businessObjectEvents(simpleFilter: {tenantId: $tenantId}, eventParams: {}, cursorParams: {after: $cursorId, first: $pageLength, sort: [{fieldPath: "timestampEventReceived", order: ASC}]}, advancedFilter: {OR: [{EQUALS: [{SELECT: "eventDetails.businessObject.id", type: STRING}, {VALUE: $workItemId, type: STRING}]}, {AND: [{EQUALS_ANY: [{SELECT: "eventDetails.businessObject.type", type: STRING}, {VALUES: ["WorkItem", "Note", "CollaborationSpace"], type: STRING}]}, {EQUALS: [{SELECT: "eventDetails.businessObject.tags[name=WorkItemID].value", type: STRING}, {VALUE: $workItemId, type: STRING}]}]}]}) {
    totalCount
    pageInfo {
      hasNextPage
      endCursor
    }
    edges {
      cursor
      object {
        sourceId
        timestampEventOccurred
        timestampEventReceived
        eventCode
        eventDetails {
          remove {
            id
          }
          replace {
            id
          }
          businessObject {
            ... on CollaborationSpaceEvent {
              collaborationSpaceType
              externalId
              businessObject {
                id
                type
              }
              tags {
                name
                value
              }
            }
            ... on NoteEvent {
              userId
              content
              businessObject {
                id
                type
              }
              tags {
                name
                value
              }
            }
            ... on WorkItemEvent {
              priority
              status
              userAssigned
              id
              businessObject {
                id
                type
              }
              actionDefinition {
                id
              }
              additionalInfo {
                name
                value
              }
              endDate
            }
            __typename
          }
        }
      }
    }
  }
}
```

- Query Params

```javascript

{
  "pageLength": 10,
  "tenantId": "a5de4a1b-d963-4158-9776-2c56786a7e2a",
  "workItemId": "4b917875-7cfa-446e-b2b1-a05b14b9f6fa"
}
```

[Query](https://data.infohub.shared-services-wdc.np.wce.ibm.com/?query=query%20workItemActivityLogViewAll(%24tenantId%3A%20String!%2C%20%24workItemId%3A%20String!%2C%20%24cursorId%3A%20String%2C%20%24pageLength%3A%20Int)%20%7B%0A%20%20workItemActivityLogViewAll%3A%20businessObjectEvents(simpleFilter%3A%20%7BtenantId%3A%20%24tenantId%7D%2C%20eventParams%3A%20%7B%7D%2C%20cursorParams%3A%20%7Bafter%3A%20%24cursorId%2C%20first%3A%20%24pageLength%2C%20sort%3A%20%5B%7BfieldPath%3A%20%22timestampEventReceived%22%2C%20order%3A%20ASC%7D%5D%7D%2C%20advancedFilter%3A%20%7BOR%3A%20%5B%7BEQUALS%3A%20%5B%7BSELECT%3A%20%22eventDetails.businessObject.id%22%2C%20type%3A%20STRING%7D%2C%20%7BVALUE%3A%20%24workItemId%2C%20type%3A%20STRING%7D%5D%7D%2C%20%7BAND%3A%20%5B%7BEQUALS_ANY%3A%20%5B%7BSELECT%3A%20%22eventDetails.businessObject.type%22%2C%20type%3A%20STRING%7D%2C%20%7BVALUES%3A%20%5B%22WorkItem%22%2C%20%22Note%22%2C%20%22CollaborationSpace%22%5D%2C%20type%3A%20STRING%7D%5D%7D%2C%20%7BEQUALS%3A%20%5B%7BSELECT%3A%20%22eventDetails.businessObject.tags%5Bname%3DWorkItemID%5D.value%22%2C%20type%3A%20STRING%7D%2C%20%7BVALUE%3A%20%24workItemId%2C%20type%3A%20STRING%7D%5D%7D%5D%7D%5D%7D)%20%7B%0A%20%20%20%20totalCount%0A%20%20%20%20pageInfo%20%7B%0A%20%20%20%20%20%20hasNextPage%0A%20%20%20%20%20%20endCursor%0A%20%20%20%20%7D%0A%20%20%20%20edges%20%7B%0A%20%20%20%20%20%20cursor%0A%20%20%20%20%20%20object%20%7B%0A%20%20%20%20%20%20%20%20sourceId%0A%20%20%20%20%20%20%20%20timestampEventOccurred%0A%20%20%20%20%20%20%20%20timestampEventReceived%0A%20%20%20%20%20%20%20%20eventCode%0A%20%20%20%20%20%20%20%20eventDetails%20%7B%0A%20%20%20%20%20%20%20%20%20%20remove%20%7B%0A%20%20%20%20%20%20%20%20%20%20%20%20id%0A%20%20%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%20%20%20%20replace%20%7B%0A%20%20%20%20%20%20%20%20%20%20%20%20id%0A%20%20%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%20%20%20%20businessObject%20%7B%0A%20%20%20%20%20%20%20%20%20%20%20%20...%20on%20CollaborationSpaceEvent%20%7B%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20collaborationSpaceType%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20externalId%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20businessObject%20%7B%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20id%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20type%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20tags%20%7B%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20name%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20value%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%20%20%20%20%20%20...%20on%20NoteEvent%20%7B%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20userId%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20content%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20businessObject%20%7B%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20id%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20type%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20tags%20%7B%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20name%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20value%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%20%20%20%20%20%20...%20on%20WorkItemEvent%20%7B%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20priority%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20status%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20userAssigned%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20id%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20businessObject%20%7B%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20id%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20type%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20actionDefinition%20%7B%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20id%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20additionalInfo%20%7B%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20name%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20value%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20endDate%0A%20%20%20%20%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%20%20%20%20%20%20__typename%0A%20%20%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%7D%0A%20%20%20%20%7D%0A%20%20%7D%0A%7D%0A&variables=%7B%0A%20%20%22pageLength%22%3A%2010%2C%0A%20%20%22tenantId%22%3A%20%22a5de4a1b-d963-4158-9776-2c56786a7e2a%22%2C%0A%20%20%22workItemId%22%3A%20%224b917875-7cfa-446e-b2b1-a05b14b9f6fa%22%0A%7D)
</details>

---

## Work Queue / Item by ID (Not in use yet)

<details>  
  
<summary> Work Queue By Id</summary>  
- GraphQL

```GraphQL

//Query
query WorkQueueById($tenantId: String, $id: String, $sortBy: String = "priority", $sortOrder: SortOrder = DESC) {
  workQueues: businessObjects(simpleFilter: {type: WorkQueueDefinition, tenantId: $tenantId, id: $id}, hint: {viewId: "objectwarehouse-adhoc"}, cursorParams: {first: 50, sort: {fieldPath: $sortBy, order: $sortOrder}}) {
    totalCount
    pageInfo {
      hasNextPage
      endCursor
    }
    edges {
      cursor
      object {
        ... on WorkQueueDefinition {
          id
          logicalName
          priority
          description
          detailedDescription
          simpleFilter
          advancedFilter
          counts {
            currentOpenCount
          }
          hint
          primaryBusinessObjectTypes
        }
      }
    }
  }
}


```

- Query Params

```javascript

//Query params
{
  "tenantId": "452a8f27-8a93-4bf5-bf25-543b69eb3188",
  "sortOrder": "DESC",
  "id":"a2cf3c6a-e6cb-473b-bae3-bf1a4ac30b1f" 
}
```
[Query](https://data.infohub.shared-services-wdc.np.wce.ibm.com/?query=query%20WorkQueueById(%24tenantId%3A%20String%2C%20%24id%3A%20String%2C%20%24sortBy%3A%20String%20%3D%20%22priority%22%2C%20%24sortOrder%3A%20SortOrder%20%3D%20DESC)%20%7B%0A%20%20workQueues%3A%20businessObjects(simpleFilter%3A%20%7Btype%3A%20WorkQueueDefinition%2C%20tenantId%3A%20%24tenantId%2C%20id%3A%20%24id%7D%2C%20hint%3A%20%7BviewId%3A%20%22objectwarehouse-adhoc%22%7D%2C%20cursorParams%3A%20%7Bfirst%3A%2050%2C%20sort%3A%20%7BfieldPath%3A%20%24sortBy%2C%20order%3A%20%24sortOrder%7D%7D)%20%7B%0A%20%20%20%20totalCount%0A%20%20%20%20pageInfo%20%7B%0A%20%20%20%20%20%20hasNextPage%0A%20%20%20%20%20%20endCursor%0A%20%20%20%20%7D%0A%20%20%20%20edges%20%7B%0A%20%20%20%20%20%20cursor%0A%20%20%20%20%20%20object%20%7B%0A%20%20%20%20%20%20%20%20...%20on%20WorkQueueDefinition%20%7B%0A%20%20%20%20%20%20%20%20%20%20id%0A%20%20%20%20%20%20%20%20%20%20logicalName%0A%20%20%20%20%20%20%20%20%20%20priority%0A%20%20%20%20%20%20%20%20%20%20description%0A%20%20%20%20%20%20%20%20%20%20detailedDescription%0A%20%20%20%20%20%20%20%20%20%20simpleFilter%0A%20%20%20%20%20%20%20%20%20%20advancedFilter%0A%20%20%20%20%20%20%20%20%20%20counts%20%7B%0A%20%20%20%20%20%20%20%20%20%20%20%20currentOpenCount%0A%20%20%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%20%20%20%20hint%0A%20%20%20%20%20%20%20%20%20%20primaryBusinessObjectTypes%0A%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%7D%0A%20%20%20%20%7D%0A%20%20%7D%0A%7D%0A&operationName=WorkQueueById&variables=%7B%22tenantId%22%3A%20%22452a8f27-8a93-4bf5-bf25-543b69eb3188%22%2C%0A%20%20%22sortOrder%22%3A%20%22DESC%22%2C%0A%20%20%22id%22%3A%22a2cf3c6a-e6cb-473b-bae3-bf1a4ac30b1f%22%20%0A%7D)


</details>

<details>  
  
<summary>Shipment Work Item By Id</summary>

[query](https://data.infohub.shared-services-wdc.np.wce.ibm.com/?query=query%20shipmentWorkItemById(%24tenantId%3A%20String%2C%20%24workItemID%3A%20String%2C%20%24cursorId%3A%20String%2C%20%24pageLength%3A%20Int)%20%7B%0A%20%20shipmentWorkItemById%3A%20businessObjects(simpleFilter%3A%20%7BtenantId%3A%20%24tenantId%2C%20type%3A%20WorkItem%2C%20id%3A%20%24workItemID%7D%2C%20hint%3A%20%7BviewId%3A%20%22graph%22%7D%2C%20cursorParams%3A%20%7Bafter%3A%20%24cursorId%2C%20first%3A%20%24pageLength%7D)%20%7B%0A%20%20%20%20totalCount%0A%20%20%20%20pageInfo%20%7B%0A%20%20%20%20%20%20hasNextPage%0A%20%20%20%20%20%20endCursor%0A%20%20%20%20%7D%0A%20%20%20%20edges%20%7B%0A%20%20%20%20%20%20cursor%0A%20%20%20%20%20%20object%20%7B%0A%20%20%20%20%20%20%20%20...%20on%20WorkItem%20%7B%0A%20%20%20%20%20%20%20%20%20%20id%0A%20%20%20%20%20%20%20%20%20%20type%0A%20%20%20%20%20%20%20%20%20%20businessObject%20%7B%0A%20%20%20%20%20%20%20%20%20%20%20%20...%20on%20Shipment%20%7B%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20id%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20type%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20shipmentType%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20status%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20shipmentIdentifier%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20referenceReceived%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20shipFromLocation%20%7B%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20locationIdentifier%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20shipToLocation%20%7B%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20locationIdentifier%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20supplier%3A%20vendor%20%7B%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20id%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20name%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20organizationIdentifier%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20Customer%3A%20buyer%20%7B%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20id%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20name%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20organizationIdentifier%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20carrier%20%7B%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20id%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20name%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20organizationIdentifier%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20actualShipDate%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20requestedTimeOfArrival%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20committedTimeOfArrival%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20estimatedTimeOfArrival%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20actualTimeOfArrival%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20lineCount%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20dateCreated%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20shipmentLines(cursorParams%3A%20%7Bfirst%3A%201%7D)%20%7B%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20edges%20%7B%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20object%20%7B%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20...%20on%20ShipmentLine%20%7B%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20statusByDate%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20id%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20type%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20orderLine%20%7B%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20id%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20type%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20product%20%7B%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20id%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20type%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20status%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20updateReceived%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20partNumber%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20category%20%7B%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20id%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20name%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%20%20%20%20globalIdentifiers%20%7B%0A%20%20%20%20%20%20%20%20%20%20%20%20name%0A%20%20%20%20%20%20%20%20%20%20%20%20value%0A%20%20%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%20%20%20%20actionDefinition%20%7B%0A%20%20%20%20%20%20%20%20%20%20%20%20id%0A%20%20%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%20%20%20%20additionalInfo%20%7B%0A%20%20%20%20%20%20%20%20%20%20%20%20name%0A%20%20%20%20%20%20%20%20%20%20%20%20value%0A%20%20%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%20%20%20%20sourceId%0A%20%20%20%20%20%20%20%20%20%20sourceType%0A%20%20%20%20%20%20%20%20%20%20status%0A%20%20%20%20%20%20%20%20%20%20userAssigned%0A%20%20%20%20%20%20%20%20%20%20priority%0A%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%7D%0A%20%20%20%20%7D%0A%20%20%7D%0A%7D%0A&operationName=shipmentWorkItemById&variables=%7B%0A%20%20%22tenantId%22%3A%20%22452a8f27-8a93-4bf5-bf25-543b69eb3188%22%2C%0A%20%20%22workItemID%22%3A%20%2299509634-4c88-44b6-9240-1f35316c596b%22%2C%0A%20%20%22pageLength%22%3A%2050%0A%7D)

- GraphQL

```GraphQL
query shipmentWorkItemById($tenantId: String, $workItemID: String, $cursorId: String, $pageLength: Int) {
  shipmentWorkItemById: businessObjects(simpleFilter: {tenantId: $tenantId, type: WorkItem, id: $workItemID}, hint: {viewId: "graph"}, cursorParams: {after: $cursorId, first: $pageLength}) {
    totalCount
    pageInfo {
      hasNextPage
      endCursor
    }
    edges {
      cursor
      object {
        ... on WorkItem {
          id
          type
          businessObject {
            ... on Shipment {
              id
              type
              shipmentType
              status
              shipmentIdentifier
              referenceReceived
              shipFromLocation {
                locationIdentifier
              }
              shipToLocation {
                locationIdentifier
              }
              supplier: vendor {
                id
                name
                organizationIdentifier
              }
              Customer: buyer {
                id
                name
                organizationIdentifier
              }
              carrier {
                id
                name
                organizationIdentifier
              }
              actualShipDate
              requestedTimeOfArrival
              committedTimeOfArrival
              estimatedTimeOfArrival
              actualTimeOfArrival
              lineCount
              dateCreated
              shipmentLines(cursorParams: {first: 1}) {
                edges {
                  object {
                    ... on ShipmentLine {
                      statusByDate
                      id
                      type
                      orderLine {
                        id
                        type
                        product {
                          id
                          type
                          status
                          updateReceived
                          partNumber
                          category {
                            id
                            name
                          }
                        }
                      }
                    }
                  }
                }
              }
            }
          }
          globalIdentifiers {
            name
            value
          }
          actionDefinition {
            id
          }
          additionalInfo {
            name
            value
          }
          sourceId
          sourceType
          status
          userAssigned
          priority
        }
      }
    }
  }
}
	
```

- Query Params

```javascript
{
  "tenantId": "452a8f27-8a93-4bf5-bf25-543b69eb3188",
  "workItemID": "99509634-4c88-44b6-9240-1f35316c596b",
  "pageLength": 50
}
```
</details>

<details>  
  
<summary> Inventory Work Item By Id</summary>  

[query](https://data.infohub.shared-services-wdc.np.wce.ibm.com/?query=query%20inventoryWorkItemById(%24tenantId%3A%20String%2C%20%24workItemID%3A%20String%2C%20%24cursorId%3A%20String%2C%20%24pageLength%3A%20Int)%20%7B%0A%20%20inventoryWorkItemById%3A%20businessObjects(simpleFilter%3A%20%7BtenantId%3A%20%24tenantId%2C%20type%3A%20WorkItem%2C%20id%3A%20%24workItemID%7D%2C%20hint%3A%20%7BviewId%3A%20%22graph%22%7D%2C%20cursorParams%3A%20%7Bafter%3A%20%24cursorId%2C%20first%3A%20%24pageLength%7D)%20%7B%0A%20%20%20%20totalCount%0A%20%20%20%20pageInfo%20%7B%0A%20%20%20%20%20%20hasNextPage%0A%20%20%20%20%20%20endCursor%0A%20%20%20%20%7D%0A%20%20%20%20edges%20%7B%0A%20%20%20%20%20%20cursor%0A%20%20%20%20%20%20object%20%7B%0A%20%20%20%20%20%20%20%20...%20on%20WorkItem%20%7B%0A%20%20%20%20%20%20%20%20%20%20id%0A%20%20%20%20%20%20%20%20%20%20tenantId%0A%20%20%20%20%20%20%20%20%20%20type%0A%20%20%20%20%20%20%20%20%20%20businessObject%20%7B%0A%20%20%20%20%20%20%20%20%20%20%20%20...%20on%20Inventory%20%7B%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20id%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20type%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20quantity%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20quantityBelowLowerThreshold%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20quantityAboveUpperThreshold%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20quantityUnits%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20daysOfSupply%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20daysOfSupplyBelowLowerThreshold%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20daysOfSupplyAboveUpperThreshold%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20plannerCode%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20velocityCode%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20value%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20valueCurrency%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20product%20%7B%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20id%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20type%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20status%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20name%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20partNumber%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20plannerCode%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20category%20%7B%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20id%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20name%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20location%20%7B%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20id%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20type%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20locationIdentifier%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%20%20%20%20globalIdentifiers%20%7B%0A%20%20%20%20%20%20%20%20%20%20%20%20name%0A%20%20%20%20%20%20%20%20%20%20%20%20value%0A%20%20%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%20%20%20%20actionDefinition%20%7B%0A%20%20%20%20%20%20%20%20%20%20%20%20id%0A%20%20%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%20%20%20%20additionalInfo%20%7B%0A%20%20%20%20%20%20%20%20%20%20%20%20name%0A%20%20%20%20%20%20%20%20%20%20%20%20value%0A%20%20%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%20%20%20%20sourceId%0A%20%20%20%20%20%20%20%20%20%20sourceType%0A%20%20%20%20%20%20%20%20%20%20status%0A%20%20%20%20%20%20%20%20%20%20userAssigned%0A%20%20%20%20%20%20%20%20%20%20priority%0A%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%7D%0A%20%20%20%20%7D%0A%20%20%7D%0A%7D%0A&operationName=inventoryWorkItemById&variables=%7B%0A%20%20%22tenantId%22%3A%20%22452a8f27-8a93-4bf5-bf25-543b69eb3188%22%2C%0A%20%20%22workItemID%22%3A%20%2299509634-4c88-44b6-9240-1f35316c596b%22%2C%0A%20%20%22pageLength%22%3A%2050%0A%7D)

- GraphQL

```GraphQL
query inventoryWorkItemById($tenantId: String, $workItemID: String, $cursorId: String, $pageLength: Int) {
  inventoryWorkItemById: businessObjects(simpleFilter: {tenantId: $tenantId, type: WorkItem, id: $workItemID}, hint: {viewId: "graph"}, cursorParams: {after: $cursorId, first: $pageLength}) {
    totalCount
    pageInfo {
      hasNextPage
      endCursor
    }
    edges {
      cursor
      object {
        ... on WorkItem {
          id
          tenantId
          type
          businessObject {
            ... on Inventory {
              id
              type
              quantity
              quantityBelowLowerThreshold
              quantityAboveUpperThreshold
              quantityUnits
              daysOfSupply
              daysOfSupplyBelowLowerThreshold
              daysOfSupplyAboveUpperThreshold
              plannerCode
              velocityCode
              value
              valueCurrency
              product {
                id
                type
                status
                name
                partNumber
                plannerCode
                category {
                  id
                  name
                }
              }
              location {
                id
                type
                locationIdentifier
              }
            }
          }
          globalIdentifiers {
            name
            value
          }
          actionDefinition {
            id
          }
          additionalInfo {
            name
            value
          }
          sourceId
          sourceType
          status
          userAssigned
          priority
        }
      }
    }
  }
}
	
```

- Query Params

```javascript
{
  "tenantId": "452a8f27-8a93-4bf5-bf25-543b69eb3188",
  "workItemID": "99509634-4c88-44b6-9240-1f35316c596b",
  "pageLength": 50
}
```
</details>

<details>  
  
<summary> Demand Plan Work Item By Id </summary>  

[query](https://data.infohub.shared-services-wdc.np.wce.ibm.com/?query=query%20demandPlanWorkItemById(%24tenantId%3A%20String!%2C%20%24workItemID%3A%20String!%2C%20%24cursorId%3A%20String%2C%20%24pageLength%3A%20Int)%20%7B%0A%20%20demandPlanWorkItemById%3A%20businessObjects(simpleFilter%3A%20%7BtenantId%3A%20%24tenantId%2C%20type%3A%20WorkItem%2C%20id%3A%20%24workItemID%7D%2C%20hint%3A%20%7BviewId%3A%20%22graph%22%7D%2C%20cursorParams%3A%20%7Bafter%3A%20%24cursorId%2C%20first%3A%20%24pageLength%7D)%20%7B%0A%20%20%20%20totalCount%0A%20%20%20%20pageInfo%20%7B%0A%20%20%20%20%20%20hasNextPage%0A%20%20%20%20%20%20endCursor%0A%20%20%20%20%7D%0A%20%20%20%20edges%20%7B%0A%20%20%20%20%20%20cursor%0A%20%20%20%20%20%20object%20%7B%0A%20%20%20%20%20%20%20%20...%20on%20WorkItem%20%7B%0A%20%20%20%20%20%20%20%20%20%20id%0A%20%20%20%20%20%20%20%20%20%20tenantId%0A%20%20%20%20%20%20%20%20%20%20type%0A%20%20%20%20%20%20%20%20%20%20businessObject%20%7B%0A%20%20%20%20%20%20%20%20%20%20%20%20...%20on%20DemandPlan%20%7B%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20type%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20planType%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20planParentType%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20startDate%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20duration%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20quantity%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20quantityUnits%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20product%20%7B%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20id%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20type%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20partNumber%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20status%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20plannerCode%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20category%20%7B%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20name%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20location%20%7B%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20id%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20type%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20locationIdentifier%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%20%20%20%20globalIdentifiers%20%7B%0A%20%20%20%20%20%20%20%20%20%20%20%20name%0A%20%20%20%20%20%20%20%20%20%20%20%20value%0A%20%20%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%20%20%20%20actionDefinition%20%7B%0A%20%20%20%20%20%20%20%20%20%20%20%20id%0A%20%20%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%20%20%20%20additionalInfo%20%7B%0A%20%20%20%20%20%20%20%20%20%20%20%20name%0A%20%20%20%20%20%20%20%20%20%20%20%20value%0A%20%20%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%20%20%20%20sourceId%0A%20%20%20%20%20%20%20%20%20%20sourceType%0A%20%20%20%20%20%20%20%20%20%20status%0A%20%20%20%20%20%20%20%20%20%20userAssigned%0A%20%20%20%20%20%20%20%20%20%20priority%0A%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%7D%0A%20%20%20%20%7D%0A%20%20%7D%0A%7D%0A&operationName=demandPlanWorkItemById&variables=%7B%0A%20%20%22tenantId%22%3A%20%22452a8f27-8a93-4bf5-bf25-543b69eb3188%22%2C%0A%20%20%22workItemID%22%3A%20%2299509634-4c88-44b6-9240-1f35316c596b%22%2C%0A%20%20%22pageLength%22%3A%2050%0A%7D)

- GraphQL

```GraphQL
query demandPlanWorkItemById($tenantId: String!, $workItemID: String!, $cursorId: String, $pageLength: Int) {
  demandPlanWorkItemById: businessObjects(simpleFilter: {tenantId: $tenantId, type: WorkItem, id: $workItemID},
    hint: {viewId: "graph"}, cursorParams: {after: $cursorId, first: $pageLength}) {
    totalCount
    pageInfo {
      hasNextPage
      endCursor
    }
    edges {
      cursor
      object {
        ... on WorkItem {
          id
          tenantId
          type
          businessObject {
            ... on DemandPlan{
              type
              planType
              planParentType
              startDate
              duration
              quantity
              quantityUnits
              product{
                id
                type
                partNumber
                status
                plannerCode
                category{name}
              }
              location{
                id
                type
                locationIdentifier
              }
            }
          }
          globalIdentifiers {
            name
            value
          }
          actionDefinition {
            id
          }
          additionalInfo {
            name
            value
          }
          sourceId
          sourceType
          status
          userAssigned
          priority
        }
      }
    }
  }
}

	
```

- Query Params

```javascript
{
  "tenantId": "452a8f27-8a93-4bf5-bf25-543b69eb3188",
  "workItemID": "99509634-4c88-44b6-9240-1f35316c596b",
  "pageLength": 50
}
```
</details>


<details>  
  
<summary>OrderLine Work item By Id </summary>  

[query](https://data.infohub.shared-services-wdc.np.wce.ibm.com/?query=query%20orderLineWorkitemById(%24tenantId%3A%20String%2C%20%24workItemID%3A%20String%2C%20%24cursorId%3A%20String%2C%20%24pageLength%3A%20Int)%20%7B%0A%20%20orderLineWorkitemById%3A%20businessObjects(simpleFilter%3A%20%7BtenantId%3A%20%24tenantId%2C%20type%3A%20WorkItem%2C%20id%3A%20%24workItemID%7D%2C%20hint%3A%20%7BviewId%3A%20%22graph%22%7D%2C%20cursorParams%3A%20%7Bafter%3A%20%24cursorId%2C%20first%3A%20%24pageLength%7D)%20%7B%0A%20%20%20%20totalCount%0A%20%20%20%20pageInfo%20%7B%0A%20%20%20%20%20%20hasNextPage%0A%20%20%20%20%20%20endCursor%0A%20%20%20%20%7D%0A%20%20%20%20edges%20%7B%0A%20%20%20%20%20%20cursor%0A%20%20%20%20%20%20object%20%7B%0A%20%20%20%20%20%20%20%20...%20on%20WorkItem%20%7B%0A%20%20%20%20%20%20%20%20%20%20id%0A%20%20%20%20%20%20%20%20%20%20tenantId%0A%20%20%20%20%20%20%20%20%20%20type%0A%20%20%20%20%20%20%20%20%20%20businessObject%20%7B%0A%20%20%20%20%20%20%20%20%20%20%20%20...%20on%20OrderLine%20%7B%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20orderLineIdentifier%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20orderLineNumber%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20quantity%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20requestedShipDate%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20plannedShipDate%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20quantityUnits%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20status%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20shipmentStatus%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20createdDate%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20deliveryStatusByDate%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20Origin%3A%20shipFromInstructionLocation%20%7B%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20locationName%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20locationIdentifier%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20Destination%3A%20shipToLocation%20%7B%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20locationName%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20locationIdentifier%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20product%20%7B%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20name%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20partNumber%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20id%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20category%20%7B%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20name%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20localIdentifiers%20%7B%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20name%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20order%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20value%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20order%20%7B%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20orderIdentifier%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20orderStatus%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20id%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20type%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20quantity%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20supplier%3A%20vendor%20%7B%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20id%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20name%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20organizationIdentifier%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20Customer%3A%20buyer%20%7B%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20id%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20name%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20organizationIdentifier%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20deliveryStatus%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%20%20%20%20globalIdentifiers%20%7B%0A%20%20%20%20%20%20%20%20%20%20%20%20name%0A%20%20%20%20%20%20%20%20%20%20%20%20value%0A%20%20%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%20%20%20%20actionDefinition%20%7B%0A%20%20%20%20%20%20%20%20%20%20%20%20id%0A%20%20%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%20%20%20%20additionalInfo%20%7B%0A%20%20%20%20%20%20%20%20%20%20%20%20name%0A%20%20%20%20%20%20%20%20%20%20%20%20value%0A%20%20%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%20%20%20%20sourceId%0A%20%20%20%20%20%20%20%20%20%20sourceType%0A%20%20%20%20%20%20%20%20%20%20status%0A%20%20%20%20%20%20%20%20%20%20userAssigned%0A%20%20%20%20%20%20%20%20%20%20priority%0A%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%7D%0A%20%20%20%20%7D%0A%20%20%7D%0A%7D%0A&operationName=orderLineWorkitemById&variables=%7B%0A%20%20%22tenantId%22%3A%20%22452a8f27-8a93-4bf5-bf25-543b69eb3188%22%2C%0A%20%20%22workItemID%22%3A%20%2299509634-4c88-44b6-9240-1f35316c596b%22%2C%0A%20%20%22pageLength%22%3A%2050%0A%7D)

- GraphQL

```GraphQL
query orderLineWorkitemById($tenantId: String, $workItemID: String, $cursorId: String, $pageLength: Int) {
  orderLineWorkitemById: businessObjects(simpleFilter: {tenantId: $tenantId, type: WorkItem, id: $workItemID}, hint: {viewId: "graph"}, cursorParams: {after: $cursorId, first: $pageLength}) {
    totalCount
    pageInfo {
      hasNextPage
      endCursor
    }
    edges {
      cursor
      object {
        ... on WorkItem {
          id
          tenantId
          type
          businessObject {
            ... on OrderLine {
              orderLineIdentifier
              orderLineNumber
              quantity
              requestedShipDate
              plannedShipDate
              quantityUnits
              status
              shipmentStatus
              createdDate
              deliveryStatusByDate
              Origin: shipFromInstructionLocation {
                locationName
                locationIdentifier
              }
              Destination: shipToLocation {
                locationName
                locationIdentifier
              }
              product {
                name
                partNumber
                id
                category {
                  name
                }
              }
              localIdentifiers {
                name
                order
                value
              }
              order {
                orderIdentifier
                orderStatus
                id
                type
                quantity
                supplier: vendor {
                  id
                  name
                  organizationIdentifier
                }
                Customer: buyer {
                  id
                  name
                  organizationIdentifier
                }
                deliveryStatus
              }
            }
          }
          globalIdentifiers {
            name
            value
          }
          actionDefinition {
            id
          }
          additionalInfo {
            name
            value
          }
          sourceId
          sourceType
          status
          userAssigned
          priority
        }
      }
    }
  }
}

```

- Query Params

```javascript
{
  "tenantId": "452a8f27-8a93-4bf5-bf25-543b69eb3188",
  "workItemID": "99509634-4c88-44b6-9240-1f35316c596b",
  "pageLength": 50
}
```
</details>



<details>  
  
<summary> Order Work Item By Id </summary>  

[query](https://data.infohub.shared-services-wdc.np.wce.ibm.com/?query=query%20orderWorkItemById(%24tenantId%3A%20String%2C%20%24workItemID%3A%20String%2C%20%24cursorId%3A%20String%2C%20%24pageLength%3A%20Int)%20%7B%0A%20%20orderWorkItemById%3A%20businessObjects(simpleFilter%3A%20%7BtenantId%3A%20%24tenantId%2C%20type%3A%20WorkItem%2C%20id%3A%20%24workItemID%7D%2C%20hint%3A%20%7BviewId%3A%20%22graph%22%7D%2C%20cursorParams%3A%20%7Bafter%3A%20%24cursorId%2C%20first%3A%20%24pageLength%7D)%20%7B%0A%20%20%20%20totalCount%0A%20%20%20%20pageInfo%20%7B%0A%20%20%20%20%20%20hasNextPage%0A%20%20%20%20%20%20endCursor%0A%20%20%20%20%7D%0A%20%20%20%20edges%20%7B%0A%20%20%20%20%20%20cursor%0A%20%20%20%20%20%20object%20%7B%0A%20%20%20%20%20%20%20%20...%20on%20WorkItem%20%7B%0A%20%20%20%20%20%20%20%20%20%20id%0A%20%20%20%20%20%20%20%20%20%20tenantId%0A%20%20%20%20%20%20%20%20%20%20type%0A%20%20%20%20%20%20%20%20%20%20businessObject%20%7B%0A%20%20%20%20%20%20%20%20%20%20%20%20...%20on%20Order%20%7B%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20id%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20type%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20orderStatus%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20orderIdentifier%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20localIdentifiers%20%7B%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20name%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20value%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20order%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20supplier%3A%20vendor%20%7B%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20id%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20name%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20organizationIdentifier%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20Customer%3A%20buyer%20%7B%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20id%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20name%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20organizationIdentifier%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20requestedShipDate%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20plannedShipDate%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20deliveryStatus%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20shipmentStatus%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20Origin%3A%20shipFromInstructionLocation%20%7B%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20locationName%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20locationIdentifier%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20Destination%3A%20shipToLocation%20%7B%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20locationName%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20locationIdentifier%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20createdDate%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20orderLines%20%7B%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20edges%20%7B%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20object%20%7B%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20...%20on%20OrderLine%20%7B%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20product%20%7B%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20name%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20value%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20partNumber%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%20%20%20%20globalIdentifiers%20%7B%0A%20%20%20%20%20%20%20%20%20%20%20%20name%0A%20%20%20%20%20%20%20%20%20%20%20%20value%0A%20%20%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%20%20%20%20actionDefinition%20%7B%0A%20%20%20%20%20%20%20%20%20%20%20%20id%0A%20%20%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%20%20%20%20additionalInfo%20%7B%0A%20%20%20%20%20%20%20%20%20%20%20%20name%0A%20%20%20%20%20%20%20%20%20%20%20%20value%0A%20%20%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%20%20%20%20sourceId%0A%20%20%20%20%20%20%20%20%20%20sourceType%0A%20%20%20%20%20%20%20%20%20%20status%0A%20%20%20%20%20%20%20%20%20%20userAssigned%0A%20%20%20%20%20%20%20%20%20%20priority%0A%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%7D%0A%20%20%20%20%7D%0A%20%20%7D%0A%7D%0A&operationName=orderWorkItemById&variables=%7B%0A%20%20%22tenantId%22%3A%20%22452a8f27-8a93-4bf5-bf25-543b69eb3188%22%2C%0A%20%20%22workItemID%22%3A%20%2299509634-4c88-44b6-9240-1f35316c596b%22%2C%0A%20%20%22pageLength%22%3A%2050%0A%7D)

- GraphQL

```GraphQL
query orderWorkItemById($tenantId: String, $workItemID: String, $cursorId: String, $pageLength: Int) {
  orderWorkItemById: businessObjects(simpleFilter: {tenantId: $tenantId, type: WorkItem, id: $workItemID}, hint: {viewId: "graph"}, cursorParams: {after: $cursorId, first: $pageLength}) {
    totalCount
    pageInfo {
      hasNextPage
      endCursor
    }
    edges {
      cursor
      object {
        ... on WorkItem {
          id
          tenantId
          type
          businessObject {
            ... on Order {
              id
              type
              orderStatus
              orderIdentifier
              localIdentifiers {
                name
                value
                order
              }
              supplier: vendor {
                id
                name
                organizationIdentifier
              }
              Customer: buyer {
                id
                name
                organizationIdentifier
              }
              requestedShipDate
              plannedShipDate
              deliveryStatus
              shipmentStatus
              Origin: shipFromInstructionLocation {
                locationName
                locationIdentifier
              }
              Destination: shipToLocation {
                locationName
                locationIdentifier
              }
              createdDate
              orderLines {
                edges {
                  object {
                    ... on OrderLine {
                      product {
                        name
                        value
                        partNumber
                      }
                    }
                  }
                }
              }
            }
          }
          globalIdentifiers {
            name
            value
          }
          actionDefinition {
            id
          }
          additionalInfo {
            name
            value
          }
          sourceId
          sourceType
          status
          userAssigned
          priority
        }
      }
    }
  }
}

```

- Query Params

```javascript
{
  "tenantId": "452a8f27-8a93-4bf5-bf25-543b69eb3188",
  "workItemID": "99509634-4c88-44b6-9240-1f35316c596b",
  "pageLength": 50
}
```
</details>


<details>  
  
<summary> Supply Plan Work Item By Id </summary>  

[query](https://data.infohub.shared-services-wdc.np.wce.ibm.com/?query=query%20supplyPlanWorkItemById(%24tenantId%3A%20String!%2C%20%24workItemID%3A%20String!%2C%20%24cursorId%3A%20String%2C%20%24pageLength%3A%20Int)%20%7B%0A%20%20supplyPlanWorkItemById%3A%20businessObjects(simpleFilter%3A%20%7BtenantId%3A%20%24tenantId%2C%20type%3A%20WorkItem%2C%20id%3A%20%24workItemID%7D%2C%20hint%3A%20%7BviewId%3A%20%22graph%22%7D%2C%20cursorParams%3A%20%7Bafter%3A%20%24cursorId%2C%20first%3A%20%24pageLength%7D)%20%7B%0A%20%20%20%20totalCount%0A%20%20%20%20pageInfo%20%7B%0A%20%20%20%20%20%20hasNextPage%0A%20%20%20%20%20%20endCursor%0A%20%20%20%20%7D%0A%20%20%20%20edges%20%7B%0A%20%20%20%20%20%20cursor%0A%20%20%20%20%20%20object%20%7B%0A%20%20%20%20%20%20%20%20...%20on%20WorkItem%20%7B%0A%20%20%20%20%20%20%20%20%20%20id%0A%20%20%20%20%20%20%20%20%20%20tenantId%0A%20%20%20%20%20%20%20%20%20%20type%0A%20%20%20%20%20%20%20%20%20%20businessObject%20%7B%0A%20%20%20%20%20%20%20%20%20%20%20%20...%20on%20SupplyPlan%20%7B%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20id%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20planType%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20location%20%7B%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20id%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20locationIdentifier%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20product%20%7B%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20id%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20status%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20plannerCode%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20name%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20category%20%7B%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20name%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20planParentType%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20startDate%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20duration%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20quantity%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20quantityUnits%0A%20%20%20%20%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%20%20%20%20globalIdentifiers%20%7B%0A%20%20%20%20%20%20%20%20%20%20%20%20name%0A%20%20%20%20%20%20%20%20%20%20%20%20value%0A%20%20%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%20%20%20%20actionDefinition%20%7B%0A%20%20%20%20%20%20%20%20%20%20%20%20id%0A%20%20%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%20%20%20%20additionalInfo%20%7B%0A%20%20%20%20%20%20%20%20%20%20%20%20name%0A%20%20%20%20%20%20%20%20%20%20%20%20value%0A%20%20%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%20%20%20%20sourceId%0A%20%20%20%20%20%20%20%20%20%20sourceType%0A%20%20%20%20%20%20%20%20%20%20status%0A%20%20%20%20%20%20%20%20%20%20userAssigned%0A%20%20%20%20%20%20%20%20%20%20priority%0A%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%7D%0A%20%20%20%20%7D%0A%20%20%7D%0A%7D%0A&operationName=supplyPlanWorkItemById&variables=%7B%0A%20%20%22tenantId%22%3A%20%22452a8f27-8a93-4bf5-bf25-543b69eb3188%22%2C%0A%20%20%22workItemID%22%3A%20%2299509634-4c88-44b6-9240-1f35316c596b%22%2C%0A%20%20%22pageLength%22%3A%2050%0A%7D)

- GraphQL

```GraphQL

query supplyPlanWorkItemById($tenantId: String!, $workItemID: String!, $cursorId: String, $pageLength: Int) {
  supplyPlanWorkItemById: businessObjects(simpleFilter: {tenantId: $tenantId, type: WorkItem, id: $workItemID}, hint: {viewId: "graph"}, cursorParams: {after: $cursorId, first: $pageLength}) {
    totalCount
    pageInfo {
      hasNextPage
      endCursor
    }
    edges {
      cursor
      object {
        ... on WorkItem {
          id
          tenantId
          type
          businessObject {
            ... on SupplyPlan {
              id
              planType
              location {
                id
                locationIdentifier
              }
              product {
                id
                status
                plannerCode
                name
                category {
                  name
                }
              }
              planParentType
              startDate
              duration
              quantity
              quantityUnits
            }
          }
          globalIdentifiers {
            name
            value
          }
          actionDefinition {
            id
          }
          additionalInfo {
            name
            value
          }
          sourceId
          sourceType
          status
          userAssigned
          priority
        }
      }
    }
  }
}
```

- Query Params

```javascript
{
  "tenantId": "452a8f27-8a93-4bf5-bf25-543b69eb3188",
  "workItemID": "99509634-4c88-44b6-9240-1f35316c596b",
  "pageLength": 50
}
```
</details>


<details>  
  
<summary> Product Work Item By Id </summary>  

[query](https://data.infohub.shared-services-wdc.np.wce.ibm.com/?query=query%20productWorkItemById(%24tenantId%3A%20String!%2C%20%24workItemID%3A%20String!%2C%20%24cursorId%3A%20String%2C%20%24pageLength%3A%20Int)%20%7B%0A%20%20productWorkItemById%3A%20businessObjects(simpleFilter%3A%20%7BtenantId%3A%20%24tenantId%2C%20type%3A%20WorkItem%2C%20id%3A%20%24workItemID%7D%2C%20hint%3A%20%7BviewId%3A%20%22graph%22%7D%2C%20cursorParams%3A%20%7Bafter%3A%20%24cursorId%2C%20first%3A%20%24pageLength%7D)%20%7B%0A%20%20%20%20totalCount%0A%20%20%20%20pageInfo%20%7B%0A%20%20%20%20%20%20hasNextPage%0A%20%20%20%20%20%20endCursor%0A%20%20%20%20%7D%0A%20%20%20%20edges%20%7B%0A%20%20%20%20%20%20cursor%0A%20%20%20%20%20%20object%20%7B%0A%20%20%20%20%20%20%20%20...%20on%20WorkItem%20%7B%0A%20%20%20%20%20%20%20%20%20%20id%0A%20%20%20%20%20%20%20%20%20%20tenantId%0A%20%20%20%20%20%20%20%20%20%20type%0A%20%20%20%20%20%20%20%20%20%20businessObject%20%7B%0A%20%20%20%20%20%20%20%20%20%20%20%20...%20on%20Product%20%7B%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20type%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20id%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20category%20%7B%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20name%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20status%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20value%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20valueCurrency%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20name%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20plannerCode%0A%20%20%20%20%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%20%20%20%20globalIdentifiers%20%7B%0A%20%20%20%20%20%20%20%20%20%20%20%20name%0A%20%20%20%20%20%20%20%20%20%20%20%20value%0A%20%20%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%20%20%20%20actionDefinition%20%7B%0A%20%20%20%20%20%20%20%20%20%20%20%20id%0A%20%20%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%20%20%20%20additionalInfo%20%7B%0A%20%20%20%20%20%20%20%20%20%20%20%20name%0A%20%20%20%20%20%20%20%20%20%20%20%20value%0A%20%20%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%20%20%20%20sourceId%0A%20%20%20%20%20%20%20%20%20%20sourceType%0A%20%20%20%20%20%20%20%20%20%20status%0A%20%20%20%20%20%20%20%20%20%20userAssigned%0A%20%20%20%20%20%20%20%20%20%20priority%0A%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%7D%0A%20%20%20%20%7D%0A%20%20%7D%0A%7D%0A&operationName=productWorkItemById&variables=%7B%0A%20%20%22tenantId%22%3A%20%22452a8f27-8a93-4bf5-bf25-543b69eb3188%22%2C%0A%20%20%22workItemID%22%3A%20%2299509634-4c88-44b6-9240-1f35316c596b%22%2C%0A%20%20%22pageLength%22%3A%2050%0A%7D)

- GraphQL

```GraphQL
query productWorkItemById($tenantId: String!, $workItemID: String!, $cursorId: String, $pageLength: Int) {
  productWorkItemById: businessObjects(simpleFilter: {tenantId: $tenantId, type: WorkItem, id: $workItemID}, hint: {viewId: "graph"}, cursorParams: {after: $cursorId, first: $pageLength}) {
    totalCount
    pageInfo {
      hasNextPage
      endCursor
    }
    edges {
      cursor
      object {
        ... on WorkItem {
          id
          tenantId
          type
          businessObject {
            ... on Product {
              type
              id
              category {
                name
              }
              status
              value
              valueCurrency
              name
              plannerCode
            }
          }
          globalIdentifiers {
            name
            value
          }
          actionDefinition {
            id
          }
          additionalInfo {
            name
            value
          }
          sourceId
          sourceType
          status
          userAssigned
          priority
        }
      }
    }
  }
}

```

- Query Params

```javascript
{
  "tenantId": "452a8f27-8a93-4bf5-bf25-543b69eb3188",
  "workItemID": "99509634-4c88-44b6-9240-1f35316c596b",
  "pageLength": 50
}
```
</details>


<details>  
  
<summary> Organization Work Item By Id </summary>  

[query](https://data.infohub.shared-services-wdc.np.wce.ibm.com/?query=query%20organizationWorkItemById(%24tenantId%3A%20String!%2C%20%24workItemID%3A%20String!%2C%20%24cursorId%3A%20String%2C%20%24pageLength%3A%20Int)%20%7B%0A%20%20organizationWorkItemById%3A%20businessObjects(simpleFilter%3A%20%7BtenantId%3A%20%24tenantId%2C%20type%3A%20WorkItem%2C%20id%3A%20%24workItemID%7D%2C%20hint%3A%20%7BviewId%3A%20%22graph%22%7D%2C%20cursorParams%3A%20%7Bafter%3A%20%24cursorId%2C%20first%3A%20%24pageLength%7D)%20%7B%0A%20%20%20%20totalCount%0A%20%20%20%20pageInfo%20%7B%0A%20%20%20%20%20%20hasNextPage%0A%20%20%20%20%20%20endCursor%0A%20%20%20%20%7D%0A%20%20%20%20edges%20%7B%0A%20%20%20%20%20%20cursor%0A%20%20%20%20%20%20object%20%7B%0A%20%20%20%20%20%20%20%20...%20on%20WorkItem%20%7B%0A%20%20%20%20%20%20%20%20%20%20id%0A%20%20%20%20%20%20%20%20%20%20tenantId%0A%20%20%20%20%20%20%20%20%20%20type%0A%20%20%20%20%20%20%20%20%20%20businessObject%20%7B%0A%20%20%20%20%20%20%20%20%20%20%20%20...%20on%20Organization%20%7B%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20type%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20name%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20id%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20location%20%7B%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20id%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20locationName%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20city%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20stateProvince%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20country%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20address1%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20address2%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20postalCode%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20geo%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20division%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20createReceived%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20referenceReceived%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20updateReceived%0A%20%20%20%20%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%20%20%20%20globalIdentifiers%20%7B%0A%20%20%20%20%20%20%20%20%20%20%20%20name%0A%20%20%20%20%20%20%20%20%20%20%20%20value%0A%20%20%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%20%20%20%20actionDefinition%20%7B%0A%20%20%20%20%20%20%20%20%20%20%20%20id%0A%20%20%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%20%20%20%20additionalInfo%20%7B%0A%20%20%20%20%20%20%20%20%20%20%20%20name%0A%20%20%20%20%20%20%20%20%20%20%20%20value%0A%20%20%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%20%20%20%20sourceId%0A%20%20%20%20%20%20%20%20%20%20sourceType%0A%20%20%20%20%20%20%20%20%20%20status%0A%20%20%20%20%20%20%20%20%20%20userAssigned%0A%20%20%20%20%20%20%20%20%20%20priority%0A%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%7D%0A%20%20%20%20%7D%0A%20%20%7D%0A%7D%0A&operationName=organizationWorkItemById&variables=%7B%0A%20%20%22tenantId%22%3A%20%22452a8f27-8a93-4bf5-bf25-543b69eb3188%22%2C%0A%20%20%22workItemID%22%3A%20%2299509634-4c88-44b6-9240-1f35316c596b%22%2C%0A%20%20%22pageLength%22%3A%2050%0A%7D)

- GraphQL

```GraphQL
query organizationWorkItemById($tenantId: String!, $workItemID: String!, $cursorId: String, $pageLength: Int) {
  organizationWorkItemById: businessObjects(simpleFilter: {tenantId: $tenantId, type: WorkItem, id: $workItemID}, hint: {viewId: "graph"}, cursorParams: {after: $cursorId, first: $pageLength}) {
    totalCount
    pageInfo {
      hasNextPage
      endCursor
    }
    edges {
      cursor
      object {
        ... on WorkItem {
          id
          tenantId
          type
          businessObject {
            ... on Organization {
              type
              name
              id
              location {
                id
                locationName
                city
                stateProvince
                country
                address1
                address2
                postalCode
                geo
              }
              division
              createReceived
              referenceReceived
              updateReceived
            }
          }
          globalIdentifiers {
            name
            value
          }
          actionDefinition {
            id
          }
          additionalInfo {
            name
            value
          }
          sourceId
          sourceType
          status
          userAssigned
          priority
        }
      }
    }
  }
}

```

- Query Params

```javascript
{
  "tenantId": "452a8f27-8a93-4bf5-bf25-543b69eb3188",
  "workItemID": "99509634-4c88-44b6-9240-1f35316c596b",
  "pageLength": 50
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