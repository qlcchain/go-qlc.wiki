# QLC-Defi Introduction

## Contents

There‘re mainly 2 parts of QLC-Defi project:

1. NEP5 QLC Swap to ERC20 QLC
2. QuickSwap Dex exchange





![QLC-Defi-1](./QLC-Defi-1.png)



## NEP5 QLC Swap to ERC20 QLC

### Description 

Support NEP5 QLC Holder Swap NEP5 QLC from NEO to Ethereum with ERC20 QLC at ration 1:1, With ERC20 QLC, QLC holder could easily participate in DeFi World.

### WorkFlow

https://github.com/qlcchain/eth-staking-contracts/wiki/NEP5-TO-ERC20-Token-Swap

### Interfaces

https://docs.qlcchain.online/eth-staking-contracts/ 





## QuickSwap Dex 

### Description

QuickSwap is an experiment fork from uniswap which the most famous AMM(auto market maker)Dex using x*y=c as its curve.  QuickSwap follow on the basic AMM exchange rules with two main optimization：

1. Reduce traders' slippage
2. Enhance Liquidity Providers' interest or Mitigating Impermanent Loss



![QuickAMM](./QuickAMM.png)

#### Reduce traders' slippage

Slippage happens when trading on AMM exchange, especially when trading large amount of tokens. 

> Let's say there's a ETH/DAI pair with price 1ETH = 400DAI, there are 10 ETH and 4000DAI in the pool. Alice would like to trade 2 ETH to DAI which is 800 without slippage. Let's say how much Alice can get in uniswap.
>
> Begin:
>
> $ 10 * 4,000 = 40,000 $
>
> When Alice put 2 ETH in the pool:
>
> $ (10+2)*(4,000-dy) = 40,000 $
>
> $ dy = 666.67 $
>
> Slippage is $ 800 - 666.67 = 133.33 $

QuickSwap will use oracle to get the market price, when trading happens, QuickSwap protocol will identify it's a “Forward Trading” or "Backward Trading". “Forward Trading” means trader will lose slippage while "Backward Trading" means trader will got arbitrage comparing to the market price.

When “Forward Trading”  happens, Trader will mint a specific amount of "Slippage Token" together with the output token, Trader could burn the "Slippage Token" to get "QLC" as the compensation of Slippage.

"Backward Trading" happens when the pool provider higher return that the market, QuickSwap protocol will save half of arbitrage space, which will return to “Forward Trading” traders and Liquidity providers.



#### Enhance Liquidity Providers' interest 

besides the trading fee, Liquidity Providers in QuickSwap could get half of the saving arbitrage space as QLC, so it make the LPs has higher interest than uniswap



### WorkFlow

#### Liquidity Provider

1. Add Liquidity token to the pool, eg ETH and DAI pair, got LP tokens.
2. Burn LP token to get Liquidity token and plus QLC back.

#### Traders

##### Forward trading

1. Put in A token and Got B token and Slippage Token.
2. Burn Slippage Token to get QLC as the compensation of Slippage.

##### Backward Trading

1. Put in A token and Got B token which is higher than trading in other market.



### Interfaces

  ##### Interface from Contract

 Be adding by Wenchao/LC.

##### User operating interfaces

1. Reference from Uniswap

   > https://app.uniswap.org/#/swap
   >
   > https://uniswap.info/home
   >
   > Github: https://github.com/Uniswap/uniswap-interface
   >
   > Github: https://github.com/Uniswap/uniswap-info

2. Basic elements needed

   - Liquidity providers to add and remove Liquidity 

   - Traders to trade Token

   - SP token holders to claim QLC

   - Numbers and Status of the whole protocol

     