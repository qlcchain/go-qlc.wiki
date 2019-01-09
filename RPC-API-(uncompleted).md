# Accounts



## AccountBlockCount

Get number of blocks for a  specific account
Request:  

```json
{
  "jsonrpc": "2.0",
  "id":3,
  "method":"qlcclassic_accountBlockCount",
  "params":  ["qlc_1x8zh6nd55gfaptrqkyecr3ms6mcmidzyb3d16zf9wtiipsjkqiie6saqs1q"]
}
```

Response:  

```json
{
  "jsonrpc": "2.0",
  "id": 3,
  "result":10
}
```



## AccountCreate `m`

Creates a new account, *insert next deterministic key* in wallet

- Parameters
  - `string` walletid
  - `bool` *disables work generation after creating account, or not*

Request:

```json
{
    "jsonrpc": "2.0",
    "id": 3,
    "method": "qlcclassic_accountCreate",
    "params": ["000D1BAEC8EC208142C99059B393051BAC8380F9B5A2E6B2489A277D81789F3F",true]
}
```

Response:  

```json
{
  "jsonrpc": "2.0",
  "id": 3,
  "result":"qlc_1x8zh6nd55gfaptrqkyecr3ms6mcmidzyb3d16zf9wtiipsjkqiie6saqs1q"
}
```

## AccountGet

Get account number for the public key

Request:  

```json
{
  "jsonrpc": "2.0",
  "id":3,
  "method":"qlcclassic_accountGetPublicKey",
  "params":["3068BB1CA04525BB0E416C485FE6A67FD52540227D267CC8B6E8DA958A7FA039"]
}
```

Response:  

```json
{
  "jsonrpc": "2.0",
  "id": 3,
  "result":"qlc_1x8zh6nd55gfaptrqkyecr3ms6mcmidzyb3d16zf9wtiipsjkqiie6saqs1q"
}
```

## AccountHistoryTopn `done`

- if n = -1, return all
- Change blocks are skipped

## AccountInfo `done `

- default
  Returns frontier, open block, change representative block, balance, last modified timestamp from local database & block count for account
- Optional "representative", "weight", "pending"
  Additionally returns representative, voting weight, pending balance for account



## AccountList

Lists all the accounts inside wallet

- Parameters
  - `string` walletid

Request:

```json
{
  "jsonrpc": "2.0",
  "id":3,
  "method":"qlcclassic_accountList",
  "params":["000D1BAEC8EC208142C99059B393051BAC8380F9B5A2E6B2489A277D81789F3F"]
}
```

Response:  

```json
{
  "jsonrpc": "2.0",
  "id": 3,
 "result":["qlc_1x8zh6nd55gfaptrqkyecr3ms6mcmidzyb3d16zf9wtiipsjkqiie6saqs1q","qlc_3ajyep41dot83n8ctkis6w6797gn79tsh8iq3bqnrbpj44mqhj95n75cio4h"]
}
```

## AccountsMove `m`

Moves accounts from *source to wallet*

- Parameters
  - `string` walletid
  - `string` source
  - `array` accounts

Request:

```json
{
    "jsonrpc": "2.0",
    "id": 3,
    "method": "qlcclassic_accountsMove",
    "params": [
"000D1BAEC8EC208142C99059B393051BAC8380F9B5A2E6B2489A277D81789F3F",        "000D1BAEC8EC208142C99059B393051BAC8380F9B5A2E6B2489A277D81789F3F",
 ["qlc_1e5aqegc1jb7qe964u4adzmcezyo6o146zb8hm6dft8tkp79za3sxwjym5rx",
"qlc_3oftfjxu9x9pcjh1je3xfpikd441w1wo313qjc6ie1es5aobwed5x4pjojic"]
 ]
}
```

Response:  

```json
{
  "jsonrpc": "2.0",
  "id": 3,
  "result":1
```

## AccountPublicKey

Get the public key for account

Request:  

```json
{
  "jsonrpc": "2.0",
  "id":3,
  "method":"qlcclassic_accountPublicKey",
  "params":["qlc_1x8zh6nd55gfaptrqkyecr3ms6mcmidzyb3d16zf9wtiipsjkqiie6saqs1q"]
}
```

Response:  

```json
{
  "jsonrpc": "2.0",
  "id": 3,
  "result":"3068BB1CA04525BB0E416C485FE6A67FD52540227D267CC8B6E8DA958A7FA039"
}
```

## AccountRemove

- Parameters
  - `string` walletid
  - `string` address

Request:

