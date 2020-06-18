# Auctions

On top of selling them, the AtomicMarket also allows for auctioning assets.


## Creating an auction

To create an auction, it first has to be announced used the [announceauct](https://github.com/pinknetworkx/atomicmarket-contract/wiki/Actions#announceauct) action. Any supported token (found in the [config](https://github.com/pinknetworkx/atomicmarket-contract/wiki/Tables#config)) can be used for the _starting\_bid_. The duration must be within the limits defined in the [config](https://github.com/pinknetworkx/atomicmarket-contract/wiki/Tables#config).

You can list any number of assets in a single auction. However, all assets need to belong to the same collection, and need to be transferable. Also, the seller / creator needs to own all the assets.

Then, the seller / creator needs to transfer the assets to the AtomicMarket account using the AtomicAssets [transfer](https://github.com/pinknetworkx/atomicassets-contract/wiki/Actions#transfer) action. The memo of the transfer must be `auction`.


## Bidding on an auction

Bids are paid from internal [balance](https://github.com/pinknetworkx/atomicmarket-contract/wiki/Tables#balances) of the buyer. Therefore, the bidder first needs to deposit the necessary tokens ([More Details](https://github.com/pinknetworkx/atomicmarket-contract/wiki/Depositing-&-Withdrawing-tokens)).

After depositing the required tokens, a bid can be placed using the [auctionbid](https://github.com/pinknetworkx/atomicmarket-contract/wiki/Actions#auctionbid) action.

If the auction has no previous bidders (_current\_bidder_ field is empty), the _bid_ must be at least as big as the starting bid (stored in the _current\_bid_ field). \
If the auction has a previous bidder, the _bid_ must be bigger than the previous bid by at least _minimum\_bid\_increase_ (stored in the [config](https://github.com/pinknetworkx/atomicmarket-contract/wiki/Tables#config) singleton). (`new bid >= (1 + minimum_bid_increase) * current_bid`)

If the auction would end in less than _auction\_reset\_duration_ seconds (stored in the [config](https://github.com/pinknetworkx/atomicmarket-contract/wiki/Tables#config) singleton), the auction's end time is set to _auction\_reset\_duration_ seconds in the future. This means that any **last second bids** reset the auction's remaining time to _auction\_reset\_duration_ seconds.

The _bid_ is deducted from the _bidder_'s balance. If there has been a previous bid, the previous bidder's bid is refunded to their balance.


## Claiming a finished auction

### Claim as buyer / highest bidder
The highest bidder can claim the assets won using the [auctionclaimbuy](https://github.com/pinknetworkx/atomicmarket-contract/wiki/Actions#auctclaimbuy) action.

### Claim as seller / creator
The seller / creator of the auction can claim the tokens of the highest bid using the [auctionclaimbuy](https://github.com/pinknetworkx/atomicmarket-contract/wiki/Actions#auctclaimbuy) action. As part of that, the marketplaces and the collection also get their cut ([Fee structure](https://github.com/pinknetworkx/atomicmarket-contract/wiki/Fee-Structure)).

After both the buyer and the seller of an auction claim their part, the auction is erased from the table.


## Cancelling an auction

Auctions can be cancelled using the [cancelauct](https://github.com/pinknetworkx/atomicmarket-contract/wiki/Actions#cancelauct) action, but only if no bid has been placed on it yet. If the seller / creator already transferred their assets to the AtomicMarket account, they are transferred back.


***

## Inactive auctions

When the _assets\_transferred_ field for an auction is `false`, that means that the assets for it have not yet been transferred to the AtomicMarket contract. The auction is therefore considered **inactive** and can not be bid on.