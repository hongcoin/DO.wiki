# Introduction

In the smart contract, we have defined some variables that controls the execution of in the lifecycle of the contract. The values are visible in the blockchain. Anyone who watches the contract can check the status of the contract with their Ethereum wallet.

Here we list the variables we defined in the contract, with the description to each of them. By understanding the definition of the variables, interested parties can have a clearer idea about how the HONG contract works. 


## How to view contract functions of a contract?

After watching a contract in Mist, you will be able to see the following page. 
Contract functions are listed under the session `WRITE TO CONTRACT`:

[[https://github.com/hongcoin/DO/blob/master/images/contract_detail.PNG]]



## Types of functions defined in the HONG contract

There are three types of functions defined in the contract. Not all of them should be executed by any contract watchers.
The functions below are labelled with the corresponding caller type.
* For Management Body only `[MB]`
 * Functions prefixed `mgmt` are designed to be executed by Management Body only. No effect for HONG token holders.


* For token holders only `[HTH]`
 * Functions for token holders to vote for their decision. 


* Not for execution in blockchain `[NE]`
 * State checking functions that should not be called by token holders at any time. There will be no effect to the data in the contract.

Note: when the function is executed to the blockchain, the contract will check whether the caller is eligible to trigger the function or not. If an error occurs, it will simply exit the execution without any notification.

## Functions defined in the HONG contract

`mgmtDistribute()` - `[MB]`
* Management Body executes this function to distribute fund after investment is returned and approved by `harvest()` of token holders.
* Condition required:
  * `isHarvestEnabled` is `YES`
* Execution result: 
  * 20% of result ether balance will be transferred to management body wallet, the remaining 80% will be distributed to HONG token holders to claim.
  * Marking `isDistributionReady` to `YES`.


`kickoff()` - `[HTH]`
* Vote to support kickoff the next fiscal year.
* Execution result: 
  * `supportKickoffQuorum[FiscalYear]` increments by amount of token of the caller for the upcoming fiscal year
  * `votedKickoff[FiscalYear][CallerAddress]` becomes amount of token of the caller for the upcoming fiscal year
  * When the total voter exceeds target quorum, will trigger the following actions:
    * `isKickoffEnabled[FiscalYear]` set to `YES`
    * `currentFiscalYear` increment by `1`
    * `lastKickoffDate` set to current time
    * If this is the first fiscal year:
      * `annualManagementFee` set to 2% of total available fund
      * `isInitialKickoffEnabled` set to `YES`

      
`harvest()` - `[HTH]`
* Vote to support harvest of the fund.
* Execution result: 
  * `supportHarvestQuorum` increments by amount of token of the caller
  * `votedHarvest[CallerAddress]` becomes amount of token of the caller
  * When the total voter exceeds target quorum, will trigger the following actions:
    * `isHarvestEnabled` set to `YES`


`refund()` - `[HTH]`
* Vote to claim refund before ICO target is reached.
* Execution result: 
  * Caller gets back ether
  * Reset balance of caller to `0`


`isMinTokensReached()` - `[NE]`
* Internal state function to indicate whether or not the minimum target of ICO is reached.

`isMaxTokensReached()` - `[NE]`
* Internal state function to indicate whether or not the maximum target of ICO is reached.


`collectReturn()` - `[HTH]`
* Action to claim ether back after the lifecycle of the HONG contract completes. (After freeze or harvest is triggered)
* Condition required:
  * `isDistributionReady` is `YES`
* Execution result: 
  * Token holders get ether back based on their token in proportion with total amount of tokens issued.

`freeze()` - `[HTH]`
* Vote to freeze the HONG fund.
* Execution result: 
  * `votedFreeze[msg.sender]` increment by `balanceOf[WalletAddress]`.
  * When the total voter exceeds target quorum, will trigger the following actions:
    * Ether in all HONG managed accounts (Main account, `extraBalance`, `ManagementFeePoolWallet`, `HONGRewardAccount`) will be transferred to `ReturnAccount` immediately.
    * `isFreezeEnabled` is set to `YES`


`unFreeze()` - `[HTH]`
* Vote to cancel the freeze action. This function will be ineffective once the `freezeQuorum` is reached.
* Condition required:
  * Caller has to vote for `freeze` before
* Execution result: 
  * `votedFreeze[msg.sender]` decrement by `balanceOf[WalletAddress]`.

  
`mgmtInvestProject(WalletAddress, Balance)` - `[MB]`
* Management Body executes this function to send ether to external wallet address for investment, after it is approved by token holders.
* Execution result: 
  * Ether `Balance` will be sent to external `WalletAddress`.
  

`transfer(WalletAddress, Balance)` - `[HTH]`
* Token holders transfer token to other wallet address on Ethereum.
* Execution result: 
  * `balanceOf[WalletAddress]` decrement by `Balance`
  * If the token holder has voted for `kickoff`, `freeze` and `harvest`, the votedQuorum will be deducted by amount of tokens to be transferred.


`createTokenProxy(WalletAddress)` - `[HTH]`
* Ether holder sends ether to exchange some HONG tokens.
* Note: Ether holders can send ether to `ContractAddress` of the HONG address to purchase HONG tokens.


`mgmtIssueBountyToken(WalletAddress)` - `[MB]`
* Management Body executes this function to issue bounty token to target wallet address given by bounty reward owners.
* Execution result: 
  * `balanceOf[WalletAddress]` increment by the amount of tokens issued.


## More about the contract

- [Wiki page: _About the Smart Contract: Understanding the variables_](https://github.com/hongcoin/DO/wiki/About-the-Smart-Contract:-Understanding-the-variables)
