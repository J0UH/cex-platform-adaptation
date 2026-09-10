[← All work](https://github.com/J0UH) · [Exchange and market infrastructure](https://github.com/J0UH/exchange-market-infrastructure)

# CEX and DAX platform adaptation

Adapting established exchange platforms to a different product, with care for the architecture already there.

<img src="assets/hero-v2.webp" alt="CEX and DAX platform adaptation illustrated as a crafted architectural model, with exposed sketch and structural framing" width="100%" />

Starting from an existing exchange gives you a substantial foundation and a substantial set of assumptions. Accounts, orders, balances, custody, and administration already have relationships that a product adaptation needs to understand.

This work adapts OpenDAX and CoinAlpha's public Gateway API. The original platforms remain their authors' work. My focus is the topology, identity and wallet connections, deployment, and operator workflows around the adaptation.

## Finding the seams before changing them

I start by mapping who owns a balance and which transitions can change it. That helps separate product-specific changes from the underlying exchange model.

The same thinking applies to upgrades. A useful adaptation needs a way to take upstream fixes without reworking every local change. Licence history and the distinction between upstream and local work stay visible.

The resulting engineering problem reaches well beyond the public interface. The custody connection, gateway, and administrator's view all need to agree about the state of the product.

## Built on

The platform work adapts [OpenDAX](https://github.com/openware/opendax) and CoinAlpha's public Gateway API, both retained under Apache-2.0. The integration covers topology, identity, wallet and custody connections, operator workflows, deployment, and a maintainable upgrade path.

## What the work covers

- Open-source exchange evaluation
- Service and deployment architecture
- Identity, account, and wallet integration
- Market and operator workflow adaptation
- Upgrade and licence management
- Gateway and application integration

<details>
<summary>A closer look at the technical flow</summary>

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

</details>

## Related work

- [Exchange and market infrastructure](https://github.com/J0UH/exchange-market-infrastructure)
- [Technology adaptation and orchestration](https://github.com/J0UH/technology-adaptation)

Working on a similar problem? [Tell me what you are building](mailto:ju@jomena.group?subject=CEX%20and%20DAX%20platform%20adaptation).

*This is a public account of the work. Source code and private operating details are not included in this repository.*