```json
{
  "jsonrpc": "2.0",
  "id":3,
  "method":"qlcclassic_accountRemove",
  "params":["000D1BAEC8EC208142C99059B393051BAC8380F9B5A2E6B2489A277D81789F3F", "qlc_39a73oy5ungrhxy5z5oao1xso4zo7dmgpjd4u74xcrx3r1w6rtazuouw6qfi"]
}
```

Response:  

```json
{
  "jsonrpc": "2.0",
  "id": 3,
  "result":1
}
```

## 

## AccountRepresentative

Returns the representative for account

Request:

```json
{
  "jsonrpc": "2.0",
  "id":3,
  "method":"qlcclassic_accountRepresentative",
  "params":["qlc_39a73oy5ungrhxy5z5oao1xso4zo7dmgpjd4u74xcrx3r1w6rtazuouw6qfi"]
}
```

Response:  

```json
{
  "jsonrpc": "2.0",
  "id": 3,
  "result":"qlc_16u1uufyoig8777y6r8iqjtrw8sg8maqrm36zzcm95jmbd9i9aj5i8abr8u5"
}
```

## AccountRepresentativeSet `m`

Sets the representative for account in wallet

- Parameters
  - `string` *walletid*
  - `string` account
  - `string` representative
- Returns
  - `string` block hash

Request:

```json
{
  "jsonrpc": "2.0",
  "id":3,
  "method":"qlcclassic_accountRepresentativeSet",
  "params":["000D1BAEC8EC208142C99059B393051BAC8380F9B5A2E6B2489A277D81789F3F", "qlc_39a73oy5ungrhxy5z5oao1xso4zo7dmgpjd4u74xcrx3r1w6rtazuouw6qfi","qlc_16u1uufyoig8777y6r8iqjtrw8sg8maqrm36zzcm95jmbd9i9aj5i8abr8u5"]
}
```

Response:  

```json
{
  "jsonrpc": "2.0",
  "id": 3,
  "result":"000D1BAEC8EC208142C99059B393051BAC8380F9B5A2E6B2489A277D81789F3F"
}
```

- Optional "work"

Uses work value for block from external source

## AccountWeight

Returns the voting weight for account

Request:  

```json
{
  "jsonrpc": "2.0",
  "id":3,
  "method":"qlcclassic_accountWeight",
  "params":["qlc_1x8zh6nd55gfaptrqkyecr3ms6mcmidzyb3d16zf9wtiipsjkqiie6saqs1q"]
}
```

Response:  

```json
{
  "jsonrpc": "2.0",
  "id": 3,
  "result":1200000
}
```

## AccountsBalances `done`

## AccountsFrontiers`done`

## AccountsCreate



## AccountsPending `done`

- Optional "threshold"

Returns a list of pending block hashes with amount more or equal to threshold

## ValidateAccount `done`

# Blocks

## BlockAccount

Returns the account containing block

Request:
```json
{
  "jsonrpc": "2.0",
  "id":3,
  "method":"qlcclassic_blockAccount",
  "params":["000D1BAEC8EC208142C99059B393051BAC8380F9B5A2E6B2489A277D81789F3F"]
}
```

Response:  

```json
{
  "jsonrpc": "2.0",
  "id": 3,
  "result":"qlc_3e3j5tkog48pnny9dmfzj1r16pg8t1e76dz5tmac6iq689wyjfpi00000000"
}
```

## BlockConfirm `m`
Request confirmation for block from known online representative nodes. Check results with `Confirmation history`

Request:
```json
{
  "jsonrpc": "2.0",
  "id":3,
  "method":"qlcclassic_blockConfirm",
  "params":["000D1BAEC8EC208142C99059B393051BAC8380F9B5A2E6B2489A277D81789F3F"]
}
```

Response:  

```json
{
  "jsonrpc": "2.0",
  "id": 3,
  "result":1
}
```
## BlockCount
Reports the number of blocks in the ledger and unchecked synchronizing blocks

Request:

```json
{
  "jsonrpc": "2.0",
  "id":3,
  "method":"qlcclassic_blockCount",
  "params":["000D1BAEC8EC208142C99059B393051BAC8380F9B5A2E6B2489A277D81789F3F"]
}
```

Response:  

```json
{
    "jsonrpc": "2.0",
    "id": 3,
    "result": {
        "count": 10000,
        "unchecked": 10
    }
}
```

## BlockCountByType


Request:
```json
{
  "jsonrpc": "2.0",
  "id":3,
  "method":"qlcclassic_blockCountByType"
```

Response:  

```json
{
    "jsonrpc": "2.0",
    "id": 3,
    "result": {
        "send": 3000,
        "receive": 2000,
        "open": 10,
        "change": 20
    }
}
```



## Process `done`




# Wallet



## WalletAccountsBalance

Returns how much balance is owned and how many have not yet been received by all accounts in wallet

Request:

