# Daily automation run — 2026-12-19

Run window: `2026-12-19T00:00Z` – `2026-12-19T00:20Z` (UTC)
Repository HEAD at start: `23578ac` (`23578ac631a90b077aae4ed3b84d458c3bdd152d`, local `main`)
Remote `main` at start: `23578ac` (in sync; `git rev-list --left-right --count origin/main...HEAD` → `0 0`)
Working tree at start: only the two pre-existing untracked paths (`README.zh-CN.md`,
`evidence/closeout-20261114/`), left untouched by this run.

Summary: **5 PASS, 1 BLOCKED** (repository visibility). Both indexer instances answered on the first
probe and the sslip.io backup also returned 200, the Vercel production page answered 200 from three
independent external nodes with the expected chain id and pair address, and both testnet fixtures
still carry runtime code with unchanged deployer balances and nonces. No transaction was signed or
broadcast, no indexer was restarted and no fixture was redeployed.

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

`gh` is installed outside the default non-login `PATH`, so the check needs a login shell:

```
$ wsl bash -lc 'command -v gh; gh auth status'
/home/chenhy/.local/bin/gh
github.com
  ✓ Logged in to github.com account chenhynju (/home/chenhy/.config/gh/hosts.yml)
  - Active account: true
  - Git operations protocol: https
  - Token: gho_************************************
  - Token scopes: 'gist', 'read:org', 'repo', 'workflow'
```

The token was never printed in clear text and no credential file was read.

### 1b. Remote sync — PASS

```
$ export https_proxy=http://127.0.0.1:8899 http_proxy=http://127.0.0.1:8899   # as prescribed by the runbook
$ git ls-remote origin refs/heads/main
23578ac631a90b077aae4ed3b84d458c3bdd152d	refs/heads/main
$ git rev-list --left-right --count origin/main...HEAD
0	0
```

No divergence, so no fetch/merge or backup ref was required.

The prescribed `127.0.0.1:8899` proxy is **not** the working egress on this host. It now has a
listener, but it rejects tunnelling for every HTTPS host:

```
$ Get-NetTCPConnection -State Listen -LocalPort 8899
127.0.0.1  8899  44228                      # listener present

$ curl --proxy http://127.0.0.1:8899 https://github.com/ -I
curl: (7) CONNECT tunnel failed, response 501
$ curl --proxy http://127.0.0.1:8899 https://onchaindata.purelamp.uk/metadata
curl: (7) CONNECT tunnel failed, response 501
```

Working egress is the WSL login-shell environment, `https_proxy=http://127.0.0.1:6382` (port `6382`),
and every network probe below that needs egress runs through it. This differs from the previous run,
which reported no listener at all on 8899; the runbook should be corrected rather than silently
overridden.

### 1c. Repository visibility — BLOCKED

```
$ gh repo view chenhynju/w07-chain-observatory --json name,visibility,defaultBranchRef,pushedAt
{"defaultBranchRef":{"name":"main"},"name":"w07-chain-observatory",
 "pushedAt":"2026-12-14T00:14:05Z","visibility":"PUBLIC"}
```

The runbook requests a private repository; GitHub still reports `PUBLIC`. Visibility is the owner's
decision, so it is reported and not changed. The tree contains no secrets: the keystore and the
password file live outside the repository and no `.env` file is tracked.

## 2. Server indexers — PASS

Fresh probes on both public hostnames and the sslip.io backup, no restart required and no
`docker compose ... --force-recreate` run.

| Endpoint | Status | Payload summary |
| --- | --- | --- |
| `https://onchaindata.purelamp.uk/metadata` | 200 | `chainId: 84532`, pair `0x3d47126774E5B1E10d4Bf2093A52A1F0b2C6044F`, `historyStartBlock 55659138`, `coverage.complete: true`, `configuredStartBlock` / `pairCreationBlock` `55659119` |
| `https://onchaindata.purelamp.uk/latest` | 200 | block `55659158`, hash `0x66756c6d4e24bf68118fc9d69a8290f78b5561f4b2919e3c30802945e19d27ca`, `chainId 84532`, reserve0 `1001000000000000000000000`, reserve1 `1000000000000000000000000` |
| `https://onchaindata.purelamp.uk/eth/metadata` | 200 | `chainId: 11155111`, pair `0x4A9c4C103EC26ED88528A9c8DAf032BEdB854999`, `historyStartBlock 12083601`, `coverage.complete: true`, `configuredStartBlock` / `pairCreationBlock` `12083600` |
| `https://onchaindata.purelamp.uk/eth/latest` | 200 | block `12083602`, hash `0x36209f588c91d449f75f13eaec20155a70844166dbb4a0ad7802fcc825731f19`, `chainId 11155111`, reserve0 `1001000000000000000000000`, reserve1 `1000000000000000000000000` |
| `https://43-130-127-57.sslip.io/metadata` (backup) | 200 | backup route healthy |
| `https://43-130-127-57.sslip.io/latest` (backup) | 200 | backup route healthy |

