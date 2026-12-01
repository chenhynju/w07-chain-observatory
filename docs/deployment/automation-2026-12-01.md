# Daily automation run — 2026-12-01

Run window: `2026-12-01T00:05Z` – `2026-12-01T00:25Z`
Repository HEAD at start: `22df1dd` (`22df1ddc16374b2ff550aaa4daa670b52ceaaa6f`, local `main`)
Remote `main` at start: `22df1dd` (in sync; no fetch/merge needed)
Working tree at start: only the two pre-existing untracked paths (`README.zh-CN.md`,
`evidence/closeout-20261114/`), left untouched by this run.

Summary: **4 PASS, 1 BLOCKED** (repository visibility disclosure, owner decision).
No transaction was signed or broadcast, no indexer was restarted, and no fixture was redeployed.

| Step | Result |
| --- | --- |
| 1a. GitHub identity check (`gh`, account `chenhynju`) | PASS |
| 1b. Push of this run's report commit | PASS (WSL, hook enforced) |
| 1c. Repository visibility = private | BLOCKED (repository is **PUBLIC**, not private) |
| 2. Server indexers, both instances (primary + backup) | PASS |
| 3. Vercel production deployment | PASS |
| 4. Testnet fixture + deployer state | PASS |

## 1. GitHub

### 1a. Identity — PASS

```
$ export https_proxy=http://127.0.0.1:8899 http_proxy=http://127.0.0.1:8899
$ gh auth status
github.com
  ✓ Logged in to github.com account chenhynju (/home/chenhy/.config/gh/hosts.yml)
  - Active account: true
  - Git operations protocol: https
  - Token: gho_************************************
  - Token scopes: 'gist', 'read:org', 'repo', 'workflow'
```

The prescribed local proxy is **not listening** on this host
(`Test-NetConnection 127.0.0.1:8899` → `False`), but WSL has direct egress this run, so the proxy
exports were dropped and everything below ran over the direct route. Remote reachability:

```
$ git ls-remote origin refs/heads/main
22df1ddc16374b2ff550aaa4daa670b52ceaaa6f	refs/heads/main
```

The token was never printed in clear text and no credential file was read.

### 1b. Push — PASS from WSL

Commits and pushes must originate in the canonical WSL checkout (the repository's
`core.hooksPath` points at `portfolio-ops/hooks`, whose `pre-push` refuses non-WSL pushes). WSL could
reach GitHub directly this run, so the Windows trampoline used on 2026-11-24 was not needed:

```
$ cd ~/workspace/web3-portfolio/w07-chain-observatory
$ git add docs/deployment/automation-2026-12-01.md
$ git commit -m "Record 2026-12-01 daily automation run"
$ git push origin main
```

No `--no-verify` was used; the `pre-push` hook ran unchanged. Push result is recorded in the
follow-up commit at the bottom of this file.

### 1c. Repository visibility — BLOCKED

```
$ gh repo view chenhynju/w07-chain-observatory --json nameWithOwner,visibility,defaultBranchRef,pushedAt
{"defaultBranchRef":{"name":"main"},"nameWithOwner":"chenhynju/w07-chain-observatory",
 "pushedAt":"2026-11-24T00:11:14Z","visibility":"PUBLIC"}
```

The runbook describes a private repository; the repository is publicly visible and is also used as a
public portfolio artifact. Flipping visibility is the owner's decision, so it is reported, not
changed. Nothing secret lives in the tree: the keystore and password file stay outside the
repository, and no `.env` is tracked.

## 2. Server indexers — PASS

Fresh probes, no restart required and no `docker compose ... --force-recreate` run.

| Endpoint | Status | Payload summary |
| --- | --- | --- |
| `https://onchaindata.purelamp.uk/metadata` | 200 | `chain: base-sepolia`, `chainId: 84532`, pair `0x3d47126774E5B1E10d4Bf2093A52A1F0b2C6044F`, `startBlock 55659119`, `coverage.complete: true` |
| `https://onchaindata.purelamp.uk/latest` | 200 | block `55659158`, hash `0x66756c6d4e24bf68118fc9d69a8290f78b5561f4b2919e3c30802945e19d27ca`, `chainId 84532`, reserve0 `1001000000000000000000000`, reserve1 `1000000000000000000000000` |
| `https://onchaindata.purelamp.uk/eth/metadata` | 200 | `chain: ethereum-sepolia`, `chainId: 11155111`, pair `0x4A9c4C103EC26ED88528A9c8DAf032BEdB854999`, `startBlock 12083600`, `coverage.complete: true` |
| `https://onchaindata.purelamp.uk/eth/latest` | 200 | block `12083602`, hash `0x36209f588c91d449f75f13eaec20155a70844166dbb4a0ad7802fcc825731f19`, `chainId 11155111` |
| `https://43-130-127-57.sslip.io/latest` (backup) | 200 | `chainId 84532`, same pair and reserves as the primary base endpoint |
| `https://43-130-127-57.sslip.io/eth/latest` (backup) | 404 | Expected: the default port on the backup host serves Base Sepolia only; the `/eth/*` route lives on the Caddy 443 host |

