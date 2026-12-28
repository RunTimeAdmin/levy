# Deployment

Levy deploys in two parts. The two immutable contracts go on-chain with a Foundry script. The keeper and API run as Docker containers behind a TLS reverse proxy. All of this has run on Arc testnet only; nothing is on mainnet and nothing is audited. A step that is a recommendation and not a shipped tool is marked as one. For the variables see [Keeper Configuration](Keeper-Configuration.md); for day-two work see [Monitoring and Maintenance](Monitoring-and-Maintenance.md).

## Runtime layout

```mermaid
flowchart LR
    B["Browser"] -->|"HTTPS"| N["nginx with TLS"]
    N -->|"127.0.0.1 port 3001"| A["levy-api container"]
    A --- V["levy-data volume"]
    K["levy-keeper container"] --- V
    K -->|"JSON-RPC"| R["Arc RPC"]
    K -->|"signed webhooks over HTTPS"| M["Merchant endpoints"]
```

Compose publishes the API on the host's loopback only, so the reverse proxy is the single public entry point. The keeper publishes nothing: it calls the Arc RPC and delivers webhooks to merchants' own HTTPS endpoints. Both containers share one SQLite database and the webhook signing key through the `levy-data` volume.

## Deploying the contracts

`script/Deploy.s.sol` deploys `FeeRouter`, then a `SubscriptionManager` wired to it. Gas on Arc is paid in USDC (18 decimals natively; the ERC-20 interface Levy uses has 6, so 1 USDC = 1,000,000 units there). Testnet USDC comes from https://faucet.circle.com.

| Variable | Required | Meaning |
|---|---|---|
| `DEPLOYER_PRIVATE_KEY` | yes | Signs and pays for the deployment. Never commit it. |
| `LEVY_TREASURY` | yes | Where `FeeRouter.sweep()` sends the 1% fee |
| `LEVY_USDC` | no | USDC ERC-20 interface. Default `0x3600000000000000000000000000000000000000` |
| `LEVY_PERMIT2` | no | Default is the canonical `0x000000000022D473030F116dDEE9F6B43aC78BA3` |

The script checks the chain before deploying:

| Check | Testnet (5042002) | Mainnet (5042) |
|---|---|---|
| USDC and Permit2 have code | yes | yes |
| USDC reports 6 decimals | yes | yes |
| USDC and Permit2 are the canonical addresses | no | yes |
| Treasury is a contract | no | yes |

