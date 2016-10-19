![image](https://cloud.githubusercontent.com/assets/1584275/19524624/5e854508-95ec-11e6-80fc-6e5b292b628b.png)

## Functional Requirements

The User Page Store Tab is one of the tabs on the User Page. It should be shown when:
* the user clicks on the store tab in the User Page.
* the user enters an address with the store in the route (ie: /guid/store [routing is still being finalized]).
* the user clicks on an internal link with the store in the route.
* the user clicks on an external link with the store in the route.

FOR FURTHER DISCUSSION: Deep linking to filtered experiences

The User Page Store Tab should show the following information:
* the listings within the store, with optional sorting and filters applied. Each listing should be a Listing Card.
* the total number of listings for the selected criteria (filters).

The elements below are interactive:
* the search input
    * the search input allows the user to enter one or more search terms, which filter the list by those terms.
    * search will use title, description.
* the grid/list toggle button will switch the layout of the Listing Cards from a grid to a list of horizontal rows.
    * the wide view only applies when the listings are in grid view.
    * it would be ideal if the last setting for the grid width is saved and applied when the user looks at other User Pages.
* the width toggle button will switch the area that displays the Listing Cards from 950px to 100% of the available width of the window minus the left side controls (shipping, category, etc.) and the chat sidebar.
* the sort by drop down will change the order of the listings when it is selected. The available options are [Price low to high, Price high to low, Name (title) A-Z, Name Z-A, Rating].
* the Shipping/Type section 
    * has a list of all countries.
    * is set to the country in their settings by default.
    * the Shipping section has a checkbox next to the address select list and next to the Free Shipping option. If the checkbox next to the address select list is not selected, the free shipping option should be disabled.
    * if an address is selected and the checkbox next to the address select list is checked, the listings should be filtered by listings that can be shipped to the country of that address.
    * if an address is selected and the checkbox next to the address select list is checked and the free shipping option is checked, the listings should be filtered by listings that have a free shipping option for the country of that address.
* this section has set of type check boxed options (Physical, Digital, Service).
* the Type Section
    * only the types that exist in the listings should be shown.
    * all types are selected by default (All option).
    * if only one type is available this section is grayed out/disabled.
    * if the physical type is unchecked, the Shipping section is grayed out/disabled.
* the Category section
    * is a set of radio buttons that shows a list of all categories within the store.
    * the first option is always All.
    * selecting a category filters the listings by that category.
    * if more than 6 categories exist, the categories beyond 6 are hidden.
    * if more than 6 categories exist, a "more" link is shown, with the number of hidden categories.
    * clicking the more link expands the Category section to show the rest of the categories.
    * the section can expand up to twice it's height, after that it should get a scroll bar.
    * under the current design, there is no limit to the number of categories.
* the Price section (DEFERRED FEATURE - DO NOT BUILD)
    * is a list of options with check boxes
    * checking an option filters the listings by all the options that are checked.
    * clicking "select all" clears the check boxes and removes the Price filter from the listings.
    * how to determine the options for other fiat currencies has not been determined.
* the Rating section
    * is a list of radio buttons that have ratings from 0 and up to 5."
    * zero is the default.
    * selecting one of the options filters the list for listings with that rating or more.

If the user is also the page owner, the following functionality is added:
* the Status section
    * is a set of options that can be turned on and off.
    * the options include:
        * all (default)
        * published
        * draft
        * out of stock
        * other options may be private (to be determined)

## Data
The following data is needed for this feature:

* an array of listing objects (Array of Objects)
    * see the [Listing Card](https://github.com/OpenBazaar/openbazaar-desktop/wiki/Listing-Card) for the data needed for each Listing Card.
