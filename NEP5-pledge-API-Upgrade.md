

# Introduce

Because the nep5 interface sometimes response timeout, the interface need to be upgraded. By wrapper log,  The  time-consuming operations include checking the pledge information on the neo node, calculating block work,  processing block and wait for block confirmed. And the main interfaces involved are `ledger_process`  and `nep5_benefitPledge`.



The main modification is to change the above interface from synchronous call to asynchronous call. 

like `ledger_process`,  synchronous operation is that the client initiates a request, and then waits for the response until a result is returned. 

If  use asynchronous operation, client can get response immediately. first,  client  gets a unique id but not the real processing results, because at this time the server has not completed the processing .   Then,  client can query the real result by this unique id later (maybe 10 seconds later)



# RPC API

## ledger_process

`ledger_process`   changes  to  `ledger_processAsync`  and `ledger_processCheck`

client can call `ledger_processAsync` first, and get a unique id from the response immediately, then client can call `ledger_processCheck` later  to check whether the execution result can be obtained.

### ledger_processAsync

- parameters

  - parameters are same as `ledger_process` , see [detail](https://github.com/qlcchain/go-qlc/wiki/NEP5-pledge-API#ledger_process)
- returns

  - `string` , unique id

- example

request:

```
{
  "jsonrpc": "2.0",
  "id": 3,
  "method": "ledger_processAsync",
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

response:

```
{
  "jsonrpc": "2.0",
  "id": 18,
  "result": "8bd4-78a4-e731-2736"
}
```



### ledger_processCheck

- parameters

  - `string`  , unique id from `ledger_processAsync`
- returns

  - returns are same as `ledger_process` , see [detail](https://github.com/qlcchain/go-qlc/wiki/NEP5-pledge-API#ledger_process)，
  - if no error return , means  execute successfully and get the right response
  - if return error and  error is `NotCompleted`,  means that  server is still executing and no results have been produced yet, so client should call `ledger_processCheck` again later.  if error is not `NotCompleted` , means  exception occurred and execution failed

- example

request:

```
{
	"jsonrpc": "2.0",
	"id": 3,
	"method": "ledger_processCheck",
	"params": ["8bd4-78a4-e731-2736"]
}
```

response:

- no error return, means  execution is complete and successful

```
{
  "jsonrpc": "2.0",
  "id": 18,
  "result": "e871b861f88df5628bcfd39f731391293a0f53ad8478eb265a7f4792a1f7587f"
}
```
- error return and error is `NotCompleted`, means execution is  not complete, should call  `ledger_processCheck` again
```
{
  "jsonrpc": "2.0",
  "id": 3,
  "error": {
    "code": -32000,
    "message": "NotCompleted"
  }
}
```

- error return and error is not  `NotCompleted`, means execution fail

```
{
  "jsonrpc": "2.0",
  "id": 3,
  "error": {
    "code": -32000,
    "message": "process pledge send block error"
  }
}
```



## nep5_benefitPledge

`nep5_benefitPledge`  changes  to  `nep5_benefitPledgeAsync` 和 `nep5_benefitPledgeCheck`

### nep5_benefitPledgeAsync

- parameters
  - parameters are same as `nep5_benefitPledge` , see [detail](https://github.com/qlcchain/go-qlc/wiki/NEP5-pledge-API#nep5_benefitpledge)
- returns
  - `string` unique id
- example

request

```
{
	"jsonrpc": "2.0",
	"id": 3,
	"method": "nep5_benefitPledgeAsync",
	"params": [
	    "cdd66670fe05305adfa680abd8bd478a4e7312736d39bf17840e54277df1da05"
	]
}
```

response

```
{
    "jsonrpc": "2.0",
    "id": 3,
    "result": "8bd4-78a4-e731-2736"
}
```



### nep5_benefitPledgeCheck

- parameters

  - `string`  , unique id from `nep5_benefitPledgeAsync`
- returns

  - returns are same as `nep5_benefitPledge` , see [detail](https://github.com/qlcchain/go-qlc/wiki/NEP5-pledge-API#nep5_benefitpledge), 
  - if no error return , means  execute successfully and get the right response
	- if return error and  error is `NotCompleted`,  means that  server is still executing and no results have been produced yet, so client should call `nep5_benefitPledgeCheck` again later.  if error is not `NotCompleted` , means  exception occurred and execution failed

- example

request:

```
{
	"jsonrpc": "2.0",
	"id": 3,
	"method": "nep5_benefitPledgeCheck",
	"params": ["8bd4-78a4-e731-2736"]
}
```

response:

- no error return, means  execution is complete and successful
```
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

- error return and error is `NotCompleted`, means execution is  not complete, should call  `nep5_benefitPledgeCheck` again
```
{
  "jsonrpc": "2.0",
  "id": 3,
  "error": {
    "code": -32000,
    "message": "NotCompleted"
  }
}
```

- error return and error is not  `NotCompleted`, means execution fail

```
{
  "jsonrpc": "2.0",
  "id": 3,
  "error": {
    "code": -32000,
    "message": "process pledge send block error"
  }
}
```




# Client Changes

## BenefitWithdraw

Most of the timeout situations occur during withdraw operate , and the relevant API is `ledger_process`, so  call  `ledger_process` should change to call `ledger_processAsync` and `ledger_processCheck`

the withdraw flow can change to :  (the original operation is [link](https://github.com/qlcchain/go-qlc/wiki/NEP5-pledge-API#benefit-withdraw))

- `nep5_benefitWithdraw`
- `ledger_processAsync`
- `ledger_processCheck`



## BenefitPledge

BenefitPledge operation  has problems sometimes , but not sure if it is a timeout problem.  If later determined that it is also the same problem , can also be changed like this.

the relevant API is `nep5_benefitPledge`, so  call  `nep5_benefitPledge` should change to call `nep5_benefitPledgeAsync` and `nep5_benefitPledgeCheck`

the pledge flow can change to :  (the original operation is [link](https://github.com/qlcchain/go-qlc/wiki/NEP5-pledge-API#benefit-pledge))

- `nep5_prePareBenefitPledge`
- `nep5_benefitPledgeAsync`
- `nep5_benefitPledgeCheck`
- `ledger_process`


