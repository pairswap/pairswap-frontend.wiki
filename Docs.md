## KO Exchange DEX

- IP:
  - Dev: 143.110.153.236
  - Staging: 18.212.183.4

- Tech stacks: `NextJs` `React` `EtherJS` `Ethereum` `Cardano` `Solana`.
- Supported chains (testnet): ETH-based chains (Polygon, BSC, Fantom, Avalanche, Goerli), Cardano, Solana.
- Supported tokens (testnet): TIGER, KANGAROO, MOUSE, MONKEY, BUNNY, ADA.
- Supported wallets (testnet):
  - ETH-based chains: Metamask, Coinbase
  - Cardano: Nami, Eternl, Typhon
  - Solana: Phantom
- Pages:
  - [Home](https://app.ko.exchange): DEX page
  - [Wallet](https://app.ko.exchange/wallet): show all token balances
  - [History](https://app.ko.exchange/history): show all transaction history
  - [Support](https://app.ko.exchange/support): support form
  - [Faucet](https://faucet.ko.exchange): faucet to get testnet tokens

## Flow

#### Context

```javascript
<ErrorProvider>
  <TokenProvider>
    <ChainProvider>
      <Web3Provider>...</Web3Provider>
    </ChainProvider>
  </TokenProvider>
</ErrorProvider>
```

- ErrorProvider: handle all errors
- TokenProvider: get supported tokens from config
- ChainProvider: show supported chains base on selected token
- Web3Provider: integrate with web3 wallets and choose one from supported wallets

#### Request

- Ethereum:
  - Use `EtherJS` to get token balances, approve and transfer tokens
  - Use injected wallet to connect, get account, balance, sign
- Cardano:
  - Use `Random-Improve` coin selection algorithm from Nami wallet
  - Use `cardano-serialization-lib` to get token balance, build transaction
  - Use injected wallet to sign and submit transaction
- Solana:
  - Use `@solana/web3.js` and `@solana/spl-token` to get token balance, build transaction
  - Use injected wallet to sign and submit transaction
- Restful API:
  - Get gas fee in token
  - Get and post transaction history
  - Post support-form

#### Wallet provider interface

```javascript
  init() {}

  enable() {}

  connect() {}

  getBalance() {}

  getTokenBalance() {}

  getAccount() {}

  getChainId() {}

  addChain() {} // Optional

  changeChain() {} // Optional

  getCurrentAllowance() {} // Optional

  checkApproval() {} // Optional

  approve() {} // Optional

  transfer() {}
```



