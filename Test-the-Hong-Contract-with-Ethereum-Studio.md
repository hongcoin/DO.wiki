We have setup unit test suites for the HONG contract, which developers can run in [Ethereum Studio](https://live.ether.camp/).

## Steps to test

1. Create an account in Ethereum Studio
2. Login and go to your workspace
3. In the command console, clone the Hong GitHub repo with
 `git clone https://github.com/hongcoin/DO.git`
4. There will be a new directory called DO. Enter it with `cd DO`
5. Create a directory for the compiled files
`mkdir compiled`
6. Install NodeJS dependencies
`npm install`
7. To test all cases, execute `mocha test test/*`.  To test a specific scenario `N`, execute `mocha test test/scenarioN`.