# Sales

There are two kinds of sales.

**Direct sales** list assets for a certain on-chain token, which are subsequently also paid with that token.

**Delphi sales** use the [delphioracle](https://github.com/eostitan/delphioracle) to allow for sales that use a listing price that has a different symbol than the token the sale is actually paid in. An example would be listing a sale for 10.00 USD, but when someone decides to purchase it, it is paid in WAX tokens, which are worth 10.00 USD **at the time of purchase**.

> :warning: If you're planning on developing an interface for the AtomicMarket, please take also take a look at the [Inactive / Invalid Sales](https://github.com/pinknetworkx/atomicmarket-contract/wiki/Sales#inactive--invalid-sales) and the [A note about smart contract sellers](https://github.com/pinknetworkx/atomicmarket-contract/wiki/Sales#a-note-about-smart-contract-sellers) sections.

***

## Direct Sales

### Creating the Sale

First, you need to announce the sale using the [announcesale](https://github.com/pinknetworkx/atomicmarket-contract/wiki/Actions#announcesale) action. Any supported token (found in the [config](https://github.com/pinknetworkx/atomicmarket-contract/wiki/Tables#config)) can be used for the _listing\_price_. For _settlement\_symbol_, you need to use the symbol of the listing price. \
An example would be `listing_price: "10.00000000 WAX" , settlement_symbol: "8,WAX"`

You can sell any number of assets in a single sale. However, all assets need to belong to the same collection, and need to be transferable. Also, the seller needs to own all the assets.

Then, an AtomicAssets offer needs to be created using the [createoffer](https://github.com/pinknetworkx/atomicassets-contract/wiki/Actions#createoffer) action in the AtomicAssets contract. \
This offer needs to be from the **seller** to the **AtomicMarket account** and need to **offer the assets** of the announced sale and **ask for nothing in return**. The **memo** needs to be `sale`.

This offer will only be accepted by the AtomicMarket account when somebody purchases the sale. Therefore, sellers keep ownership of their assets while they are listed for sale.


### Purchasing the Sale

Sales are paid from internal [balance](https://github.com/pinknetworkx/atomicmarket-contract/wiki/Tables#balances) of the buyer. Therefore, the buyer first needs to deposit the necessary tokens ([More Details](https://github.com/pinknetworkx/atomicmarket-contract/wiki/Depositing-&-Withdrawing-tokens)).

After depositing the required tokens, the sale can be purchased using the [purchasesale](https://github.com/pinknetworkx/atomicmarket-contract/wiki/Actions#purchasesale) action. The _intended\_delphi\_median_ is only used for Delphi sales, therefore it needs to be set to 0.

The offer previously created by the seller is then accepted by the AtomicMarket contract, and the assets are consequently transferred to the buyer. The price is deducted from the buyer's balance and the seller / the marketplaces / the collection all have their share of the price added to their balance ([Fee structure](https://github.com/pinknetworkx/atomicmarket-contract/wiki/Fee-Structure)).


***

## Cancelling Sales

Sales can be cancelled using the [cancelsale](https://github.com/pinknetworkx/atomicmarket-contract/wiki/Actions#cancelsale) action.

***

## Delphi Sales

### Creating the Sale

The process for creating a Delphi sale is similar. First, the sale needs to be announced using the [announcesale](https://github.com/pinknetworkx/atomicmarket-contract/wiki/Actions#announcesale) action. The supported pairs for Delphi sales are listed in the _supported\_symbol\_pairs_ field in the [config](https://github.com/pinknetworkx/atomicmarket-contract/wiki/Tables#config). The listing price needs to use the _listing\_symbol_ defined in the pair, and the _settlement\_symbol_ needs to equal the one defined in the pair.

Just like for direct sales, any amount of transferable assets from the same collection can be sold at once.

And just like for direct sales, the seller has to create an AtomicAssets offer, offering the assets with the memo `sale`.


### Purchasing the Sale

After depositing the required tokens (the ones belonging to the _settlement\_symbol_), once again the [purchasesale](https://github.com/pinknetworkx/atomicmarket-contract/wiki/Actions#purchasesale) action needs to be called.

The _intended\_delphi\_median_ parameter now needs to be the [delphioracle](https://github.com/eostitan/delphioracle) median that should be **used for the price calculation**. By supplying this as a parameter (instead of e.g. always using the latest median), you can already calculate how much actual tokens of the _settlement\_symbol_ the purchase will cost at the time of signing the action.

The _datapoints_ table (belonging to the _delphi\_pair\_name_ defined in the used [SYMBOLPAIR](https://github.com/pinknetworkx/atomicmarket-contract/wiki/Custom-Types#symbolpair)) in the [delphioracle](https://github.com/eostitan/delphioracle) smart contract is then checked. **At least one row of that** needs to have the same median as the _intended\_delphi\_median_ parameter.

Assuming there are an adequate number of block producers pushing price data to the [delphioracle](https://github.com/eostitan/delphioracle), this means that the _intended\_delphi\_median_ needs to equal a real median of the last few minutes, thus giving users enough time between creating the transaction and actually signing and broadcasting it, but without opening the door for exploits that try to use old price data.

The final price that needs to be pair (for non-inverted symbol pairs) is: 

```cpp
uint64_t settlement_price_amount = (double) sale_itr->listing_price.amount / (double) intended_delphi_median * pow(
    10,
    pair_itr->quoted_precision + sale_itr->settlement_symbol.precision() - sale_itr->listing_price.symbol.precision()
);

sale_price = asset(settlement_price_amount, sale_itr->settlement_symbol);
```

Just like with direct sales, the offer that the seller previously created is then accepted and the assets are transferred to the buyer. The settlement price is deducted from the buyer's balance and added the seller / marketplaces / collection get their cut of the sale.


***

## Inactive / Invalid Sales

Not all sales in the [sales](https://github.com/pinknetworkx/atomicmarket-contract/wiki/Tables#sales) table can actually be accepted. Inactive and invalid sales should therefore not be displayed by marketplaces, as they would result in an error when attempting to purchase them.

### Inactive Sales

When the _offer\_id_ in the [sales](https://github.com/pinknetworkx/atomicmarket-contract/wiki/Tables#sales) table row is `-1`, no offer for this sale has been created by the seller. Therefore, the AtomicMarket contract can't get ownership of the assets, and the sale is considered **inactive**.

### Inactive Sales

There are two things that can make a sale invalid:

* If the _offer\_id_ stored in the [sales](https://github.com/pinknetworkx/atomicmarket-contract/wiki/Tables#sales) entry of this sale does not exist anymore in the AtomicAssets offers table, that means it was cancelled by the seller. The AtomicMarket therefore can't get ownership of the assets, and the sale is considered **invalid**.
* If the seller does not own all of the assets of the sale, because they transferred it away after announcing the sale, the created offer can not be accepted and the AtomicMarket therefore can't get ownership of the assets, and the sale is considered **invalid**.

Invalid offers can be cancelled using the [cancelsale](https://github.com/pinknetworkx/atomicmarket-contract/wiki/Actions#cancelsale) action without the authorization of the seller. This is meant to be used as a convenience functionality, so that dapps can run scripts off-chain that automatically cancel invalid offers to free the RAM.


***

## A note about smart contract sellers

When a sale listing is purchased, the AtomicAssets offer created by the seller is accepted. This triggers an inline notification to the sender of the offer = the seller. The seller could deploy a smart contract on their account that makes the transaction throw.

An attacker could for example list assets for way below market price, and then make every purchase attempt throw through a smart contract deployed on their account. This is not harmful in and of itself, however it can cause a bad experience for the tricked buyer who probably won't understand why their purchase does not work.

When developing public marketplaces, we therefore advise not to display sales of accounts that have a smart contract deployed, or only display them from trusted smart contract accounts.