# Account

## AccountCreate

Creates a new account by seed and index

- Parameters:
  - `string` : seed
  - `int` : index , it is a  **optional** parameter , if not set,  default  value is 0
- Returns:

  - `Account`   private key and public key for the new account
- Example:

1. if  don't set index 

  Request:  

```json
{
    "jsonrpc": "2.0",
    "id": 3,
    "method": "account_create",
    "params": ["1234567890123456789012345678901234567890123456789012345678901234"]
}
```
Response:  
```json
{
    "jsonrpc": "2.0",
    "id": 3,
    "result": {
        "pubKey": "c39010e6c0a9d53a3e83f3a36970b660257f000ee940648d6cdfbc1d7a932b71",
        "privKey": "f59e77456e068c5e4384776c9a6bbfd774abb7bdd99aa072a3304e40599fd658c39010e6c0a9d53a3e83f3a36970b660257f000ee940648d6cdfbc1d7a932b71"
    }
}
```

2. if set index 

Request:  

```json
{
    "jsonrpc": "2.0",
    "id": 3,
    "method": "account_create",
    "params": ["1234567890123456789012345678901234567890123456789012345678901234",1]
}
```
Response:  

```json
{
    "jsonrpc": "2.0",
    "id": 3,
    "result": {
        "pubKey": "c39010e6c0a9d53a3e83f3a36970b660257f000ee940648d6cdfbc1d7a932b71",
        "privKey": "f59e77456e068c5e4384776c9a6bbfd774abb7bdd99aa072a3304e40599fd658c39010e6c0a9d53a3e83f3a36970b660257f000ee940648d6cdfbc1d7a932b71"
    }
}
```

## AccountForPublicKey

Get account number for the public key

- Parameters:

  - `string` : public key
- Returns:

  - `string` :  address
- Example:

Request:  

