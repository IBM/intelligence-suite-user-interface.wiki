![Layout empty state](https://github.com/IBM/intelligence-suite-user-interface/blob/main/images/tutorial_widgetLayoutStates1.png)


Currently 2 different types of states are supported, layout states and widget states. The states follow the guidelines outlined in https://carbondesignsystem.com/patterns/empty-states-pattern/

### State Options

See https://carbondesignsystem.com/patterns/empty-states-pattern/#anatomy

| State | Description |
|-------|-------------|
| title | Describe the issue |
| body  | Explain the next action to populate the space and/or the reason for the issue |
| image | (Optional) A non-interactive image that relates to the situation. Currently supported images can be seen as part of the `imageMap` [here](https://github.ibm.com/SC-Shared-Services/uihub-core-ui/blob/bfc618ca8c7658d4e4e7cbb0c344c3af4ce2b5ea/libs/dashboard/feature-widgets/src/lib/components/widget-wrapper/widget-states/widget-state.component.ts#L31-L37) |


### Implementing states

States can be implemented on a widget or layout by specifying the state properties as part of the widgets `devConfigurations` for a widget or `properties` for a layout following the pattern of
```
state.[state type].[state option]
```
with `"metaInformation": "widgetOption"` for widgets and `"metaInformation": "layoutOption"` for layouts. State options can be seen below.


### Empty State Example
For example, following widget empty state would have this configuration
![Widget empty state](https://github.com/IBM/intelligence-suite-user-interface/blob/main/images/tutorial_widgetLayoutStates2.png)



```
    {
      "name": "state.empty.title",
      "values": ["No data to display"],
      "metaInformation": "widgetOption"
    },
    {
      "name": "state.empty.body",
      "values": ["Wait for a few days after your data is turned on"],
      "metaInformation": "widgetOption"
    },
    {
      "name": "state.empty.image",
      "values": ["dataEmpty"],
      "metaInformation": "widgetOption"
    }
```

### Error State Example
Similarly, for a widget error state we could do the following:
```
    {
      "name": "state.error.title",
      "values": ["An error has occurred"],
      "metaInformation": "widgetOption"
    },
    {
      "name": "state.error.body",
      "values": ["Please contact support for assistance"],
      "metaInformation": "widgetOption"
    },
    {
      "name": "state.empty.image",
      "values": ["systemError"],
      "metaInformation": "widgetOption"
    }
```


# Widget States

Each widget implements its own mechanism for displaying the corresponding states. There is no standard mechanism that all widgets follow in order to determine when to display each corresponding state, since the method by which this would happen is different for each widget.

### Supported states
| State | Description |
|-------|-------------|
| empty | when a widget has no data |
| error | when a failure has occurred |


# Layout States
Layout states are configured based on the state set in the `dashboardContext` state store. 



### Supported states
| State | Description |
|-------|-------------|
| empty | when a widget has no data |
| error | when a failure has occurred |
| configure | when a layout needs additional actions to be performed, ie. apply a filter |


#### empty
The empty state for a layout is currently uses the `totalCount` returned from all widgets in the layout to determine when to enable the state. Since it is not enforced that all widgets _must_ return the `totalCount` as part of their transformation, it is possible to have a scenario where in a layout we have:


- Widget A which returns totalCount of 0
- Widget B which has results, but does not include totalCount as part of the transformation


Where we will show the empty state since all widgets that have totalCount included as part of the transformation is 0.


#### configure

The configure state has additional properties needed in order to determine when a state has been configured. For example determining if filters have been applied
```
    {
      "name": "state.configure.subscription",
      "values": ["hubFilter.appliedFilters"],
      "metaInformation": "layoutOption"
    },
    {
      "name": "state.configure.condition",
      "values": ["no-filters"],
      "metaInformation": "layoutOption"
    },
    {
      "name": "state.configure.eventScope",
      "values": ["configureState"],
      "metaInformation": "layoutOption"
    },
```
