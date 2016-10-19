![image](https://cloud.githubusercontent.com/assets/1584275/19524624/5e854508-95ec-11e6-80fc-6e5b292b628b.png)

## Functional Requirements

The User Page Store Tab is one of the tabs on the User Page. It should be shown when:
* the user clicks on the store tab in the User Page.
* the user enters an address with the store in the route (ie: /guid/store [routing is still being finalized]).
* the user clicks on an external link with the store in the route.

The User Page Store Tab should show the following information:
* the listings within the store, with optional sorting and filters applied. Each listing should be a Listing Card.
* the total number of listings for the selected criteria (filters).

The elements below are interactive:
* the search input
    * the search input allows the user to enter one or more search terms. This will use the user's currently selected 3rd party search service to return results that match within the current store.
    * if the user is not using a 3rd party search service, the search input should be disabled.
* the grid/list toggle button will switch the layout of the Listing Cards from a grid to a list of horizontal rows.
* the width toggle button will switch the area that displays the Listing Cards from 950px to 100% of the available width of the window minus the left side controls (shipping, category, etc.) and the chat sidebar.
* the sort by drop down will change the order of the listings when it is selected. The available options are [Price low to high, Price high to low, Name, Rating].
* the Shipping/Type section 
    * this section has set of type check boxed options (Physical, Digital, Service).
    * only the types that exist in the listings should be shown.
    * if the physical type is unchecked, the shipping options are disabled.
    * the Shipping section is pre-populated with the user's default address, if any. 
    * the Shipping section should allow the user to select any of their existing addresses.
    * we may want to add a link to open the Settings modal to add a new address in the Shipping section.
    * the Shipping section has a checkbox next to the address select list and next to the Free Shipping option. If the checkbox next to the address select list is not selected, the free shipping option should be disabled.
    * if an address is selected and the checkbox next to the address select list is checked, the listings should be filtered by listings that can be shipped to the country of that address.
    * if an address is selected and the checkbox next to the address select list is checked and the free shipping option is checked, the listings should be filtered by listings that have a free shipping option for the country of that address.
* the Category section
    * is a set of radio buttons that shows a list of all categories within the store.
    * the first option is always All.
    * selecting a category filters the listings by that category.
    * if more than 6 categories exist, the categories beyond 6 are hidden.
    * if more than 6 categories exist, a "more" link is shown, with the number of hidden categories.
    * clicking the more link expands the Category section to show the rest of the categories.
    * under the current design, there is no limit to the number of categories.
* the Price section
    * is a list of options with check boxes
    * checking an option filters the listings by all the options that are checked.
    * clicking "select all" clears the check boxes and removes the Price filter from the listings.
    * how to determine the options for other fiat currencies has not been determined.
    * THIS SECTION MAY BE REMOVED depending on if we can think of a good way to handle different currencies.
* the Rating section
    * is a list of radio buttons that have ratings from 1 and up to 5.
    * selecting one of the options filters the list for listings with that rating or more.

If the user is also the page owner, the following functionality is added:
* the Status section
    * is a set of options that can be turned on and off.
    * the options include:
        * active
        * inactive
        * out of stock
        * other options may be draft, private (to be determined)

## Data
The following data is needed for this feature:

* an array of listing objects (Array of Objects)
    * see the [Listing Card](https://github.com/OpenBazaar/openbazaar-desktop/wiki/Listing-Card) for the data needed for each Listing Card.
    * some of the functionality may require either the full set of listings, or that information provided separately from the API. That data is:
        * the total number of listings.
        * the categories
        * the types that have at least one listing (physical, digital, service). 
* if search is used, this data may come from the search service instead. 
* filters require either the entire set of data, which is filtered by the client, or the API (either node or search) supports those filters.