A failed check reverts with `NoCode`, `WrongDecimals`, `NotCanonical` or `TreasuryNotContract` during the simulation, before anything is sent. The mainnet rules apply on chain ID 5042 only; any other chain, a local anvil node included, gets the testnet rules. USDC and Permit2 are immutable in the manager, hence no substitutes on mainnet, and the contract-treasury rule makes the fee destination a multisig from day one ([below](#treasury-multisig)). `deploy()` is separate from `run()` so that `test/Deploy.t.sol` can call it ([Testing](Testing.md)).

```bash
export DEPLOYER_PRIVATE_KEY=0x...
export LEVY_TREASURY=0x...
forge script script/Deploy.s.sol --rpc-url arc_testnet             # simulate
forge script script/Deploy.s.sol --rpc-url arc_testnet --broadcast # deploy
```

`arc_testnet` and `arc_mainnet` are aliases in `foundry.toml`. Add `--legacy` if fee estimation fails. Do not add `[etherscan]` entries for chains 5042 or 5042002: until Foundry ships Arc metadata, an unknown chain ID breaks `forge script`.

The script prints the FeeRouter address, the treasury, a block number (the keeper must reach back to it; see `LEVY_LOOKBACK_BLOCKS`) and the lines the keeper and API need: `LEVY_CHAIN_ID`, `LEVY_MANAGER_ADDRESS` and `LEVY_USDC_ADDRESS`. The manager address appears only there and in the broadcast record. The 2026-10-03 deploy used 3.79M gas at 29.7 gwei, about 0.11 USDC.

**Windows helper.** `script/deploy-testnet.ps1` wraps the testnet broadcast. It asks for the deployer's private key (hidden as it is pasted) and address, rejects an address pasted as a key, checks that the key derives that address and that the wallet holds at least 0.3 USDC, runs `forge script ... --broadcast` with the two variables set, then clears them. The treasury is always the deployer's own address, so use it for testnet only. Flags: `-DryRun`, `-Legacy`, `-Foundry <folder>`.

**Deployment record.** `--broadcast` writes `broadcast/Deploy.s.sol/<chainId>/run-<timestamp>.json` and `run-latest.json`; simulations go to `dry-run/` folders, which git ignores. Commit the testnet and mainnet records. Each holds the transaction hashes, addresses, receipts and a `commit` field, which is the git HEAD when the script ran. A deploy from an uncommitted tree therefore records the last commit, not the code that went on-chain; the record for block 64031023 shows this.

## Current testnet deployment

Arc testnet, chain 5042002, deployed 2026-10-24 in blocks 68869601 and 68869602 from commit `54724d0`, with the fixes from the 2026-10-24 review. `retryGap` reads 1, 3 and 7 days. The deploy used 4.12M gas at 25 gwei, about 0.10 USDC.

| Contract | Address |
|---|---|
| SubscriptionManager | `0xea24ac9c1217a671139d93225fdcf19ea3c4df4e` |
| FeeRouter | `0x9e62309243da8be600a718a323fbbdfce00f3ce8` |
| Deployer and treasury | `0xe305652DB35Ed45A567538438c9B29ede7097162` (testnet only) |

Built with solc 0.8.33. `foundry.toml` does not pin the compiler, so another version gives a different metadata tail (`SECURITY_REVIEW.md` section 9, item 12). The source is not yet verified on the explorer. The deployment of 2026-10-03 (block 65201372, SubscriptionManager `0x62a6512335d630ef19fcadb497adf98d883f77c6`, commit `08991fa`) ran soak 1 and is retired: it predates the 2026-10-24 fixes, including the two-step treasury move. Two earlier testnet deployments (blocks 64020204 and 64031023) are superseded and were never used for billing; the README lists them all.

The contracts have no owner and no upgrade path; the only admin functions are the FeeRouter's two-step treasury move, `proposeTreasury` and `acceptTreasury`. A fix means a new deployment: new addresses in `ops/.env`, a fresh database, and new plans and subscriptions. The soak host did this three times (2026-09-26, 2026-10-03 and 2026-10-24) and kept the old database aside each time.

## Earlier testnet deployments

- **Retired** after soak 1 (`ops/testnet-soak-1.md`, 2026-10-07 to 2026-10-24, 58 charges): 2026-10-03, block 65201372 (SubscriptionManager `0x62a6512335d630ef19fcadb497adf98d883f77c6`, FeeRouter `0x4819975f4fa3a693ec67539bcb121eb06f280541`, record `run-1790987718240.json`, code `08991fa`). It predates the 2026-10-24 fixes. The keeper no longer charges it and its fees were swept on 2026-10-24; its subscriptions keep whatever allowance their wallets left on it.
- **Superseded**, never used for billing, and nothing points at them:
  - 2026-09-26, block 64031023 (SubscriptionManager `0x33c8e7e46583bdfd2e001f55ac1c58bd84eb739f`, FeeRouter `0xa6efee5f5a2eb2afae102f790b4889fcc01fe848`, record `run-1790390636694.json`, code `08dd7b7`; the record itself says `58ed3ba`, the head when forge ran before the fix was committed): recorded failures only a day apart, so a caller could pause a subscription on day 3 instead of day 11 (finding 2 of the 2026-10-02 review). No plan or subscription was ever created on it.
  - 2026-09-26, block 64020204 (SubscriptionManager `0x9df75ab83bde215f773af982af95b00646318189`, FeeRouter `0x79c6bb4030c688e64efdd2d33f0178e63fdf0b9f`, record `run-1790385119083.json`): predates the H-1 fix.

## Keeper and API with Docker Compose

```bash
cp ops/.env.example ops/.env     # edit it; ops/.env is git-ignored
bash ops/set-keeper-key.sh       # stores the keeper key, see below
docker compose -f ops/docker-compose.yml --env-file ops/.env up -d --build
```

`ops/.env.example` defaults to Arc **mainnet** (chain 5042, the mainnet RPC, zero addresses). For testnet, change at least `LEVY_RPC_URL` (`https://rpc.testnet.arc.io`), `LEVY_CHAIN_ID` (`5042002`), `LEVY_MANAGER_ADDRESS` and `LEVY_USDC_ADDRESS` (from the deploy output) and `LEVY_PUBLIC_ORIGIN` (the exact public origin, for example `https://app.getlevy.xyz`; the API will not start without it). If the keeper first starts more than 5000 blocks (about 40 minutes) after the deploy, set `LEVY_LOOKBACK_BLOCKS` to the current block minus the deploy block.

| | keeper | api |
|---|---|---|
| Container | `levy-keeper` | `levy-api` |
| Build | context `keeper/`, `ops/Dockerfile.keeper` | context is the repo root, `ops/Dockerfile.api` |
| Ports | none | `127.0.0.1:${LEVY_API_PORT:-3001}` to container port 3001 |
| Volume | `levy-data` at `/data` | the same |
| Forced env | `LEVY_DB_PATH=/data/levy.db`, `LEVY_WEBHOOK_KEY_PATH=/data/webhook-signing-key.pem` | the same, plus `LEVY_API_PORT=3001` |
| Health | none | `fetch` of `/api/health` every 30 s |
| Restart | `unless-stopped` | `unless-stopped`, starts after the keeper |
| Logs | json-file, 5 files of 50 MB | the same |

`--env-file` is what makes `LEVY_API_PORT` apply on the host side; if you change it, change the nginx `proxy_pass` to match.

Both images are multi-stage builds on `node:24-slim` with production dependencies only, and run as a non-root `levy` user that can write only `/data`. The API image also compiles `keeper/src`, because the API imports the keeper's database and webhook code, so a change under `keeper/src` means rebuilding both. The keeper image bakes in `keeper/abi/`, so regenerate the ABIs after any contract change. The root `.dockerignore` keeps `.git`, `node_modules`, `lib`, `out`, `cache`, `broadcast`, `.env`, `*.pem` and `*.db` out of the API build context.

### Setting the keeper key

The keeper key is a hot wallet that pays gas; fund it minimally. `ops/set-keeper-key.sh` keeps the key out of chat, shell history and the repository:

1. Create a separate keeper wallet (`cast wallet new`) and note only its address.
2. Run the script on the host. It prompts for the private key with no echo and rejects a 40-hex address pasted by mistake.
3. It derives the address by piping the key to the `levy-keeper` image on stdin, writes `LEVY_KEEPER_KEY=` into `ops/.env` and sets mode 600.
4. It prints the keeper address and its USDC balance (via `python3`; "unknown" if that fails), so you can confirm it is the wallet you funded.

It needs the keeper image built and a `LEVY_KEEPER_KEY=` line already in `ops/.env`, because it replaces that line with `sed`. One caveat from reading it: the key passes through a `sed` argument for an instant, so run it where only you can list processes. Compose gives the whole `ops/.env` to the keeper only. The API container gets an explicit list of the variables it reads, so its environment does not hold the key. After changing the key, recreate the keeper with `docker compose -f ops/docker-compose.yml --env-file ops/.env up -d --force-recreate keeper`. A plain `docker restart` does not re-read the env file.

### Verifying

```bash
curl -sf http://127.0.0.1:3001/api/health               # {"ok":true,"service":"levy-api",...}
curl -s  http://127.0.0.1:3001/api/config               # chain ID and contract addresses
curl -s  http://127.0.0.1:3001/api/webhooks/public-key  # 503 until the keeper has booted
docker logs levy-keeper | head                          # chain, manager, keeper address
cast call <MANAGER> "feeRouter()(address)" --rpc-url https://rpc.testnet.arc.io
cast call <FEEROUTER> "treasury()(address)" --rpc-url https://rpc.testnet.arc.io
```

## systemd instead of Docker

`ops/keeper.service` runs the keeper alone. The API is not packaged for systemd; the unit's comments say to run it with Docker against the same database and key. Setup, as the unit describes it:

1. Put the repo in `/srv/levy` (edit the unit's paths if different). Node 24 must be at `/usr/bin/node`, since the keeper uses built-in `node:sqlite`.
2. `cd /srv/levy/keeper && npm ci && npx tsc && npm prune --omit=dev`. The unit runs `node dist/index.js`.
3. Create the `levy` system user and `/var/lib/levy` (database and signing key).
4. Copy `ops/.env.example` to `/etc/levy/keeper.env`, fill it in, set mode 600.
5. Install the unit as `levy-keeper.service`, then `systemctl daemon-reload && systemctl enable --now levy-keeper`.

It restarts on failure after 10 seconds, gives up after 5 failed starts in 5 minutes (`start-limit-hit`), is hardened (`NoNewPrivileges`, `ProtectSystem=strict`, `ProtectHome`, `PrivateTmp`, writes only to `/var/lib/levy` and its working directory) and logs to journald as `levy-keeper`.

## Reverse proxy and TLS

`ops/nginx-app.conf.example` is the nginx site the testnet soak host uses. Copy it to `sites-available`, link it, run `nginx -t && systemctl reload nginx`, then `certbot --nginx -d <your domain>`. Run `nginx -t` before every reload: a bad config takes down every site on that nginx.

- Everything proxies to `127.0.0.1:3001`; request bodies are capped at 64 KB.
- `POST /api/auth/challenge` is the one unauthenticated endpoint that writes, so it is limited per client IP to 10 a minute with bursts of 5; beyond that nginx answers 429.
- nginx adds `X-Content-Type-Options`, `Referrer-Policy` and a one-year `Strict-Transport-Security`. The API sends the pages' Content-Security-Policy itself.
- `/.well-known/security.txt` is served from the repo's `site/` folder. The example hardcodes `/docker/levy/site/...` in its `alias`, so edit that path.
- The server listens on port 80 until certbot adds the TLS listener and redirect. ACME challenges need port 80.

The repository ships no certificate renewal config; see [Monitoring and Maintenance](Monitoring-and-Maintenance.md#certificate-renewal).

## Treasury multisig

The 1% fee accrues in `FeeRouter` until anyone calls `sweep()`, which sends it to `treasury`. On mainnet the treasury is a Safe from the start. `ops/treasury-multisig.md` recommends 2 of 3: it survives one lost key and one unresponsive signer, while 1 of N and 3 of 3 each leave a single point of failure. The seats are for the owner to fill. Deploy and test the Safe first, then deploy Levy with its address.

- **Before:** the Safe exists on chain 5042, every signer has proven they hold their key, and `getThreshold()` reads 2. SPEC.md records code at the canonical Safe v1.4.1 addresses on Arc mainnet (checked 2026-10-07, exact versions unverified), so confirm before relying on it.
- **After:** `treasury()` returns the Safe, a `sweep()` lands USDC in it, and one real `charge()` plus a sweep delivers exactly the 1%.
- **Later:** only the current treasury can call `proposeTreasury`, and it accepts any non-zero address, a plain key included; the new address takes over only when it calls `acceptTreasury`. Treat every `TreasuryProposed` and `TreasuryUpdated` event as something to verify.

`SPEC.md` (M4) lists what comes before mainnet: a soak of at least a week (soak 2, day 0 2026-10-26), manager v2 with an external audit and a soak of its own, Permit2 checked end to end on Arc, and the open items in `SECURITY_REVIEW.md` section 9. See [Security](Security.md).

## The public site

The public site, getlevy.xyz, is the static `site/` folder with no build step. It is uploaded as-is to Hostinger web hosting (`public_html`), which serves it through Hostinger's CDN; `site/.htaccess` sets its headers, redirects and cache lifetimes. Nothing in the repo or CI deploys it, so upload the changed files after merging, from a checkout with `core.autocrlf=false` so text files keep LF endings. `site/levy-whitepaper.pdf` is printed from `site/whitepaper.html` with headless Edge; print it again whenever the paper changes. `site/docs.html` is the public copy of `docs/merchant-guide.md`.

## Source files

- [script/Deploy.s.sol](https://github.com/RunTimeAdmin/levy/blob/main/script/Deploy.s.sol)
- [script/deploy-testnet.ps1](https://github.com/RunTimeAdmin/levy/blob/main/script/deploy-testnet.ps1)
- [foundry.toml](https://github.com/RunTimeAdmin/levy/blob/main/foundry.toml)
- [broadcast/Deploy.s.sol/5042002/run-latest.json](https://github.com/RunTimeAdmin/levy/blob/main/broadcast/Deploy.s.sol/5042002/run-latest.json)
- [ops/docker-compose.yml](https://github.com/RunTimeAdmin/levy/blob/main/ops/docker-compose.yml)
- [ops/Dockerfile.api](https://github.com/RunTimeAdmin/levy/blob/main/ops/Dockerfile.api)
- [ops/Dockerfile.keeper](https://github.com/RunTimeAdmin/levy/blob/main/ops/Dockerfile.keeper)
- [ops/.env.example](https://github.com/RunTimeAdmin/levy/blob/main/ops/.env.example)
- [ops/set-keeper-key.sh](https://github.com/RunTimeAdmin/levy/blob/main/ops/set-keeper-key.sh)
- [ops/keeper.service](https://github.com/RunTimeAdmin/levy/blob/main/ops/keeper.service)
- [ops/nginx-app.conf.example](https://github.com/RunTimeAdmin/levy/blob/main/ops/nginx-app.conf.example)
- [ops/treasury-multisig.md](https://github.com/RunTimeAdmin/levy/blob/main/ops/treasury-multisig.md)