```json
{
  "jsonrpc": "2.0",
  "id":3,
  "method":"account_forPublicKey",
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

## AccountPublicKey

Get the public key for the account

- Parameters:
  - `string` : address
- Returns:
  - `string` :  public key
- Example:

Request:  

```json
{
  "jsonrpc": "2.0",
  "id":3,
  "method":"account_publicKey",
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

## AccountValidate

Returns whether the address is valid or not 

- Parameters:
  - `string` : address
- Returns:
   - `bool`   if valid , return `true`, or return `false`

- Example:

Request:

```json
{
  "jsonrpc": "2.0",
  "id":1,
  "method":"account_validate",
  "params":  ["qlc_3nihnp4a5zf5iq9pz54twp1dmksxnouc4i5k4y6f8gbnkc41p1b5ewm3inpw"]
}

```
Response:

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": true
}
```



# Ledger

## AccountBlocksCount

Get number of blocks for a  specific account

- Parameters:
  - `string` : address
- Returns:
  - `int` :10 
- Example:

Request:  

```json
{
  "jsonrpc": "2.0",
  "id":3,
  "method":"ledger_accountBlocksCount",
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

## AccountHistoryTopn 

Returns blocks of the account, blocks count of each token of the account up to n

- Parameters:
  - `string` : address
  - `int`: get the maximum number of blocks,  if set to `-1`,  will list all blocks of this account 
- Returns:
  - `[]APIBlock`  blockinfos
- Example:

Request:

```json
{
  "jsonrpc": "2.0",
  "id":1,
  "method":"ledger_accountHistoryTopn",
  "params":  ["qlc_3gkfq68xh8z53n3afgw4okoyf6rje6niw78pgrd6wts1pm8a9pg1rxnpj5hj",10]
}
```

Response:

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": [
    {
      "token": "9bf0dd78eb52f56cf698990d7d3e4f0827de858f6bdabc7713c869482abfd914",
      "balance": "6000000",
      "link": "0000000000000000000000000000000000000000000000000000000000000000",
      "representative": "qlc_1t7yczfb1dzbsxs4pxis8nhsqwm5w97sstcourfqntiujkt8gnffsc4sry89",
      "type": "State",
      "address": "qlc_1t7yczfb1dzbsxs4pxis8nhsqwm5w97sstcourfqntiujkt8gnffsc4sry89",
      "previous": "4e805af709013d3a35bcb32f22ef9249dcc760ed86c6d7757f16ce96865be317",
      "extra": "0000000000000000000000000000000000000000000000000000000000000000",
      "work": "0000000000ab567f",
      "signature": "37ba87de05d03895fcac296e2739e2f9fb8c612e97f97934271a6c9ef03b306caeb09eea8be4d0a14de6c38f3799efb63e18031a449b6073609db547604b1704",
      "subType": "change",
      "tokenName": "QLC",
      "amount": "0",
      "hash": "203042e945be24f6c177846ad101a3f9e829e7f1d314bad323578508af23dd28"
    },
    {
      "token": "9bf0dd78eb52f56cf698990d7d3e4f0827de858f6bdabc7713c869482abfd914",
      "balance": "3000000",
      "link": "f78f4046f2e8a2c50ea99593509ceadeb2cfe7b8f82921f01fe640cae6d2f2a2",
      "representative": "qlc_1t7yczfb1dzbsxs4pxis8nhsqwm5w97sstcourfqntiujkt8gnffsc4sry89",
      "type": "State",
      "address": "qlc_1t7yczfb1dzbsxs4pxis8nhsqwm5w97sstcourfqntiujkt8gnffsc4sry89",
      "previous": "203042e945be24f6c177846ad101a3f9e829e7f1d314bad323578508af23dd28",
      "extra": "0000000000000000000000000000000000000000000000000000000000000000",
      "work": "000000000113d819",
      "signature": "73613d33e2a911c48841c55956e8fca8da5081cf84411e6935e212a577b7581ee7ed2dafcc72d8a7e1e4992bab2a533c823b92f249a2dfe0b68cf4d1341dd701",
      "subType": "send",
      "tokenName": "QLC",
      "amount": "3000000",
      "hash": "36d5c9447ce1541581a6d35287da17c5736a482d0cff19d500994eb33d99b0d7"
    }
  ]
}
```

## AccountInfo 

Returns account info of the account , include each token in the account

- Parameters:
  - `string` : address
- Returns:
  -  info of the account,  fields mean :
    - `account` :  address of the account
    - `coinBalance` : balance of main token
    - `representative` : representative address of the account
    - `tokens`: each token infos of the account
- Example:

Request:

```json
{
  "jsonrpc": "2.0",
  "id":2,
  "method":"ledger_accountInfo",
  "params":  ["qlc_3nihnp4a5zf5iq9pz54twp1dmksxnouc4i5k4y6f8gbnkc41p1b5ewm3inpw"]
}
```

Response:

```json
{
  "jsonrpc": "2.0",
  "id":2,
  "result": {
    "account": "qlc_3nihnp4a5zf5iq9pz54twp1dmksxnouc4i5k4y6f8gbnkc41p1b5ewm3inpw",
    "coinBalance":"19475014140000000000",
    "representative":"qlc_3b6i3tth3oh7q7odgkgc776fpt9mtyanke9j1ojxrzucerknphoccwaj1txy",
    "tokens": [
      {
        "type": "a1f10a367d7209fb10b0b4f5a75bb40e4020050c9377817ce60c4565e31c05c5",
        "header": "f32d91751e16b84809f8cc29a880be243c536386456cf18d94508666e1847e57",
        "representative": "qlc_3b6i3tth3oh7q7odgkgc776fpt9mtyanke9j1ojxrzucerknphoccwaj1txy",
        "open": "89d52f7fac51192da338fe54c50edd0c116665f8abdf22afb6b9154d0d833e34",
        "balance": "19475014140000000000",
        "account": "qlc_3oftfjxu9x9pcjh1je3xfpikd441w1wo313qjc6ie1es5aobwed5x4pjojic",
        "modified": 1546954201,
        "blockCount": 1,
        "tokenName": "QLC",
        "pending": "221000000000"
      },
      {
        "type": "aa8ea33ff56f274b4b3272793460ca417dfb40910cc2b223dc07b4471c2e61f9",
        "header": "ba2e2b4810b265fcb609449692abbd4280a7a2e0bceee1d1365639a46d1d7ecf",
        "representative": "qlc_1qjsentjtmxyxbo4mpsujrr1mc9gxcsur7dcyfr7pmsw5oqbraak5acc99c7",
        "open": "1406ebe31e2b1a4345931a328d3f484833ca4e8cf289c4293bcc635eb84db40a",
        "balance": "212617611800000000000",
        "account": "qlc_3oftfjxu9x9pcjh1je3xfpikd441w1wo313qjc6ie1es5aobwed5x4pjojic",
        "modified": 1546954201,
        "blockCount": 1,
        "tokenName": "QN2",
        "pending": "120000000000"
      }
    ]
  }
}
```



## AccountRepresentative

Returns the representative for account

- Parameters:
  - `string` : address of the account
- Returns:
  - `string` : address of the representative
- Example:

Request:

```json
{
  "jsonrpc": "2.0",
  "id":3,
  "method":"ledger_accountRepresentative",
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



## AccountVotingWeight

Returns the voting weight for account

- Parameters:
  - `string` : address
- Returns:
  - `int`  the voting weight for account
- Example:

Request:  

```json
{
  "jsonrpc": "2.0",
  "id":3,
  "method":"ledger_accountVotingWeight",
  "params":["qlc_1x8zh6nd55gfaptrqkyecr3ms6mcmidzyb3d16zf9wtiipsjkqiie6saqs1q"]
}
```

Response:  

```json
{
  "jsonrpc": "2.0",
  "id": 3,
  "result":"1200000"
}
```

## AccountsBalances 

Returns how much balance and how many have not yet been received by each address of the accounts list

- Parameters:
  - `[]string` : addresses
- Returns:
  - balance and pending of each token in each account 
- Example:

Request:

```json
{
  "jsonrpc": "2.0",
  "id":1,
  "method":"ledger_accountsBalances",
  "params":  [["qlc_3nihnp4a5zf5iq9pz54twp1dmksxnouc4i5k4y6f8gbnkc41p1b5ewm3inpw"
,"qlc_3oftfjxu9x9pcjh1je3xfpikd441w1wo313qjc6ie1es5aobwed5x4pjojic"]]
}
```

Response:

```json
{
    "jsonrpc": "2.0",
    "id": 1,
    "result": {
        "qlc_3nihnp4a5zf5iq9pz54twp1dmksxnouc4i5k4y6f8gbnkc41p1b5ewm3inpw": {
            "QLC": {
                "balance": "2349912000000000",
                "pending": "1200000"
            },
            "QN1": {
                "balance": "2349912000000000",
                "pending": "1200000"
            }
        },
        "qlc_3oftfjxu9x9pcjh1je3xfpikd441w1wo313qjc6ie1es5aobwed5x4pjojic": {
            "QLC": {
                "balance": "2349912000000000",
                "pending": "1200000"
            },
            "QN1": {
                "balance": "2349912000000000",
                "pending": "1200000"
            }
        }
    }
}
```

## AccountsFrontiers

Returns a list of pairs of token name and block hash representing the head block for each address of the accounts list

- Parameters:
  - `[]string` : addresses
- Returns:
  -  token name and block hash representing the head block for each token in each account
- Example:

Request:

```json
{
  "jsonrpc": "2.0",
  "id":3,
  "method":"ledger_accountsFrontiers",
  "params":  [["qlc_3nihnp4a5zf5iq9pz54twp1dmksxnouc4i5k4y6f8gbnkc41p1b5ewm3inpw"
,"qlc_3oftfjxu9x9pcjh1je3xfpikd441w1wo313qjc6ie1es5aobwed5x4pjojic"]]
}
```

Response:

```json
{
  "jsonrpc": "2.0",
  "id": 3,
  "result": {
    "qlc_1x8zh6nd55gfaptrqkyecr3ms6mcmidzyb3d16zf9wtiipsjkqiie6saqs1q": {
      "QLC": 
        "d96876af286cf6e45a065a690b5c63f3011dfb13909ad7ac25d400246ac50afb"
    },
    "qlc_3cuo5tmfnarrbq63wa7x4733zgxqqf86camh8otciqzrre4ep88yo674ytax": {
      "QN1":
        "0f1200c6d9c0f3c3a289ac7ee4c6499171ff318071990c32d58c3d345015ea46"
    }
  }
}
```



## AccountsPending 

Returns a list of block hashes which have not yet been received by these accounts

- Parameters:
  - `[]string` : addresses
  - `int` : get the maximum number of pending for each address
- Returns:
  - pending info  for each token in each account, means:
    - `tokenName` : name of the token
    - `source` : address of the sender
    - `amount` : amount of transaction
    - `type` : type of the token
    - `hash` : hash of send block 
- Example:

Request:

```json
{
  "jsonrpc": "2.0",
  "id":3,
  "method":"ledger_accountsPending",
  "params":  [["qlc_3nihnp4a5zf5iq9pz54twp1dmksxnouc4i5k4y6f8gbnkc41p1b5ewm3inpw"
,"qlc_3oftfjxu9x9pcjh1je3xfpikd441w1wo313qjc6ie1es5aobwed5x4pjojic"],10]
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
                "tokenName": "QLC",
                "source": "qlc_3oftfjxu9x9pcjh1je3xfpikd441w1wo313qjc6ie1es5aobwed5x4pjojic",
                "amount": "1998888000000000000",
                "type": "9bf0dd78eb52f56cf698990d7d3e4f0827de858f6bdabc7713c869482abfd914",
                "hash": "00a88aa88f511bdf7cb73d231692e63e3dd93ee8d1ab530f2293c017cc8a84cf"
            },
            {
                "tokenName": "QN1",
                "source": "qlc_3oftfjxu9x9pcjh1je3xfpikd441w1wo313qjc6ie1es5aobwed5x4pjojic",
                "amount": "1990000000000000000",
                "type": "9bf0dd78eb52f56cf698990d7d3e4f0827de858f6bdabc7713c869482abfd914",
                "hash": "00a88aa88f511bdf7cb73d231692e63e3dd93ee8d1ab530f2293c017cc8a84cf"
            }
        ],
        "qlc_3oftfjxu9x9pcjh1je3xfpikd441w1wo313qjc6ie1es5aobwed5x4pjojic": [
            {
                "tokenName": "QLC",
                "source": "qlc_3nihnp4a5zf5iq9pz54twp1dmksxnouc4i5k4y6f8gbnkc41p1b5ewm3inpw",
                "amount": "888000000000000",
                "type": "9bf0dd78eb52f56cf698990d7d3e4f0827de858f6bdabc7713c869482abfd914",
                "hash": "91c7cb2f5f471c1b4eae9790d463c952c33a543f7a7df5a5e3f04a7ce7981642"
            }
        ]
    }
}
```



## AccountsCount

Returns the number of accounts in the ledger

- Parameters: `null`
- Returns:
  - `int` :  
- Example:

Request:

```json
{
  "jsonrpc": "2.0",
  "id":2,
  "method":"ledger_accountsCount"
}
```

Response:

```json
{
    "jsonrpc": "2.0",
    "id": 2,
    "result": 110
}
```

## BlockAccount

Returns the account containing block

- Parameters: 
  - `string` : the block hash
- Returns:
  - `string` : address
- Example:

Request:
```json
{
  "jsonrpc": "2.0",
  "id":3,
  "method":"ledger_blockAccount",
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


## BlockHash

Return hash of  the block

- Parameters:
  - `block` : block
- Returns:
  - `string` : hash of the block
- Example:

Request:

```json
{
    "jsonrpc": "2.0",
    "id": 3,
    "method": "ledger_blockHash",
    "params": [
        {
            "token": "9bf0dd78eb52f56cf698990d7d3e4f0827de858f6bdabc7713c869482abfd914",
            "balance": "5966",
            "link": "bf17296341abf560791162b966dec3c111beb0a7caf84d9b0b8acf1845a326a8",
            "representative": "qlc_3oftfjxu9x9pcjh1je3xfpikd441w1wo313qjc6ie1es5aobwed5x4pjojic",
            "type": "State",
            "address": "qlc_3ajyep41dot83n8ctkis6w6797gn79tsh8iq3bqnrbpj44mqhj95n75cio4h",
            "previous": "39836c1fcf9b44118b1d903578cbac385de526ab365cd1b784e76c7d19d9747d",
            "extra": "0000000000000000000000000000000000000000000000000000000000000000",
            "work": "0000000000108fc0",
            "signature": "4a2b581f5137603b46034f39d1cae1b570fc664b837f1ba1b9f5a6b9fb6085006c72933132a0b5bfc01545230ac7bf3ab6998914f6e976bc275f97bc29f1d40d"
        }
    ]
}
```

Response:

```json
{
    "jsonrpc": "2.0",
    "id": 3,
    "result": "7f22b5987e351ce80b62733c3d5faec362662db48911fcfc743e582c3e5ee40c"
}
```

## BlocksCount

Returns the number of blocks (include smartcontrant block) in the ledger and unchecked synchronizing blocks

- Parameters: `null`
- Returns:
  - the number of blocks , means:
    - `count` : the number of blocks , include smartcontrant block
    - `unchecked` the number of unchecked blocks
- Example:

Request:

```json
{
  "jsonrpc": "2.0",
  "id":3,
  "method":"ledger_blocksCount",
}
```

Response:  

```json
{
    "jsonrpc": "2.0",
    "id": 3,
    "result": {
        "count": 10000,
        "unchecked": 100
    }
}
```


## BlocksCountByType

Reports the number of blocks in the ledger by type (send, receive, open, change)

- Parameters: `null`

- Returns:
  - the number of blocks for each type
- Example:

Request:

```json
{
  "jsonrpc": "2.0",
  "id":3,
  "method":"ledger_blocksCountByType"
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



## BlocksInfo 

Return blockinfos by  blocks hash

- Parameters:

  - `[]string` : blocks hash
- Returns:
   - `[]APIBlock`

- Example:

Request:

```json
{
  "jsonrpc": "2.0",
  "id":1,
  "method":"ledger_blocksInfo",
  "params":  [["8c40a31f0bbe9a843155224e20c010d858f4c1745b442bf67b94ff623f02498e","dbe0c5d6331a4f8f08e95169b24e3cbf0d043c3988496d26c5e8653a2020e571"]]
}
```

Response:

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": [
    {
      "token": "9bf0dd78eb52f56cf698990d7d3e4f0827de858f6bdabc7713c869482abfd914",
      "balance": "4000000000000",
      "link": "7d3a38d3f52ab1a3e2e3219bece6acf9f1d71220a4a66e4610f83b5d7e2d5d29",
      "representative": "qlc_1wzkyq3pc4oy6sqbgpekf6jws5ygk3iaanmuic4s1448zeoz885hypprimkk",
      "type": "State",
      "address": "qlc_1wzkyq3pc4oy6sqbgpekf6jws5ygk3iaanmuic4s1448zeoz885hypprimkk",
      "previous": "7f22b5987e351ce80b62733c3d5faec362662db48911fcfc743e582c3e5ee40c",
      "extra": "0000000000000000000000000000000000000000000000000000000000000000",
      "work": "000000000231bcb5",
      "signature": "74445c50533d2cbb93f218fa3c04b2a7d8b9f85dcfa97e6f47ef7bd1d8850a143912a3a7be36ecba0fd1f3ca23d1a3dcf15397588720d096c24155ea403a110a",
      "subType": "send",
      "tokenName": "QLC",
      "amount": "6000000000000000",
      "hash": "3c1253c7c31f94d2de5dfa8639c540e810c1b0d2b6b5e5fcbf04f667ad8dd432"
    },
    {
      "token": "9bf0dd78eb52f56cf698990d7d3e4f0827de858f6bdabc7713c869482abfd914",
      "balance": "6000000000000",
      "link": "0000000000000000000000000000000000000000000000000000000000000000",
      "representative": "qlc_1zbt95bzccojnhjg8aeuxmmcsyhjtwb43b78fs533y3udoz4tqbbfutm4r7q",
      "type": "State",
      "address": "qlc_1zbt95bzccojnhjg8aeuxmmcsyhjtwb43b78fs533y3udoz4tqbbfutm4r7q",
      "previous": "96ca1256926b407a48eb9d45cfb96ed42e264eec78527db77c7bf4fc3815faaf",
      "extra": "0000000000000000000000000000000000000000000000000000000000000000",
      "work": "0000000000447701",
      "signature": "fea7167fbd9e010321463bab89adfb2ddb6adf1a160c2b97d76b3aef2d6ba44db62ac02f6b8bb2891a5c5120508413f20e1c7dec567ea169f3e31934aae4b605",
      "subType": "change",
      "tokenName": "QLC",
      "amount": "0",
      "hash": "35db29e4022cca1416f7b2327e9965d3e399b9f8a9b7bf7b712a0217bc34afc6"
    }
  ]
}
```

## Chain

Returns a consecutive list of block hashes in the account chain starting at block up to count

- Parameters:
  - `string` : block hash
  - `int`: get the maximum number of blocks, if set n to -1,  will list blocks to open block
- Returns:
  - `[]string`  block hashes
- Example:

Request:

```json
{
  "jsonrpc": "2.0",
  "id":1,
  "method":"ledger_chain",
  "params":  ["203042e945be24f6c177846ad101a3f9e829e7f1d314bad323578508af23dd28",2]
}
```

Response:

```json
{
    "jsonrpc": "2.0",
    "id": 1,
    "result": [
        "203042e945be24f6c177846ad101a3f9e829e7f1d314bad323578508af23dd28",
        "35db29e4022cca1416f7b2327e9965d3e399b9f8a9b7bf7b712a0217bc34afc6"
    ]
}
```

## Delegators

Returns a list of pairs of delegator names given account a representative and its balance

- Parameters:
  - `string` : address
- Returns:
  - each delegator and it's balance
- Example:

Request:

```json
{
  "jsonrpc": "2.0",
  "id":1,
  "method":"ledger_delegators",
  "params":  ["qlc_3oftfjxu9x9pcjh1je3xfpikd441w1wo313qjc6ie1es5aobwed5x4pjojic"]
}
```

Response:

```json
{
    "jsonrpc": "2.0",
    "id": 1,
    "result": {
        "qlc_1161bz3drzg37xt7g9gbem6oh1xzmwgh5sh4eacgxkf5ueeyarxbo1fbteey": "1500000000",
        "qlc_11c1qw1u3fmjyhjbmfq5r7hr1q87wgtwzo1fso81eo9rccatq47gkjodgwsj": "10000000",
        "qlc_11eff13siqpwnuyiatpnopwpghn1cys9yrk9yiacxoy5e3ezpzgscbnfpwqx": "20000000000"
    }
}
```

## DelegatorsCount

Get number of delegators for a specific representative account

- Parameters:
  - `string` : address
- Returns:
  - `int` :   number of delegators  for the account
- Example:

Request:

```json
{
  "jsonrpc": "2.0",
  "id":1,
  "method":"ledger_delegatorsCount",
  "params":  ["qlc_3oftfjxu9x9pcjh1je3xfpikd441w1wo313qjc6ie1es5aobwed5x4pjojic"]
}
```

Response:

```json
{
    "jsonrpc": "2.0",
    "id": 1,
    "result":3
}
```

## GenerateSendBlock

Returns send block by send parameter and private key

- Parameters:
  - `sendPara` : send info for the block
  - `string`: private key  
- Returns:
  - `stateblock`  send block 
- Example:

Request:

```json
{
    "jsonrpc": "2.0",
    "id": 2,
    "method": "ledger_generateSendBlock",
    "params": [
        {
            "send": "qlc_3s1agkbw6osftnodbcu9otawgdhz6q74xzpgsu641qzjgs8qdqfujim3z7ii",
            "tokenName": "QLC",
            "to": "qlc_1uudbhpenjr1ii3k4ah9kax8f5f1qh3tt9qirjkj9mghew61qkfibw4haxtc",
            "amount": "10000000000000000"
        },
"f59e77456e068c5e4384776c9a6bbfd774abb7bdd99aa072a3304e40599fd658c39010e6c0a9d53a3e83f3a36970b660257f000ee940648d6cdfbc1d7a932b71"
    ]
}
```

Response:

```json
{
    "jsonrpc": "2.0",
    "id": 2,
    "result": {
        "token": "9bf0dd78eb52f56cf698990d7d3e4f0827de858f6bdabc7713c869482abfd914",
        "balance": "4000000",
        "link": "7d3a38d3f52ab1a3e2e3219bece6acf9f1d71220a4a66e4610f83b5d7e2d5d29",
        "representative": "qlc_1wzkyq3pc4oy6sqbgpekf6jws5ygk3iaanmuic4s1448zeoz885hypprimkk",
        "type": "State",
        "address": "qlc_3s1agkbw6osftnodbcu9otawgdhz6q74xzpgsu641qzjgs8qdqfujim3z7ii",
        "previous": "7f22b5987e351ce80b62733c3d5faec362662db48911fcfc743e582c3e5ee40c",
        "extra": "0000000000000000000000000000000000000000000000000000000000000000",
        "work": "000000000231bcb5",
        "signature": "74445c50533d2cbb93f218fa3c04b2a7d8b9f85dcfa97e6f47ef7bd1d8850a143912a3a7be36ecba0fd1f3ca23d1a3dcf15397588720d096c24155ea403a110a"
    }
}
```



## GenerateReceiveBlock

Returns receive block by send block and private key

- Parameters:
  - `stateblock` :  send block
  - `string`: private key  
- Returns:
  - `stateblock`  receive block 
- Example:

Request:

```json
{
    "jsonrpc": "2.0",
    "id": 3,
    "method": "ledger_generateReceiveBlock",
    "params": [
        {
            "token": "9bf0dd78eb52f56cf698990d7d3e4f0827de858f6bdabc7713c869482abfd914",
            "balance": "5966",
            "link": "bf17296341abf560791162b966dec3c111beb0a7caf84d9b0b8acf1845a326a8",
            "representative": "qlc_3oftfjxu9x9pcjh1je3xfpikd441w1wo313qjc6ie1es5aobwed5x4pjojic",
            "type": "State",
            "address": "qlc_3ajyep41dot83n8ctkis6w6797gn79tsh8iq3bqnrbpj44mqhj95n75cio4h",
            "previous": "39836c1fcf9b44118b1d903578cbac385de526ab365cd1b784e76c7d19d9747d",
            "extra": "0000000000000000000000000000000000000000000000000000000000000000",
            "work": "0000000000108fc0",
            "signature": "4a2b581f5137603b46034f39d1cae1b570fc664b837f1ba1b9f5a6b9fb6085006c72933132a0b5bfc01545230ac7bf3ab6998914f6e976bc275f97bc29f1d40d"
        },
    "f59e77456e068c5e4384776c9a6bbfd774abb7bdd99aa072a3304e40599fd658c39010e6c0a9d53a3e83f3a36970b660257f000ee940648d6cdfbc1d7a932b71"
    ]
}
```

Response:

```json
{
    "jsonrpc": "2.0",
    "id": 2,
    "result": {
        "token": "9bf0dd78eb52f56cf698990d7d3e4f0827de858f6bdabc7713c869482abfd914",
        "balance": "4000000",
        "link": "7d3a38d3f52ab1a3e2e3219bece6acf9f1d71220a4a66e4610f83b5d7e2d5d29",
        "representative": "qlc_1wzkyq3pc4oy6sqbgpekf6jws5ygk3iaanmuic4s1448zeoz885hypprimkk",
        "type": "State",
        "address": "qlc_3s1agkbw6osftnodbcu9otawgdhz6q74xzpgsu641qzjgs8qdqfujim3z7ii",
        "previous": "7f22b5987e351ce80b62733c3d5faec362662db48911fcfc743e582c3e5ee40c",
        "extra": "0000000000000000000000000000000000000000000000000000000000000000",
        "work": "000000000231bcb5",
        "signature": "74445c50533d2cbb93f218fa3c04b2a7d8b9f85dcfa97e6f47ef7bd1d8850a143912a3a7be36ecba0fd1f3ca23d1a3dcf15397588720d096c24155ea403a110a"
    }
}
```



## GenerateChangeBlock

Returns change block by send block and private key

- Parameters:
  - `string` : address  
  - `string` : address  
  - `string`: private key  
- Returns:
  - `stateblock`  change block 
- Example:

Request:

```json
{
    "jsonrpc": "2.0",
    "id": 2,
    "method": "ledger_generateChangeBlock",
    "params": [
        "qlc_3s1agkbw6osftnodbcu9otawgdhz6q74xzpgsu641qzjgs8qdqfujim3z7ii",
        "qlc_1uudbhpenjr1ii3k4ah9kax8f5f1qh3tt9qirjkj9mghew61qkfibw4haxtc",
        "f59e77456e068c5e4384776c9a6bbfd774abb7bdd99aa072a3304e40599fd658c39010e6c0a9d53a3e83f3a36970b660257f000ee940648d6cdfbc1d7a932b71"
    ]
}
```

Response:

```json
{
    "jsonrpc": "2.0",
    "id": 2,
    "result": {
        "token": "9bf0dd78eb52f56cf698990d7d3e4f0827de858f6bdabc7713c869482abfd914",
        "balance": "4000000",
        "link": "0000000000000000000000000000000000000000000000000000000000000000",
        "representative": "qlc_1wzkyq3pc4oy6sqbgpekf6jws5ygk3iaanmuic4s1448zeoz885hypprimkk",
        "type": "State",
        "address": "qlc_3s1agkbw6osftnodbcu9otawgdhz6q74xzpgsu641qzjgs8qdqfujim3z7ii",
        "previous": "7f22b5987e351ce80b62733c3d5faec362662db48911fcfc743e582c3e5ee40c",
        "extra": "0000000000000000000000000000000000000000000000000000000000000000",
        "work": "000000000231bcb5",
        "signature": "74445c50533d2cbb93f218fa3c04b2a7d8b9f85dcfa97e6f47ef7bd1d8850a143912a3a7be36ecba0fd1f3ca23d1a3dcf15397588720d096c24155ea403a110a"
    }
}
```

## Process 

check block and ledger process by the block

- Parameters:
  - `stateblock` : the block base info
- Returns:
   - `string` : hash of the block

- Example:

Request:

```json
{
    "jsonrpc": "2.0",
    "id": 3,
    "method": "ledger_process",
    "params": [
        {
            "token": "9bf0dd78eb52f56cf698990d7d3e4f0827de858f6bdabc7713c869482abfd914",
            "balance": "5966",
            "link": "bf17296341abf560791162b966dec3c111beb0a7caf84d9b0b8acf1845a326a8",
            "representative": "qlc_3oftfjxu9x9pcjh1je3xfpikd441w1wo313qjc6ie1es5aobwed5x4pjojic",
            "type": "State",
            "address": "qlc_3ajyep41dot83n8ctkis6w6797gn79tsh8iq3bqnrbpj44mqhj95n75cio4h",
            "previous": "39836c1fcf9b44118b1d903578cbac385de526ab365cd1b784e76c7d19d9747d",
            "extra": "0000000000000000000000000000000000000000000000000000000000000000",
            "work": "0000000000108fc0",
            "signature": "4a2b581f5137603b46034f39d1cae1b570fc664b837f1ba1b9f5a6b9fb6085006c72933132a0b5bfc01545230ac7bf3ab6998914f6e976bc275f97bc29f1d40d"
        }
    ]
}
```
Response:

```json
{
  "jsonrpc": "2.0",
  "id": 3,
  "result": "7f22b5987e351ce80b62733c3d5faec362662db48911fcfc743e582c3e5ee40c"
}
```

## Representatives

Returns a list of pairs of representative and its voting weight

- Parameters: 
  - `bool` : sorting, it is a `optional` parameter, if not set  or set `false`, will return representatives randomly, if set `true`,  will sorting represetntative balance in descending order
- Returns:
  - each representative and its voting weight
- Example:

1. if don't set sorting

Request:

```json
{
  "jsonrpc": "2.0",
  "id":2,
  "method":"ledger_representatives",
  "params": []
}
```

Response:

```json
{
  "jsonrpc": "2.0",
  "id": 18,
  "result": [
    {
      "address": "qlc_15ouo5bij3yrcszfwhwptczk9ghf744ii3z7qis7rn1dpfs97bacito63gae",
      "balance": "7000000"
    },
    {
      "address": "qlc_3nihnp4a5zf5iq9pz54twp1dmksxnouc4i5k4y6f8gbnkc41p1b5ewm3inpw",
      "balance": "1000000000300"
    },
    {
      "address": "qlc_3oftfjxu9x9pcjh1je3xfpikd441w1wo313qjc6ie1es5aobwed5x4pjojic",
      "balance": "10000000020"
    }
  ]
}
```

2. if set sorting

Request:

```json
{
  "jsonrpc": "2.0",
  "id":2,
  "method":"ledger_representatives",
  "params": [true]
}
```

Response:

```json
{
  "jsonrpc": "2.0",
  "id": 18,
  "result": [
    {
      "address": "qlc_3nihnp4a5zf5iq9pz54twp1dmksxnouc4i5k4y6f8gbnkc41p1b5ewm3inpw",
      "balance": "1000000000300"
    },
    {
      "address": "qlc_3pu4ggyg36nienoa9s9x95a615m1natqcqe7bcrn3t3ckq1srnnkh8q5xst5",
      "balance": "20000000001"
    },
    {
      "address": "qlc_3oftfjxu9x9pcjh1je3xfpikd441w1wo313qjc6ie1es5aobwed5x4pjojic",
      "balance": "10000000020"
    }
  ]
}
```

## Tokens 

Return all the smart contrant tokens 

- Parameters: `null`
- Returns:
  - `[]TokenInfo` :   the tokens info
- Example:

Request:

```json
{
  "jsonrpc": "2.0",
  "id":1,
  "method":"ledger_tokens"
}

