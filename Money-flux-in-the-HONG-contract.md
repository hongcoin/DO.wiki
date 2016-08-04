_[This is a draft version. The content may change without prior notice before our final announcement. Check out at our Slack channel for latest information.]_

#Abbreviation

In the HONG smart contract, we defined 5 accounts that is managed by the HONG fund. These accounts are:
- The Main Account  `mainAccount`
- Extra Balance Account  `extraBalance`
- Management Fee Pool Wallet `ManagementFeePoolWallet`
- Reward Account  `HONGRewardAccount`
- Return Account  `ReturnAccount`

# Flux of the fund

![Flux of the money in the HONG](https://github.com/hongcoin/DO/blob/master/images/HongCoin_moneyFlow.png)

### Description to the above diagram

**Step A:** In the Initial Coin Offering (ICO) period, Ether holders send Ether to our `mainAccount` wallet address to exchange HONG tokens.

**Step B:** After the fund is locked<sup>1</sup>, token holders can start to vote for `kickoff` with parameter `1` for the first year (`2` for the next year, etc). Once the `kickOffQuorum`<sup>2</sup> is met, balances in `extraBalance` will be merged with `mainAccount`. 8% of total Fund will be transferred to `ManagementFeePoolWallet` for 4 years of management fee, and the remaining fund will be kept for future investment.

**Step C:** 2% of total initial fund will be transferred from `ManagementFeePoolWallet` to Management Body's external account after `kickOffQuorum` is met every fiscal year.

**Step D:** When a project is approved by voting in our web platform (outside the blockchain), management body will issue command to invest fund to external address.

**Step E:** Any investment rewards will be sent to `HONGRewardAccount`.

**Step F:** At the final fiscal year, token holders can vote for `harvest()`. When `harvestQuorum` is met, all the remaining fund in `mainAccount`, `ManagementFeePoolWallet` and `HONGRewardAccount` will be transferred to `ReturnAccount`.

**Step G:** Final step - management body executes command to enable distribution of 80% of the fund to all token holders. Remaining 20% of the fund will be distributed to management body's external wallet as the reward to their hard work.

### Note

<sup>1</sup>: More information of ICO process is available [here](https://github.com/hongcoin/DO/wiki/ICO-Period-and-Target)

<sup>2</sup>: More information of Voting mechanism is available [here](https://github.com/hongcoin/DO/wiki/Voting-mechanism-for-The-HONG)