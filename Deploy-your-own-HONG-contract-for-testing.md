## Preparation

Download the latest release of contract code from our [release page](https://github.com/hongcoin/DO/releases). The contract code is named `HongCoin_[version].sol`. 

## To deploy a new contract

In order to deploy the contract, you will need to download a few things.
* Mist, or Ethereum Wallet
* Contract source code

### Steps
1. Open Mist or Ethereum Wallet, switch to TESTNET mode.
2. In the CONTRACT tab, click DEPLOY NEW CONTRACT.
3. Paste the source code obtained.
4. From the right hand side, pick "HONG" in the list of contract names.
5. Fill in the customized value of parameter settings.
6. Create contract by confirming your wallet password.

### Tips

* `_closingTime` is a timestamp. You can generate one easily with [This tool](http://www.4webhelp.net/us/timestamp.php)
* `_closingTimeExtensionPeriod` and `_lastKickoffDateBuffer` are input represented by the number of seconds.
* For internal testing, it is recommended NOT to set the value of `_tokensPerTier`, `_minTokensToCreate` and `_maxTokensToCreate` to be too high. There is a internal configuration to be 1 Ether to 100 Tokens as the initial rate.


## To Watch a deployed contract

[Our website](http://www.hongcoin.org/get-test-coins) has an explanation about how to watch a contract.