```

Response:

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": [
    {
      "tokenId": "9bf0dd78eb52f56cf698990d7d3e4f0827de858f6bdabc7713c869482abfd914",
      "tokenName": "QLC",
      "tokenSymbol": "qlc",
      "totalSupply": "60000000000000000",
      "decimals": 8,
      "owner": "qlc_3oftfjxu9x9pcjh1je3xfpikd441w1wo313qjc6ie1es5aobwed5x4pjojic"
    },
    {
      "tokenId": "02acb4a0e87c1fdd09b794a317ccaa6eddcb143c5fa0139f6fe145e9d94fcb17",
      "tokenName": "QN1",
      "tokenSymbol": "qn1",
      "totalSupply": "70000000000000000",
      "decimals": 8,
      "owner": "qlc_1uudbhpenjr1ii3k4ah9kax8f5f1qh3tt9qirjkj9mghew61qkfibw4haxtc"
    },
    {
      "tokenId": "3b32f29885c04d9931319a8a564692880f68d1310a4ed527dd65bfd87896e8e4",
      "tokenName": "QN2",
      "tokenSymbol": "qn2",
      "totalSupply": "50000000000000000",
      "decimals": 8,
      "owner": "qlc_3s1agkbw6osftnodbcu9otawgdhz6q74xzpgsu641qzjgs8qdqfujim3z7ii"
    }
  ]
}
```



