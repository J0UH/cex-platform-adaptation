[← All systems](https://github.com/J0UH) · [Exchange and market infrastructure](https://github.com/J0UH/exchange-market-infrastructure)

<p align="center">
  <img src="assets/hero.webp" alt="A new structural wing is bolted to an existing frame at three visible seam plates" width="100%" />
</p>

# CEX and DAX platform adaptation

Some exchange work starts from an established open-source platform rather than a blank repository. The engineering challenge is still substantial: understand the topology, remove assumptions that do not fit, integrate custody and identity, shape the operator model, and make upgrades survivable.

## The engineering problem

A CEX or DAX combines accounts, orders, balances, markets, custody, administration, and compliance-sensitive workflows. Adapting one safely requires a system view, not a theme change.


## Foundation and adaptation

The platform work adapts [OpenDAX](https://github.com/openware/opendax) and CoinAlpha's public Gateway API, both retained under Apache-2.0. The integration covers topology, identity, wallet and custody connections, operator workflows, deployment, and a maintainable upgrade path.

## What the system covers

- Open-source exchange evaluation
- Service and deployment architecture
- Identity, account, and wallet integration
- Market and operator workflow adaptation
- Upgrade and licence management
- Gateway and application integration

## System shape

```mermaid
flowchart TD
accTitle: CEX and DAX platform adaptation
accDescr: Client traffic and the upstream exchange core meet at an explicit product adaptation seam. Market and custody state must reconcile before it is presented to operators; mismatches return to the integration layer.
    upstream["Upstream exchange core"] --> seam["Product adaptation seam"]
    clients["Client applications"] --> gateway["API gateway"]
    gateway --> seam
    seam --> services["Exchange services"]
    services --> market["Market and custody"]
    market --> verify{"State reconciled?"}
    verify -->|Yes| controls["Operator controls"]
    verify -->|No| seam
```

## Build notes

- Start by mapping ownership of balances and state transitions.
- Keep upstream changes separable from product-specific adaptation.
- Treat licences, security updates, and upgrade paths as architecture constraints.

<sub>Public overview only. Source code, customer data, credentials, and private operating details are not included.</sub>

## Talk through a similar problem

Working on something similar? [Tell me about it](mailto:ju@jomena.group?subject=CEX%20and%20DAX%20platform%20adaptation).
