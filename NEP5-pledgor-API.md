# Sequence Chart

![](images/WechatIMG234.png)
![](images/WechatIMG235.png)
![](images/WechatIMG236.png)
![](images/WechatIMG237.png)

# Introduce

## PledgeInfo Struct

|    **field**    | **type** | **describe**                |
| :-------------: | :------: | --------------------------- |
|   beneficial    |  string  | beneficial address          |
|     pledge      |  string  | pledge address              |
|     amount      |  string  | pledge amount               |
| multiSigAddress |  string  | multiple signature          |
|    nep5TxId     |  string  | lock transaction id         |
|  withdrawTime   |  int64   | timestamp, withdraw time    |
| lastModifyTime  |  int64   | timestamp, last modify time |
|      state      |  string  | pledge state                |

pledge state  include 

- `PledgeStart`, pledge started,   but pledge on NEO chain and on QLC chain all have not finished
- `PledgeProcess`,  pledge on NEO chain has finished, but  pledge on QLC chain has not finished
- `PledgeDone`, pledge on NEO chain and on QLC chain all have finished 

- `WithdrawStart` , withdraw started,   but withdraw on QLC chain and on NEO chain all have not finished
- `WithdrawProcess` ,   withdraw on QLC chain has finished, but  withdraw on NEO chain has not finished
- `WithdrawDone` , withdraw on QLC chain and on NEO chain all have finished 



## benefit pledge

1. when nep5 txid created,  immediately call `nep5_prePareBenefitPledge`,  parameters include pledge info and lock transaction info , return is true or false,  server only store the parameters . 
2. when transaction on neo-chain confirmed, call `nep5_benefitpledge` ,  parameters is lock transaction id , return is reward block without signature and work
3. call `ledger_process` , parameter include reward block with signature and work , lock transaction id , return is block hash

## benefit withdraw

1. call `nep5_benefitWithdraw`, parameter include pledge info, lock transaction id , return is send block without signature and work
2. call `ledger_process`, parameters include send block with signature and work,  lock transaction id , and unlock transaction info created locally



## mintage Pledge

1. when nep5 txid created,  immediately call `nep5_prePareMintagePledge`,  parameters include mintage params  and lock transaction info , return is true or false,  server only store the parameters . 
2. when transaction on neo-chain confirmed, call `nep5_mintagePledge` ,  parameters is lock transaction id , return is reward block without signature and work
3. call `ledger_process` , parameter include reward block with signature and work , lock transaction id , return is block hash

## mintage withdraw

1. call `nep5_mintageWithdraw`, parameter include token id , lock transaction id , , and unlock transaction info created locally  , return is block hash



# RPC API

## nep5_prePareBenefitPledge

store pledge info for benefit 

- parameters
  - `benefitParams`
    - `beneficial`, pledge's beneficial address on qlc chain
    - `amount`, pledge amount
    - `pType`, pledge type,  example:  `vote`
  - `LockTxParams`
    - `multiSigAddress`,  multiple signature address
    - `publicKey`,  wallet's nep5 account public key, by hex encode
    - `lockTxId`,  lock transaction ID 

- returns
  - `bool`  if return `true`,   successfully store the data， or return `false`
- example

request

```json
{
	"jsonrpc": "2.0",
	"id": 3,
	"method": "nep5_prePareBenefitPledge",
	"params": [
		{
			"beneficial": "qlc_1u1d7mgo8hq5nad8jwesw6azfk53a31ge5minwxdfk8t1fqknypqgk8mi3z7",
			"amount": "240000000",
			"pType": "vote"
		},
		{
			"multiSigAddress": "AH7E3oeRbN6EBp2dmf6EBE8sBoMiwkJqG6",
			"publicKey": "03d0219db0282dcc8170842d17a47a8dc79784c6894537006475542e8aba7887ab",
			"lockTxId": "cdd66670fe05305adfa680abd8bd478a4e7312736d39bf17840e54277df1da05"
		}
	]
}
```

response

```go
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": true
}
```



## nep5_benefitpledge

pledger for benefit 

- parameters
  
  - `string`  lock transaction id
  
- returns
  
  - `block` reward block without sign and work
  
- example

request

