# Creating a marketplace

The AtomicMarket is designed to not have a centralized entity that receives all the fees. Instead, fees are paid to the marketplaces that facilitate the creation of sales and auctions as well as the marketplaces that facilitate the purchases of sales and the bids for auctions.

## Registering a new marketplace

If you plan to run a marketplace and what to receive these fees, the first step is to call the [regmarket](https://github.com/pinknetworkx/atomicmarket-contract/wiki/Actions#regmarket) action to register a new market. This name can either be your own account name or any 12 character name that is not also used by another account. This is to prevent impersonation.

## Use your marketplace name in actions

The following actions have parameters for the marketplace that facilitates the action:

* [announcesale](https://github.com/pinknetworkx/atomicmarket-contract/wiki/Actions#announcesale)
* [purchasesale](https://github.com/pinknetworkx/atomicmarket-contract/wiki/Actions#purchasesale)
* [announceauct](https://github.com/pinknetworkx/atomicmarket-contract/wiki/Actions#announceauct)
* [auctionbid](https://github.com/pinknetworkx/atomicmarket-contract/wiki/Actions#auctionbid)
* [createbuyo](https://github.com/pinknetworkx/atomicmarket-contract/wiki/Actions#createbuyo)
* [acceptbuyo](https://github.com/pinknetworkx/atomicmarket-contract/wiki/Actions#acceptbuyo)
* [createtbuyo](https://github.com/pinknetworkx/atomicmarket-contract/wiki/Actions#createtbuyo)
* [fulfilltbuyo](https://github.com/pinknetworkx/atomicmarket-contract/wiki/Actions#fulfilltbuyo)

When your marketplace facilitates any of these actions, fill the respective marketplace parameter with the marketplace name you just created.

## Withdraw collected fees

Fees are automatically added to your [balance](https://github.com/pinknetworkx/atomicmarket-contract/wiki/Tables#balances) when a sale listing is purchased and when the seller / creator of an auction claims his tokens. You can then use the [withdraw](https://github.com/pinknetworkx/atomicmarket-contract/wiki/Actions#withdraw) action to withdraw these tokens.
