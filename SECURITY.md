# Security

## Reporting a vulnerability

Please do not open a public issue. Report vulnerabilities privately through GitHub: on this repository's **Security**
tab, choose **Report a vulnerability**.

## Reviews

Xindex has not been audited externally yet. An external audit comes before any mainnet deployment.

The team has run the internal reviews below. Their reports are not public: they are kept in the team's private
repository with the design records. Each finding is fixed or recorded as a known limitation
([docs/known-limitations.md](docs/known-limitations.md)), and every testable finding keeps a regression test named
after its id, so `grep -rn RX8 test/` finds the test for RX-8.

| Review | Finding ids |
|---|---|
| v5 design review | `V5-…` |
| v5 logic review | `V5R-…` |
| Security audit | `CF-…` |
| Security audit of the fee, cadence and builder engine | `XS-…` |
| Red team | `RX-…` |
| Review of the rebalance | `RB-…` |
| Review of the request filler, the preview and the gated referrer | `AU-…` |
| Two red teams of the contracts and the keeper | `RY-…`, `RZ-…` |
| Skills audit | `A7-…`, `A1a-…` |
| Red team of the oracle-free rebalance | `RW-…` |
| Consolidated audit | `CA-…` |
| Attack replays against past DeFi hacks | `HK-…` |

Findings in the keeper, which is not published here, keep their tests in the private repository. Ids whose mechanism a
later design removed have no test in this repository.

## Guarantees the tests hold

- The backing invariant: every component's balance covers the shares' backing plus open claims.
- Issue, redeem, `redeemSkipping` and claims never read a price.
- Only the factory's owner or guardian starts a rebalance, every start carries their quote, and a fill must clear
  both the bar on units and the quote.
- 100% line, statement, branch and function coverage on every file, fuzz and invariant suites, and mainnet fork tests.
- Static analysis with Aderyn, Wake and Foundry's linter reports nothing on `src/`.
