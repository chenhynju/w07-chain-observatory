# Daily automation run — 2026-12-13

Run window: `2026-12-13T01:00Z` – `2026-12-13T01:10Z`
Repository HEAD at start: `f6779c3` (`f6779c3d81a0942e9005dce99e9ef29623a28d57`, local `main`)
Remote `main` at start: `f6779c3` (in sync; `git rev-list --left-right --count origin/main...HEAD` → `0 0`)
Working tree at start: only the two pre-existing untracked paths (`README.zh-CN.md`,
`evidence/closeout-20261114/`), left untouched by this run.

Summary: **4 PASS, 1 BLOCKED** (repository visibility). Both indexer instances (primary and backup),
the Vercel production page and both testnet fixtures were healthy on first probe. No transaction was
signed or broadcast, no indexer was restarted and no fixture was redeployed.

| Step | Result |
| --- | --- |
| 1a. GitHub identity check (`gh`, account `chenhynju`) | PASS |
| 1b. Local `main` matches remote `main` before the run | PASS |
| 1c. Repository visibility = private | BLOCKED (repository is **PUBLIC**, not private) |
| 2. Server indexers, both instances (primary + backup) | PASS |
| 3. Vercel production deployment (status + HTML content) | PASS |
| 4. Testnet fixture + deployer state | PASS |
| 5. This report committed and pushed | PASS (see "Push verification") |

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

As on the previous two runs, the prescribed proxy `127.0.0.1:8899` has **no listener** on this host.
A proxy-wrapped `git ls-remote` hung and then failed:

```
$ git ls-remote origin refs/heads/main        # with http(s)_proxy=127.0.0.1:8899
fatal: unable to access 'https://github.com/chenhynju/w07-chain-observatory.git/':
       Failed to connect to 127.0.0.1 port 8899 after 133530 ms: Couldn't connect to server
```

Direct egress worked for GitHub, both indexer hosts and Vercel, so every probe below used direct
egress. The token was never printed in clear text and no credential file was read.

### 1b. Remote sync — PASS

```
$ git ls-remote origin refs/heads/main        # direct egress
f6779c3d81a0942e9005dce99e9ef29623a28d57	refs/heads/main
$ git rev-list --left-right --count origin/main...HEAD
0	0
```

No divergence, so no fetch/merge or backup ref was required.

### 1c. Repository visibility — BLOCKED

```
$ gh repo view chenhynju/w07-chain-observatory --json name,visibility,defaultBranchRef,pushedAt
{"defaultBranchRef":{"name":"main"},"name":"w07-chain-observatory",
 "pushedAt":"2026-12-08T00:08:21Z","visibility":"PUBLIC"}
```

The runbook requests a private repository; GitHub reports `PUBLIC`. Visibility is the owner's
decision, so it is reported and not changed. The tree contains no secrets: the keystore and the
password file live outside the repository and no `.env` file is tracked.

## 2. Server indexers — PASS

Fresh probes, no restart required and no `docker compose ... --force-recreate` run.

| Endpoint | Status | Payload summary |
| --- | --- | --- |
| `https://onchaindata.purelamp.uk/metadata` | 200 | `chain: base-sepolia`, `chainId: 84532`, pair `0x3d47126774E5B1E10d4Bf2093A52A1F0b2C6044F`, `startBlock 55659119`, `coverage.complete: true`, `finality.rpcConfigured: true` |
| `https://onchaindata.purelamp.uk/latest` | 200 | block `55659158`, hash `0x66756c6d4e24bf68118fc9d69a8290f78b5561f4b2919e3c30802945e19d27ca`, `chainId 84532`, reserve0 `1001000000000000000000000`, reserve1 `1000000000000000000000000` |
| `https://onchaindata.purelamp.uk/eth/metadata` | 200 | `chain: ethereum-sepolia`, `chainId: 11155111`, pair `0x4A9c4C103EC26ED88528A9c8DAf032BEdB854999`, `startBlock 12083600`, `coverage.complete: true` |
| `https://onchaindata.purelamp.uk/eth/latest` | 200 | block `12083602`, hash `0x36209f588c91d449f75f13eaec20155a70844166dbb4a0ad7802fcc825731f19`, `chainId 11155111`, reserve0 `1001000000000000000000000`, reserve1 `1000000000000000000000000` |
| `https://43-130-127-57.sslip.io/metadata` (backup) | 200 | `chainId 84532`, same pair, `coverage.complete: true` |

Chain heads at `2026-12-13T01:04Z`: Base Sepolia `71,010,681` and Ethereum Sepolia `12,325,821`,
both well ahead of the 2026-12-08 heads (`68,832,303` / `12,291,926`). The `/latest` blocks still
equal each fixture's last synthetic swap (`55659158` / `12083602`), i.e. the pair's last observed
event, not a stalled indexer. Because both instances answered on first probe, the SSH recovery path
(`D:\appspace\w07_server_probe.py` → `docker compose --env-file ../../.env up -d --force-recreate
indexer|indexer-eth`) was **not** executed and no container state was touched.

## 3. Vercel — PASS

```
$ curl -sS -o /tmp/w07-vercel.html -w 'HTTP:%{http_code}\n' https://w07-chain-observatory.vercel.app/
HTTP:200
$ wc -c /tmp/w07-vercel.html                                        -> 24,351 bytes
$ grep -o '84532' /tmp/w07-vercel.html | wc -l                      -> 2
$ grep -oi '0x3d47126774E5B1E10d4Bf2093A52A1F0b2C6044F' ... | wc -l -> 2
$ grep -o '<title>[^<]*</title>' /tmp/w07-vercel.html               -> <title>W07 Chain Observatory</title>
```