Chain heads at `2026-12-19T00:09Z`: Base Sepolia `73,585,402` and Ethereum Sepolia `12,366,070`, both
ahead of the 2026-12-14 heads (`71,425,918` / `12,332,392`). `/latest` still returns each fixture's
last synthetic swap (`55659158` / `12083602`), i.e. the pair's last observed event, not a stalled
indexer: the fixtures are event sources that receive no new traffic by design.

Recovery path status (not needed, but exercised for readiness): `D:\appspace\w07_server_probe.py`
failed again at the paramiko transport layer with `EOFError` during `start_client`, while a raw TCP
check on `43.130.127.57:22` succeeded (`TcpTestSucceeded: True`). Port 22 is reachable, so the failure
is in the SSH handshake, not in reachability. This stays an open item because the runbook relies on
that probe when an indexer is down; both indexers were healthy, so no container state was touched.

## 3. Vercel — PASS

Local DNS for `*.vercel.app` is hijacked on this host, and this run the hijack also survived public
resolvers:

```
$ nslookup w07-chain-observatory.vercel.app 8.8.8.8
Name:    w07-chain-observatory.vercel.app
Addresses:  2a03:2880:f12c:183:face:b00c:0:25de
            104.244.43.208                          # Facebook range, not Vercel
$ nslookup w07-chain-observatory.vercel.app 223.5.5.5
Addresses:  2a03:2880:f107:83:face:b00c:0:25de
            31.13.87.9                              # Facebook range, not Vercel

$ curl -H 'accept: application/dns-json' 'https://1.1.1.1/dns-query?name=w07-chain-observatory.vercel.app&type=A'
curl: (28) Connection timed out after 20012 milliseconds     # DoH blocked on this network
```

Real Vercel edge addresses were resolved through an external resolver (`dns.google`, read through the
WebFetch tool — no local DNS involved): `64.29.17.3`, `216.198.79.3`. Connecting to them directly is
blocked by TLS-SNI filtering, so three network-independent verification paths were used instead of
trusting local DNS:

```
$ nslookup ... / curl --resolve 64.29.17.3,216.198.79.3
curl: (35) Recv failure: Connection was reset          # SNI-level reset, both IPs
```

1. **HTTP status from three independent external nodes** (check-host.net, Canada / Iran / Ukraine):

   | Node | Result | Time | Code | Edge IP |
   | --- | --- | --- | --- | --- |
   | Canada, Vancouver | OK | 0.428 s | 200 (OK) | 216.198.79.67 |
   | Iran, Isfahan | OK | 0.713 s | 200 (OK) | 64.29.17.3 |
   | Ukraine, Kyiv | OK | 0.665 s | 200 (OK) | 216.198.79.195 |

2. **Raw production HTML** (fetched through an external HTTP relay, 15,992 characters):

   ```
   count[84532]=2
   count[0x3d47126774E5B1E10d4Bf2093A52A1F0b2C6044F]=1
   count[<title>W07 Chain Observatory</title>]=1
   chain <strong>base-sepolia</strong> · id <strong>84532</strong>
   pair <strong>0x3d47…044F</strong>
   ```

3. **Rendered page** (WebFetch, external infrastructure): Base Sepolia data rendered with pair
   `0x3d47…044F`, latest Sync at block `55,659,158`, reserve0 `1,001,000`, reserve1 `1,000,000`,
   spot TVL token0 `2,002,000`, 1 indexed LP holder, 2 reserve points,
   `coverage reason: complete`, coverage start `55,659,119`, deployed `2026-11-07 12:15:00 UTC`.

Both required assertions hold: the page returns 200 and the served HTML contains chain id `84532` and
pair `0x3d47126774E5B1E10d4Bf2093A52A1F0b2C6044F`. Because the local network cannot reach Vercel at
all, the HTTP status is evidence from external nodes rather than from this host; that limitation is
recorded explicitly instead of being papered over.

## 4. Testnet fixtures — PASS

`deployments/base-sepolia.json` and `deployments/ethereum-sepolia.json` both report
`status: DEPLOYED`, `sourceVerification: VERIFIED_SOURCIFY`, so nothing was redeployed. Read-only
`cast` checks confirm the records match the live chains. RPC endpoints were
`https://base-sepolia.gateway.tenderly.co` (Base Sepolia; no `sepolia.base.org`) and
`https://ethereum-sepolia-rpc.publicnode.com` (Ethereum Sepolia).

| Network | PairFixture | Recorded block | Deploy tx | Runtime code size | Deployer balance | Nonce |
| --- | --- | --- | --- | --- | --- | --- |
| Base Sepolia (84532) | `0x3d47126774E5B1E10d4Bf2093A52A1F0b2C6044F` | 55659119 | `0x5ef93f92db959be2146c34b71f12f34d4dc16fb53e8e99e8ab188f501200d692` | 4,580 bytes, `0x60806040523480156100…` | 26,671,609,333,828,371 wei ≈ 0.0266716 ETH | 50 |
| Ethereum Sepolia (11155111) | `0x4A9c4C103EC26ED88528A9c8DAf032BEdB854999` | 12083600 | `0x5b67c56b5c6789ea6bc3b5e007f9e4171d8fa1a4314d7aca8692c5c9d2a0f05a` | 4,580 bytes, `0x60806040523480156100…` | 98,339,098,586,003,849 wei ≈ 0.0983391 ETH | 7 |

