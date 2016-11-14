![image](https://cloud.githubusercontent.com/assets/1584275/20278313/3903182e-aa72-11e6-9fc0-8e3b3a875c66.png)

##Functional Requirements

The About Modal is a modal that should be shown when 
- the About link in the page navigation list is clicked. 
- it is programmatically opened  (we don't have a use case where this would be triggered other than the About link currently, but it should still work).

Currently, there is no plan to have functionality to open the About modal to a specific tab.

When the About Modal is open, it does not change the address shown in the address bar. 

Opening the About Modal should be recorded in the browser history, so hitting the back button will close it, and then hitting the forward button will open it again.

**The User Page Store Tab should show the following elements:**
- the current value of one Bitcoin in the user's fiat currency.
    - if the user has selected BTC as their currency, the current value element is not shown.
- a tab menu with the following tabs:
    - The Story
    - Contributors
    - Donations
    - Licensing
- clicking each tab will show that tab section, and put an active indicator on the tab element.
- The headline of the currently active tab.
- The version number of the app. It's assumed that the client and server will have the same version number, so only one needs to be displayed.
- A "Check for Update" button. This will activate the update code, and update the app if an update is available. 
- The logo of OpenBazaar, along with the text "OpenBazaar" and some icons. This is visual only, and has no functionality.
- A close button. This will close the modal.

**The tabs have the following elements/functionality:** 

**The Story**
- The headline, "The Story of OpenBazaar". 
- The main text in the modal (content TBD). This will be static formatted HTML text.

**Contributors**
- The headline, "Contributors". 
- The main text area in the modal will have some text, and a list of the contributors to OpenBazaar.
- TBD: whether contributor names should link to their github accounts, or have other github data.

**Donations**
- The headline, "Donations". 
- A QR code for the address to send donations to the OpenBazaar project.
- The same address in plain text.
- Clicking on the address will add it to the user's clipboard.
- A "Copy Address" button. Clicking on it will add the BitCoin address to the user's clipboard.
- A "Open in Wallet" button. Clicking on it will open the transaction in the app's internal wallet.
- A static text area is at the bottom.

**Licensing**
- The headline, "Licensing". 
- The main text in the modal includes the MIT license, and a list of the libraries being used. 
- It would be great if the list of libraries could be populated automatically, from both the server and client. 

##Data

No data is required from the server for this feature.


![image](https://cloud.githubusercontent.com/assets/1584275/20281842/1ec146ee-aa80-11e6-9910-1e17a933c8f0.png)

![image](https://cloud.githubusercontent.com/assets/1584275/20281862/35c871b4-aa80-11e6-9491-0191d0f585f3.png)

![image](https://cloud.githubusercontent.com/assets/1584275/20281803/edc88c78-aa7f-11e6-8636-516746e22504.png)