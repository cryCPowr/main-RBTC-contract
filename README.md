# main-RBTC-contract

Money on Chain — smart contracts for a bitcoin-collateralized stablecoin (**Dollar on Chain, DoC**) and a passive-income token (**BitPro, BPRO**) on Rootstock (RSK). Version 3.0.7.

Deposits of Rootstock-BTC (RBTC) collateralize DoC; BitPro absorbs the USD–BTC rate fluctuations. See [docs/README.md](docs/README.md) for the full introduction.

## Repository layout

- `contracts/` — Solidity contracts (`token`, `governance`, `changers`, `base`, `interface`, `auxiliar`, `mocks`, `test-contracts`)
- `docs/` — contract documentation (GitBook source, see [docs/SUMMARY.md](docs/SUMMARY.md))
- `test/` — Truffle tests
- `scripts/` — helper scripts (deployment, testing, Ganache)
- `abis/` — generated contract ABIs
- `migrations/` — Truffle migrations

## Requirements

- Node.js (see `.nvmrc`)
- Truffle
- Ganache for local testing (via `scripts/run_ganache.sh`)

## Build & test

```bash
npm install
npm run truffle-compile   # truffle compile --all
npm test                  # compile + run the test suite
npm run truffle-test      # npx truffle test
npm run coverage          # solidity-coverage run
```

Other useful scripts (see `package.json`): `ganache-cli`, `truffle-test-regtest`, `migrate-development`, `deploy-reset-development`, `deploy-reset-regtest`, `deploy-reset-testnet`, `solium`, `eslint`.

## Documentation

- Contract docs in this repo: [docs/](docs/) — start at [docs/README.md](docs/README.md) and [docs/SUMMARY.md](docs/SUMMARY.md)
- Documentation wiki: https://docs.moneyonchain.com/main-rbtc-contract/

## License

Copyright MOC Investments Corp. 2020. All rights reserved — see [LICENSE](LICENSE).

Fork of [money-on-chain/main-RBTC-contract](https://github.com/money-on-chain/main-RBTC-contract).
