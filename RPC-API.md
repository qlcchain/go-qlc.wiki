
# AccountsFrontiers 

Returns a list of pairs of token hash and block hash representing the head block for each address of the accounts list


- Parameters:
  - `[]string` : addresses
- Returns:
  - `map`
  	- `key`: address
  	- `value`: `map`
  		- `key` : token hash
  		- `value`: the  frontier block hash 
- Example:

Request:

```json
{
  "jsonrpc": "2.0",
  "id":3,
  "method":"qlcclassic_accountsFrontiers",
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
      "9bf0dd78eb52f56cf698990d7d3e4f0827de858f6bdabc7713c869482abfd914": "d96876af286cf6e45a065a690b5c63f3011dfb13909ad7ac25d400246ac50afb"
    },
    "qlc_3cuo5tmfnarrbq63wa7x4733zgxqqf86camh8otciqzrre4ep88yo674ytax": {
      "9bf0dd78eb52f56cf698990d7d3e4f0827de858f6bdabc7713c869482abfd914": "0f1200c6d9c0f3c3a289ac7ee4c6499171ff318071990c32d58c3d345015ea46"
    }
  }
}
```

# AccountsBalances

Returns how much balance and how many have not yet been received by each address of the accounts list

- Parameters:
	- `[]string` : addresses
- Returns:
	- `map`
		- `key`: address
		- `value`: `map`
			- `key` : token hash
			- `value`:  include two values,  the first  is token balance, the second is pending amount
	
- Example:

Request:
```json
{
  "jsonrpc": "2.0",
  "id":1,
  "method":"qlcclassic_accountsBalances",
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
      "5cf2e09fd74e53163a2a562bbb581b6cc8a8699f2729e19876305f1a9851b506": [
        "1539022610",
        "0"
      ],
      "b4a285e3666efa3abfc853154f39bb6d5bc82d214edceae6f3e554a8848b5e33": [
        "1693916588",
        "0"
      ]
    },
    "qlc_3oftfjxu9x9pcjh1je3xfpikd441w1wo313qjc6ie1es5aobwed5x4pjojic": {
      "9ca2c53e18c265db2ad623a30191d1017aab2a82d31a2c13ab544e1cff6faaab": [
        "1440134343",
        "0"
      ],
      "a1f10a367d7209fb10b0b4f5a75bb40e4020050c9377817ce60c4565e31c05c5": [
        "1947501414",
        "0"
      ]
    }
  }
}
```


# AccountHistoryTopn

Returns the  top of  blocks of the account

- Parameters:
  - `string` : address
  - `int`: get the maximum number of blocks
- Returns:
  - `array`  blockinfos,  the blockinfo is a `map`
     - `block`:  base info of the block
     - `subType`: the sub type of the block, include `send`,`receive`,`open`,`change`
     - `tokenName`: the token name of the block

- Example:

Request:

```json
{
  "jsonrpc": "2.0",
  "id":1,
  "method":"qlcclassic_accountHistoryTopn",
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
      "block": {
        "token": "9bf0dd78eb52f56cf698990d7d3e4f0827de858f6bdabc7713c869482abfd914",
        "balance": "3000000",
        "link": "74df7928b18dcd45b58bcbcc56033c926a9c17ff242b013ed3f35085b3195e10",
        "representative": "qlc_3cuo5tmfnarrbq63wa7x4733zgxqqf86camh8otciqzrre4ep88yo674ytax",
        "type": "State",
        "address": "qlc_3cuo5tmfnarrbq63wa7x4733zgxqqf86camh8otciqzrre4ep88yo674ytax",
        "previous": "9a27f5a919f57145cf8dda8b852eebcff0b22963e6eab692b6d15e80e6d307a4",
        "extra": "0000000000000000000000000000000000000000000000000000000000000000",
        "work": "00000000003999fb",
        "signature": "104ca93d9d87da2087f1334c8269e4c3a57c13e8a2ee15d8e1e6925772a67d4401f0c3fab88d88191fbda83c975cecd51ea5736f50fb207dd16d5e239f99140c"
      },
      "subType": "send",
      "tokenName": "QLC"
    },
    {
      "block": {
        "token": "9bf0dd78eb52f56cf698990d7d3e4f0827de858f6bdabc7713c869482abfd914",
        "balance": "6000000",
        "link": "dbe0c5d6331a4f8f08e95169b24e3cbf0d043c3988496d26c5e8653a2020e571",
        "representative": "qlc_1x8zh6nd55gfaptrqkyecr3ms6mcmidzyb3d16zf9wtiipsjkqiie6saqs1q",
        "type": "State",
        "address": "qlc_3cuo5tmfnarrbq63wa7x4733zgxqqf86camh8otciqzrre4ep88yo674ytax",
        "previous": "0000000000000000000000000000000000000000000000000000000000000000",
        "extra": "0000000000000000000000000000000000000000000000000000000000000000",
        "work": "0000000000067ee7",
        "signature": "c78d688bba693f2cbb3fe1b3fc78216f23df7e786d6d005ca723822fcb85aec78192273e1b8b2904af47595d888930b18ba69ec98f3c5114f868571b97fc800f"
      },
      "subType": "open",
      "tokenName": "QLC"
    }
  ]
}
```