## TransactionsCount
Reports the number of blocks ( not include smartcontrant block) in the ledger and unchecked synchronizing blocks

- Parameters: `null`
- Returns:
  -  the number of blocks ,  means:
    - `count` : the number of blocks , not include smartcontrant block
    - `unchecked` the number of unchecked blocks
- Example:

Request:

```json
{
  "jsonrpc": "2.0",
  "id":3,
  "method":"ledger_transactionsCount",
}
```

Response:  

```json
{
    "jsonrpc": "2.0",
    "id": 3,
    "result": {
        "count": 9000,
        "unchecked": 100
    }
}
```




# Wallet



## GetBalances

Returns balance  for each token of the wallet 

- Parameters: 
  - `string` : master address of the wallet
  - `string` : passphrase  
- Returns:
  - balance of each token in the wallet
- Example:

Request:

```json
{
    "jsonrpc": "2.0",
    "id": 2,
    "method": "wallet_getBalances",
}
```

Response:

```json
{
    "jsonrpc": "2.0",
    "id": 1,
    "result": {
        "QLC": "234000000000000000000",
        "QN1": "234991200",
        "QN2": "23499001200"
    }
}
```



## GetRawKey

Returns raw key (public key and private key)  for a address

- Parameters: 
  - `string` : address
  - `string` : passphrase  
