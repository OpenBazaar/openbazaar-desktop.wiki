![image](https://cloud.githubusercontent.com/assets/1584275/19492904/a3c08034-9546-11e6-9880-d111e419c5a7.png)

## Functional Requirements

The Listing Details view is a modal. It should be created and shown when:
* the user clicks on a Listing Card's listing link in the UserPage Store tab
* the user clicks on a Listing Card's listing link in a Channel
* the user clicks on a Listing Card's listing link in Search Results
* the user enters the address of the listing in the address bar and presses the enter key
* the user clicks on an external link with the address of the listing
* the route for the listing is navigated to for any reason

The Listing Detail modal should show the following information:
* the listing title
* the listing price in the user's chosen currency
* the listing type (physical, digital, service)
* the listing condition
* the item description
* the default image for the listing (Medium, Large for retina screens)
* the other images, if any, for the listing (shown at reduced size, but loaded at Medium/Large size)
* the attachments, if the listing is digital
* shipping information
* the terms and condition
* the return policy
* the average review rating
* the total number of reviews
* whether the listing has free shipping (if physical)
* the reviews
* the tags

The following elements are interactive:
* clicking the Buy Now button will start the purchase flow.
* if the listing has variants, they will be shown as select lists, with the default for each variant selected.
* if variants are out of stock, they are shown, but are grayed out and can not be selected
* if clicked on, the small images for the listing will be shown at a larger size (still being determined)
* the large image can be zoomed (still being determined) 
* the Load More button will load additional reviews when clicked
* the close button closes the modal, per the standard modal behavior

If the user is the owner of the listing:
* an edit button is shown. Clicking on it opens the edit modal for this listing.

## Data
The following data is needed for this feature: 
* the listing title (String)
* the listing price (Number)
* the currency code for the price (String, 3 digit)
* the listing type (String or Number, UNKNOWN [0], PHYSICAL_GOOD[1], DIGITAL_GOOD[2], SERVICE[3], CROWD_FUND [4])
* the listing condition (String?)
* the item description (String)
* the Medium hashes for all the images (String)
* the Large hashes for all the images (String)
* the Original hashes for all the images for zooming (String)
* a list of the attachments (Array of Strings)
* shipping information (Object - details still being determined)
* the terms and condition (String)
* the return policy (String)
* the average review rating (Number)
* the total number of reviews (Number)
* whether the listing has free shipping (Boolean)
* the reviews (details being determined)
* the tags (Array of Strings)
* the details on variants (Array of objects? Each variant needs a group name, variant name, inventory)