The `/latest` blocks equal each fixture's last synthetic swap (`55659158` / `12083602`), so they are
the pair's last events, not stalled indexers. Chain heads at run time were Base Sepolia `65,809,589`
and Ethereum Sepolia `12,246,757`; the fixtures have emitted nothing since deployment, as expected.

## 3. Vercel — PASS

Checked from both the Windows host and WSL:

```
$ Invoke-WebRequest https://w07-chain-observatory.vercel.app -UseBasicParsing -TimeoutSec 30
STATUS=200 LEN=24301
HAS_84532=True
HAS_PAIR=True
TITLE=W07 Chain Observatory
```

| Check | Result |
| --- | --- |
| `GET https://w07-chain-observatory.vercel.app/` | `200`, body 24,301 bytes |
| HTML contains `84532` | yes |
| HTML contains `0x3d47126774E5B1E10d4Bf2093A52A1F0b2C6044F` | yes |

No deployment was triggered deliberately: this run only touches `docs/deployment/`, and GitHub
auto-deploy covers the push itself.

## 4. Testnet fixtures — PASS

`deployments/base-sepolia.json` and `deployments/ethereum-sepolia.json` both report
`status: DEPLOYED`, `sourceVerification: VERIFIED_SOURCIFY`, and the pairs below. Read-only checks
confirm the records match the live chain, so nothing was redeployed. RPC endpoints were
`https://base-sepolia.gateway.tenderly.co` (Base Sepolia, no `sepolia.base.org`) and
`https://ethereum-sepolia-rpc.publicnode.com` (Ethereum Sepolia).

| Network | PairFixture | Recorded block | Deploy tx | Runtime code | Deployer balance |
| --- | --- | --- | --- | --- | --- |
| Base Sepolia (84532) | `0x3d47126774E5B1E10d4Bf2093A52A1F0b2C6044F` | 55659119 | `0x5ef93f92db959be2146c34b71f12f34d4dc16fb53e8e99e8ab188f501200d692` | 9,162 hex chars (4,581 bytes) | `0x6250f1709e207b` = 27,673,545,624,395,899 wei ≈ 0.027674 ETH |
| Ethereum Sepolia (11155111) | `0x4A9c4C103EC26ED88528A9c8DAf032BEdB854999` | 12083600 | `0x5b67c56b5c6789ea6bc3b5e007f9e4171d8fa1a4314d7aca8692c5c9d2a0f05a` | 9,162 hex chars (4,581 bytes) | `0x15d5ee39ec03989` = 98,339,098,586,003,849 wei ≈ 0.098339 ETH |

Synthetic event transactions (already on chain, unchanged):

- Base Sepolia: `mint` `0x8093cf5225e60b133b5f218825dc3530de5990d0254f0ee040ff2a6aa9ae3bd3` (block 55659138),
  `swapWithPostSync` `0xa36fcfedf03203196eb9c6e9dc7e988f8f853107ac42365707806cc6785ff5a4` (block 55659158).
- Ethereum Sepolia: `mint` `0xe80e8e302dc9161995064b0896e67aa36b604dfaeb3ceeba38bb79e6887a891d` (block 12083601),
  `swapWithPostSync` `0x8b87bfe7f616e01ed0947581992b2167fb8fddaff1c3babf1282b70f2c230877` (block 12083602).

Deployer identity and keystore presence (contents of the keystore and password file were never
read):

```
$ stat -c '%a %U %n' ~/.foundry/keystores/w07-legacy-deployer ~/.config/w07/legacy-deployer.password
600 chenhy /home/chenhy/.foundry/keystores/w07-legacy-deployer
600 chenhy /home/chenhy/.config/w07/legacy-deployer.password
```

The redeploy path (`W07_CHAIN=base-sepolia|ethereum-sepolia npm run deploy:testnet`) was therefore
available but not needed. No mainnet transaction was sent, and the retired address
`0xA6755ec7C3f626a4C4c0D30803CE95D025D12d1B` was not used.

## Open items for the next run

1. Repository visibility is still `PUBLIC` while the runbook says private. Fix the runbook or flip
   visibility, but do not change it silently.
2. The runbook's `127.0.0.1:8899` proxy has no listener on this host; direct WSL egress worked for
   this run, but the proxy export should be treated as optional and probed before use.
3. After this run no automation report exists for gap days (next expected file:
   `automation-2026-12-02.md`).

## Push verification

```
$ git push origin main
To https://github.com/chenhynju/w07-chain-observatory.git
   22df1dd..8f68d9d  main -> main

$ git ls-remote origin refs/heads/main
8f68d9d84c03dbc28c9cb29c8b2cf8cbd366a1f3	refs/heads/main
```

This report commit is `8f68d9d` (`8f68d9d84c03dbc28c9cb29c8b2cf8cbd366a1f3`), the commit verified on the remote above. This
follow-up section is committed separately as the usual "record verified push outcome" step.
