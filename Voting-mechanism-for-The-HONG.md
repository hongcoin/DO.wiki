_[This is a draft version. The content may change without prior notice before our final announcement. Check out at our Slack channel for latest information.]_

#Background

Every token holder of the HONG token holds the right to participate in every critical decision of the fund in its life cycle. There are two types of voting in the operation of The HONG fund - (1) Voting on the Blockchain, and (2) Voting outside the Blockchain. We will explain the difference between these two, and why this was designed.

#Voting

## Voting on the Blockchain

We defined in the HONG Smart Contract to let token holders vote for all the critical decisions of the fund. These critical actions include `kickoff`, `freeze` and `harvest`. All the voting records will be synchronized with the Ethereum Blockchain, and are transparent to the public.

### The critical actions

**`kickoff`** -- Target quorum: 25% of token issued

Kickoff the given fiscal year - Authorize management body to start the operation of the fund for the specified fiscal year. The required quorum for passing this voting is 25% of all token issued. Management fee will be issued to Management Body when the voting passes.

**`freeze`** -- Target quorum: 60% of token issued

If token holders are not satisfied with performance of Management Body, they can vote for the `freeze()` voting to indicate their preference. When `freezeQuorum` exceeds 60% of all token issued, the fund will be immediately suspended. All the available fund in multiple HONG Managed accounts will be transferred to `ReturnAccount` and available for all token holders to extract by `collectReturn()`. However, any fund we allocated to external project cannot be harvested anymore from this point.

There is `unfreeze()` function to let token holders change their decision after they vote for `freeze()`. This voting is only effective before `freezeQuorum` is met. Once `freezeQuorum` is met, all fund will be immediately transferred to `ReturnAccount`, which is an irreversible step. `unfreeze()` becomes meaningless after fund was frozen.

**`harvest`** -- Target quorum: 50% of token issued

At the final fiscal year, token holders can vote for `harvest()` to authorize Management Body to collect the reward from external projects to `ReturnAccount`.  The required quorum for passing this voting is 50% of all token issued.  After the fund is collected, management body will unlock the distribution feature to let all token holder collect their fund with `collectReturn()`.

## Voting outside the Blockchain

We understand there is some storage limitation with Ethereum blockchain, and everyone needs to spend some Ether to write to the blockchain. We designed the system to have minimum and necessary effort to process with the blockchain. A web platform will be set up for all the off-blockchain voting, including projects voting, and some non-critical operations by the Management Body.

## Note

We plan to have the target quorum as the stated percentage above. The value is subject to change before ICO begins.