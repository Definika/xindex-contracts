# Xindex

[![License: BUSL-1.1](https://img.shields.io/badge/License-BUSL--1.1-blue.svg)](LICENSE)

This repository publishes Xindex's contracts: their source, tests, ABIs, deployment scripts and documentation. Its
`src/` is the build the testnets run (see [Deployments](#deployments)). The team's internal design records, review
reports, changelog and operator tooling, the keeper among them, are kept in a private repository, so a reference here to
`docs/design/`, `audits/`, `keeper/`, `ARCHITECTURE.md`, `CHANGELOG.md` or `CLAUDE.md` does not resolve.

Xindex is a protocol for index tokens, built for three deployments of the same contracts that share nothing:
Ethereum, BNB Chain and Base, each holding its own chain's tokens. A wallet the factory's owner approved creates an
index of 2 to 200 listed assets at weights it chooses, and anyone can mint, redeem and trade it. Each index is an
ERC-20 fully backed in kind: minting deposits the basket and redeeming returns it. An auction brings an index back
toward its weights: only the factory's owner or guardian opens one, each start posting their quote, and anyone fills
it. No contract reads a price. A rebalance is judged on units, and is then held to the quote's prices, a check that
can only refuse a fill.

## How it works

- **Create, and buy.** `WeightedIndexFactory.createAndIssue` deploys an index, a clone of `WeightedHub`, with its own
  name, symbol, components and weights, and issues its first shares in the same call: creating an index is buying
  it. The basket is pulled from the creator, who approved the index's address, which `predictIndexAddress` gives,
  before it existed. `createIndex` creates one with no shares, for an index too wide for one transaction (the two
  together fit up to about 125 components). No contract compares a creation's units with its weights: that would
  need a price. Only a wallet the factory's owner approved can create (`setApprovedCreator`), and the team creates on
  the weights, at the app's prices. The components never change. The weights change only when the index's creator
  proposes new ones (`proposeWeights`) and 7 days pass without the owner, the guardian or the creator cancelling
  them; anyone then executes the change, and the units follow at the next rebalance. A partner takes over an index
  by its creator role, which moves to any account.
- **Mint and redeem.** `issue` takes each component in proportion to the shares minted, and `redeem` burns shares and
  pays the components out. No oracle sits on either path, so nothing can block an exit. `redeemSkipping` exits around a
  frozen component, which can be claimed later.
- **Trade with stablecoins.** `IndexZap` mints with USDC or USDT and burns to USDC or USDT in one transaction,
  through Uniswap's Universal Router (V3 and V4 pools) and, leg by leg, the chain's own DEX (PancakeSwap on BNB
  Chain, Aero on Base); a USDC permit spares the approval, so the mint is one
  transaction, signed after the permit itself. The two stablecoins are the only currencies, on each chain its own:
  no mint, burn, buy or sale takes ether. The one place ether enters is the
  factory's creation fee, zero until the owner sets one, which an approved creator pays when it creates an index.
  `BasketBuilder` does the same over several transactions for baskets too wide for one. `MintRequests` holds limit
  orders anyone can fill.
- **Rebalance.** Only the factory's owner or guardian starts a rebalance, and every start posts their quote: a price
  of theirs for each component, fixed for that proposal, and a tolerance (`startRebalance(keepMask, prices,
  tolerance)`). An index's first start waits its own interval (7 to 91 days) from its creation, and every later one a
  week from the last fill. After 2 hours of notice, a 4-hour auction lets any contract settle it. The executor names
  the units each component is to have, and the index accepts them only if their weighted gain clears a bar that halves
  every twelve minutes. The bar falls until some executor finds the trade worth making. One fill takes at most 20% of
  a component and at most doubles one, and never lowers the weighted product of the units, a constant-weight pool's
  invariant. A fill the units accept must then bring in, at the quote's prices, at least what it takes less the
  tolerance: so an executor bidding alone keeps at most the tolerance of what it trades, counted at prices fixed at
  the start, and the market's move since the start on top. Competition, filling earlier, returns the rest. An index
  whose owner and guardian post no quote does not rebalance; holders mint and redeem throughout.
- **Fees.** Creator and platform fees on mint and redeem, and an optional streaming fee, all paid in new shares. No fee
  moves a component.

```
                  createAndIssue(name, symbol, [{token, weight, units}, ...], params, shares, to)
   creator ──────────────────────────────────► WeightedIndexFactory ──CREATE2 clone───► WeightedHub (ERC-20)
                                               │ listings (the owner's,               │ holds the basket
                                               │ at once), guardian,                  │ issue / redeem in kind
                                               │ registry, weight changes             │ redeemSkipping / claim
                                                                                      │
   owner or guardian ── startRebalance(keepMask, prices, tolerance) ────────────────► │ 2 hours of notice
   executor ── executeRebalance(newUnits, data) ────────────────────────────────────► │ gain ≥ bar(t), the quote, callback
                                                                                      │
   user ── mintWithToken(USDC) ──► IndexZap ── exactOutput swaps ──► Universal Router ─► V3 / V4
        ◄─ burnToToken(USDT)  ───     │      ◄─ exactInput swaps  ──                  │
                                      └──────── issue() / redeem() ───────────────────┘

   requester ── requestMint(USDC, minShares) ──► MintRequests ◄── fill(id) ── anyone holding shares
             ◄─ at least minShares ────────────   (escrow)    ── the USDC ──►
```

## Roles and limits

| Who | Can | Cannot |
|---|---|---|
| Factory owner | List a token, in force at once (`listToken`), and delist one. Approve the wallets that create indexes (`setApprovedCreator`), at once. Set the fee policy for indexes created afterwards. Start a rebalance, always with a quote, and cancel one. Pause minting on one index or on all (`pauseMinting`), and resume it (`resumeMinting`, the owner alone). Cancel a pending weight change. Propose a new guardian, who takes the role after 7 days. Hand ownership on, in two steps. | Move funds, shares or components. Pause redeeming, claims, transfers or rebalances. Upgrade anything. Renounce ownership. |
| Guardian | Start a rebalance with a quote, with or without a keep mask that holds a frozen component's units, and cancel one. Delist a token. Pause minting. Cancel a pending weight change. Cancel a guardian change that would remove the role. | Resume minting, list a token or approve a creator. Block its own replacement. |
| An index's creator | Propose new weights (`proposeWeights`), which wait 7 days. Gate minting to an allowlist, and open it for good. Hand the creator role on, in two steps. | Start or cancel a rebalance. Change the components. Touch funds. |
| Anyone | Mint (unless minting is paused, or the index is gated and the recipient not allowed), redeem, claim, trade through the zap, the builder and `MintRequests`. Fill an open auction. Execute a weight change or a guardian change once its 7 days have passed. | Start a rebalance. |

- No upgrades, no pause of redemptions, and no admin access to funds, to shares, or to an index's components. The
  mint pause is the one brake, and only `issue` reads it: redeeming, claims, transfers and rebalances go on.
- No contract reads a price, so no feed can block an exit, misprice a mint or set the terms of a rebalance. A
  rebalance is judged on units first: on its weights an index cannot lose value to a fill, and off them a fill can
  take at most the index's distance from its weights. The quote the owner or guardian posts with each start then caps
  what a lone executor keeps at the tolerance of what it trades, counted at the quote's prices, which are fixed at the
  start, so a fill can cost the tolerance plus the market's move since. A quote can only refuse: one that is wrong,
  stale or hostile can stop its own proposal from filling and can let through no fill the units refuse. If the roles
  post no quote, the index does not rebalance, and holders redeem throughout.
- On a mainnet the owner is a Safe that needs at least 3 signatures and the guardian a Safe that needs at least 2;
  `DeployWeighted` refuses anything else on chains 1, 56 and 8453. On the testnets the owner is the deployer's own key
  and the guardian an externally owned account.
- A listing, an approval and the fee policy are read at creation only: none reaches an existing index. A weight change
  reaches its own index alone, after its notice.
- The team runs a keeper that fills auctions and requests. It holds no role, and anyone may fill instead: an executor is
  any contract that implements `IRebalanceExecutor`.

Every index holds, for each component `i`, at all times:

```
token_i.balanceOf(index) >= floor(totalSupply × units_i × scale / 1e36) + totalClaims[token_i]
```

## Contracts

| Contract | Role |
|---|---|
| [`WeightedIndexFactory`](src/WeightedIndexFactory.sol) | Lists assets, creates indexes, and holds the registry, the roles, weight changes and the fee policy. |
| [`WeightedHub`](src/WeightedHub.sol) | The index token: issue, redeem, claims, fees and rebalancing. |
| [`WeightedMath`](src/WeightedMath.sol) | The rebalance settlement's arithmetic, shared by every index. |
| [`IndexZap`](src/IndexZap.sol) | Mints with USDC or USDT and burns to USDC or USDT in one transaction. |
| [`BasketBuilder`](src/BasketBuilder.sol) | The same over several transactions, for baskets of any size. |
| [`MintRequests`](src/MintRequests.sol) | Limit orders in USDC or USDT, escrowed until filled, cancelled or expired. |
| [`OpenCreator`](script/testnet/OpenCreator.sol) | Testnets only: a relay the owner approves, through which any wallet creates an index and then takes its creator role. Its constructor refuses every other chain. |

## Deployments

**Ethereum, BNB Chain and Base:** not deployed yet. Each follows an external audit. Their address books, lists and
fork suites are built (`script/MainnetAddresses.sol`, `script/BnbChainAddresses.sol`, `script/BaseAddresses.sol`
and `test/fork/`).

**Testnets.** Every factory on a testnet, the build it runs and where its source is:

| Network | Chain id | WeightedIndexFactory | Built from | Source | Status |
|---|---|---|---|---|---|
| Sepolia | 11155111 | [`0x84475Ee634263A535A0Aa85B05FE2d6291d6E546`](https://sepolia.etherscan.io/address/0x84475Ee634263A535A0Aa85B05FE2d6291d6E546) | `a2bb0ab` | this repository's `src/`, from the commit that added this table | current |
| Base Sepolia | 84532 | [`0x3541347212cc20603F6dBBC49da3fFfE75e12CB1`](https://sepolia.basescan.org/address/0x3541347212cc20603F6dBBC49da3fFfE75e12CB1) | `a2bb0ab` | this repository's `src/`, from the commit that added this table | current |
| Sepolia | 11155111 | [`0x60b3CAA43781DE2385E3DFDb05FBfA0B9880549C`](https://sepolia.etherscan.io/address/0x60b3CAA43781DE2385E3DFDb05FBfA0B9880549C) | `5b7635f` | `src/` at `46638c0`, this repository's first commit | earlier build, still on chain; nothing drives it |
| Sepolia | 11155111 | [`0x787139b915753F0CfFfa14708D1e665dCf5AA0bA`](https://sepolia.etherscan.io/address/0x787139b915753F0CfFfa14708D1e665dCf5AA0bA) | `07aeae1` | not published | earlier Pyth-priced build, still on chain; nothing drives it |

"Built from" names the build's commit in the team's private repository, as `deployments/*.json` records it. The
current build's `src/` is this repository's, byte for byte, so the runtime code at the addresses below is what
`forge build` produces here, its immutables aside, the metadata hash included: compare `cast code <address>` with
`forge inspect <Contract> deployedBytecode`, skipping the ranges `immutableReferences` names in
`out/<Contract>.sol/<Contract>.json`. Until this table was added, this repository published the
`5b7635f` build, whose rules differ: there anyone could start a rebalance once an index's interval had passed and a
start needed no quote, a listing waited 2 days, an index held at most 100 components, its weights never changed, and
minting could not be paused.

The current deployment on each testnet, `a2bb0ab`'s, with `OpenCreator` built from `d9a4c7a`, whose
`script/testnet/OpenCreator.sol` is this repository's:

| Contract | Sepolia | Base Sepolia |
|---|---|---|
| WeightedIndexFactory | [`0x84475Ee634263A535A0Aa85B05FE2d6291d6E546`](https://sepolia.etherscan.io/address/0x84475Ee634263A535A0Aa85B05FE2d6291d6E546) | [`0x3541347212cc20603F6dBBC49da3fFfE75e12CB1`](https://sepolia.basescan.org/address/0x3541347212cc20603F6dBBC49da3fFfE75e12CB1) |
| WeightedHub (implementation) | [`0x048078BA6af62D4f98C71ffA409a88d6961E3871`](https://sepolia.etherscan.io/address/0x048078BA6af62D4f98C71ffA409a88d6961E3871) | [`0x09DA95249a049a121B0dC072E109643fde34a234`](https://sepolia.basescan.org/address/0x09DA95249a049a121B0dC072E109643fde34a234) |
| WeightedMath | [`0xdE6867DF958d16eD82195e49b5A4799323c4fe6e`](https://sepolia.etherscan.io/address/0xdE6867DF958d16eD82195e49b5A4799323c4fe6e) | [`0x8a00bb0d976e9418C32171d26305be48074D39bC`](https://sepolia.basescan.org/address/0x8a00bb0d976e9418C32171d26305be48074D39bC) |
| IndexZap | [`0x0bA5daF951934D51D3AF97687c51F88A944fe8E1`](https://sepolia.etherscan.io/address/0x0bA5daF951934D51D3AF97687c51F88A944fe8E1) | [`0xf021fA4D07E217a005D331ed573bF8E4a2202E1F`](https://sepolia.basescan.org/address/0xf021fA4D07E217a005D331ed573bF8E4a2202E1F) |
| BasketBuilder | [`0xbD0d04b23Cd1013C590A08FE48Ca2f0681CB35a6`](https://sepolia.etherscan.io/address/0xbD0d04b23Cd1013C590A08FE48Ca2f0681CB35a6) | [`0x9E6df8aD499A9D60669bC07cA718576B10931523`](https://sepolia.basescan.org/address/0x9E6df8aD499A9D60669bC07cA718576B10931523) |
| MintRequests | [`0x2af006115F0FEaeb43347b5Ed8C4DaB5798EEFDc`](https://sepolia.etherscan.io/address/0x2af006115F0FEaeb43347b5Ed8C4DaB5798EEFDc) | [`0x6D09e467cBE890f958f35F1d787E027E11ED0954`](https://sepolia.basescan.org/address/0x6D09e467cBE890f958f35F1d787E027E11ED0954) |
| OpenCreator | [`0x0be9D62e6BD158e4af5eED86a93f790F2777c1bb`](https://sepolia.etherscan.io/address/0x0be9D62e6BD158e4af5eED86a93f790F2777c1bb) | [`0x6c915E755E5Be142f0a8ccc4367a748846a06533`](https://sepolia.basescan.org/address/0x6c915E755E5Be142f0a8ccc4367a748846a06533) |
| Owner (the deployer's key) | `0x82cF2fDb2Ccdf463f90379568a2483Cd6E732053` | `0x82cF2fDb2Ccdf463f90379568a2483Cd6E732053` |
| Guardian | `0x8cef9aAa300aA0A1EA5A0D8593EFc9ADED7B55a1` | `0x8cef9aAa300aA0A1EA5A0D8593EFc9ADED7B55a1` |

`deployments/` records each one's contracts, market and listed tokens. The test tokens, the earlier deployments' other
contracts and how to use them are in [docs/deployment.md](docs/deployment.md).

## Getting started

Requires [Foundry](https://book.getfoundry.sh/getting-started/installation).

```bash
git clone --recurse-submodules https://github.com/Definika/xindex-contracts.git
cd xindex-contracts
forge build
forge test
```

Coverage, fork tests against mainnet and static analysis are in [docs/development.md](docs/development.md).

## Repository structure

```
src/                 the protocol's contracts, their interfaces and libraries
test/                unit, fuzz, invariant and regression tests; test/fork/ runs against mainnet, BNB Chain and Base
script/              deployment, listing and token-check scripts; script/testnet/ the test markets and the open-creation relay
abi/                 the ABIs apps decode with
deployments/         the testnet deployments' addresses, owner, guardian, market and listed tokens
docs/                integration, assets, known limitations, deployment and development guides
```

## Documentation

- [Integration](docs/integration.md): how each flow works and what an app must get right.
- [Known limitations](docs/known-limitations.md): what the contracts do not protect against.
- [Assets](docs/assets.md): the listing policy, the asset list and the labels an app must show.
- [Deployment](docs/deployment.md): deploying, operating, and the Sepolia and Base Sepolia test deployments.
- [Development](docs/development.md): building and testing.

## Security

Xindex has been reviewed internally and red-teamed, and every finding is fixed or documented. It has not been audited
externally yet; that comes before any mainnet deployment. See [SECURITY.md](SECURITY.md) for how to report a
vulnerability.

## License

Business Source License 1.1, see [LICENSE](LICENSE): non-production use is free, running the keeper against our
deployments and integrating with them is granted, and the code becomes MIT on 2030-10-28. The interfaces under
`src/interfaces` are MIT now. Files copied from Wormhole and Uniswap keep their own licenses, listed in
[NOTICE](NOTICE).
