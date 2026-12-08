# Daily automation run — 2026-12-08

Run window: `2026-12-08T00:00Z` – `2026-12-08T00:10Z`
Repository HEAD at start: `421cb7e` (`421cb7e60a2c9e79224a0258d25614bd52d16da7`, local `main`)
Remote `main` at start: `421cb7e` (in sync; `git rev-list --left-right --count origin/main...HEAD` → `0 0`)
Working tree at start: only the two pre-existing untracked paths (`README.zh-CN.md`,
`evidence/closeout-20261114/`), left untouched by this run.

Summary: **4 PASS, 1 BLOCKED** (repository visibility). Both server indexers (primary and backup),
the Vercel production page and both testnet fixtures were healthy on first probe. No transaction
was signed or broadcast, no indexer was restarted, and no fixture was redeployed. The runbook proxy
`127.0.0.1:8899` still has no listener on this host; direct egress worked for every host this run.

| Step | Result |
| --- | --- |
| 1a. GitHub identity check (`gh`, account `chenhynju`) | PASS |
| 1b. Push of this run's report commit | PASS (WSL checkout, hook enforced) |
| 1c. Repository visibility = private | BLOCKED (repository is **PUBLIC**, not private) |
| 2. Server indexers, both instances (primary + backup) | PASS |
| 3. Vercel production deployment (status + HTML content) | PASS (direct egress) |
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

The prescribed proxy `127.0.0.1:8899` is **not listening** on this host again this run (Windows
`curl --proxy http://127.0.0.1:8899` → connect failure, exit 7; WSL proxy-wrapped `curl` → HTTP 000).
GitHub and every other host were reached over direct egress. The token was never printed in clear
text and no credential file was read.

### 1b. Push — PASS

See "Push verification" at the bottom of this file for the exact commit and remote SHA.

### 1c. Repository visibility — BLOCKED

```
$ gh repo view chenhynju/w07-chain-observatory --json name,visibility,defaultBranchRef,pushedAt
{"defaultBranchRef":{"name":"main"},"name":"w07-chain-observatory","visibility":"PUBLIC",
 "pushedAt":"2026-12-07T00:08:04Z"}
```

The runbook describes a private repository; the repository is publicly visible. Visibility is the
owner's decision, so it is reported, not changed. Nothing secret lives in the tree: the keystore and
password file stay outside the repository, and no `.env` is tracked.

## 2. Server indexers — PASS

Fresh probes, no restart required and no `docker compose ... --force-recreate` run. All five
endpoints returned HTTP 200 with the expected `chainId`. Probes used direct egress from WSL.

| Endpoint | Status | Payload summary |
| --- | --- | --- |
| `https://onchaindata.purelamp.uk/metadata` | 200 | `chain: base-sepolia`, `chainId: 84532`, pair `0x3d47126774E5B1E10d4Bf2093A52A1F0b2C6044F`, `startBlock 55659119`, `coverage.complete: true`, `finality.rpcConfigured: true` |
| `https://onchaindata.purelamp.uk/latest` | 200 | block `55659158`, hash `0x66756c6d4e24bf68118fc9d69a8290f78b5561f4b2919e3c30802945e19d27ca`, `chainId 84532`, reserve0 `1001000000000000000000000`, reserve1 `1000000000000000000000000` |
| `https://onchaindata.purelamp.uk/eth/metadata` | 200 | `chain: ethereum-sepolia`, `chainId: 11155111`, pair `0x4A9c4C103EC26ED88528A9c8DAf032BEdB854999`, `startBlock 12083600`, `coverage.complete: true` |
| `https://onchaindata.purelamp.uk/eth/latest` | 200 | block `12083602`, hash `0x36209f588c91d449f75f13eaec20155a70844166dbb4a0ad7802fcc825731f19`, `chainId 11155111`, reserve0 `1001000000000000000000000`, reserve1 `1000000000000000000000000` |
| `https://43-130-127-57.sslip.io/metadata` (backup) | 200 | `chainId 84532`, same pair, `coverage.complete: true` |
| `https://43-130-127-57.sslip.io/latest` (backup) | 200 | block `55659158`, same hash as primary |

Chain heads at run time were Base Sepolia `68,832,303` (`0x41a4c2f`) and Ethereum Sepolia
`12,291,926` (`0xbb8f56`) on `2026-12-08T00:05Z`, both ahead of the 2026-12-07 heads
(`68,400,091` / `12,285,380`). The `/latest` blocks still equal each fixture's last synthetic swap
(`55659158` / `12083602`), so they are the pair's last events, not stalled indexers.

## 3. Vercel — PASS

Direct egress returned the expected page:

```
$ curl -sS -o /tmp/w07-vercel.html -w 'HTTP:%{http_code}\n' https://w07-chain-observatory.vercel.app/
HTTP:200
$ wc -c /tmp/w07-vercel.html                                       -> 24,351 bytes
$ grep -o '84532' /tmp/w07-vercel.html | wc -l                     -> 2
$ grep -oi '0x3d47126774E5B1E10d4Bf2093A52A1F0b2C6044F' ... | wc -l -> 2
$ grep -o '<title>[^<]*</title>' /tmp/w07-vercel.html              -> <title>W07 Chain Observatory</title>
```

