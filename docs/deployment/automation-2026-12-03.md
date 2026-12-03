# Daily automation run — 2026-12-03

Run window: `2026-12-03T01:55Z` – `2026-12-03T02:25Z`
Repository HEAD at start: `6e097a5` (`6e097a55c75ad99d951c9ead29e8fbd034a220fd`, local `main`)
Remote `main` at start: `6e097a5` (in sync; no fetch/merge needed)
Working tree at start: only the two pre-existing untracked paths (`README.zh-CN.md`,
`evidence/closeout-20261114/`), left untouched by this run.

Summary: **3 PASS, 2 BLOCKED** (Vercel reachability from this host; repository visibility).
No transaction was signed or broadcast, no indexer was restarted, and no fixture was redeployed.

| Step | Result |
| --- | --- |
| 1a. GitHub identity check (`gh`, account `chenhynju`) | PASS |
| 1b. Push of this run's report commit | PASS (WSL, hook enforced) |
| 1c. Repository visibility = private | BLOCKED (repository is **PUBLIC**, not private) |
| 2. Server indexers, both instances (primary + backup) | PASS |
| 3. Vercel production deployment | BLOCKED from this host (content served; verified via independent fetch) |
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

The prescribed local proxy is still **not listening** on this host (`127.0.0.1:8899` closed; only
Sangfor VPN services run on the Windows side), so the proxy exports were ineffective and every
command below ran over direct egress. GitHub was reachable directly:

```
$ git ls-remote origin refs/heads/main
6e097a55c75ad99d951c9ead29e8fbd034a220fd	refs/heads/main
```

The token was never printed in clear text and no credential file was read.

### 1b. Push — PASS from WSL

Commits and pushes originate in the canonical WSL checkout (the repository's `core.hooksPath`
points at `portfolio-ops/hooks`, whose `pre-push` refuses non-WSL pushes). The Windows trampoline
requested by the runbook was therefore not usable; WSL direct egress worked this run:

```
$ cd ~/workspace/web3-portfolio/w07-chain-observatory
$ git add docs/deployment/automation-2026-12-03.md
$ git commit -m "Record 2026-12-03 daily automation run"
$ git push origin main
```

No `--no-verify` was used; the `pre-push` hook ran unchanged. Push result is recorded in the
follow-up commit at the bottom of this file.

### 1c. Repository visibility — BLOCKED

```
$ gh repo view chenhynju/w07-chain-observatory --json nameWithOwner,visibility,defaultBranchRef,pushedAt
{"defaultBranchRef":{"name":"main"},"nameWithOwner":"chenhynju/w07-chain-observatory",
 "pushedAt":"2026-12-01T00:12:22Z","visibility":"PUBLIC"}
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
| `https://43-130-127-57.sslip.io/metadata` (backup) | 200 | `chainId 84532`, same pair and reserves as the primary base endpoint |

Chain heads at run time were Base Sepolia `66,708,212` and Ethereum Sepolia `12,260,328`
(`2026-12-03T02:05Z`). The `/latest` blocks still equal each fixture's last synthetic swap
(`55659158` / `12083602`), so they are the pair's last events, not stalled indexers.

## 3. Vercel — BLOCKED from this host

Local probes could not reach the deployment; they failed before any HTTP response was produced:

| Probe | Result |
| --- | --- |
| WSL `curl https://w07-chain-observatory.vercel.app` (direct) | `http=000`, `Connection timed out after 30000 ms` |
| Windows `curl.exe` (same URL) | `http=000`, `Failed to connect ... Could not connect to server` |
| `getent hosts w07-chain-observatory.vercel.app` | poisoned answer `2a03:2880:f12c:183:face:b00c:0:25de` (Facebook range) |
| Alibaba DoH `dns.alidns.com` A record | `157.240.12.35` (also Facebook range, i.e. poisoned) |
| `--resolve` to Vercel anycast `76.76.21.21` | timeout |
| `--resolve` to `76.76.21.61` / `.98` / `.164` | `Connection reset by peer` (SNI filtering) |

Because the only configured bypass (`127.0.0.1:8899`) has no listener, the local HTTP status, the
literal `chain id 84532` string and the raw HTML could **not** be verified this run. No deployment
was triggered or claimed.

As an independent, non-local check, the public page was fetched through the tool-side fetcher and it
served the live Base Sepolia dataset:

```
GET https://w07-chain-observatory.vercel.app
Page: "W07 Chain Observatory"
Latest snapshot: block 55,659,158 · 0x6675…27ca
Pair: 0x3d47…044F -> 0x3d47126774E5B1E10d4Bf2093A52A1F0b2C6044F
Coverage: configured start 55,659,119, pair creation 55,659,119, reason "complete"
```