```json
{
	"jsonrpc": "2.0",
	"id": 3,
	"method": "nep5_benefitPledge",
	"params": [
	    "cdd66670fe05305adfa680abd8bd478a4e7312736d39bf17840e54277df1da05"
	]
}
```

response

```go
{
    "jsonrpc": "2.0",
    "id": 3,
    "result": {
        "type": "ContractReward",
        "token": "a7e8fa30c063e96a489a47bc43909505bd86735da4a109dca28be936118a8582",
        "address": "qlc_1u1d7mgo8hq5nad8jwesw6azfk53a31ge5minwxdfk8t1fqknypqgk8mi3z7",
        "balance": "0",
        "vote": "240000000",
        "network": "0",
        "storage": "0",
        "oracle": "0",
        "previous": "6c0d0d2054639c35efd98fb169308fc8775614550c225414a9f9909d2bb7e5e6",
        "link": "4b7f57f9406a80df07f7d909c2dd9e8282567a5ae6b10db5c6c16b28a5e5940f",
        "message": "0000000000000000000000000000000000000000000000000000000000000000",
        "data": "AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAEAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAADk4cAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAABc0C73bAss3VM+46IWaPGZ4RH2yGFAQOYOcKc6tsjaA28qete/hsg/tL+59Jubj6WTyM9BKMniFyDEh1ZbUvxmQKno8wAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAADAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAEBjZGQ2NjY3MGZlMDUzMDVhZGZhNjgwYWJkOGJkNDc4YTRlNzMxMjczNmQzOWJmMTc4NDBlNTQyNzdkZjFkYTA1",
        "povHeight": 0,
        "timestamp": 1557146786,
        "extra": "e3369a88b0be811efe456818c3c186cb4516466be1da5610f678d29dc43131e9",
        "representative": "qlc_3hw8s1zubhxsykfsq5x7kh6eyibas9j3ga86ixd7pnqwes1cmt9mqqrngap4",
        "work": "0000000000000000",
        "signature": "00000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000"
    }
}
```



## nep5_benefitWithdraw
- parameters
  - `benefitParams`
    - `beneficial`, pledge's beneficial address of qlc chain
    - `amount`, pledge amount
    - `pType`, pledge type,  example:  `vote`
  - `string` lock transaction id
- returns
  - `block`, send block without sign and work
- example

request

```json
{
  "jsonrpc": "2.0",
  "id": 3,
  "method": "nep5_benefitWithdraw",
  "params": [
    {
      "beneficial": "qlc_1u1d7mgo8hq5nad8jwesw6azfk53a31ge5minwxdfk8t1fqknypqgk8mi3z7",
      "amount": "240000000",
      "pType": "vote"
    },
    "0a3b1fdaa5d4edd885cfb40ac0e83d29996a7be843e410d6038fbba4bb862ca1"
  ]
}
```

response

```json
{
    "jsonrpc": "2.0",
    "id": 3,
    "result": {
        "type": "ContractSend",
        "token": "a7e8fa30c063e96a489a47bc43909505bd86735da4a109dca28be936118a8582",
        "address": "qlc_1u1d7mgo8hq5nad8jwesw6azfk53a31ge5minwxdfk8t1fqknypqgk8mi3z7",
        "balance": "0",
        "vote": "2270000000",
        "network": "0",
        "storage": "0",
        "oracle": "0",
        "previous": "6c0d0d2054639c35efd98fb169308fc8775614550c225414a9f9909d2bb7e5e6",
        "link": "b7902600dfc79387b2601edc347b854d55d6b31142e324a4e54ff00a4c519c91",
        "message": "0000000000000000000000000000000000000000000000000000000000000000",
        "data": "TUPlfmwLLN1TPuOiFmjxmeER9shhQEDmDnCnOrbI2gNvKnrXAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA5OHAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAQ==",
        "povHeight": 0,
        "timestamp": 1557187382,
        "extra": "0000000000000000000000000000000000000000000000000000000000000000",
        "representative": "qlc_3hw8s1zubhxsykfsq5x7kh6eyibas9j3ga86ixd7pnqwes1cmt9mqqrngap4",
        "work": "0000000000000000",
        "signature": "00000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000"
    }
}
```



## nep5_prePareMintagePledge

store pledge info for mintage 

