**this is a temporary version, we will discard later，please read [finally version](https://github.com/qlcchain/go-qlc/wiki/NEP5-pledgor-API)**

# Sequence Chart

![](images/WechatIMG234.png)
![](images/WechatIMG235.png)
![](images/WechatIMG236.png)
![](images/WechatIMG237.png)
# RPC API
## benefit pledge

pledger for benefit , such as `vote`

- parameters
  - `string`, pledgor
  - `string`, pledge amount
  - `string`, pledge type,  example:  `vote`
  - `string`, neo pledge transaction ID 
- returns
  - reward block without sign and work
- example

request

```json
{
  "jsonrpc": "2.0",
  "id":3,
  "method":"nep5_benefitPledge",
  "params":  [["qlc_3nihnp4a5zf5iq9pz54twp1dmksxnouc4i5k4y6f8gbnkc41p1b5ewm3inpw"
,"1000000","vote","141693c7292c0ba082ae768948102f38240e1e7dd0e80065267d2ab5b7053230"]]
}
```

response

```go
{
  "jsonrpc": "2.0",
  "id": 3,
  "result": {
    "type": "ContractReward",
    "token": "45dd217cd9ff89f7b64ceda4886cc68dde9dfa47a8a422d165e2ce6f9a834fad",
    "address": "qlc_3nihnp4a5zf5iq9pz54twp1dmksxnouc4i5k4y6f8gbnkc41p1b5ewm3inpw",
    "balance": "10000",
    "previous": "0a5f919673c3a95b66c520b74a7b2416abf6fe6cc8606d04303819f81e6db1a1",
    "link": "941693c7292c0ba082ae768948102f38240e1e7dd0e80065267d2ab5b705323d",
    "message": "0000000000000000000000000000000000000000000000000000000000000000",
    "data": "Rd0hfNn/ife2TO2kiGzGjd6d+keopCLRZeLOb5qDT60AABBBAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAABIAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAFgAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAANUprp6GAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAABBBb9SU8ZGcvxUyT07W5og0olly4+AunBGDtP5nLVHvVAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAGgb9SU8ZGcvxUyT07W5og0olly4+AunBGDtP5nLVHvVAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAANRTEMAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAABBBAAAAAAAAAAAAAAAAAAAAAAADUUxDAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA=",
    "timestamp": 1553990410,
    "vote": "1000000",
    "network": "0",
    "storage": "0",
    "oracle": "0",
    "extra": "0000000000000000000000000000000000000000000000000000000000000000",
    "representative": "qlc_3oftfjxu9x9pcjh1je3xfpikd441w1wo313qjc6ie1es5aobwed5x4pjojic",
    "work": "000000000000000",
    "signature": "00000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000"
  }
}
```



## benefit withdraw
- parameters
  -  `string`, pledgor
  -  `string`, amount
  -  `string `, pledge type,  example:  `vote`
- returns
  - send block without sign and work
- example

request

```json
{
  "jsonrpc": "2.0",
  "id":3,
  "method":"nep5_benefitWithdraw",
  "params":  [["qlc_3nihnp4a5zf5iq9pz54twp1dmksxnouc4i5k4y6f8gbnkc41p1b5ewm3inpw"
,"1000000","vote"]]
}
```

response

```json
{
  "jsonrpc": "2.0",
  "id": 3,
  "result": {
    "type": "ContractSend",
    "token": "45dd217cd9ff89f7b64ceda4886cc68dde9dfa47a8a422d165e2ce6f9a834fad",
    "address": "qlc_3nihnp4a5zf5iq9pz54twp1dmksxnouc4i5k4y6f8gbnkc41p1b5ewm3inpw",
    "balance": "10000",
    "previous": "0a5f919673c3a95b66c520b74a7b2416abf6fe6cc8606d04303819f81e6db1a1",
    "link": "941693c7292c0ba082ae768948102f38240e1e7dd0e80065267d2ab5b705323d",
    "message": "0000000000000000000000000000000000000000000000000000000000000000",
    "data": "Rd0hfNn/ife2TO2kiGzGjd6d+keopCLRZeLOb5qDT60AABBBAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAABIAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAFgAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAANUprp6GAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAABBBb9SU8ZGcvxUyT07W5og0olly4+AunBGDtP5nLVHvVAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAGgb9SU8ZGcvxUyT07W5og0olly4+AunBGDtP5nLVHvVAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAANRTEMAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAABBBAAAAAAAAAAAAAAAAAAAAAAADUUxDAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA=",
    "timestamp": 1553990410,
    "vote": "1000000",
    "network": "0",
    "storage": "0",
    "oracle": "0",
    "extra": "0000000000000000000000000000000000000000000000000000000000000000",
    "representative": "qlc_3oftfjxu9x9pcjh1je3xfpikd441w1wo313qjc6ie1es5aobwed5x4pjojic",
    "work": "000000000000000",
    "signature": "00000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000"
  }
}
```



## mintage pledge

pledge for mintage

- parameters
  - `string`, pledgor
  - `string`, token name
  - `string`, token symbol
  - `string`, token supply
  - `string`, decimals
  - `string`, neo pledge transaction ID 
- returns
  - reward block without sign and work
- example

request

```json
{
  "jsonrpc": "2.0",
  "id":3,
  "method":"nep5_mintagePledgor",
	"params": [
		{
			"pledgor": "qlc_3hw8s1zubhxsykfsq5x7kh6eyibas9j3ga86ixd7pnqwes1cmt9mqqrngap4",
			"tokenName": "QLT",
			"tokenSymbol": "QLT",
			"totalSupply": "1000000000",
			"decimals": 8,
		},
		"141693c7292c0ba082ae768948102f38240e1e7dd0e80065267d2ab5b7053230"
	]
}
```

response

```json
{
  "jsonrpc": "2.0",
  "id": 3,
  "result": {
    "type": "ContractReward",
    "token": "13dd2c0ba082ae768948102f38240e6dde9dfa47a8a42d1fe6cc8606d0430381",
    "address": "qlc_3nihnp4a5zf5iq9pz54twp1dmksxnouc4i5k4y6f8gbnkc41p1b5ewm3inpw",
    "balance": "1000000000000000000",
    "previous": "0000000000000000000000000000000000000000000000000000000000000000",
    "link": "941693c7292c0ba082ae768948102f38240e1e7dd0e80065267d2ab5b705323d",
    "message": "0000000000000000000000000000000000000000000000000000000000000000",
    "data": "Rd0hfNn/ife2TO2kiGzGjd6d+keopCLRZeLOb5qDT60AABBBAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAABIAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAFgAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAANUprp6GAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAABBBb9SU8ZGcvxUyT07W5og0olly4+AunBGDtP5nLVHvVAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAGgb9SU8ZGcvxUyT07W5og0olly4+AunBGDtP5nLVHvVAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAANRTEMAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAABBBAAAAAAAAAAAAAAAAAAAAAAADUUxDAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA=",
    "timestamp": 1553990410,
    "vote": "0",
    "network": "0",
    "storage": "0",
    "oracle": "0",
    "extra": "0000000000000000000000000000000000000000000000000000000000000000",
    "representative": "qlc_3oftfjxu9x9pcjh1je3xfpikd441w1wo313qjc6ie1es5aobwed5x4pjojic",
    "work": "000000000000000",
    "signature": "00000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000"
  }
}
```



## mintage withdraw
- parameters
  - `string`,  token id
- returns
  - send block without sign and work
- example

request

```json
{
  "jsonrpc": "2.0",
  "id":3,
  "method":"nep5_mintageWithdraw",
   "params": [
		"13dd2c0ba082ae768948102f38240e6dde9dfa47a8a42d1fe6cc8606d0430381"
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
    "token": "13dd2c0ba082ae768948102f38240e6dde9dfa47a8a42d1fe6cc8606d0430381",
    "address": "qlc_3nihnp4a5zf5iq9pz54twp1dmksxnouc4i5k4y6f8gbnkc41p1b5ewm3inpw",
    "balance": "1000000000000000000",
    "previous": "0a5f919673c3a95b66c520b74a7b2416abf6fe6cc8606d04303819f81e6db1a1",
    "link": "941693c7292c0ba082ae768948102f38240e1e7dd0e80065267d2ab5b705323d",
    "message": "0000000000000000000000000000000000000000000000000000000000000000",
    "data": "Rd0hfNn/ife2TO2kiGzGjd6d+keopCLRZeLOb5qDT60AABBBAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAABIAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAFgAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAANUprp6GAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAABBBb9SU8ZGcvxUyT07W5og0olly4+AunBGDtP5nLVHvVAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAGgb9SU8ZGcvxUyT07W5og0olly4+AunBGDtP5nLVHvVAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAANRTEMAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAABBBAAAAAAAAAAAAAAAAAAAAAAADUUxDAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA=",
    "timestamp": 1553990410,
    "vote": "1000000",
    "network": "0",
    "storage": "0",
    "oracle": "0",
    "extra": "0000000000000000000000000000000000000000000000000000000000000000",
    "representative": "qlc_3oftfjxu9x9pcjh1je3xfpikd441w1wo313qjc6ie1es5aobwed5x4pjojic",
    "work": "000000000000000",
    "signature": "00000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000"
  }
}
```

l

## ledger process

get lock info by transaction id

- parameters
  - `block`, block with signature and work
- returns
  - `string` , if block is `ContractSend`, return neo unlock transaction id  , if block is `ContractReward` , return block hash
- example

request

```json
{
	"jsonrpc": "2.0",
	"id": 18,
	"method": "ledger_process",
	"params": [
		{
			"type": "ContractReward",
			"token": "a7e8fa30c063e96a489a47bc43909505bd86735da4a109dca28be936118a8582",
			"address": "qlc_17thgze57uyf3c8cjqun9uqpz6uoadp5y4tt56q6rbeznd7dif18oqz416y9",
			"balance": "10000000000000",
			"vote": "10000000000000000",
			"network": "0",
			"storage": "0",
			"oracle": "0",
			"previous": "ac7ca412d5e5458ed1d7437287a2f066bc12a6e6fb82584716fa5831d4dfaa21",
			"link": "0000000000000000000000000000000000000000000000000000000000000000",
			"message": "0000000000000000000000000000000000000000000000000000000000000000",
			"povHeight": 0,
			"timestamp": 1556464149,
			"extra": "0000000000000000000000000000000000000000000000000000000000000000",
			"representative": "qlc_3t18f6ruhp4n3jkqo7fnhzmcdunpwk9niqu5z9sg1otkhthnm6n1hdz5i4ho",
			"work": "00000000004db2c1",
			"signature": "efa9f4bc2a8310eb28d692a5cd03cd27b82f75576ea4a278c0539b33464264ca2475818581fde56b406252ce954e52ef9c0645a02bbefa3042ac118c6d3b6a09"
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



## getLockInfo

get lock info by transaction id

- parameters
  -  `string`, txid
- returns
  - lockinfo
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



## neoTransaction

deliver a neo transaction to neo chain and execute

- parameters
  - string neo transaction script 
- returns
  - string neo transaction  id
- example

request
```
    {
      "jsonrpc": "2.0",
      "id":3,
      "method":"nep5_neoTransaction",
    	"params": 
    "zGjd6d+keopCLRZeLOb5qDT60og0olly4+AunBGDtP5og0olly4+AunBGDtP5nLVHvVAAAAAAAAAAAAAAAAAAAAAFgAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAANUpog0olly4+AunBGDtP5nLVHvVAAAAAAAAAAog0olly4+AunBGDtP5nLVHvVAAAAABBBb9SU8ZGcvxUyT07W5og0olly4+AunBGDtP5nLVHvVAAAAAAAAAAAAAAAAAAAog0olly4+AunBGDtP5nLVHvVAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA"
    	]
    }
```
response
```
    {
      "jsonrpc": "2.0",
      "id": 3,
      "result": "66c520b74a7b2410a5f919673c3a95b6ad04303819f81e6db1a1bf6fe6cc8606"
    }
```