Response headers confirmed a fresh render, not a stale edge copy:

```
HTTP/2 200
age: 0
x-vercel-cache: MISS
x-vercel-id: sfo1::iad1::sz2j2-1797124015681-dc6900dcf8e0
```

## 4. Testnet fixtures — PASS

`deployments/base-sepolia.json` and `deployments/ethereum-sepolia.json` both report
`status: DEPLOYED`, `sourceVerification: VERIFIED_SOURCIFY`. Read-only `cast` checks confirm the
records match the live chains (non-zero runtime code starting `0x6080604052...`), so nothing was
redeployed. RPC endpoints were `https://base-sepolia.gateway.tenderly.co` (Base Sepolia; no
`sepolia.base.org`) and `https://ethereum-sepolia-rpc.publicnode.com` (Ethereum Sepolia).

| Network | PairFixture | Recorded block | Deploy tx | Runtime code | Deployer balance | Nonce |
| --- | --- | --- | --- | --- | --- | --- |
| Base Sepolia (84532) | `0x3d47126774E5B1E10d4Bf2093A52A1F0b2C6044F` | 55659119 | `0x5ef93f92db959be2146c34b71f12f34d4dc16fb53e8e99e8ab188f501200d692` | non-zero | 26,671,609,333,828,371 wei ≈ 0.0266716 ETH | 50 |
| Ethereum Sepolia (11155111) | `0x4A9c4C103EC26ED88528A9c8DAf032BEdB854999` | 12083600 | `0x5b67c56b5c6789ea6bc3b5e007f9e4171d8fa1a4314d7aca8692c5c9d2a0f05a` | non-zero | 98,339,098,586,003,849 wei ≈ 0.0983391 ETH | 7 |

Both balances and both nonces are byte-identical to the 2026-12-08 record, confirming that no
transaction has been sent from the deployer since then. Synthetic event transactions (already on
chain, unchanged):

- Base Sepolia: `mint` `0x8093cf5225e60b133b5f218825dc3530de5990d0254f0ee040ff2a6aa9ae3bd3` (block 55659138),
  `swapWithPostSync` `0xa36fcfedf03203196eb9c6e9dc7e988f8f853107ac42365707806cc6785ff5a4` (block 55659158).
- Ethereum Sepolia: `mint` `0xe80e8e302dc9161995064b0896e67aa36b604dfaeb3ceeba38bb79e6887a891d` (block 12083601),
  `swapWithPostSync` `0x8b87bfe7f616e01ed0947581992b2167fb8fddaff1c3babf1282b70f2c230877` (block 12083602).

Deployer identity and keystore presence (keystore and password file contents were never read):

```
$ ls -l ~/.foundry/keystores/w07-legacy-deployer ~/.config/w07/legacy-deployer.password
-rw------- 1 chenhy chenhy  32 Nov  7 20:49 /home/chenhy/.config/w07/legacy-deployer.password
-rw------- 1 chenhy chenhy 436 Nov  7 20:49 /home/chenhy/.foundry/keystores/w07-legacy-deployer
```

The redeploy path (`W07_CHAIN=base-sepolia|ethereum-sepolia npm run deploy:testnet`) was not needed.
No mainnet transaction was sent, and the retired address
`0xA6755ec7C3f626a4C4c0D30803CE95D025D12d1B` was not used.

## Open items for the next run

1. Repository visibility is still `PUBLIC` while the runbook says private. Either flip visibility or
   fix the runbook; do not change it silently.
2. The runbook's `127.0.0.1:8899` proxy still has no listener on this host. Direct egress worked for
   every host; the runbook should either restore the proxy or document the direct-egress fallback.
3. The server SSH probe was not exercised this run (both indexers healthy). It remains the documented
   recovery path for the next failure.
4. The two untracked paths (`README.zh-CN.md`, `evidence/closeout-20261114/`) remain uncommitted;
   decide whether they belong in the archived tree.

## Push verification

Local `main` and remote `main` were identical at the start (`f6779c3`), so this run's only new commit
is this report. It was committed and pushed from the canonical WSL checkout; the repository
`pre-push` hook ran unchanged. The Windows trampoline was not used because the repository hook lives
at a WSL path that the Windows git binary cannot execute (observed on 2026-12-08).

The exact pushed SHA, remote re-read and post-push Vercel probe are appended below in a follow-up
commit, as in previous runs.

## Push verification (completed)

```
$ git -C ~/workspace/web3-portfolio/w07-chain-observatory push origin main
To https://github.com/chenhynju/w07-chain-observatory.git
   f6779c3..dc5c39c  main -> main

$ git ls-remote origin refs/heads/main
dc5c39cea4805db8b31915ff4259b27afd5622cc	refs/heads/main
```

The report commit is `dc5c39c` (`dc5c39cea4805db8b31915ff4259b27afd5622cc`), verified on the remote
above. The file mode was corrected to `100644` (the copy out of the Windows temp path initially
landed as `100755`) before the amended commit was pushed.

Post-push Vercel probe at `2026-12-13T01:08:37Z`: HTTP/2 200, 24,351 bytes,
`x-vercel-cache: MISS`, `age: 0`, with `84532` and
`0x3d47126774E5B1E10d4Bf2093A52A1F0b2C6044F` present (2 matches each).
This follow-up section is committed separately as the usual "record verified push outcome" step.