- parameters
  - `MintagePledgeParams`
    - `beneficial`, pledge's beneficial address on qlc chain
    - `tokenName`, token name
    - `tokenSymbol`  token symbol
    - `totalSupply`  total amount for token
    - `decimals` decimal point number of digits
  - `LockTxParams`
    - `multiSigAddress`,  multiple signature address
    - `publicKey`,  wallet's nep5 account public key, by hex encode
    - `lockTxId`,  lock transaction ID 
- returns
  - `bool`   if return `true`,   successfully store the data， or return `false`
- example

request

```json
{
	"jsonrpc": "2.0",
	"id": 3,
	"method": "nep5_prePareMintagePledge",
	"params": [
		{
			"beneficial": "qlc_1u1d7mgo8hq5nad8jwesw6azfk53a31ge5minwxdfk8t1fqknypqgk8mi3z7",
			"tokenName": "QAC",
			"tokenSymbol": "qa",
      "totalSupply": "10000000",
      "decimals": 8
		},
		{
			"multiSigAddress": "AH7E3oeRbN6EBp2dmf6EBE8sBoMiwkJqG6",
			"publicKey": "03d0219db0282dcc8170842d17a47a8dc79784c6894537006475542e8aba7887ab",
			"lockTxId": "cdd66670fe05305adfa680abd8bd478a4e7312736d39bf17840e54277df1da05"
		}
	]
}
```

response

```go
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": true
}
```



## nep5_mintagePledge

pledger for mintage

- parameters
  - `string` lock transaction id
- returns
  - `block` reward block without sign and work
- example

request

```json
{
	"jsonrpc": "2.0",
	"id": 3,
	"method": "nep5_mintagePledge",
	"params": [
		  "cdd66670fe05305adfa680abd8bd478a4e7312736d39bf17840e54277df1da05"
	]
}
```

response

```go
{
        	"type": "ContractReward",
        	"token": "b55664fbb75017f1293cd527d0d9f433da10b48b10a083ac74dae9f30ae657ea",
        	"address": "qlc_1u1d7mgo8hq5nad8jwesw6azfk53a31ge5minwxdfk8t1fqknypqgk8mi3z7",
        	"balance": "10000000000000000",
        	"vote": "0",
        	"network": "0",
        	"storage": "0",
        	"oracle": "0",
        	"previous": "0000000000000000000000000000000000000000000000000000000000000000",
        	"link": "eeda9126ff6187d2dbef10c3168068a09323970decc70acd0185519a0068d976",
        	"message": "0000000000000000000000000000000000000000000000000000000000000000",
        	"data": "tVZk+7dQF/EpPNUn0Nn0M9oQtIsQoIOsdNrp8wrmV+oAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAABQAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAGAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAX14QAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAACGwLLN1TPuOiFmjxmeER9shhQEDmDnCnOrbI2gNvKnrXAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAADuaygAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAXOTnnL+GyD+0v7n0m5uPpZPIz0EoyeIXIMSHVltS/GZAqejzAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAcAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA1FFQwAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAJxZQAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAABAMzBlYTc4YTM5NjcwZGRiNmI0ZTJhOGMxNWE1Y2ZlNmFiNzhkYjVkOTU2YzJlNjI4MjMwNGY4NGYwNTcyOThhMg==",
        	"povHeight": 0,
        	"timestamp": 1558504775,
        	"extra": "b96acc7dccfd1c4c494f83601fb0659a562386febdcd2f765d6b1cb7f55d0b81",
        	"representative": "qlc_1u1d7mgo8hq5nad8jwesw6azfk53a31ge5minwxdfk8t1fqknypqgk8mi3z7",
        	"work": "000000000048f5b9",
        	"signature": "be7bbd987ea090aeeacb56f5e3c6bab28fbe7e5d04051b5e1cf9fd144064411c7f5e4bac40ccb516cd0ac40428de0e11b53149feecf313e71f32021f1d68af0c"
        }
```



## nep5_mintageWithdraw

- parameters
  - `string` token id
  - `string`  lock transaction id
  - `UnlockTxParams`   
    - `unsignedRawTx`, unsigned raw transaction data for unlock , by hex encode
    - `signature`, wallet signature for unlock transaction ,by hex encode
    - `publicKey`, wallet's nep5 account public key, by hex encode
    - `unlockTxId`, unlock transaction id