# AccountsPending

Returns a list of block hashes which have not yet been received by these accounts

- Parameters:
	- `[]string` : addresses
	- `int` : get the maximum number of pending for each address
- Returns:
  - `map` 
    - `key`:address
    - `value`:  pendinginfos , the pendinginfo it's a `map`
    	- `pendingInfo`: base info of pending
    	- `tokenName` : the token's name of the token in the pending
    	- `hash`: the send block's hash, the  pending created via the block

- Example:

Request:

```json
{
  "jsonrpc": "2.0",
  "id":3,
  "method":"qlcclassic_accountsPending",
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


# AccountInfo

Returns accountmeta info of account

- Parameters:
  - `string` : address
- Returns:
  - `map` accountmeta info
     - `account`:  address of the account
     - `tokens`: tokeninfos of the account

- Example:

Request:


```json
{
  "jsonrpc": "2.0",
  "id":2,
  "method":"qlcclassic_accountInfo",
  "params":  ["qlc_3nihnp4a5zf5iq9pz54twp1dmksxnouc4i5k4y6f8gbnkc41p1b5ewm3inpw"]
}
```
Response:

```json
{
  "jsonrpc": "2.0",
  "id":2,
  "result": {
    "account": "qlc_3oftfjxu9x9pcjh1je3xfpikd441w1wo313qjc6ie1es5aobwed5x4pjojic",
    "tokens": [
      {
        "type": "a1f10a367d7209fb10b0b4f5a75bb40e4020050c9377817ce60c4565e31c05c5",
        "header": "f32d91751e16b84809f8cc29a880be243c536386456cf18d94508666e1847e57",
        "rep": "qlc_3b6i3tth3oh7q7odgkgc776fpt9mtyanke9j1ojxrzucerknphoccwaj1txy",
        "open": "89d52f7fac51192da338fe54c50edd0c116665f8abdf22afb6b9154d0d833e34",
        "balance": "1947501414",
        "account": "qlc_3oftfjxu9x9pcjh1je3xfpikd441w1wo313qjc6ie1es5aobwed5x4pjojic",
        "modified": 1546954201,
        "block_count": 1
      },
      {
        "type": "aa8ea33ff56f274b4b3272793460ca417dfb40910cc2b223dc07b4471c2e61f9",
        "header": "ba2e2b4810b265fcb609449692abbd4280a7a2e0bceee1d1365639a46d1d7ecf",
        "rep": "qlc_1qjsentjtmxyxbo4mpsujrr1mc9gxcsur7dcyfr7pmsw5oqbraak5acc99c7",
        "open": "1406ebe31e2b1a4345931a328d3f484833ca4e8cf289c4293bcc635eb84db40a",
        "balance": "2126176118",
        "account": "qlc_3oftfjxu9x9pcjh1je3xfpikd441w1wo313qjc6ie1es5aobwed5x4pjojic",
        "modified": 1546954201,
        "block_count": 1
      }
    ]
  }
}
```

# ValidateAccount

Return whether the address is valid or not 

- Parameters:
	- `string` : address
- Returns:
  	- `bool`   valid return `true`, or return `false`

- Example:

Request:

```json
{
  "jsonrpc": "2.0",
  "id":1,
  "method":"qlcclassic_validateAccount",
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

# BlocksInfo

Return blockinfos by  blocks hash

- Parameters:

  - `[]string` : blocks hash
- Returns:
   - `array` blockinfos,  the blockinfo is a `map`
   	- `block`:  base info of the block
   	- `subType`: the sub type of the block, default is `state`
   	- `tokenName`: the token name of  token in the block

- Example:

Request:

```json
{
  "jsonrpc": "2.0",
  "id":1,
  "method":"qlcclassic_blocksInfo",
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
      "block": {
        "token": "9bf0dd78eb52f56cf698990d7d3e4f0827de858f6bdabc7713c869482abfd914",
        "balance": "59800000000000000",
        "link": "94e3cd652c5bd3a6bb40d8b9084c959e63f33457a26bbba4e1c323040571b29e",
        "representative": "qlc_3oftfjxu9x9pcjh1je3xfpikd441w1wo313qjc6ie1es5aobwed5x4pjojic",
        "type": "State",
        "address": "qlc_3oftfjxu9x9pcjh1je3xfpikd441w1wo313qjc6ie1es5aobwed5x4pjojic",
        "previous": "2636429d3e3959987c6fccb400070478bd0fa555563210a175854900f649a105",
        "extra": "0000000000000000000000000000000000000000000000000000000000000000",
        "work": "00000000007d393f",
        "signature": "39579e233f8731aaa85cc81d9bf4f176c38cbca66e53a9e1f022f5e0d66195698d7cdba0249625797220c3a2e77e77a0ac1452f487e7f66787938898590f5108"
      },
      "subType": "state",
      "tokenName": "QLC"
    },
    {
      "block": {
        "token": "9bf0dd78eb52f56cf698990d7d3e4f0827de858f6bdabc7713c869482abfd914",
        "balance": "4000000",
        "link": "ab751ea6da23184dc81e20bd11421fbbb7bb4c45226f3574a85ff8c304cb18de",
        "representative": "qlc_1x8zh6nd55gfaptrqkyecr3ms6mcmidzyb3d16zf9wtiipsjkqiie6saqs1q",
        "type": "State",
        "address": "qlc_1x8zh6nd55gfaptrqkyecr3ms6mcmidzyb3d16zf9wtiipsjkqiie6saqs1q",
        "previous": "80b623ff1662bda824c048c359820acd3ee76e28d3742cae6acfb2fd1f855290",
        "extra": "0000000000000000000000000000000000000000000000000000000000000000",
        "work": "0000000000a81989",
        "signature": "0f22bfba4f80ef2a949e1927360b165f38c4e5e51c4a7c8061a20059781aa05ea824e0630e0bc4e020516ec19d7b26f9632364d417ffbbe12cc1ae77880d4309"
      },
      "subType": "state",
      "tokenName": "QLC"
    }
  ]
}
```

# Process

check block and ledger process by the block

- Parameters:
	- `object` : the block base info
- Returns:
  	- `int` : `0` represent  success   , others represent fail
  
- Example:

Request:

```json
{
    "jsonrpc": "2.0",
    "id": 3,
    "method": "qlcclassic_process",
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
  "result": 0
}
```


# Tokens

Return all the smart contrant tokens 

- Parameters: `null`
- Returns:
  	- `array` :   the tokens info
  
- Example:

Request:

```json
{
  "jsonrpc": "2.0",
  "id":1,
  "method":"qlcclassic_tokens"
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

# GetOnlineRepresentatives

Returns  the online representative 

- Parameters: `null`
- Returns:
  	- `array` :   addresses
  
- Example:

Request:
```json
{
  "jsonrpc": "2.0",
  "id":2,
  "method":"qlcclassic_getOnlineRepresentatives"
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