# Development

Requires [Foundry](https://book.getfoundry.sh/getting-started/installation), and Python 3 for the settlement model.

```bash
git clone --recurse-submodules https://github.com/Definika/xindex-contracts.git
cd xindex-contracts

forge build --sizes --deny warnings    # a compiler warning fails the build, as in CI
forge lint -D notes                    # fails on any warning or note
forge fmt --check
forge test                             # unit, fuzz, invariant and regression tests; no RPC needed
forge coverage                         # 100% on every file
python3 -I test/vectors/settlement.py > test/vectors/settlement.json  # after a change to WeightedMath: the exact
                                       # model's vectors, which test/WeightedMath.vectors.t.sol replays (commit both)
python3 -I test/vectors/proofs.py        # the proof behind the settlement, checked in exact rationals (no dependency)
aderyn .                               # static analysis of src/, configured in aderyn.toml; reports nothing
```

## Fork tests

The fork suites run against Ethereum mainnet: the real Universal Router, V3 and V4 pools, USDC, USDT and every listed
token. They are skipped when `MAINNET_RPC_URL` is unset and need an archive node for the pinned block.

```bash
MAINNET_RPC_URL=https://... forge test --match-path 'test/fork/*' -j 1
# a non-archive RPC serves only recent state: pin a recent block instead
MAINNET_RPC_URL=https://... FORK_BLOCK=<recent block> forge test --match-path 'test/fork/*'
```

`WeightedHub.fork.t.sol` takes about an hour on a cold RPC cache. `-j 1` keeps a keyed RPC under its rate limit.

BNB Chain's deployment and Base's each have a suite of their own, skipped when its variable is unset:

```bash
BNB_RPC_URL=https://... forge test --match-path 'test/fork/BnbChainAddresses.fork.t.sol'
BASE_RPC_URL=https://... forge test --match-path 'test/fork/BaseAddresses.fork.t.sol'
# Coinbase's stock tokens, run on Base's node through eth_simulateV1, which the RPC must serve
BASE_RPC_URL=https://... forge test --match-path 'test/fork/BaseStocks.fork.t.sol'
# on a non-archive RPC, pin near the head: BNB_FORK_BLOCK=<recent block>, BASE_FORK_BLOCK=<recent block>
```

## CI

This repository is a published copy of the team's working repository and carries no CI workflow. The team's CI runs
the gates above on every push there: fmt, build with `--deny warnings`, lint, the tests with 100% coverage, the ABI
diff, the Wake detectors on `src/`, a mutation gate and the keeper's own tests, with pinned Foundry and Wake versions,
and the fork suites. Run them yourself here before relying on a change. `test/Repo.t.sol`, which pins the team's
repository files and CI configuration, and the mutation gate's mutants are not published, since they read files this
copy does not carry.

After an ABI change, regenerate `abi/`:

```bash
for c in IndexZap BasketBuilder MintRequests WeightedIndexFactory WeightedHub; do
  forge inspect $c abi --json > abi/$c.json
done
```
