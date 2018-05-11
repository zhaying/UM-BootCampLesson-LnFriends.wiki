# Coins
This table holds the api data for the coin's value against a currency.\
ONE Coin has MANY [Currencies]
### [Tables](https://github.com/zhaying/LnFriends/wiki/Tables)

+ Coins
    - CoinID varchar(150)
    - CoinName varchar(150)
    - CoinSymbol varchar(150)
    - FiateCurrencyID varchar(150) FK
    - CoinPrice varchar(150)
    - CreatedDate (datetime)
    - LastModifiedDate (datetime)
    - LastModifiedBy (int)
    - Deleted(bit)