- returns
  - `block`,  reward block hash
- example

request

```json
{
  "jsonrpc": "2.0",
  "id": 3,
  "method": "nep5_benefitWithdraw",
  "params": [
    "f6d7068e3d0caa544e5d95c934e7c6acc8737fb97fb2e6271da9aa86f73e98a6",
    "64e1398c6f283af81c16f3bf845895f6717ebf34db8ae13f6afc9b844e52a750",
    {
      "unsignedRawTx": "d1004504f50278b27520a12c86bba4bb8f03d610e443e87b6a99293de8c00ab4cf85d8edd4a5da1f3b0a51c106756e6c6f636b673d40515dc14c978eddd696497b5229a19897f63001200ea10f459f856cfb4e7df263655be48c61e0a8760000",
      "signature": "5653a2be8ceb32674d735cd203eaafdda3206e907b050960fd917774c123895ed3dd2d43dd085abd80990f0ca1cc5e7d6122b17ac314e7090c5dbc2b1dff11c5",
      "publicKey": "03d0219db0282dcc8170842d17a47a8dc79784c6894537006475542e8aba7887ab",
      "unlockTxId": "febf1e2f60b5810a34806dd35d5928e776846f880c2e06544dd2e27da37b1ae8"
    }
  ]
}
```

response

```json
{
    "jsonrpc": "2.0",
    "id": 3,
    "result":"b7902600dfc79387b2601edc347b854d55d6b31142e324a4e54ff00a4c519c91"
}
```



## nep5_getLockInfo

get lock info by transaction id

- parameters
  - `string`, txid
- returns
  - `lockinfo`
- example

request

```json
{
	"jsonrpc": "2.0",
	"id": 3,
	"method": "nep5_getLockInfo",
	"params": [
		"25d7cc4334afb4c4451f5a1683c7ae4405a8e6a48c2a107b82cf06d530db5044"
	]
}
```

response

```json
{
  "jsonrpc": "2.0",
  "id": 3,
  "result": {
    "neoAddress": "ARLvNLbDBwrzSP9aJrwvCyPxHRgvhRWvDN",
    "qlcAddress": "qlc_1u1d7mgo8hq5nad8jwesw6azfk53a31ge5minwxdfk8t1fqknypqgk8mi3z7",
    "lockTimestamp": 1556590780,
    "unLockTimestamp": 1556591440,
    "amount": "100000000",
    "state": true
  }
}
```



## ledger_process

- parameters
  - `block`, block with signature and work
  - `string` , lock transaction id
  - `UnlockTxParams`   `optional` , only processing benefit withdraw need
    - `unsignedRawTx`, unsigned raw transaction data for unlock , by hex encode
    - `signature`, wallet signature for unlock transaction ,by hex encode
    - `publicKey`, wallet's nep5 account public key, by hex encode
    - `unlockTxId`, unlock transaction id
- returns
  - `string` , reward block hash
- example

request

```json
{
  "jsonrpc": "2.0",
  "id": 3,
  "method": "ledger_process",
  "params": [
    {
      "type": "ContractSend",
      "token": "a7e8fa30c063e96a489a47bc43909505bd86735da4a109dca28be936118a8582",
      "address": "qlc_1u1d7mgo8hq5nad8jwesw6azfk53a31ge5minwxdfk8t1fqknypqgk8mi3z7",
      "balance": "0",
      "vote": "2270000000",
      "network": "0",
      "storage": "0",
      "oracle": "0",
      "previous": "6c0d0d2054639c35efd98fb169308fc8775614550c225414a9f9909d2bb7e5e6",
      "link": "b7902600dfc79387b2601edc347b854d55d6b31142e324a4e54ff00a4c519c91",
      "message": "0000000000000000000000000000000000000000000000000000000000000000",
      "data": "TUPlfmwLLN1TPuOiFmjxmeER9shhQEDmDnCnOrbI2gNvKnrXAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA5OHAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAQ==",
      "povHeight": 0,
      "timestamp": 1557187260,
      "extra": "0000000000000000000000000000000000000000000000000000000000000000",
      "representative": "qlc_3hw8s1zubhxsykfsq5x7kh6eyibas9j3ga86ixd7pnqwes1cmt9mqqrngap4",
      "work": "00000000003c9240",
      "signature": "3392660507ac4ee8aab0b3d7306b46ea3437f5cc038952e8b0c496788bb110a7da310c8b4fd5a44c586067f6e80fb8e0af8d536c98a5d40e96aff7f421f4780c"
    },
    "0a3b1fdaa5d4edd885cfb40ac0e83d29996a7be843e410d6038fbba4bb862ca1",
    {
      "unsignedRawTx": "d1004504f50278b27520a12c86bba4bb8f03d610e443e87b6a99293de8c00ab4cf85d8edd4a5da1f3b0a51c106756e6c6f636b673d40515dc14c978eddd696497b5229a19897f63001200ea10f459f856cfb4e7df263655be48c61e0a8760000",
      "signature": "5653a2be8ceb32674d735cd203eaafdda3206e907b050960fd917774c123895ed3dd2d43dd085abd80990f0ca1cc5e7d6122b17ac314e7090c5dbc2b1dff11c5",
      "publicKey": "03d0219db0282dcc8170842d17a47a8dc79784c6894537006475542e8aba7887ab",
      "unlockTxId": "febf1e2f60b5810a34806dd35d5928e776846f880c2e06544dd2e27da37b1ae8"
    }
  ]
}
```

