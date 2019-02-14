# Server

## walletimport

- feature：import a wallet
- parameters:
  - --seed     seed for a wallet
  - --pwd    password for seed
  - --config   path for config (default is null)
- example：

```
$ gqlc walletimport --seed 1234567890123456789012345678901234567890123456789012345678901234  --password 123456

import seed[1234567890123456789012345678901234567890123456789012345678901234] password[123456] => qlc_3iwi45me3cgo9aza9wx5f7rder37hw11xtc1ek8psqxw5oxb8cujjad6qp9y success
```

## start

- feature：start server
- parameters：
  - --config     path for config file  (default is null)
  - --account   wallet address,if is nil,just run a node
  - -- password   password for wallet
  - -- profile  enable profile
- example：

```shell
$ gqlc --account qlc_3iwi45me3cgo9aza9wx5f7rder37hw11xtc1ek8psqxw5oxb8cujjad6qp9y --password 123456
```



# Client

## blockcount

- feature：returns the total number of blocks in the database
- example：

```shell
$ gqlcc blockcount

total block count is : 15
```

## batchsend

- feature：send transactions from one account to batch  accounts

- parameters：

  - --from     send account private key
  - --to      receive accounts
  - --amount   send amount
  - --token    token name for send action (default is  QLC)
- example：

```shell
$ gqlcc batchsend --from 91487739c1c9735c5ce7e053f54ca7dedd0471d04840b9a8f2b6167242f5286d881777977dd2c5a5781ec9d88902b1fb1b221ef5b098e339d538341ae717a136 --to qlc_3pu4ggyg36nienoa9s9x95a615m1natqcqe7bcrn3t3ckq1srnnkh8q5xst5,qlc_3c6ezoskbkgajq8f89ntcu75fdpcsokscgp9q5cdadndg1ju85fief7rrt11 --amount 100000  --token QLC
```

## balance

- feature：returns balance for accounts
- parameters：
  - --address    address for accounts
- example：

```shell
$ gqlcc balance --address qlc_3p1mnf5w3opm6sf4f9m7faeamks6cdeemx7p63tp4c9z456emzhhb1n9srco,qlc_3nihnp4a5zf5iq9pz54twp1dmksxnouc4i5k4y6f8gbnkc41p1b5ewm3inpw

qlc_3nihnp4a5zf5iq9pz54twp1dmksxnouc4i5k4y6f8gbnkc41p1b5ewm3inpw
        QLC, balance:1000000000, pending:80092600000000
        QN1, balance:60199, pending:0
qlc_3p1mnf5w3opm6sf4f9m7faeamks6cdeemx7p63tp4c9z456emzhhb1n9srco
        QLC, balance:90000000, pending:0
```


## send

- feature：send transaction

- parameters：

  - --from     send account private key
  - --to     receive account
  - --token     token name for send action (default is  QLC)
  - --amount     send amount 


- example：


```shell
$ gqlcc send --from 07543e863bca1e5de656b220c39435b4f6ffe2728bdcb98a22cc959a195b497da88cfd7324c9c88dccd31e9a56ca36aecacd65953ac7b8d4b42e8b7023b30db0 --to qlc_3ajyep41dot83n8ctkis6w6797gn79tsh8iq3bqnrbpj44mqhj95n75cio4h --token QLC --amount 10
```



## performance

- feature：get performance time

- example：

```shell
$ gqlcc performance
```




## tokens
- feature：returns the tokens list for QLCChain
- example：


```shell
$ gqlcc tokens

TokenId:9bf0dd78eb52f56cf698990d7d3e4f0827de858f6bdabc7713c869482abfd914  TokenName:QLC  TokenSymbol:QLC  TotalSupply:60000000000000000  Decimals:8  Owner:qlc_3oftfjxu9x9pcjh1je3xfpikd441w1wo313qjc6ie1es5aobwed5x4pjojic
TokenId:02acb4a0e87c1fdd09b794a317ccaa6eddcb143c5fa0139f6fe145e9d94fcb17  TokenName:QN1  TokenSymbol:QN1  TotalSupply:70000000000000000  Decimals:8  Owner:qlc_1uudbhpenjr1ii3k4ah9kax8f5f1qh3tt9qirjkj9mghew61qkfibw4haxtc
TokenId:3b32f29885c04d9931319a8a564692880f68d1310a4ed527dd65bfd87896e8e4  TokenName:QN2  TokenSymbol:QN2  TotalSupply:50000000000000000  Decimals:8  Owner:qlc_3s1agkbw6osftnodbcu9otawgdhz6q74xzpgsu641qzjgs8qdqfujim3z7ii
```

## version

- feature：returns the version info
- example：


```
$ gqlcc version

build time: 2019-02-14 17:29:45 
version:    0.0.5
hash:       2fd25d2
```



## account

- feature：generate account
- parameters：
  - seed    account seed
  - count   account count
- example：


```shell
$ gqlcc account --seed 1234567890123456789012345678901234567890123456789012345678901234  --count 10
```


## walletcreate

- feature：create a wallet 
- parameters：
  - --password   password for wallet
- example：


```
$ gqlcc walletcreate --password 123456

create wallet: address=>qlc_1xbcufm38if7uoukd8nwfrjw3hbhesp67yfuehq8c3utxdboi8jw3a7q994t, password=>123456 success
```



## wallet changepassword

- feature：change wallet password
- parameters:
  - --account     address for account
  - --newpwd      password for account
  - --newPassword  new password for account
- example：


```shell
$ gqlcc  changepassword --account qlc_3dmpk64gnxq5nnmnwwbns6mismtjs86epunh6ihremz5mjrik5we3wyrjhtj --password 123456 --newPassword 654321 

change password success for account: qlc_3dmpk64gnxq5nnmnwwbns6mismtjs86epunh6ihremz5mjrik5we3wyrjhtj
```



## walletlist

- feature：address list in the wallet
- example：


```
$ gqlcc walletlist

qlc_1zkzrj6ww8qcgo1qzh5p66sakfu8msst9obcckp9t73u4p89q7x37455edej
qlc_3qfusxhkabk7wzfnctungkji8xbkk1wnifuwuuqkr8qqzdjtzuqbafshfbey
qlc_1xbcufm38if7uoukd8nwfrjw3hbhesp67yfuehq8c3utxdboi8jw3a7q994t
```

## walletremove

- feature：remove wallet
- parameters:
  - --account  wallet address
- example：


```
$ gqlcc walletremove --account qlc_13oyjfn6g7z18hsfhwc95ojf75htuc4hmar5qhaqkpd39b7zkn4hkuhst3wu

remove wallet: qlc_13oyjfn6g7z18hsfhwc95ojf75htuc4hmar5qhaqkpd39b7zkn4hkuhst3wu success
```