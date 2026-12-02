<p align="center"><img src="assets/banner.png" alt="memes pool" width="900"></p>

<h3 align="center">Every meme deserves a pool.</h3>

<p align="center">Open a trading-fee pool for any graduated meme token on Elysium. Set the fee, pair it, and earn on every trade.</p>

<p align="center">
  <a href="https://memespool.xyz"><b>Website</b></a> ·
  <a href="https://memespool.xyz/docs"><b>Docs</b></a> ·
  <a href="https://x.com/memespoolHQ"><b>X</b></a> ·
  <a href="https://github.com/MemesPool/protocol-spec"><b>Spec</b></a> ·
  <a href="https://github.com/MemesPool/contracts"><b>Contracts</b></a> ·
  <a href="https://github.com/MemesPool/audits"><b>Audits</b></a> ·
  <a href="https://github.com/MemesPool/sdk"><b>SDK</b></a> ·
  <a href="https://github.com/MemesPool/mips"><b>MIPs</b></a> ·
  <a href="https://github.com/MemesPool/brand"><b>Brand</b></a>
</p>

> **Status: live on Elysium mainnet, internally reviewed.** The contracts are deployed and the code is open. They have an [internal security review](https://github.com/MemesPool/audits) and no third-party audit yet. Do not put in funds you cannot afford to lose.

## What is Memes Pool

Memes Pool lets anyone open a trading-fee pool for a meme token that has graduated from its launchpad on Elysium, the Kinetiq L2 for the Hyperliquid ecosystem. The opener picks a fee from 0.3% to 3% in 0.1% steps and pairs the token with native HYPE, KNTQ or MONTRA. Liquidity providers earn that fee on every trade.

The pools are standard Uniswap v4 pools with a static fee. One small hook validates a pool once, when it is created, and records it in an on-chain registry. After that, swaps and liquidity never touch it. LPs hold ordinary Uniswap v4 position NFTs, and there is no protocol fee.

## How it works

1. **Pick a graduated token.** Eligibility is read from the chain, not from a list.
2. **Set the fee and the pair.** 0.3% to 3%, paired with HYPE, KNTQ or MONTRA.
3. **Add liquidity.** Open and seed the pool in one transaction. You hold a standard position NFT.
4. **Earn on every trade.** LPs keep the whole fee.

```mermaid
flowchart LR
    O["Opener"] --> P["PositionManager"] --> M["PoolManager"]
    M -. "once, at creation" .-> H["FeeTierHook"]
    H -. "staticcall" .-> V["LaunchStageVerifier"]
    T["Trader"] --> R["Universal Router"] --> M
```

## Key terms

- **Fee tier.** One of 28 static fees, 0.3% to 3.0% in 0.1% steps. Tick spacing is the fee divided by 50.
- **Pair asset.** HYPE, KNTQ or MONTRA. One side of every pool.
- **Graduated.** A launchpad token whose pool has reached stage 2, 3 or 4, checked on chain by `LaunchStageVerifier`.
- **MIP.** A Memes Pool Improvement Proposal, a public design document that proposes one change.

## Trust in one table

| The owner can | The owner cannot |
| --- | --- |
| Pause new pools and change the rules for future pools | Touch LP funds or existing pools |
| Rescue funds sent to the contracts by mistake | Stop, pause or tax swaps |
| Approve new launchpad hooks in the verifier | Change an existing pool's fee, or renounce ownership |

Squatted and off-market pools are blocked in the app. The full model is in the [trust model](https://github.com/MemesPool/contracts/blob/main/docs/trust-model.md) and the [protocol spec](https://github.com/MemesPool/protocol-spec/blob/main/docs/06-admin-and-trust.md).

## Deployed contracts

Elysium mainnet, chain id 99901.

| Contract | Address |
| --- | --- |
| `FeeTierHook` | [`0x24DB6c3058E518Df626d07A79d7707Cbd804e000`](https://elysium.kinetiq.xyz/address/0x24DB6c3058E518Df626d07A79d7707Cbd804e000) |
| `LaunchStageVerifier` | [`0xaB249c3bf80027139f5318350E9bC6d33f12D7f3`](https://elysium.kinetiq.xyz/address/0xaB249c3bf80027139f5318350E9bC6d33f12D7f3) |

Pools run on the official Uniswap v4 deployment on Elysium. The other addresses are in the [architecture doc](https://github.com/MemesPool/contracts/blob/main/docs/architecture.md).

## Repositories

| Repo | What it is |
| --- | --- |
| [contracts](https://github.com/MemesPool/contracts) | Solidity source for the hook and the verifier, with unit, fuzz, invariant and fork tests, docs and the deployment script. |
| [audits](https://github.com/MemesPool/audits) | The internal security review of the contracts: scope, method, findings MP-01 to MP-08, tests and proof-of-concept code. Not a third-party audit. |
| [protocol-spec](https://github.com/MemesPool/protocol-spec) | The formal specification: pool key rules, fee grid, eligibility, registry, admin powers, invariants and security considerations. |
| [sdk](https://github.com/MemesPool/sdk) | Typed TypeScript library on viem: pool keys, tick and liquidity math, PositionManager encoders and registry reads. Version 0.1.0, not on npm. |
| [mips](https://github.com/MemesPool/mips) | Memes Pool Improvement Proposals, the place where changes to the rules are proposed and argued in public. |
| [app](https://github.com/MemesPool/app) | The web app. React, Vite, Tailwind. |
| [brand](https://github.com/MemesPool/brand) | Logos, colors, tokens and type, with usage rules. |

## Start here

- New to the project: read the [overview](https://github.com/MemesPool/protocol-spec/blob/main/docs/00-overview.md) and the [FAQ](https://github.com/MemesPool/protocol-spec/blob/main/docs/faq.md).
- Want to open a pool from code: the [integration guide](https://github.com/MemesPool/contracts/blob/main/docs/integration.md) and the [SDK](https://github.com/MemesPool/sdk).
- Want to know what you are trusting: [security considerations](https://github.com/MemesPool/protocol-spec/blob/main/docs/08-security-considerations.md).
- Want to change a rule: browse the [MIPs](https://github.com/MemesPool/mips).

## Take part

The contracts have only an internal review, so careful review is the most useful contribution.

- Ask about something unclear in the spec with a [spec question](https://github.com/MemesPool/protocol-spec/issues/new?template=spec-question.md).
- Propose a rule change through a [MIP](https://github.com/MemesPool/mips/blob/main/mips/mip-0001.md). Start from an idea issue and discuss it in public first.
- Fix typos and broken links with a pull request in the repository concerned.

## Security

To report a vulnerability, send a direct message to [@memespoolHQ](https://x.com/memespoolHQ) on X. See the [security policy](https://github.com/MemesPool/contracts/blob/main/SECURITY.md). Do not open a public issue.

## Links

- Website: https://memespool.xyz
- Docs: https://memespool.xyz/docs
- X: https://x.com/memespoolHQ
- Contracts: https://github.com/MemesPool/contracts
- Audits: https://github.com/MemesPool/audits
- Protocol spec: https://github.com/MemesPool/protocol-spec
- SDK: https://github.com/MemesPool/sdk
- MIPs: https://github.com/MemesPool/mips
- Brand: https://github.com/MemesPool/brand
