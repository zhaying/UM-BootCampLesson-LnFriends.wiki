# Wallets
This table holds the wallet address of the coins being mined.
ONE Wallets has ONE [Coin]
### [Tables](https://github.com/zhaying/LnFriends/wiki/Tables)

+ Wallets
    - WalletID varchar(150)
    - WalletAddress varchar(150)
    - CoinID varchar(150) FK
    - UserID varchar(150) FK
    - CreatedDate (datetime)
    - LastModifiedDate (datetime)
    - LastModifiedBy (int)
    - Deleted(bit)
