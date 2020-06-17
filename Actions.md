* **Admin actions**
  * [init](https://github.com/pinknetworkx/atomicassets-contracts/wiki/Actions#init)
  * [setminbidinc](https://github.com/pinknetworkx/atomicassets-contracts/wiki/Actions#setminbidinc)
  * [setversion](https://github.com/pinknetworkx/atomicassets-contracts/wiki/Actions#setversion)
  * [addconftoken](https://github.com/pinknetworkx/atomicassets-contracts/wiki/Actions#addconftoken)
  * [adddelphi](https://github.com/pinknetworkx/atomicassets-contracts/wiki/Actions#adddelphi)
  * [setmarketfee](https://github.com/pinknetworkx/atomicassets-contracts/wiki/Actions#setmarketfee)
* **Misc actions**
  * [regmarket](https://github.com/pinknetworkx/atomicassets-contracts/wiki/Actions#regmarket)
  * [withdraw](https://github.com/pinknetworkx/atomicassets-contracts/wiki/Actions#withdraw)


***


# init

### Parameters:
None

### Description:

Initializes the config table if it hasn't been initialized before, otherwise does nothing. Has to be called once after deploying the contract.

### Required Authorization:

**atomicmarket** account.

***

# setminbidinc

### Parameters:

| Type   | Name                 | Description              |
|--------|----------------------|--------------------------|
| double | **minimum_bid_increase** | New minimum bid increase |

### Description:

Set the minimum bid increase that will be stored in the [config](https://github.com/pinknetworkx/atomicmarket-contract/wiki/Tables#config) table.

### Required Authorization:

**atomicmarket** account.

***

# setversion

### Parameters:

| Type   | Name        | Description |
|--------|-------------|-------------|
| string | **new_version** | New version |

### Description:

Updates the version in the [config](https://github.com/pinknetworkx/atomicmarket-contract/wiki/Tables#config) table.

### Required Authorization:

**atomicmarket** account.

***

# addconftoken

### Parameters:

| Type   | Name           | Description                          |
|--------|----------------|--------------------------------------|
| name   | **token_contract** | Contract that the token is stored in |
| symbol | **token_symbol**   | Symbol of the token                  |

### Description:

Adds a new [TOKEN](https://github.com/pinknetworkx/atomicmarket-contract/wiki/Custom-Types#token) to the _supported\_tokens_ vector in the config.

### Required Authorization:

**atomicmarket** account.

***

# adddelphi

### Parameters:

| Type   | Name               | Description                                                 |
|--------|--------------------|-------------------------------------------------------------|
| name   | **delphi_pair_name**   | Name of the pair in the delphioracle account                |
| bool   | **invert_delphi_pair** | If true, the price coming from the delphioracle is inverted |
| symbol | **listing_symbol**     | Symbol that the sales using this pair will be listed for    |
| symbol | **settlement_symbol**  | Symbol that the sales using this pair will be paid in       |

### Description:

Adds a new [SYMBOLPAIR](https://github.com/pinknetworkx/atomicmarket-contract/wiki/Custom-Types#symbolpair) to the _supported\_symbol\_pairs_ vector in the config. See [Sales](https://github.com/pinknetworkx/atomicmarket-contract/wiki/Sales) for more details.

### Required Authorization:

**atomicmarket** account.

***

# setmarketfee

### Parameters:

| Type   | Name             | Description                                                 |
|--------|------------------|-------------------------------------------------------------|
| double | **maker_market_fee** | Fee that the market market of a sale / auction will receive |
| double | **taker_market_fee** | Fee that the market market of a sale / auction will receive |

### Description:

Sets the _maker\_market\_fee_ and _taker\_market\_fee_ values in the config.

### Required Authorization:

**atomicmarket** account.

***

# regmarket

### Parameters:

| Type | Name             | Description                                                           |
|------|------------------|-----------------------------------------------------------------------|
| name | **creator**          | Creator of the marketplace. This account will get any fees generated. |
| name | **marketplace_name** | Name of the marketplace                                               |

### Description:

Creates a new marketplace. See [Creating a marketplace](https://github.com/pinknetworkx/atomicmarket-contract/wiki/Creating-a-marketplace) for more details.

### Required Authorization:

**\<creator\>**

***

# withdraw

### Parameters:

| Type  | Name              | Description                      |
|-------|-------------------|----------------------------------|
| name  | **owner**             | Account to withdraw balance from |
| asset | **token_to_withdraw** | The token and amount to withdraw |

### Description:

Withdraws a token from _owner_'s balance

### Required Authorization:

**\<owner\>**