- Returns:
  - private key and public key for the address
- Example:

Request:

```json
{
    "jsonrpc": "2.0",
    "id": 2,
    "method": "wallet_getRawKey",
    "params": ["qlc_3s1agkbw6osftnodbcu9otawgdhz6q74xzpgsu641qzjgs8qdqfujim3z7ii","ge#QWDdsf123"]
}
```

Response:

```json
{
    "jsonrpc": "2.0",
    "id": 3,
    "result": {
        "pubKey": "c39010e6c0a9d53a3e83f3a36970b660257f000ee940648d6cdfbc1d7a932b71",
        "privKey": "f59e77456e068c5e4384776c9a6bbfd774abb7bdd99aa072a3304e40599fd658c39010e6c0a9d53a3e83f3a36970b660257f000ee940648d6cdfbc1d7a932b71"
    }
}
```

## NewSeed

Generate new seed

- Parameters: `null`
- Returns:
  - `string` hex string for seed 
- Example:

Request:

```json
{
    "jsonrpc": "2.0",
    "id": 2,
    "method": "wallet_newSeed",
}
```

Response:

```json
{
    "jsonrpc": "2.0",
    "id": 2,
    "result": "1234567890123456789012345678901234567890123456789012345678901234"
}
```

## NewWallet

Create new wallet and Returns the master address