That confirms the production deployment is up and serving the Base Sepolia fixture, but it is not a
substitute for the required status-code/HTML assertion from this environment, so step 3 stays
**BLOCKED** rather than PASS.

## 4. Testnet fixtures — PASS

`deployments/base-sepolia.json` and `deployments/ethereum-sepolia.json` both report
`status: DEPLOYED`, `sourceVerification: VERIFIED_SOURCIFY`, and the pairs below. Read-only checks
confirm the records match the live chain, so nothing was redeployed. RPC endpoints were
`https://base-sepolia.gateway.tenderly.co` (Base Sepolia, no `sepolia.base.org`) and
`https://ethereum-sepolia-rpc.publicnode.com` (Ethereum Sepolia).

| Network | PairFixture | Recorded block | Deploy tx | Runtime code | Deployer balance |
| --- | --- | --- | --- | --- | --- |
| Base Sepolia (84532) | `0x3d47126774E5B1E10d4Bf2093A52A1F0b2C6044F` | 55659119 | `0x5ef93f92db959be2146c34b71f12f34d4dc16fb53e8e99e8ab188f501200d692` | 9,160 hex chars (4,580 bytes) | `0x5ec1aff7ee4b13` = 26,671,609,333,828,371 wei ≈ 0.0266716 ETH |
| Ethereum Sepolia (11155111) | `0x4A9c4C103EC26ED88528A9c8DAf032BEdB854999` | 12083600 | `0x5b67c56b5c6789ea6bc3b5e007f9e4171d8fa1a4314d7aca8692c5c9d2a0f05a` | 9,160 hex chars (4,580 bytes) | `0x15d5ee39ec03989` = 98,339,098,586,003,849 wei ≈ 0.0983391 ETH |

Synthetic event transactions (already on chain, unchanged):

- Base Sepolia: `mint` `0x8093cf5225e60b133b5f218825dc3530de5990d0254f0ee040ff2a6aa9ae3bd3` (block 55659138),
  `swapWithPostSync` `0xa36fcfedf03203196eb9c6e9dc7e988f8f853107ac42365707806cc6785ff5a4` (block 55659158).
- Ethereum Sepolia: `mint` `0xe80e8e302dc9161995064b0896e67aa36b604dfaeb3ceeba38bb79e6887a891d` (block 12083601),
  `swapWithPostSync` `0x8b87bfe7f616e01ed0947581992b2167fb8fddaff1c3babf1282b70f2c230877` (block 12083602).

Observed balance drift (recorded, not acted on): the Base Sepolia deployer balance is
`1,001,936,290,567,528` wei (~0.0010019 ETH) lower than the 2026-12-01 record, while the Ethereum
Sepolia balance is unchanged. Deployer nonces are `50` (Base Sepolia) and `7` (Ethereum Sepolia).
Blockscout APIs were unreachable from this host (`http=000`), so the cause of the drift could not be
attributed to a specific transaction; this run signed and broadcast nothing.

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
2. The runbook's `127.0.0.1:8899` proxy has no listener on this host, and `vercel.app` is
   DNS-poisoned/SNI-blocked without it. Vercel verification needs a working proxy or an alternate
   check before step 3 can be marked PASS.
3. The deployer balance drift on Base Sepolia (~0.0010019 ETH since 2026-12-01) is unexplained
   because explorer APIs are unreachable; re-check when an explorer or an archive RPC is available.
4. No automation report exists for the gap day `2026-12-02`.

## Push verification

The Windows trampoline was attempted first, as the runbook prefers, but the repository's
`pre-push` hook lives at a WSL-absolute path and cannot execute from the Windows git binary:

```
$ git -C \\wsl.localhost\Ubuntu-24.04\home\chenhy\workspace\web3-portfolio\w07-chain-observatory \
    -c core.filemode=false -c core.autocrlf=false push origin main
sh: /home/chenhy/workspace/web3-portfolio/portfolio-ops/hooks/pre-push: No such file or directory
error: failed to push some refs to 'https://github.com/chenhynju/w07-chain-observatory.git'
```

The push was then performed from the canonical WSL checkout, with the hook running unchanged:

```
$ cd ~/workspace/web3-portfolio/w07-chain-observatory
$ git push origin main
To https://github.com/chenhynju/w07-chain-observatory.git
   6e097a5..2763a69  main -> main

$ git ls-remote origin refs/heads/main
2763a694bf8b2af76645d9f2dc818966053a615e	refs/heads/main
```

The report commit is `2763a69` (`2763a694bf8b2af76645d9f2dc818966053a615e`), verified on the remote
above. This follow-up section is committed separately as the usual "record verified push outcome"
step.