Both balances and both nonces are byte-identical to the 2026-12-14 record, confirming that no
transaction has been sent from the deployer since then, and both pair addresses still return runtime
code with the previously recorded `0x6080604052…` prefix. Synthetic event transactions (already on
chain, unchanged):

- Base Sepolia: `mint` `0x8093cf5225e60b133b5f218825dc3530de5990d0254f0ee040ff2a6aa9ae3bd3` (block 55659138),
  `swapWithPostSync` `0xa36fcfedf03203196eb9c6e9dc7e988f8f853107ac42365707806cc6785ff5a4` (block 55659158).
- Ethereum Sepolia: `mint` `0xe80e8e302dc9161995064b0896e67aa36b604dfaeb3ceeba38bb79e6887a891d` (block 12083601),
  `swapWithPostSync` `0x8b87bfe7f616e01ed0947581992b2167fb8fddaff1c3babf1282b70f2c230877` (block 12083602).

Deployer identity and keystore presence (keystore and password file contents were never read; the
rotated 32-byte password in `~/.config/w07/legacy-deployer.password` was not opened):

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
2. The runbook's `127.0.0.1:8899` proxy now has a listener but answers `501` to every HTTPS
   `CONNECT`, so it is unusable for egress. Working egress is `https_proxy=http://127.0.0.1:6382`
   from the WSL login shell. The runbook should be corrected.
3. Local DNS for `*.vercel.app` is hijacked for the system resolver **and** for public resolvers
   queried from this network, DoH to `1.1.1.1` / `dns.google` times out, and direct connections to
   the real edge IPs are reset at the TLS-SNI layer. Verify Vercel through an external prober
   (`check-host.net`, WebFetch, external HTTP relay), and say so in the report.
4. `D:\appspace\w07_server_probe.py` still fails with `EOFError` inside paramiko `start_client`
   although port 22 answers on TCP. Investigate before the next run that actually needs a container
   restart, otherwise recovery from an indexer outage depends on a broken tool.
5. The two untracked paths (`README.zh-CN.md`, `evidence/closeout-20261114/`) remain uncommitted after
   five runs; decide whether they belong in the archived tree or should be discarded.
6. `deployments/base-sepolia.json` `indexer.latestSyncBlock` (`55659158`) is the pair's last event, not
   the chain head; anything that reads that field as a liveness signal must compare it with the chain
   head, not with the previous run's value.

## Push verification

Local `main` and remote `main` were identical at the start (`23578ac`), so this run's only new commit
is this report. It is committed and pushed from the canonical WSL checkout, which is where
`AGENTS.md` §18 requires source edits, commits and pushes to originate; the Windows mirror is
read-only review material. The exact pushed SHA, remote re-read and post-push Vercel probe are
appended below in a follow-up commit, as in previous runs.

## Push verification (completed)

```
$ git -c core.filemode=false -c core.autocrlf=false push origin main
To https://github.com/chenhynju/w07-chain-observatory.git
   23578ac..ae428ec  main -> main

$ git ls-remote origin refs/heads/main
ae428ecc374a753a34fdb82038eece1b98c66e92	refs/heads/main

$ git ls-files -s docs/deployment/automation-2026-12-19.md
100644 adb7f00eb1816f59ab8c236ac4130720c619eb0c 0	docs/deployment/automation-2026-12-19.md
```

The report commit is `ae428ec` (`ae428ecc374a753a34fdb82038eece1b98c66e92`), mode `100644`, verified on
the remote above. The Windows mirror path was not used for the write: the canonical checkout is the
WSL one, and the push carried `-c core.filemode=false -c core.autocrlf=false`.

Post-push Vercel probes at `2026-12-19T00:11Z`, two requests with distinct `X-Vercel-Id` values, so
neither is a cached response:

```
HTTP/1.1 200 OK
Date: Sat, 19 Dec 2026 00:11:11 GMT
Age: 0
Server: Vercel
X-Vercel-Cache: MISS
X-Vercel-Id: iad1::iad1::lm6wc-1797639071751-909360c7fb01
```

Post-push content re-read through the external relay (`?probe=ae428ec` to defeat any edge copy),
15,970 characters:

```
count[84532]=2
count[0x3d47126774E5B1E10d4Bf2093A52A1F0b2C6044F]=1
count[<title>W07 Chain Observatory</title>]=1
```

The three-node `200 (OK)` table in §3 was captured before the push; check-host.net serves its result
page for a repeated identical request, so the post-push status above is taken from a direct header
probe instead of re-reading that table. No application code changed in this run, so the page content
is expected to be identical apart from the build id.
