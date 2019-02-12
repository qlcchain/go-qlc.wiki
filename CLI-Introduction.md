# Server

## import account

- feature：start server by account and password
- parameters：
  - --address    wallet address
  - --pwd    password for wallet
- example：

```shell
$ go run main.go import account --address qlc_3795sokkrpymntxn3p7s338bd9m5yet7hamdqgkg5is51i4q5enyy65rh67c --pwd 12345
```

## import config

- feature：start server by config file
- parameters：
  - --path     path for config file
- example：

```shell
$ go run main.go import config --path /Users/qlc/GQlcchain/qlc.json
```



# Client

## blockcount

- feature：returns the total number of blocks in the database
- parameters：null
- example：

```shell
$ go run main.go blockcount

total block count is : 15
```

## batchsend

- feature：send transactions from one account to batch  accounts

- parameters：

  - --from     send account private key
  - --to      receive accounts
  - --amount   send amount
  - --token    token hash for send action (default is hash for QLC)
- example：

```shell
$ go run main.go batchsend --from 91487739c1c9735c5ce7e053f54ca7dedd0471d04840b9a8f2b6167242f5286d881777977dd2c5a5781ec9d88902b1fb1b221ef5b098e339d538341ae717a136 --to [qlc_3pu4ggyg36nienoa9s9x95a615m1natqcqe7bcrn3t3ckq1srnnkh8q5xst5,qlc_3c6ezoskbkgajq8f89ntcu75fdpcsokscgp9q5cdadndg1ju85fief7rrt11] --amount 100000  --token 9bf0dd78eb52f56cf698990d7d3e4f0827de858f6bdabc7713c869482abfd914
```



## batchseed

- feature：send batch transactions by batch seeds
- parameters：
  - --count   maxinum transaction count (default 100)  
  - --begin     begin index for seeds  (default 1)
  - --end      end index for seeds (default 10)
  - --path    path for seed file  (default is default dir for QLC)
- example：

```
$ go run main.go batchseed --count 100 --begin 1 --end 100 --path /Users/qlc/GQlcchain/seeds.txt
```



## balance

- feature：returns balance for account
- parameters：
  - --address    address for accounts
- example：

```
$ go run main.go balance --address ["qlc_3nihnp4a5zf5iq9pz54twp1dmksxnouc4i5k4y6f8gbnkc41p1b5ewm3inpw"
,"qlc_3oftfjxu9x9pcjh1je3xfpikd441w1wo313qjc6ie1es5aobwed5x4pjojic"]
```



## send

- feature：send transaction

- parameters：

  - --from     send account
  - --to     receive account
  - --token     token hash for send action (default is hash for QLC)
  - --amount     send amount 
  - --pwd    password for account

- example：

```shell
$ go run main.go send --from qlc_3oftfjxu9x9pcjh1je3xfpikd441w1wo313qjc6ie1es5aobwed5x4pjojic --to qlc_1uxmmpagxqoeupatnj9a9qohtx83ezsrcnzs9znycih5uneeopdqj9s9ct6s --amount 10000 --pwd 123456
```



## performance

- feature：get performance time

- parameters：nil

- example：

```shell
$ go run main.go performance
```




## tokens
- feature：returns the tokens list for QLCChain
- parameters：null
- example：


```
$ go run cmd/main.go tokens

TokenId:9bf0dd78eb52f56cf698990d7d3e4f0827de858f6bdabc7713c869482abfd914  TokenName:QLC  TokenSymbol:QLC  TotalSupply:60000000000000000  Decimals:8  Owner:qlc_3oftfjxu9x9pcjh1je3xfpikd441w1wo313qjc6ie1es5aobwed5x4pjojic
TokenId:02acb4a0e87c1fdd09b794a317ccaa6eddcb143c5fa0139f6fe145e9d94fcb17  TokenName:QN1  TokenSymbol:QN1  TotalSupply:70000000000000000  Decimals:8  Owner:qlc_1uudbhpenjr1ii3k4ah9kax8f5f1qh3tt9qirjkj9mghew61qkfibw4haxtc
TokenId:3b32f29885c04d9931319a8a564692880f68d1310a4ed527dd65bfd87896e8e4  TokenName:QN2  TokenSymbol:QN2  TotalSupply:50000000000000000  Decimals:8  Owner:qlc_3s1agkbw6osftnodbcu9otawgdhz6q74xzpgsu641qzjgs8qdqfujim3z7ii
TokenId:6b50aa569c41d3a4efdfbc2138590fb39c556db4a39deb589c3f8b55530ce074 
```

## version

- feature：returns the version info
- parameters：null
- example：


```
$ go run cmd/main.go version

current version is : 1
```



## account

- feature：generate account
- parameters：
  - seed    account seed
  - count   account count
- example：


```
$ go run cmd/main.go account --seed 1234567890123456789012345678901234567890123456789012345678901234  --count 10
```



## wallet create

- feature：create a wallet 
- parameters：
  - --config   path for config (default is null)
- example：


```
$ go run cmd/main.go wallet create
```



## wallet changepwd

- feature：change wallet password
- parameters:
  - --pwd     password for wallet
  - --newpwd   new password for seed
  - --config   path for config (default is null)
- example：


```
$ go run cmd/main.go wallet changepwd --pwd 123456 --newpwd 654321
```



## wallet import

- feature：import a wallet
- parameters:
  - --seed     seed for a wallet
  - --pwd    password for seed
  - --config   path for config (default is null)
- example：


```
$ go run cmd/main.go wallet import --seed 1234567890123456789012345678901234567890123456789012345678901234  --pwd 123456
```



## wallet list

- feature：address list in the wallet

- parameters:

  - --config   path for config (default is null)
- example：


```
$ go run cmd/main.go wallet list
```

## wallet remove

- feature：remove wallet
- parameters:
  - --config   path for config (default is null)
- example：


```
$ go run cmd/main.go wallet remove
```