- Parameters: 
  - `string` : passphrase
  - `string` : hex string for seed , it is a **optional** parameter, if not set, will create seed randomly
- Returns:
  - `Address` : master address of  the wallet
- Example

1. if don't set seed 

Request:

```json
{
    "jsonrpc": "2.0",
    "id": 2,
    "method": "wallet_newWallet",
    "params": ["fgeQW#1234"]
}
```

Response:

```json
{
    "jsonrpc": "2.0",
    "id": 2,
    "result": "qlc_3s1agkbw6osftnodbcu9otawgdhz6q74xzpgsu641qzjgs8qdqfujim3z7ii"
}
```

2. if set seed 

Request:

```json
{
    "jsonrpc": "2.0",
    "id": 2,
    "method": "wallet_newWallet",
    "params": ["fgeQW#1234","1234567890123456789012345678901234567890123456789012345678901234"]
}
```

Response:

```json
{
    "jsonrpc": "2.0",
    "id": 2,
    "result": "qlc_3s1agkbw6osftnodbcu9otawgdhz6q74xzpgsu641qzjgs8qdqfujim3z7ii"
}
```



# Net

## OnlineRepresentatives 

Returns  online representative accounts that have voted recently 

- Parameters: `null`
- Returns:
  - `[]Address` :   addresses