```json
{
  "jsonrpc": "2.0",
  "id":3,
  "method":"qlcclassic_walletAccountsBalance",
  "params":["000D1BAEC8EC208142C99059B393051BAC8380F9B5A2E6B2489A277D81789F3F"]
```

Response:  

```json
{
    "jsonrpc": "2.0",
    "id": 3,
    "result": {"qlc_3e3j5tkog48pnny9dmfzj1r16pg8t1e76dz5tmac6iq689wyjfpi00000000": {
            "balance": 10000,
            "pending": 100
        },"qlc_39a73oy5ungrhxy5z5oao1xso4zo7dmgpjd4u74xcrx3r1w6rtazuouw6qfi": {
            "balance": 6000,
            "pending": 10
        }
    }
}
```

- Optional "threshold"



## WalletAddKey `m`

## WalletAddWatchOnlyAccount `m`

## 

## WalletChangePassword

Changes the password for wallet to password

```json
{
  "jsonrpc": "2.0",
  "id":3,
  "method":"qlcclassic_walletFrontiers",
  "params":["000D1BAEC8EC208142C99059B393051BAC8380F9B5A2E6B2489A277D81789F3F","12345"]
```

Response:  

```json
{
  "jsonrpc": "2.0",
  "id": 3,
  "result":1
}
```

## WalletChangeSeed `m`

`enable control required_`

## WalletContains

Check whether wallet contains account

Request:

```json
{
  "jsonrpc": "2.0",
  "id":3,
  "method":"qlcclassic_walletContains",
  "params":["000D1BAEC8EC208142C99059B393051BAC8380F9B5A2E6B2489A277D81789F3F","xrb_3e3j5tkog48pnny9dmfzj1r16pg8t1e76dz5tmac6iq689wyjfpi00000000"]
```

Response:  

```json
{
    "jsonrpc": "2.0",
    "id": 3,
    "result":true
}
```

## WalletCreate `m`

## WalletDestroy

Check whether wallet contains account

Request:

```json
{
  "jsonrpc": "2.0",
  "id":3,
  "method":"qlcclassic_walletDestroy",
  "params":["000D1BAEC8EC208142C99059B393051BAC8380F9B5A2E6B2489A277D81789F3F"]
```

Response:  

```json
{
    "jsonrpc": "2.0",
    "id": 3,
    "result":true
}
```



## WalletExport `m`

## WalletFrontiers

Returns a list of pairs of token hash and block hash representing the head block starting for accounts  from every account in wallet

Request:

```json
{
  "jsonrpc": "2.0",
  "id":3,
  "method":"qlcclassic_walletFrontiers",
  "params":["000D1BAEC8EC208142C99059B393051BAC8380F9B5A2E6B2489A277D81789F3F"]
```

Response:  

```json
{
  "jsonrpc": "2.0",
  "id": 3,
  "result": {
    "qlc_1x8zh6nd55gfaptrqkyecr3ms6mcmidzyb3d16zf9wtiipsjkqiie6saqs1q": {
      "9bf0dd78eb52f56cf698990d7d3e4f0827de858f6bdabc7713c869482abfd914": "d96876af286cf6e45a065a690b5c63f3011dfb13909ad7ac25d400246ac50afb"
    },
    "qlc_3cuo5tmfnarrbq63wa7x4733zgxqqf86camh8otciqzrre4ep88yo674ytax": {
      "9bf0dd78eb52f56cf698990d7d3e4f0827de858f6bdabc7713c869482abfd914": "0f1200c6d9c0f3c3a289ac7ee4c6499171ff318071990c32d58c3d345015ea46"
    }
  }
}
```

## WalletLedger

Returns frontier, open block, change representative block, balance, last modified timestamp from local database & block count for accounts from wallet

- Optional "representative", "weight", "pending"
  Additionally returns representative, voting weight, pending balance for each account
- Optional "modified_since"
  Return only accounts modified in local database after specific timestamp



## WalletLock

Locks wallet

```json
{
  "jsonrpc": "2.0",
  "id":3,
  "method":"qlcclassic_walletPasswordEnter",
  "params":["000D1BAEC8EC208142C99059B393051BAC8380F9B5A2E6B2489A277D81789F3F"]
```

Response:  

```json
{
  "jsonrpc": "2.0",
  "id": 3,
  "result":1
}
```

## WalletLockedCheck

Checks whether wallet is locked

```json
{
  "jsonrpc": "2.0",
  "id":3,
  "method":"qlcclassic_walletPasswordEnter",
  "params":["000D1BAEC8EC208142C99059B393051BAC8380F9B5A2E6B2489A277D81789F3F"]
```

Response:  