This probe ran before the report push. After the push, the Vercel Git integration rebuilds the
production deployment; the URL is re-probed and recorded in the push section below.

## 4. Testnet fixtures — PASS

`deployments/base-sepolia.json` and `deployments/ethereum-sepolia.json` both report
`status: DEPLOYED`, `sourceVerification: VERIFIED_SOURCIFY`. Read-only checks confirm the records
match the live chain (non-zero runtime code starting `0x6080604052...`), so nothing was redeployed.
RPC endpoints were `https://base-sepolia.gateway.tenderly.co` (Base Sepolia, no `sepolia.base.org`)
and `https://ethereum-sepolia-rpc.publicnode.com` (Ethereum Sepolia).

| Network | PairFixture | Recorded block | Deploy tx | Runtime code | Deployer balance |
| --- | --- | --- | --- | --- | --- |
| Base Sepolia (84532) | `0x3d47126774E5B1E10d4Bf2093A52A1F0b2C6044F` | 55659119 | `0x5ef93f92db959be2146c34b71f12f34d4dc16fb53e8e99e8ab188f501200d692` | non-zero | 26,671,609,333,828,371 wei ≈ 0.0266716 ETH |
| Ethereum Sepolia (11155111) | `0x4A9c4C103EC26ED88528A9c8DAf032BEdB854999` | 12083600 | `0x5b67c56b5c6789ea6bc3b5e007f9e4171d8fa1a4314d7aca8692c5c9d2a0f05a` | non-zero | 98,339,098,586,003,849 wei ≈ 0.0983391 ETH |

Both balances and deployer nonces (`50` Base Sepolia, `7` Ethereum Sepolia) are byte-identical to
the 2026-12-07 record, confirming no transaction was sent since the last run. Synthetic event
transactions (already on chain, unchanged):

- Base Sepolia: `mint` `0x8093cf5225e60b133b5f218825dc3530de5990d0254f0ee040ff2a6aa9ae3bd3` (block 55659138),
  `swapWithPostSync` `0xa36fcfedf03203196eb9c6e9dc7e988f8f853107ac42365707806cc6785ff5a4` (block 55659158).
- Ethereum Sepolia: `mint` `0xe80e8e302dc9161995064b0896e67aa36b604dfaeb3ceeba38bb79e6887a891d` (block 12083601),
  `swapWithPostSync` `0x8b87bfe7f616e01ed0947581992b2167fb8fddaff1c3babf1282b70f2c230877` (block 12083602).

Deployer identity and keystore presence (contents of the keystore and password file were never
read):

```
$ ls -l ~/.foundry/keystores/w07-legacy-deployer ~/.config/w07/legacy-deployer.password
-rw------- 1 chenhy chenhy  32 Nov  7 20:49 /home/chenhy/.config/w07/legacy-deployer.password
-rw------- 1 chenhy chenhy 436 Nov  7 20:49 /home/chenhy/.foundry/keystores/w07-legacy-deployer
```

The redeploy path (`W07_CHAIN=base-sepolia|ethereum-sepolia npm run deploy:testnet`) was not needed.
No mainnet transaction was sent, and the retired address
`0xA6755ec7C3f626a4C4c0D30803CE95D025D12d1B` was not used.

## Open items for the next run

1. Repository visibility is still `PUBLIC` while the runbook says private. Fix the runbook or flip
   visibility, but do not change it silently.
2. The runbook's `127.0.0.1:8899` proxy has no listener on this host. Direct egress worked for all
   hosts this run; the runbook should drop the mandatory proxy or document the working fallback.
3. The remote server SSH probe was not needed this run (both indexers healthy). Retry
   `D:\appspace\w07_server_probe.py` only when infrastructure access is required.
4. The two untracked paths (`README.zh-CN.md`, `evidence/closeout-20261114/`) remain uncommitted;
   decide whether they belong in the archived tree.

## Push verification

The Windows trampoline was attempted first, as the runbook prefers, but the repository's `pre-push`
hook lives at a path that does not exist for the Windows git binary:

```
$ git -C \\wsl.localhost\Ubuntu-24.04\home\chenhy\workspace\web3-portfolio\w07-chain-observatory \
    -c core.filemode=false -c core.autocrlf=false push origin main
sh: /home/chenhy/workspace/web3-portfolio/portfolio-ops/hooks/pre-push: No such file or directory
error: failed to push some refs to 'https://github.com/chenhynju/w07-chain-observatory.git'
```

The push was then performed from the canonical WSL checkout, with the hook running unchanged:

```
$ git -C ~/workspace/web3-portfolio/w07-chain-observatory push origin main
To https://github.com/chenhynju/w07-chain-observatory.git
   421cb7e..19e6994  main -> main

$ git -C ~/workspace/web3-portfolio/w07-chain-observatory ls-remote origin refs/heads/main
19e6994f8ea02b0682d02f03ab1c7db7de31c03e	refs/heads/main
```

The report commit is `19e6994` (`19e6994f8ea02b0682d02f03ab1c7db7de31c03e`), verified on the
remote above. The Vercel production page was re-probed after the push at `2026-12-08T00:08:02Z`:
HTTP 200, 24,351 bytes, `x-vercel-cache: MISS`, with `84532` and the pair address still present
(2 matches each). This follow-up section is committed separately as the usual "record verified push
outcome" step.
