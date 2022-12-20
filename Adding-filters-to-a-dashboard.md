# Overview
1. [Add a filter card](https://github.com/IBM/intelligence-suite-user-interface/wiki/Adding-filters-to-a-dashboard#Add-a-filter-card)
1. [Subscribe cards to filter panel](https://github.com/IBM/intelligence-suite-user-interface/wiki/Adding-filters-to-a-dashboard#Subscribe-cards-to-filter-panel)
1. [Configure filters for card panel](https://github.com/IBM/intelligence-suite-user-interface/wiki/Adding-filters-to-a-dashboard#Configure-filters-for-card-panel)
1. [Replacing the current filter card](https://github.com/IBM/intelligence-suite-user-interface/wiki/Adding-filters-to-a-dashboard#Replacing-the-current-filter-card)

# Add a filter card
On the Dashboard builder page, add any card of type filter to the dashboard for the first time. The "Subscribe cards to filter" side panel will then appear. This is because filter cards are handled a bit differently than all other cards so that other cards on the dashboard can respond to filter selections.

# Subscribe cards to filter panel
The "Subscribe cards to filter" panel shows the list of cards currently added to the dashboard and whether or not they are subscribed to the filter. By default, no card is subscribed to the filter. To enable the card to update given a filter selection, you can turn on the toggle for that card then hit the "Configure" button to show the "Configure filters" panel. 

# Configure filters for card panel
The "Configure filters for Card X" (where X is the name of the card) panel shows the different attributes that are associated with the filter card. These are set during the creation of the filter card itself. These attributes show up as filter categories on the filter card itself. If you want the card to update its queries when this filter category is selected, then enable the toggle for the attribute and select which attribute you want to compare to the filter selection.  A card can have multiple queries, in that case, you will have to configure an attribute for each query. The attribute you want to be compared to the filter selection can be searched for in the combobox and selected from the dropdown there. Once the configurations are made, going back to the "Subscribe cards to filter" panel will show those selected filter categories as blue pills. 

# Replacing the current filter card
If you want to replace one filter card with another for a dashboard, you only need to try to add a different filter card to the dashboard. At that time, a prompt will ask you if you truly want to replace the filter. Note, that only one filter card can be added to a dashboard at a time. If you confirm this change, any configurations you had made to the previous filter will be discarded. 