response

```json
{
  "jsonrpc": "2.0",
  "id": 18,
  "result": "e871b861f88df5628bcfd39f731391293a0f53ad8478eb265a7f4792a1f7587f"
}
```



## ledger_pledgeInfoCount

- parameters
  - `bool` ,  if set `true` , return pledges count that have not been withdrawed, if set `false` ,  return pledges count that have been withdrawed
- returns
  - `int` number of pledge count
- example

request

```go
{
	"jsonrpc": "2.0",
	"id": 3,
	"method": "ledger_pledgeInfoCount",
	"params": [
		true
	]
}
```

response

```go
{
  "jsonrpc": "2.0",
  "id": 3,
  "result": 1
}
```



## ledger_pledgeInfoList

- parameters
  
  - `bool` ,  if set `true` , return pledges info that have not been withdrawed, if set `false` ,  return pledges info that have been withdrawed
  - `int`: number of pledge to return
  - `int`: `optional`, offset, index of pledge where to start, default is 0
- returns
  
  - `pledgeinfos`  pledge info list
  
- example

request

```go
{
	"jsonrpc": "2.0",
	"id": 3,
	"method": "ledger_pledgeInfoList",
	"params": [
		true,
    2
	]
}
```

response

```go
{
  "jsonrpc": "2.0",
  "id": 3,
  "result": [
    {
      "beneficial": "qlc_1u1d7mgo8hq5nad8jwesw6azfk53a31ge5minwxdfk8t1fqknypqgk8mi3z7",
      "pledge": "qlc_3hw8s1zubhxsykfsq5x7kh6eyibas9j3ga86ixd7pnqwes1cmt9mqqrngap4",
      "amount": "240000000",
      "multiSigAddress": "AH7E3oeRbN6EBp2dmf6EBE8sBoMiwkJqG6",
      "pType": "vote",
      "nep5TxId": "bf104e1c4a09b3479eafc2a90f410f3466f2c7f29b58b7a1c9075f17d2198ca9",
      "pledgeTime": 1559125993,
      "withdrawTime": 1557253757,
      "lastModifyTime": 1557209757,
      "qgas": 23000000000
      "state": "PledgeDone"
    },
    {
      "beneficial": "qlc_1u1d7mgo8hq5nad8jwesw6azfk53a31ge5minwxdfk8t1fqknypqgk8mi3z7",
      "pledge": "qlc_3hw8s1zubhxsykfsq5x7kh6eyibas9j3ga86ixd7pnqwes1cmt9mqqrngap4",
      "amount": "240000000",
      "multiSigAddress": "AH7E3oeRbN6EBp2dmf6EBE8sBoMiwkJqG6",
      "pType": "vote",
      "nep5TxId": "e71d362cb15e2b3cfe061deb4e8796f08742908ce346d755282fa92d5c993643",
      "pledgeTime": 1559125993,
      "withdrawTime": 1557253757,
      "lastModifyTime": 1557209757,
      "qgas": 24000000000
      "state": "PledgeDone"
    }
  ]
}
```



