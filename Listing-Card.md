In the User Page Store tab

![image](https://cloud.githubusercontent.com/assets/1584275/19488453/f1642dfc-9534-11e6-9917-6958761a5849.png)

In the Search Results

![image](https://cloud.githubusercontent.com/assets/1584275/19487994/fb939cba-9532-11e6-8bf2-9079a5bd16f3.png)

## Functional Requirements

The Listing Card displays basic information about a listing. It should have the following data:
* the default image of the listing (Small, Medium on retina devices)
* the title of the listing.
* the price of the listing
* the average rating of the listing and the number of total reviews
* if it can ship to one of the user's addresses
* if the Card is a paid placement (ad)
* if the Card is NSFW, and the user has "don't show NSFW" set, the Card should be blurred or not shown (not yet determined)
* if it has free shipping

When shown in the User Page Store tab, the Listing Card should also show:
* if it is pinned
* if it is hidden

Outside the User Page Store tab, the Listing Card should also show:
* the avatar of the seller (Tiny, Small for retina)
* the country the listing ships from, if physical

Interactive Elements
* The title is clickable, clicking on it will open the Listing Detail modal.
* hovering over the country it ships from should show the name of the country (probably in a tooltip, not determined yet)
* hovering over the avatar may load that user's profile and show something similar to a user card (still being determined)

## Data 

The following data is needed for this feature:
* the hash of the Small Image (String)
* the hash of the Medium Image (String)
* the title (String)
* the hash of the full listing (String)
* the price (Number)
* the currency code for the price (String, ex AMERICAN_SAMOA)
* the type of the listing (String UNKNOWN, PHYSICAL_GOOD, DIGITAL_GOOD, SERVICE, CROWD_FUND)
    * UKNOWN and CROWD_FUND are not currently used.
* the average rating (Number)
* the number of total reviews (Number)
* a list of the countries the listing can ship to (Array of Country Codes)
* if this is an ad (Boolean)
* if this is NSFW (Boolean)
* if it has free shipping (Boolean)

When shown in the User Page Store tab:
* if it is pinned (Boolean)
* if it is hidden (Boolean)

Outside the User Page Store tab (Search and Channels)
* the hash of the tiny Avatar
* the hash of the small Avatar
* the country the listing ships from, if physical