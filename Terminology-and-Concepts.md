# Overview
1. [Layout template](#Layout-template)
1. [Widget](#Widget)


# Layout Template

To begin development, it is important to know that each page is based off of a layout template. This is a configuration that lives in our backend widget management service (WMS). It specifies such attributes as: 

1. what the id of the page is (_id_)
1. what the page will represent (_type_)
1. in what order the tab will show up (if type is Dashboard - _sequence_)
1. what widgets are included in the dashboard (_widgets_)
1. what widgets will appear on the page (widgets - _enabled_)
1. where those widgets will show up (widgets - _section_)
1. what kind of widget will show up (widgets - _chartType_)
1. in what order those widgets will show up (widgets - _sequence_)
1. if breadcrumb feature will show up (properties - _breadcrumbEnabled_)
1. What the breadcrumb path will be path (properties - _breadcrumbList_)
1. If title feature will be hidden  (properties - _hideTitle_)
1. if timestamp feature will show up (properties - _timestampEnabled_)
1. If the page has accordion sections (_accordions[X]…_) 

 It is important to note that layout templates have different types. These types refer to what kind of page is being shown. Layout templates of type Dashboard will show up as a tab under Dashboards.  


# Widget

Each page is made up of one or more widgets. These widgets display information to the user in a variety of different formats. 


Subscription

Layout

Entitlement