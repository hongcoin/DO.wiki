_[This is a draft version. The content may change without prior notice before our final announcement. Check out at our Slack channel for latest information.]_

#Background

The HONG token holders holds the right to participate in every critical decision of the fund in its life cycle. The idea is to let every token holder vote for the decision. There are two kinds of voting in the operation of The HONG fund - (1) Voting on the Blockchain, and (2) Voting outside the Blockchain.

#Voting

## Voting on the Blockchain

We defined in _The HONG_ Smart Contract to let token holders vote for all the critical decisions of the fund. These critical actions include `kickoff`, `freeze` and `harvest`.

### The critical actions

**`kickoff`**

Kickoff the given fiscal year - Authorize management body to start the operation of the fund for the specified fiscal year. The required quorum for passing this voting is 25% of all token issued. Management fee will be issued to Management Body when the voting passes.

**`freeze`**

If token holders are not satisfied with performance of Management Body, they can vote for the `freeze` voting to indicate their preference. When `freeze` quorum exceeds 50% of all token issued, the fund will be immediately suspended. All the available fund in multiple HONG Managed accounts will be transferred to `ReturnAccount` and available for all token holders to extract by `collectReturn()`. However, any fund we allocated to external project cannot be harvested anymore from this point.

There is `unfreeze()` function to let token holders change their decision after they vote for `freeze()`.

**`harvest`**

At the final fiscal year, token holders can vote for `harvest()` to authorize Management Body to collect the reward from external projects to `ReturnAccount`.  The required quorum for passing this voting is 50% of all token issued.  After the fund is collected, management body will unlock the distribution feature to let all token holder collect their fund with `collectReturn()`.

## Voting outside the Blockchain

We will have a web platform for voting the projects and some daily operations.
