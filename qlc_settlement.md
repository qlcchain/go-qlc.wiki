# Settlement 

## Backgroud

In order to simplify the settlement smart contract, we plan to implement a settlement smart contract template to generate different settlement smart contracts without writing any code. As settlement portal(front end), I am able to generate smart contract by the contract tempalte RPC interfaces.

The contract template provides interfaces for processing CDR data. By the RPC interfaces, we can save CDR data to block chain.
As CDR parser, i am able to store CDR which collected from PCCWG or CSL to blockchain.

Finally, the contract template also provides interfaces for generating reports. As settlement portal(front end), I am able to query  records by smart contract RPC interfaces to generate reports.

notic: 

- create/sign settlement contract processes are similar to `NEO wrapper`
- RPC interface prefix is `settlement`, `GetCreateContractBlock` will be register as `settlement_getCreateContractBlock`
- currently there is no SLA rules, will define them when SLA rules are availabe
- perhaps CDR data structure will be changed when CDR API ready
- perhaps generate reports interface will be changed in the future

## Create/Sign settlement contract

### sequence digram

![settlement_contract](qlc_settlement.assets/settlement_contract-0716585.svg)

### Interfaces

#### Data structure

```go
// Contractor 
type Contractor struct {
	Address types.Address `msg:"a,extension" json:"address"`
	Name    string        `msg:"n" json:"name"`
}

type CreateContractParam struct {
	PartyA      Contractor       `msg:"pa,extension" json:"partyA"`
	PartyB      Contractor       `msg:"pb,extension" json:"partyB"`
	PreHash     types.Hash       `msg:"pre,extension" json:"previous"`
	ServiceId   string           `msg:"s" json:"serviceId"`
	MCC         int              `msg:"mcc,extension" json:"mcc"`
	MNC         int              `msg:"mnc,extension" json:"mnc"`
	TotalAmount uint64           `msg:"t" json:"totalAmount"`
	UnitPrice   uint64           `msg:"u" json:"unitPrice"`
	Currency    string           `msg:"c" json:"currency"`
	SignDate    int64            `msg:"t1" json:"signDate"`
	SignatureA  *types.Signature `msg:"sa,extension" json:"signatureA"`
}

type ContractParam struct {
	CreateContractParam
	ConfirmDate int64            `msg:"t2" json:"confirmDate"`
	SignatureB  *types.Signature `msg:"sb,extension" json:"signatureB,omitempty"`
}

// SettlementContract settlement contract for RPC
type SettlementContract struct {
	abi.ContractParam               //contract params
	Address           types.Address // settlement smart contract address
}

```

#### RPC

- for create and sign smart contract

    ```go
    // GetCreateContractBlock
    // generate ContractSend block to call smart contract for generating settlement contract as PartyA
    // @param addr common settlement smart contract address
    // @param param smart contract params
    // @return state block to be processed
    func GetCreateContractBlock(addr *types.Address, param *abi.CreateContractParam) (*types.StateBlock, error) {}

    // GetSignContractBlock
    // generate ContractSend block to call smart contract for signing settlement contract as PartyB
    // smart contract address = hash(*abi.CreateContractParam)
    // param.SignatureB = sign(hash(*abi.CreateContractParam) + param.ConfirmDate)
    // @param param sign settlement contract address created by PartyA
    // @return state block(without signature) to be processed
    func GetSignContractBlock(param *abi.ContractParam) (*types.StateBlock, error) {}
    ```

- for query contract data

    ```go
    // GetContractsByAddress query all related settlement contracts info by address
    // @param addr user qlcchain address
    // @param count max settlement contract records size
    // @param offset offset of all settlement contract records(optional)
    // @return all settlement contract
    func (s *SettlementAPI) GetContractsByAddress(addr *types.Address, count int, offset *int) ([]*SettlementContract, error) {}

    // GetContractsAsPartyA query all settlement contracts as Party A info by address
    // @param addr user qlcchain address
    // @param count max settlement contract records size
    // @param offset offset of all settlement contract records(optional)
    // @return all settlement contract as PartyA
    func (s *SettlementAPI) GetContractsAsPartyA(addr *types.Address, count int, offset *int) ([]*SettlementContract, error) {} 

    // GetContractsAsPartyA query all settlement contracts as Party B info by address
    // @param addr user qlcchain address
    // @param count max settlement contract records size
    // @param offset offset of all settlement contract records(optional)
    // @return all settlement contract as PartyB
    func (s *SettlementAPI) GetContractsAsPartyB(addr *types.Address, count int, offset *int) ([]*SettlementContract, error) {}
    ```

## Process CDR

### sequence diagram
![settlement_cdr](qlc_settlement.assets/settlement_cdr-0716583.svg)

### Interfaces

#### Data structure

```go
// abi.CDRParam
type CDRParam struct {
    smsDt        string
    messageID    string
    sender       string
    destination  string
    dstCountry   string
    dstOperator  string
    dstMcc       string
    dstMnc       string
    sellPrice    float64
    sellCurrency string
    //connection         string
    customerName  string
    customerID    string
    sendingStatus string
    dlrStatus     string
    //clientIp           string
    //failureCode        string
    //dlrDt              string
    //buyPrice           float64
    //buyCurrency        string
    //mnpPrice           string
    //mnpCurrency        string
    //supplierGateName   string
    //supplierGateID     string
    //supplierCustomerID string
    //briefMessage       string
    //foreignMessageID   string
}

// TODO: to be confirmed
type CDRParam struct {
    abi.CDRParam
}
```

#### RPC

```go
// GetProcessCDRBlock save CDR data for the settlement
// @param addr settlement smart contract address
// @param params CDR params to be processed
// @return contract send block to be processed
func (s *SettlementAPI) GetProcessCDRBlock(addr *types.Address, params []*CDRParam) ([]*types.StateBlock, error) { }
```

## Generate reports data structure and interface

```go
// TODO: report data te be confirmed
type SettlementRecord struct {
    Address                  types.Address // smart contract address
    Customer                 string
    CustomerSR               string
    Country                  string
    Operator                 string
    ServiceId                string
    MCC                      int
    MNC                      int
    Currency                 string
    UnitPrice                float64
    SumOfBillableSMSCustomer int64
    SumOfTOTPrice            float64
}

// TODO: query condition to be confirmed, maybe more interface?
// GenerateReport Generate reports for specified contracts based on start and end date
// @param addr user qlcchain address
// @param start report start date
// @param end report end data
// @return settlement records for report
func (s *SettlementAPI) GenerateReport(addr *types.Address, start, end time.Time) (*[]SettlementRecord, error) { }
```