```json
{
  "jsonrpc": "2.0",
  "id": 3,
  "result":true
}
```



## WalletPasswordEnter (unlock wallet)

Enters the password in to wallet

```json
{
  "jsonrpc": "2.0",
  "id":3,
  "method":"qlcclassic_walletPasswordEnter",
  "params":["000D1BAEC8EC208142C99059B393051BAC8380F9B5A2E6B2489A277D81789F3F","12345"]
```

Response:  

```json
{
  "jsonrpc": "2.0",
  "id": 3,
  "result":1
}
```



## WalletPending

Returns a list of block hashes which have not yet been received by accounts in this wallet

Request:

```json
{
  "jsonrpc": "2.0",
  "id":3,
  "method":"qlcclassic_walletPending",
  "params":["000D1BAEC8EC208142C99059B393051BAC8380F9B5A2E6B2489A277D81789F3F",1]
}
```

Response:

```json
{
  "jsonrpc": "2.0",
  "id": 3,
  "result": {
    "qlc_3nihnp4a5zf5iq9pz54twp1dmksxnouc4i5k4y6f8gbnkc41p1b5ewm3inpw": [
      {
        "pendingInfo": {
          "source": "qlc_3oftfjxu9x9pcjh1je3xfpikd441w1wo313qjc6ie1es5aobwed5x4pjojic",
          "amount": "1998888",
          "type": "9bf0dd78eb52f56cf698990d7d3e4f0827de858f6bdabc7713c869482abfd914"
        },
        "tokenName": "QLC",
        "hash": "00a88aa88f511bdf7cb73d231692e63e3dd93ee8d1ab530f2293c017cc8a84cf"
      }
    ],
    "qlc_3oftfjxu9x9pcjh1je3xfpikd441w1wo313qjc6ie1es5aobwed5x4pjojic": [
      {
        "pendingInfo": {
          "source": "qlc_3nihnp4a5zf5iq9pz54twp1dmksxnouc4i5k4y6f8gbnkc41p1b5ewm3inpw",
          "amount": "8888",
          "type": "9bf0dd78eb52f56cf698990d7d3e4f0827de858f6bdabc7713c869482abfd914"
        },
        "tokenName": "QLC",
        "hash": "91c7cb2f5f471c1b4eae9790d463c952c33a543f7a7df5a5e3f04a7ce7981642"
      }
    ]
  }
}

```

- Optional "threshold"
  Returns a list of pending block hashes with amount more or equal to threshold
- Optional "source"
  Returns a list of pending block hashes with amount and source accounts



## WalletRepresentative

Returns the default representative for wallet

Request:

```json
{
  "jsonrpc": "2.0",
  "id":3,
  "method":"qlcclassic_walletRepresentative",
  "params":["000D1BAEC8EC208142C99059B393051BAC8380F9B5A2E6B2489A277D81789F3F"]
```

Response:  

```json
{
  "jsonrpc": "2.0",
  "id": 3,
  "result":"qlc_3e3j5tkog48pnny9dmfzj1r16pg8t1e76dz5tmac6iq689wyjfpi00000000"
}
```

## WalletRepresentativeSet

Sets the default representative for wallet


- Parameters
  - `string` walletid
  - `string` account  

Request:

```json
{
  "jsonrpc": "2.0",
  "id":3,
  "method":"qlcclassic_walletRepresentativeSet",
  "params":["000D1BAEC8EC208142C99059B393051BAC8380F9B5A2E6B2489A277D81789F3F","qlc_3e3j5tkog48pnny9dmfzj1r16pg8t1e76dz5tmac6iq689wyjfpi00000000"]
```

Response:  

```json
{
  "jsonrpc": "2.0",
  "id": 3,
  "result":1
} 
```

## WalletRepublish `m`

## WalletTotalBalance


Request:

```json
{
  "jsonrpc": "2.0",
  "id":3,
  "method":"qlcclassic_walletTotalBalance",
  "params":["000D1BAEC8EC208142C99059B393051BAC8380F9B5A2E6B2489A277D81789F3F"]
```

Response:  

```json
{
    "jsonrpc": "2.0",
    "id": 3,
    "result": {
        "balance": "10000",
        "pending": "10000"
    }
}
```

## WalletValidPassword `m`

Checks whether the password entered for wallet is valid `via WalletPasswordEnter? `

```json
{
  "jsonrpc": "2.0",
  "id":3,
  "method":"qlcclassic_walletPasswordEnter",
  "params":["000D1BAEC8EC208142C99059B393051BAC8380F9B5A2E6B2489A277D81789F3F"]
```

Response:  

```json
{
  "jsonrpc": "2.0",
  "id": 3,
  "result":1
}
```


## WalletWorkGet`m`
