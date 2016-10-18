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

When shown in the User Page Store tab, the Listing Card should also show:
* if it has free shipping
* if it is pinned
* if it is hidden

Outside the User Page Store tab, the Listing Card should also show:
* the avatar of the seller
* the country the listing ships from, if physical
* the country the listing applies to, if service

Interactive Elements
* The title is clickable, clicking on it will open the Listing Detail modal.
* hovering over the country it ships from should show the name of the country (probably in a tooltip, not determined yet)

## View

The Listing Card should have it's own view. The data for the view should be loaded by the parent view and stored in a collection. Each item in the collection should be used for one Listing Card.

The Listing Card should show any data it is given, it should **not** change it's behavior based context it is appearing in.

## Model

No information yet.

## Template

The Listing Card template should be similar to the User Card template (userShort.html).

## API

No information yet.