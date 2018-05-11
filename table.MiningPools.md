# MiningPools
This table holds the api data access method to determine coins mined.\
ONE MiningPool has MANY [Coins, Rigs, Wallets]
### [Tables](https://github.com/zhaying/LnFriends/wiki/Tables)

+ MiningPools
    - MiningPoolID varchar(150)
    - MiningPoolName varchar(150)
    - MiningPoolApiUrl varchar(150)
    - RigID varchar(150) FK
    - WalletID varchar(150) FK
    - CoinID varchar(150) FK
    - CreatedDate (datetime)
    - LastModifiedDate (datetime)
    - LastModifiedBy (int)
    - Deleted(bit)