- Example:

Request:

```json
{
  "jsonrpc": "2.0",
  "id":2,
  "method":"net_onlineRepresentatives"
}
```

Response:

```json
{
  "jsonrpc": "2.0",
  "id": 2,
  "result": ["qlc_3s1agkbw6osftnodbcu9otawgdhz6q74xzpgsu641qzjgs8qdqfujim3z7ii","qlc_3oftfjxu9x9pcjh1je3xfpikd441w1wo313qjc6ie1es5aobwed5x4pjojic"]
}
```



# Util

## Decrypt

Decrypt the  cryptograph string by passphrase

- Parameters:
  - `string` : cryptograph , encoded by base64
  - `string ` : passphrase
- Returns:
  - `string` : raw data

- Example:

Request:

```json
{
  "jsonrpc": "2.0",
  "id":2,
  "method":"util_decrypt",
  "params":  ["p7zCeF6TImaZYYCHUoxPvImQ/CR/EnQ+KpyuqFkHVqA=","98qUb5Ud"]
}
```

Response:

```json
{
  "jsonrpc": "2.0",
  "id":2,
  "result":"a7bcc2785e93226699618087528c4fbc8990fc247f12743e2a9caea8590756a0"
```

## Encrypt

Encrypt encrypt raw data by passphrase

