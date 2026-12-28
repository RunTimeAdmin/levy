# Levy: Subscription Billing on Arc

Pull-based USDC subscription billing on Arc, with the dunning rules enforced by the contract. Anyone can call `charge()`, but it can only move a subscriber's pre-approved USDC to that plan's merchant, and a failed pull counts only on the dunning schedule: 1, 3, then 7 days apart. A stranger who calls `charge()` every day can't pause a subscription any sooner than the keeper would.

A late keeper doesn't shift the billing date either, since the next charge moves one cycle on from the stored date. Nine fuzzed invariants run in CI, among them that recorded failures follow the schedule however often `charge()` gets called, and that a subscription never holds more credit than the USDC it has paid.

**Status:** runs on Arc testnet, at the addresses under [Deployments](#deployments). Not on mainnet. Not audited.

**Read next:** [Wiki](docs/wiki/Home.md) · [Getting started](docs/wiki/Getting-Started.md) · [Merchant guide](docs/merchant-guide.md) · [Spec](SPEC.md) · [Security](SECURITY.md) · [Whitepaper](https://getlevy.xyz/whitepaper.html) · [getlevy.xyz](https://getlevy.xyz)

A daily griefer against a plan with `maxFailed = 2`, once the subscriber's allowance runs out (`test_dailyGrieferCannotPauseBeforeTheSchedule` in `test/FailureCooldown.t.sol`):

```
day 0       charge()   pull fails: failure 1
day 1       charge()   failure 2: PAST_DUE
day 2-3     charge()   reverts RetryTooSoon
day 4       charge()   failure 3
day 5-10    charge()   reverts RetryTooSoon
day 11      charge()   failure 4: auto-paused
```

Around that sits what Stripe Billing users expect. Merchants define plans from a dashboard. Subscribers approve a USDC allowance once, or sign a Permit2 permit, through a checkout page. A keeper charges each cycle, retries, delivers Ed25519-signed webhooks and warns when an allowance runs low. Plan changes are prorated, and invoices export as CSV. USDC is Arc's gas token, so the keeper pays gas in USDC too. The protocol takes 1% of each payment.

```bash
git clone --recurse-submodules https://github.com/RunTimeAdmin/levy.git && cd levy
forge test        # the schedule above is test/FailureCooldown.t.sol
```

## What's in the repo

| Path | What it is |
|---|---|
| `src/` | Contracts: `SubscriptionManager.sol` (plans, subscriptions, permissionless `charge()`, proration, on-chain dunning state), `FeeRouter.sol` (holds the 1% fee until anyone calls `sweep()`, which sends it to the treasury), `IPermit2.sol` |
| `test/` | Foundry unit and invariant tests, plus the deploy script's tests |
| `script/Deploy.s.sol` | Deploys both contracts to Arc testnet or mainnet, with safety checks |
| `keeper/` | TypeScript service: indexes events, charges due subscriptions, runs dunning, delivers signed webhooks, warns when allowances run low. See `keeper/README.md` |
| `api/` | Fastify API plus the merchant dashboard, customer portal and checkout page. See `api/README.md` |
| `ops/` | Dockerfiles, docker-compose, systemd unit, env example, monitoring runbook and treasury multisig guide |
| `docs/` | Merchant guide, dunning email copy, use cases, external review records, and the project wiki (`docs/wiki/`) |
| `site/` | Static landing page, whitepaper (`whitepaper.html`, with a PDF built from it), public merchant docs (`docs.html`, from `docs/merchant-guide.md`) and security policy |
| `SPEC.md`, `SECURITY_REVIEW.md`, `FEE_MATH_AUDIT.md`, `VERIFICATION.md` | Design spec, adversarial self-review, math audit, verified Arc facts |
| `SECURITY.md` | How to report a vulnerability: contact, scope, testing rules and what we commit to |

## Architecture at a glance

```mermaid
flowchart LR
    M["Merchant wallet"]
    S["Subscriber wallet"]
    subgraph Arc["Arc"]
        SM["SubscriptionManager"]
        FR["FeeRouter"]
        USDC["USDC"]
    end
    subgraph Levy["Levy services"]
        K["Keeper"]
        DB[("SQLite database")]
        API["API and web pages"]
    end
    WH["Merchant webhook endpoint"]
    M -->|"create plans, pause, cancel"| SM
    S -->|"approve, subscribe, change plan"| SM
    K -->|"charge when due"| SM
    SM -->|"99 percent of each payment"| M
    SM -->|"1 percent"| FR
    SM -->|"pulls from the subscriber"| USDC
    K -->|"reads events"| SM
    K -->|"writes"| DB
    API <-->|"reads and writes"| DB
    M -.->|"dashboard"| API
    S -.->|"portal and checkout"| API
    K -->|"signed webhooks"| WH
```

Every on-chain write is signed in the user's wallet, and the API holds no on-chain key. The keeper indexes contract events into SQLite, sends the `charge()` transactions (paying gas in USDC), runs the dunning retries and delivers signed webhooks to the merchant's own endpoints. The API serves the dashboard, the customer portal and the checkout page from the same database. See [Architecture](docs/wiki/Architecture.md) for the sequence diagrams.

## Quick start

Requires [Foundry](https://getfoundry.sh/) for the contracts and Node 24 for the keeper and API (22.13 or later also works).

```bash
git clone --recurse-submodules https://github.com/RunTimeAdmin/levy.git && cd levy
forge build
forge test
FOUNDRY_PROFILE=ci forge test        # deeper invariant fuzzing, as CI runs it
cd keeper && npm install && npm test # unit tests + anvil integration test (needs anvil on PATH)
cd api && npm install && npm test
```

CI (`.github/workflows/ci.yml`) runs the contract tests, the keeper and API typechecks and tests, fails if `keeper/abi/*.json` no longer matches the contracts, and builds both Docker images, then starts the API container to check that it serves the pages and enforces sign-in. After changing a contract, regenerate with `forge inspect <Contract> abi --json > keeper/abi/<Contract>.json` (and `bytecode` into the `.bin`).

For a full local stack (anvil, a local deploy, the keeper and the API) follow [Getting Started](docs/wiki/Getting-Started.md).

## How charging works

1. A merchant calls `createPlan(price, cycleSeconds, trialSeconds, graceSeconds, maxFailed)` from their wallet, most simply through the dashboard's New plan form. The cycle can be 1 day to 10 years. Price is immutable; repricing means a new plan.
2. A subscriber approves a USDC allowance to the SubscriptionManager and calls `subscribe(planId, ref)`, or calls `subscribeWithPermit2(planId, ref, permit, signature)` with a Permit2 signature (submitted by the subscriber themselves). The checkout page (`/checkout.html?plan=<id>&ref=<ref>`) does the approve-and-subscribe flow for them. Billing is in advance: without a trial, the first cycle is pulled at subscribe, and the subscribe reverts if that pull fails. `ref` is the merchant's own reference for the customer (bytes32, zero for none), stored on-chain and carried on every webhook.
3. Anyone can call `charge(subId)` once `block.timestamp >= nextChargeAt`; it pays for the cycle that starts then. The contract spends any proration credit first, pulls the rest via `transferFrom`, sends 99% to the merchant and 1% to the FeeRouter, advances the cycle and emits `Charged`. The next charge date moves one cycle on from the stored date, so a late keeper does not shift the schedule; after a failed attempt, or when a whole cycle went by uncharged, it becomes one cycle from the payment instead (the overdue time is not billed). It is permissionless by design: it can only move the subscriber's pre-approved funds to that plan's merchant.
4. A failed pull does not revert: the contract records it (`ChargeFailed`), marks the subscription `PAST_DUE` at `maxFailed` failures, and auto-pauses it at twice that. It records failures only on the dunning schedule, 1, 3 and then 7 days apart (`retryGap`); a failing call sooner reverts `RetryTooSoon`, so nobody can pause a subscription sooner than its schedule by calling `charge()` (with `maxFailed` 2, not before day 11). The keeper retries on the same schedule.
5. The subscriber or merchant can pause or cancel. The subscriber can resume any pause; the merchant can resume only a pause it made itself, not one by the subscriber or a dunning auto-pause. Nothing is charged while paused; resuming is a fresh start (paused cycles are never billed, billing restarts at the resume if the charge date passed, and the failure count resets). Cancel is final.
6. A subscriber can change to another plan from the same merchant: the new plan starts and is billed immediately, less credit for unused paid time on the old plan.

### Money math

- All amounts are 6-decimal USDC units through the ERC-20 interface (`0x3600...0000`). Native 18-decimal values never enter payment logic.
- Integer arithmetic only. The fee is `amount / 100`, rounded down, so any rounding (under one unit) goes to the merchant.
- Credit only comes from a paid cycle (trial time earns none), is added to existing credit, and is spent before any pull. Excess carries forward and survives failed pulls.

### Invariants (fuzz-tested)

- Conservation: every minted unit sits in exactly one tracked account.
- `failedAttempts <= 2 * maxFailed` for every subscription.
- Recorded failures follow the dunning schedule (1, 3, then 7 days apart) however often a caller hits `charge()`. The fuzzer calls it several times back to back; a griefer calling every day is a unit test (`test_dailyGrieferCannotPauseBeforeTheSchedule`).
- Cancel is terminal: `chargeCount` never moves after cancellation.
- `nextChargeAt` never falls below the subscription's start. (It can move earlier on a switch to a shorter-cycle plan, which bills the new cycle immediately.)
- Credit is backed: a subscription never holds more credit than the USDC it has paid.
- Credit never exceeds the largest plan price.
- The manager holds no funds at rest: every pull is fully split in the same transaction. USDC sent to it by a plain transfer is outside this and stays there, since nothing can move it out.
- A successful charge never leaves its subscription chargeable, so missed cycles are never pulled back to back.

## Off-chain services

**Keeper** (`keeper/`, viem + SQLite). Two independent loops: charge cycles (every 30s) and webhook delivery (every 5s), so a slow merchant endpoint can never delay charging. Each charge cycle syncs events (chunked, and only Levy's own logs plus USDC transfers into or out of the manager), charges due subscriptions, runs dunning retries, backs off charges that revert, and checks subscribers' allowance runway. Webhooks are Ed25519-signed over timestamp, delivery id, destination webhook id, event type and body, delivered in parallel and retried with backoff (1 minute, rising to every 6 hours); a delivery still failing after about 19 hours is dead-lettered. Ten event types, including `allowance.low` when a subscriber's allowance covers fewer than 2 more rounds of their subscriptions.

**API** (`api/`, Fastify). Merchants and subscribers sign in with their wallet (Sign-In with Ethereum, 24h sessions) and only ever see their own data. It serves:

- the merchant dashboard (`/`): metrics, plans with their checkout links and a New plan form, subscriptions with references and allowance runway (each can be paused or cancelled, and resumed if the merchant paused it), dunning queue, webhooks with their delivery log, invoice CSV;
- the customer portal (`/portal.html`): subscriptions and invoices; pause, resume, cancel and plan changes from the wallet; and the Levy allowance, with a top-up and a revoke;
- the checkout page (`/checkout.html?plan=<id>&ref=<ref>`).

Webhook URLs must be https on port 443 at a public address (checked at registration and again at every delivery). The merchant guide (`docs/merchant-guide.md`) covers plans, webhooks and signature verification, checkout links and references, and dunning.

## Documentation

| Read this | For |
|---|---|
| [Project wiki](docs/wiki/Home.md) | Guided pages on the contracts, keeper, API, operations, testing and security |
| [Merchant guide](docs/merchant-guide.md) | Plans, webhooks and signature verification, checkout links, dunning (public copy: [getlevy.xyz/docs.html](https://getlevy.xyz/docs.html)) |
| [SPEC.md](SPEC.md) | The design spec |
| [SECURITY.md](SECURITY.md) | How to report a vulnerability |
| [SECURITY_REVIEW.md](SECURITY_REVIEW.md) | Adversarial self-review and review history |
| [FEE_MATH_AUDIT.md](FEE_MATH_AUDIT.md) | Audit of every arithmetic operation |
| [VERIFICATION.md](VERIFICATION.md) | Verified Arc chain facts |
| [keeper/README.md](keeper/README.md), [api/README.md](api/README.md) | Service details and configuration |
| [Whitepaper](https://getlevy.xyz/whitepaper.html) | The protocol described end to end |

## Deploy

`script/Deploy.s.sol` deploys FeeRouter and SubscriptionManager and prints the `.env` lines the keeper and API need (the API passes the addresses to the checkout page via `/api/config`). It refuses to deploy unless USDC and Permit2 have code at their addresses and USDC reports 6 decimals, and on mainnet unless USDC and Permit2 are the canonical Arc addresses and the treasury is a contract (the Safe from `ops/treasury-multisig.md`).

```bash
export DEPLOYER_PRIVATE_KEY=0x...   # pays gas in USDC; testnet USDC from https://faucet.circle.com
export LEVY_TREASURY=0x...          # FeeRouter treasury
forge script script/Deploy.s.sol --rpc-url arc_testnet             # simulate
forge script script/Deploy.s.sol --rpc-url arc_testnet --broadcast # deploy
```

On Windows, `script/deploy-testnet.ps1` does the testnet broadcast for you: it asks for the deployer's key without echoing it, checks that the key belongs to the address you give and that the wallet holds enough USDC, and clears the key when forge exits.

Use `--rpc-url arc_mainnet` for mainnet, and add `--legacy` if fee estimation fails. `LEVY_USDC` and `LEVY_PERMIT2` override the defaults on testnet; on mainnet the script accepts only the canonical USDC and Permit2. The current testnet deploy used 4.12M gas at 25 gwei, about 0.10 USDC (2026-10-24). Broadcast records land in `broadcast/`; commit the testnet and mainnet ones as the deployment record. If the keeper first starts more than `LEVY_LOOKBACK_BLOCKS` (default 5000, about 40 minutes) after the deploy, raise it to reach back to the deploy block.

To run the keeper and API: `docker compose -f ops/docker-compose.yml --env-file ops/.env up -d --build` (copy `ops/.env.example` first; `LEVY_PUBLIC_ORIGIN` is required). The API is published on the host's loopback only; put a TLS reverse proxy in front (`ops/nginx-app.conf.example` is the nginx site the testnet host uses). `ops/keeper.service` is the systemd alternative for the keeper.

## Deployments

**Arc testnet** (chain 5042002), deployed 2026-10-24 in blocks 68869601 and 68869602 from `54724d0`. The record is `broadcast/Deploy.s.sol/5042002/run-1792849705649.json` (also `run-latest.json`).

| Contract | Address | Transaction |
|---|---|---|
| SubscriptionManager | `0xea24ac9c1217a671139d93225fdcf19ea3c4df4e` | `0xa4b003da02c4631e8d1921a1f754183eba2eb047ee15cf477b1296dbbb1e730a` |
| FeeRouter | `0x9e62309243da8be600a718a323fbbdfce00f3ce8` | `0x0cd9161275c616ecd3d19f977558ffdd3b544ba10a558b0ae180805ab79106a0` |

- Deployer and treasury: `0xe305652DB35Ed45A567538438c9B29ede7097162` (testnet only; mainnet uses the Safe).
- Code: built with solc 0.8.33 from the sources at `54724d0`, the runtime bytecode of both contracts matches the chain byte for byte outside the constructor-set immutables, build metadata included. Use that solc version to reproduce it, because another one gives a different metadata tail. `retryGap` reads 1, 3 and 7 days on-chain.
- The keeper and API for it run at `https://app.getlevy.xyz`.
- Earlier testnet deployments are listed in the [deployment guide](docs/wiki/Deployment.md#earlier-testnet-deployments). Nothing charges them any more.

## Arc facts (verified 2026-09-25, see `VERIFICATION.md`)

- Mainnet chain ID 5042 (`https://rpc.mainnet.arc.io`), testnet 5042002 (`https://rpc.testnet.arc.io`). USDC is the gas token.
- Single-block deterministic finality (~0.5s blocks, Malachite BFT, no reorgs), so the keeper treats a mined transaction as final.
- Osaka-baseline EVM (PUSH0 works).
- Permit2 at the canonical `0x000000000022D473030F116dDEE9F6B43aC78BA3`, same as Ethereum.
- Transaction memos are live on mainnet (Memo contract `0x5294E9927c3306DcBaDb03fe70b92e01cCede505`).

## License

MIT, see [LICENSE](LICENSE).