## ledger_pledgeInfoByPledge

- parameters
  - `string` , pledge address
  - `int`: number of pledge to return
  - `int`: `optional`, offset, index of pledge where to start, default is 0
- returns
  - `pledgeinfos`  pledge info list
- example

request

```go
{
	"jsonrpc": "2.0",
	"id": 3,
	"method": "ledger_pledgeInfoByPledge",
	"params": [
		"qlc_3hw8s1zubhxsykfsq5x7kh6eyibas9j3ga86ixd7pnqwes1cmt9mqqrngap4",
		2
	]
}
```

response

```go
{
  "jsonrpc": "2.0",
  "id": 3,
  "result": [
    {
      "beneficial": "qlc_1u1d7mgo8hq5nad8jwesw6azfk53a31ge5minwxdfk8t1fqknypqgk8mi3z7",
      "pledge": "qlc_3hw8s1zubhxsykfsq5x7kh6eyibas9j3ga86ixd7pnqwes1cmt9mqqrngap4",
      "amount": "240000000",
      "multiSigAddress": "AH7E3oeRbN6EBp2dmf6EBE8sBoMiwkJqG6",
      "pType": "vote",
      "nep5TxId": "467efd04938d060722154cc57d3047d408ba8066601acc1ece72ccd5b0566d04",
      "pledgeTime": 1559125993,
      "withdrawTime": 1557253757,
      "lastModifyTime": 1557209757,
      "qgas": 23000000000
      "state": "PledgeDone"
    },
    {
      "beneficial": "qlc_1u1d7mgo8hq5nad8jwesw6azfk53a31ge5minwxdfk8t1fqknypqgk8mi3z7",
      "pledge": "qlc_3hw8s1zubhxsykfsq5x7kh6eyibas9j3ga86ixd7pnqwes1cmt9mqqrngap4",
      "amount": "240000000",
      "multiSigAddress": "AH7E3oeRbN6EBp2dmf6EBE8sBoMiwkJqG6",
      "pType": "vote",
      "nep5TxId": "bf104e1c4a09b3479eafc2a90f410f3466f2c7f29b58b7a1c9075f17d2198ca9",
      "pledgeTime": 1559125993,
      "withdrawTime": 1557253757,
      "lastModifyTime": 1557209757,
      "qgas": 25000000000
      "state": "PledgeDone"
    }
  ]
}
```



## ledger_pledgeInfoByBeneficial

- parameters
  - `string` , beneficial address
  - `int`: number of pledge to return
  - `int`: `optional`, offset, index of pledge where to start, default is 0
- returns
  - `pledgeinfos`  pledge info list
- example

request

```go
{
	"jsonrpc": "2.0",
	"id": 3,
	"method": "ledger_pledgeInfoByBeneficial",
	"params": [
		"qlc_1u1d7mgo8hq5nad8jwesw6azfk53a31ge5minwxdfk8t1fqknypqgk8mi3z7",
		2
	]
}
```

response

```go
{
  "jsonrpc": "2.0",
  "id": 3,
  "result": [
    {
      "beneficial": "qlc_1u1d7mgo8hq5nad8jwesw6azfk53a31ge5minwxdfk8t1fqknypqgk8mi3z7",
      "pledge": "qlc_3hw8s1zubhxsykfsq5x7kh6eyibas9j3ga86ixd7pnqwes1cmt9mqqrngap4",
      "amount": "240000000",
      "multiSigAddress": "AH7E3oeRbN6EBp2dmf6EBE8sBoMiwkJqG6",
      "pType": "vote",
      "nep5TxId": "467efd04938d060722154cc57d3047d408ba8066601acc1ece72ccd5b0566d04",
      "pledgeTime": 1559125993,
      "withdrawTime": 1557253757,
      "lastModifyTime": 1557209757,
      "qgas": 25000000000
      "state": "PledgeDone"
    },
    {
      "beneficial": "qlc_1u1d7mgo8hq5nad8jwesw6azfk53a31ge5minwxdfk8t1fqknypqgk8mi3z7",
      "pledge": "qlc_3hw8s1zubhxsykfsq5x7kh6eyibas9j3ga86ixd7pnqwes1cmt9mqqrngap4",
      "amount": "240000000",
      "multiSigAddress": "AH7E3oeRbN6EBp2dmf6EBE8sBoMiwkJqG6",
      "pType": "vote",
      "nep5TxId": "bf104e1c4a09b3479eafc2a90f410f3466f2c7f29b58b7a1c9075f17d2198ca9",
      "pledgeTime": 1559125993,
      "withdrawTime": 1557253757,
      "lastModifyTime": 1557209757,
      "qgas": 25000000000
      "state": "PledgeDone"
    }
  ]
}
```