- Parameters:
  - `string` : raw data
  - `string` : passphrase
- Returns:
  - `string`:  cryptograph , encoded by base64
- Example:

Request:

```json
{
  "jsonrpc": "2.0",
  "id":2,
  "method":"util_encrypt",
  "params":  ["a7bcc2785e93226699618087528c4fbc8990fc247f12743e2a9caea8590756a0","98qUb5Ud"]
}
```

Response:

```json
{
  "jsonrpc": "2.0",
  "id":2,
  "result":"p7zCeF6TImaZYYCHUoxPvImQ/CR/EnQ+KpyuqFkHVqA="
```

## RawToBalance

  Return balance by specific unit for raw

- Parameters:
  - `int` :  raw
  - `string` : unit
  - `string` : token name , it's a **optional** parameter, if not set , default is QLC
- Returns:
  - `int` : balance for the unit
- Example:

1. if token name not set

Request:

```json
{
  "jsonrpc": "2.0",
  "id":1,
  "method":"util_rawToBalance",
  "params":  ["200000000","QLC"]
}

```

Response:

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": "2"
}
```

2. if token name set

Request:

```json
{
  "jsonrpc": "2.0",
  "id":1,
  "method":"util_rawToBalance",
  "params":  ["200000000","QLC","QLC"]
}

```

Response:

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": "2"
}
```

## BalanceToRaw

Returns raw for the  balance by specific unit

- Parameters:
  - `int` : balance
  - `string` : unit
  - `string` : token name , it's a **optional** parameter, if not set , default is QLC
- Returns:
  - `int`  : raw 
- Example:

1. if token name not set

Request:

```json
{
  "jsonrpc": "2.0",
  "id":1,
  "method":"util_balanceToRaw",
  "params":  ["2","QLC"]
}

```

Response:

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": "200000000"
}
```

2. if token name set

Request:

```json
{
  "jsonrpc": "2.0",
  "id":1,
  "method":"util_balanceToRaw",
  "params":  ["2","QLC", "QLC"]
}

```

Response:

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": "200000000"
}
```

