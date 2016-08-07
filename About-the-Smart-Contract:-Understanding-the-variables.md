# Introduction

In the smart contract, we have defined some variables that controls the execution of in the lifecycle of the contract. The values are visible in the blockchain. Anyone who watches the contract can check the status of the contract with their Ethereum wallet.

Here we list the variables we defined in the contract, with the description to each of them. By understanding the definition of the variables, interested parties can have a clearer idea about how the HONG contract works. 


## How to view contract variables of a contract?

After watching a contract in Mist, you will be able to see the following page. 
Contract variables are listed under the session `READ FROM CONTRACT`:

[[https://github.com/hongcoin/DO/blob/master/images/contract_detail.PNG]]



## Variables defined in the HONG contract

`weiPerInitialHONG`:
* The initial price of a HONG token in unit `wei`. This is a constant value of `10**16`.


`votedHarvest[_address]`:
* The amount of tokens that an address has voted for `harvest()`. Paste an wallet address in the text field to lookup the value.


`supportHarvestQuorum`:
* The total number of tokens that has voted to harvest().


`divisor`:
* Current divisor between Ether & HONG. 
(Example: when divisor = 100, 1 Ether = 100 HONG; when divisor = 101, 1.01 Ether = 100 HONG, etc.)


`tokensCreated`:
* Total tokens that has been created in the HONG contract from Ether deposit.


`isDistributionReady`:
* This indicates whether or not the fund is ready for distribution, either after `freeze()`, or `mgmtDistribute()`.


`votedKickoff[_fiscal][_address]`:
* The amount of tokens that an address has voted for `kickoff()` with a specified fiscal year. Paste an wallet address in the text field to lookup the value.


`closingTime`:
* The closing time of ICO set when deploying the contract. 
* Result: A Unix timestamp of the closing time.


`isDayThirtyChecked`:
* The indicator to whether or not the result condition at closingTime of ICO is checked. (See our [Wiki page: _ICO Period and Target_](https://github.com/hongcoin/DO/wiki/ICO-Period-and-Target) for details)


`isFreezeEnabled`:
* This indicates whether or not the fund is frozen.
* Result:
 * `YES` - All fund are transferred to `ReturnAccount` and the ether will be ready for distribution if `isDistributionReady` is `YES`.
 * `No` - The fund is in operation.


`isDistributionInProgress`:
* The internal variable to check state of distribution progress. To prevent reentrance atttack.


`lastKickoffDate`:
* This indicates the date which the kickoff quorum is matched for the current fiscal year.


`supportFreezeQuorum`:
* The total number of tokens that has voted to `freeze()`.


`balanceOf[_address]`:
* Check the tokens balance of any address.


`isInitialKickoffEnabled`:
* This indicates whether or not the fund has its first `kickoff()` approved.


`isFundLocked`:
* After fund reaches ICO target, it will be locked. After fund is locked, no more `refund()` can be triggered by token holders.
(See our [Wiki page: _ICO Period and Target_](https://github.com/hongcoin/DO/wiki/ICO-Period-and-Target) for details)


`votedFreeze[_address]`:
* The amount of tokens that an address has voted for `freeze()`. Paste an wallet address in the text field to lookup the value.


`isHarvestEnabled`:
* This indicates if the condition for `harvest()` is reached. Once it is reached, MB can trigger `mgmtDistribute()` to proceed to the fund distribution process.


`supportKickoffQuorum[_fiscal]`:
* The total amount of tokens that has voted for `kickoff()` for a specified fiscal year.


`isKickoffEnabled[_fiscal]`:
* This shows whether `kickoff()` in a specified fiscal year is approved or not. 


`bountyTokensCreated`:
* This indicates how many bounty tokens has been created.


`annualManagementFee`:
* The amount of management fee to be sent to MB in every fiscal year. The value is calculated based on total amount of fund we have collected in the ICO period.


`isDaySixtyReached`:
* This indicates whether the ICO period has lasted to the end of the extension. 
(See our [Wiki page: _ICO Period and Target_](https://github.com/hongcoin/DO/wiki/ICO-Period-and-Target) for details)


`returnCollected[_address]`:
* The record of which wallet address has collected its return by calling `collectReturn()`.


`currentFiscalYear`:
* This indicates which fiscal year it is right now.


## More about the contract

- [Wiki page: _About the Smart Contract: Understanding the functions_](https://github.com/hongcoin/DO/wiki/About-the-Smart-Contract:-Understanding-the-functions)

