# Rigs
This table holds the single unit of one computer node that mines a coin.
ONE rig has MANY [Owners,Wallets,Mining Pools,Miners]
### [Tables](https://github.com/zhaying/LnFriends/wiki/Tables)

+ Rigs
    - RigID varchar(150)
    - RigName varchar(150)
    - RigType varchar(50)
    - RigOwners varchar(50) FK
    - RigOperator varchar(50) FK
    - Miners varchar(50) FK
    - MiningPools varchar(50) FK
    - WalletAddresses varchar(50) FK
    - CreatedDate (datetime)
    - LastModifiedDate (datetime)
    - LastModifiedBy (int)
    - Deleted(bit)