## ledger_pledgeInfoInProcess

- parameters
  - `string` , beneficial address
  - `int`: number of pledge to return
  - `int`: `optional`, offset, index of pledge where to start, default is 0
- returns
  - `pledgeinfos`  pledge info list
- example

request

```go
{
	"jsonrpc": "2.0",
	"id": 3,
	"method": "ledger_pledgeInfoInProcess",
	"params": [
		"qlc_1u1d7mgo8hq5nad8jwesw6azfk53a31ge5minwxdfk8t1fqknypqgk8mi3z7",
		2
	]
}
```

response

```go
{
  "jsonrpc": "2.0",
  "id": 3,
  "result": [
    {
      "beneficial": "qlc_1u1d7mgo8hq5nad8jwesw6azfk53a31ge5minwxdfk8t1fqknypqgk8mi3z7",
      "pledge": "qlc_3hw8s1zubhxsykfsq5x7kh6eyibas9j3ga86ixd7pnqwes1cmt9mqqrngap4",
      "amount": "240000000",
      "multiSigAddress": "AH7E3oeRbN6EBp2dmf6EBE8sBoMiwkJqG6",
      "pType": "vote",
      "nep5TxId": "467efd04938d060722154cc57d3047d408ba8066601acc1ece72ccd5b0566d04",
      "pledgeTime": 1559125993,
      "withdrawTime": 1557253757,
      "lastModifyTime": 1557209757,
      "qgas": 25000000000
      "state": "PledgeDone"
    },
    {
      "beneficial": "qlc_1u1d7mgo8hq5nad8jwesw6azfk53a31ge5minwxdfk8t1fqknypqgk8mi3z7",
      "pledge": "qlc_3hw8s1zubhxsykfsq5x7kh6eyibas9j3ga86ixd7pnqwes1cmt9mqqrngap4",
      "amount": "240000000",
      "multiSigAddress": "AH7E3oeRbN6EBp2dmf6EBE8sBoMiwkJqG6",
      "pType": "vote",
      "nep5TxId": "bf104e1c4a09b3479eafc2a90f410f3466f2c7f29b58b7a1c9075f17d2198ca9",
      "pledgeTime": 1559125993,
      "withdrawTime": 1557253757,
      "lastModifyTime": 1557209757,
      "qgas": 25000000000
      "state": "PledgeDone"
    }
  ]
}
```





## ledger_pledgeInfoByTransactionID

- parameters
  - `string` , transaction id
- returns
  - `pledgeinfo`  pledge info 
- example

request

```go
{
	"jsonrpc": "2.0",
	"id": 3,
	"method": "ledger_pledgeInfoByTransactionID",
	"params": [
		"d8e8a389048bb12cc3ef4dd9c0a2c1d26fd06ef6606f20a799022a2d7f3050d6"
	]
}
```

response

```go
{
  "jsonrpc": "2.0",
  "id": 3,
  "result": {
    "beneficial": "qlc_18mbwzt7kjks1ydzk53hw6xropyz3mb4dgwq75tyzy4pcuc4mso1635mfdfz",
    "pledge": "qlc_3hw8s1zubhxsykfsq5x7kh6eyibas9j3ga86ixd7pnqwes1cmt9mqqrngap4",
    "amount": "1500000000",
    "multiSigAddress": "AGMpXWdRvFJc1vCVN7vSS9aXwN83pbdYkC",
    "pType": "mintage",
    "nep5TxId": "d8e8a389048bb12cc3ef4dd9c0a2c1d26fd06ef6606f20a799022a2d7f3050d6",
    "pledgeTime": 1559220017,
    "withdrawTime": 1559220695,
    "lastModifyTime": 1559220925,
    "qgas": 0,
    "state": "WithdrawDone"
  }
}
```


