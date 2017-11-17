# Introduction

Thanks for being the first to try [Chain Line](https://chainline.co)!

There are three main journeys to go through in the interface. I'll go over what they are here in order to provide a brief overview of what you can do with the app.

I've really tried to make the UI intuitive so there shouldn't be much detail needed in this guide, so I'll keep it simple. Feel free to ask me (@tekn) on Slack if you need to know anything or if I can help with your testing.

I _really_ wanted to make something that regular people could feel comfortable using, so that we can finally find uses for this blockchain thing.

Without further adieu, here is the user guide:

# Concepts

* Demand - A request for a shipment to be made. This could be for a product, a package from a friend, etc. All legal here, though - the courier is well within their rights to reject a shipment if they do not agree to carry it. Their deposit will be refunded to them automatically as it is considered "reserved funds".

* Travel - A record of travel for a courier or shipping company, etc. This essentially records a few pieces of information like dates, their maximum carry space for items, user reputation required of the demand owner in order to make a match, etc.

* Match - The association of a Demand to a Travel, performed automatically by the contract.

* Tracking - You can track either the Demand or Travel mentioned above using the tracking page in the header.

* Reserved Funds - This system can work because funds are reserved in the user's "smart wallet" and are not actually sent to any other party until the transaction has been completed. It does through through the use of a custom verify script that uses an appcall to "ask" the central contract if the user can withdraw gas out.

* Reputation - A user's reputation score, incremented automatically each time they participate in a successful transaction.

# User Journeys

* You are a "demand owner" looking to ship a product from elsewhere to your location.
* You are a courier / traveller who has the capacity to transport those items (they could be an individual or a shipping company).
* You are someone who wants to track one of the above, either a third party or the original creator.

## Journey 1 - Creating a Demand

1. First you'll want to log into or create a wallet. Click the button in the far top right corner and use the options to create one. The wallet is not sent to a server and all processing happens on the front-end.

2. Use the dropdown box on the home page to select the first option, which will take you to the demand creation page.

3. Fill in all of the details on the form. It should be pretty self-explanatory. Any GAS you have to pay to make the creation process go through are explained to you in the UI.

4. When you have created your demand you will be taken to the tracking page for that demand. The tracking page will tell you its status and whether it has been matched. Be sure to write down the "tracking ID" so that you can visit later if you have not been matched with a courier yet.

## Journey 2 - Creating a Travel

1. Log into or create a wallet, same as before.

2. Use the dropdown box on the home page to select the second option OR scroll to the bottom of the page and click the link that reads "Register your travel", which will take you to the travel creation page.

3. Fill out the form shown on that page.

4. You will be taken to the tracking status page after the blockchain invocation has been performed.

## Journey 3 - Tracking

1. Click "Tracking" in the top header bar. You will have to enter the tracking ID given to you when you created your Demand or Travel, and input the same cities you used before again in the popup.

  Alternatively, you can save the URL that it takes you to when the demand or travel is created, and going back to that will take you to the same tracking page you saw before.

# Funds and Withdrawals

You can see the funds you have reserved in the top header after you have logged in. The reserved funds are deducted from your actual balance so you're not seeing the actual balance of your address up there. You can expand that menu to see a readout of the reserved funds and also your reputation score.

You can get this by interacting with the contract directly too, of course, by sending a string arg "wallet_getReservedGasBalance" along with with the script hash in an array.

# Closing remarks

This has been a really interesting challenge, and I really wanted to go all out and make something useful in the sea of exchanges/speculation/etc. There are so many things I've learned along the way and hope to get an article out on Medium as soon as possible and also commit back all of the changes I've made to CoZ/Neo projects locally on my computer but didn't have time to refine into pull requests!

Cheers guys, this has been awesome and I hope you like the idea.

# Other links

* Contracts repo wiki, with more technical information kind of bits (it's a work in progress):

  https://github.com/notatestuser/chainline-contracts-kt/wiki

* Source code documentation - javadoc style

  https://notatestuser.github.io/chainline-contracts-kt/chainline-contracts/chainline.contracts/index.html