# Daily automation run — 2026-12-20

Run window: `2026-12-20T00:00Z` – `2026-12-20T00:15Z` (UTC)
Repository HEAD at start: `b180a6a` (`b180a6a1359fa8cbb1333ff6e6cdd7904c67af16`, local `main`)
Remote `main` at start: `b180a6a` (in sync; `git rev-list --left-right --count origin/main...HEAD` → `0 0`)
Working tree at start: the two pre-existing untracked paths (`README.zh-CN.md`,
`evidence/closeout-20261114/`). This run commits the first one and documents the decision on the
second (see "Working tree").

Summary: **5 PASS, 2 BLOCKED**. Both indexer instances answered on the first probe, the backup route
answered for the Base Sepolia paths, the Vercel production page answered `200` from this host through
the working proxy with the expected chain id and pair address, and both testnet fixtures still carry
runtime code with unchanged deployer balances and nonces. The two blocked items are environmental and
carried over: repository visibility is still `PUBLIC` although the runbook says private, and the SSH
recovery tool cannot complete a handshake with the server. No transaction was signed or broadcast, no
indexer was restarted and no fixture was redeployed.

| Step | Result |
| --- | --- |
| 1a. GitHub identity check (`gh`, account `chenhynju`) | PASS |
| 1b. Local `main` matches remote `main` before the run | PASS |
| 1c. Repository visibility = private | BLOCKED (repository is **PUBLIC**, not private) |
| 2. Server indexers, both instances (+ backup route) | PASS |
| 3. Vercel production deployment (status + HTML content) | PASS |
| 4. Testnet fixture + deployer state | PASS |
| 5. Report committed and pushed | PASS (see "Push verification") |

## 1. GitHub

### 1a. Identity — PASS

`gh` lives outside the non-login `PATH`, so the check needs a login shell:

```
$ wsl bash -lc 'gh auth status'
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
$ git rev-parse --short HEAD
b180a6a
$ git ls-remote origin refs/heads/main
b180a6a1359fa8cbb1333ff6e6cdd7904c67af16	refs/heads/main
$ git rev-list --left-right --count origin/main...HEAD
0	0
```

No divergence, so no fetch/merge or backup ref was required.

The runbook's `127.0.0.1:8899` proxy is still unusable on this host, and it degraded further compared
with yesterday: the port is now silent instead of answering `501`:

```
$ curl -o /dev/null -w '%{http_code}' --max-time 10 --proxy http://127.0.0.1:8899 https://api.github.com/
000
$ curl -sv --max-time 10 --proxy http://127.0.0.1:8899 https://github.com/ -o /dev/null
*   Trying 127.0.0.1:8899...
* Connection timed out after 10002 milliseconds
```

Egress for every probe below comes from the WSL login-shell environment
(`https_proxy=http://127.0.0.1:6382`), which answers immediately:

```
$ curl -o /dev/null -w '%{http_code}' --max-time 12 --proxy http://127.0.0.1:6382 https://api.github.com/
200
```

The runbook should carry `6382` (or be made proxy-agnostic); the old port has now failed differently
on three consecutive runs.

### 1c. Repository visibility — BLOCKED

```
$ gh repo view chenhynju/w07-chain-observatory --json name,visibility,defaultBranchRef,pushedAt
{"defaultBranchRef":{"name":"main"},"name":"w07-chain-observatory",
 "pushedAt":"2026-12-19T00:12:03Z","visibility":"PUBLIC"}
```

The runbook asks for a private repository; GitHub still reports `PUBLIC`. Visibility is the owner's
decision, so it is reported and not changed. The tree contains no secrets: the keystore and the
password file live outside the repository and no `.env` file is tracked.

## 2. Server indexers — PASS

Fresh probes on both public hostnames; no restart was needed, so no
`docker compose ... --env-file ../../.env ... --force-recreate` was run and no container state was
touched.

| Endpoint | Status | Payload summary |
| --- | --- | --- |
| `https://onchaindata.purelamp.uk/metadata` | 200 | `chainId: 84532`, pair `0x3d47126774E5B1E10d4Bf2093A52A1F0b2C6044F`, `coverage.complete: true`, `configuredStartBlock` / `pairCreationBlock` `55659119`, `finality.mode: rpc-finalized` |
| `https://onchaindata.purelamp.uk/latest` | 200 | block `55659158`, hash `0x66756c6d4e24bf68118fc9d69a8290f78b5561f4b2919e3c30802945e19d27ca`, `chainId 84532`, reserve0 `1001000000000000000000000`, reserve1 `1000000000000000000000000`, `spotTvlToken0 2002000000000000000000000` |
| `https://onchaindata.purelamp.uk/eth/metadata` | 200 | `chainId: 11155111`, pair `0x4A9c4C103EC26ED88528A9c8DAf032BEdB854999`, `coverage.complete: true`, `configuredStartBlock` / `pairCreationBlock` `12083600` |
| `https://onchaindata.purelamp.uk/eth/latest` | 200 | block `12083602`, hash `0x36209f588c91d449f75f13eaec20155a70844166dbb4a0ad7802fcc825731f19`, `chainId 11155111`, reserve0 / reserve1 `1001000000000000000000000` |
| `https://43-130-127-57.sslip.io/metadata` (backup) | 200 | backup route for Base Sepolia healthy |
| `https://43-130-127-57.sslip.io/latest` (backup) | 200 | backup route for Base Sepolia healthy |
| `https://43-130-127-57.sslip.io/eth/latest` (backup) | 404 | no `/eth/*` route on the sslip.io host — expected, Caddy maps `/eth/*` only on the primary hostname |

Chain heads at `2026-12-20T00:06Z`: Base Sepolia `74,016,736` and Ethereum Sepolia `12,372,781`, both
ahead of the 2026-12-19 heads (`73,585,402` / `12,366,070`). `/latest` still reports each fixture's
last synthetic swap (`55659158` / `12083602`) because the fixtures are event sources that receive no
new traffic by design; it must not be read as the chain head.

Recovery path status — **BLOCKED** (unchanged, not needed for this run):

```
$ python D:\appspace\w07_server_probe.py --host 43.130.127.57 --command "docker ps"
  File "...\paramiko\transport.py", line 768, in start_client
    raise e
  ...
  File "...\paramiko\packet.py", line 320, in read_all
    raise EOFError()
EOFError
```

The failure is not reachability and not paramiko's key exchange alone: the server presents **no SSH
banner** at all, from either client.

```
$ timeout 15 bash -c 'exec 3<>/dev/tcp/43.130.127.57/22; head -c 120 <&3' | od -c
0000000                                  # zero bytes received, connection then closed

$ ssh -v -o ConnectTimeout=12 -o BatchMode=yes root@43.130.127.57 true
debug1: Connecting to 43.130.127.57 [43.130.127.57] port 22.
debug1: Connection established.
debug1: Local version string SSH-2.0-OpenSSH_for_Windows_9.5
                                         # no "remote protocol version" line, then the session ends
```

TCP port 22 is accepted (by the host or by a middlebox in front of it) but no `SSH-2.0-...` greeting
ever arrives, so both paramiko and OpenSSH stop before authentication. Until that is fixed, recovery
from an indexer outage cannot be performed from this workstation; the runbook's restart recipe is
therefore unverified again. Both indexers were healthy, so nothing depended on it today.

## 3. Vercel — PASS

This run the production hostname was reachable from this machine through the working proxy, so the
status code and the HTML come from a direct request instead of from external probers (yesterday local
DNS for `*.vercel.app` was hijacked; the hijack still affects the Windows resolver, which is why
`curl.exe` from PowerShell returns `HTTP:000` while the proxied WSL request succeeds).

```
$ curl -s -D - -o /tmp/w07v.html 'https://w07-chain-observatory.vercel.app/?probe=20261220'
HTTP/2 200
age: 0
date: Sun, 20 Dec 2026 00:10:20 GMT
server: Vercel
x-matched-path: /
x-vercel-cache: MISS
x-vercel-id: sfo1::iad1::v9t68-1797725420116-fa360f2319a3
$ wc -c /tmp/w07v.html
24399 /tmp/w07v.html
```

Content assertions on that fresh (cache `MISS`) response:

```
count[84532]=1
count[0x3d47126774E5B1E10d4Bf2093A52A1F0b2C6044F]=1
<title>W07 Chain Observatory</title>
```

Both required assertions hold: the deployment returns `200` and the served HTML contains chain id
`84532` and pair `0x3d47126774E5B1E10d4Bf2093A52A1F0b2C6044F`. No application code changed in this
run, so the deployment is expected to keep serving the current build.

## 4. Testnet fixtures — PASS

`deployments/base-sepolia.json` and `deployments/ethereum-sepolia.json` both report
`status: DEPLOYED` and `sourceVerification: VERIFIED_SOURCIFY`, so the redeploy path
(`W07_CHAIN=base-sepolia|ethereum-sepolia npm run deploy:testnet`) was not executed. Read-only `cast`
calls confirm the records still match the live chains. RPC endpoints were
`https://base-sepolia.gateway.tenderly.co` (Base Sepolia; `sepolia.base.org` was not used) and
`https://ethereum-sepolia-rpc.publicnode.com` (Ethereum Sepolia).

| Network | PairFixture | Recorded block | Runtime code size | Code prefix | Deployer balance | Nonce |
| --- | --- | --- | --- | --- | --- | --- |
| Base Sepolia (84532) | `0x3d47126774E5B1E10d4Bf2093A52A1F0b2C6044F` | 55659119 | 4,580 bytes | `0x608060405234801561000f575f5ffd5b506004` | 26,671,609,333,828,371 wei ≈ 0.0266716 ETH | 50 |
| Ethereum Sepolia (11155111) | `0x4A9c4C103EC26ED88528A9c8DAf032BEdB854999` | 12083600 | 4,580 bytes | `0x608060405234801561000f575f5ffd5b506004` | 98,339,098,586,003,849 wei ≈ 0.0983391 ETH | 7 |

Both balances and both nonces are identical to the 2026-12-14 and 2026-12-19 records, confirming that
no transaction has been sent from the deployer since then. Chain heads observed in the same batch:
Base Sepolia `74,016,736`, Ethereum Sepolia `12,372,781`.

Deployer identity and keystore presence (neither the keystore nor the password file was opened; the
rotated 32-byte password in `~/.config/w07/legacy-deployer.password` was not read):

```
$ ls -l ~/.foundry/keystores/w07-legacy-deployer ~/.config/w07/legacy-deployer.password
-rw------- 1 chenhy chenhy  32 Nov  7 20:49 /home/chenhy/.config/w07/legacy-deployer.password
-rw------- 1 chenhy chenhy 436 Nov  7 20:49 /home/chenhy/.foundry/keystores/w07-legacy-deployer
```

No mainnet transaction was sent and the retired address
`0xA6755ec7C3f626a4C4c0D30803CE95D025D12d1B` was not used.

## Working tree

`README.zh-CN.md` is committed by this run: it is a user-facing summary whose only internal link
(`docs/deployment/acceptance-2026-11-09.md`) exists, it contains no secrets
(`grep -rilE 'private key|mnemonic|password'` returns nothing) and it states its own limits
("真实池历史完整性未验收"). It had been untracked since 2026-11-14.

`evidence/closeout-20261114/` stays untracked, deliberately. Its logs capture an incomplete session —
`fixture.txt` is `bash: line 1: npm: command not found`, `versions.txt` records missing `node`/`npm`,
and `forge-ci.txt` starts with `Warning: Selected profile 'ci' does not exist`. Archiving it as
evidence would present environment failures as closeout proof; it should be regenerated with a working
Node toolchain or deleted, not committed as is.

## Open items for the next run

1. Repository visibility is still `PUBLIC` while the runbook says private. Flip it or fix the runbook;
   do not change it silently.
2. `127.0.0.1:8899` no longer even accepts connections (`000`, connect timeout) instead of returning
   `501`. Working egress is `https_proxy=http://127.0.0.1:6382`. The runbook needs correcting.
3. SSH to `43.130.127.57:22` completes the TCP handshake but never delivers an SSH banner, so
   `w07_server_probe.py` and OpenSSH both fail before authentication. Recovery from an indexer outage
   is still unverified; investigate the host's sshd / any middlebox before the next run that needs a
   container restart.
4. `evidence/closeout-20261114/` needs regeneration or deletion (see "Working tree").
5. `deployments/base-sepolia.json` `indexer.latestSyncBlock` (`55659158`) is the pair's last event, not
   the chain head; anything reading it as a liveness signal must compare it with the chain head.

## Push verification

Local `main` and remote `main` were identical at the start (`b180a6a`), so this run's new commits are
this report and the Chinese README. They are committed and pushed from the canonical WSL checkout,
which is where `AGENTS.md` §18 requires source edits, commits and pushes to originate; the Windows
mirror is read-only review material. The exact pushed SHA, remote re-read and post-push Vercel probe
are appended below in a follow-up commit, as in previous runs.

## Push verification (completed)

```
$ git -c core.filemode=false -c core.autocrlf=false push origin main
To https://github.com/chenhynju/w07-chain-observatory.git
   b180a6a..fa26a47  main -> main

$ git ls-remote origin refs/heads/main
fa26a47ecd6e23ebeef1798f9113a3c254dab2b4	refs/heads/main

$ git rev-parse HEAD
fa26a47ecd6e23ebeef1798f9113a3c254dab2b4

$ git ls-files -s README.zh-CN.md docs/deployment/automation-2026-12-20.md
100644 8c0a1c67f4c1db22a50988460f174f63283eb8c0 0	README.zh-CN.md
100644 b99ec321d555015b3d7974c9f9566acf750c6a47 0	docs/deployment/automation-2026-12-20.md
```

Commits pushed: `48e8984` (`docs: add Chinese project README`) and `fa26a47`
(`docs(deployment): record 2026-12-20 automation run`), mode `100644`, verified on the remote above.
No `evidence/closeout-20261114/` path was added.

Post-push Vercel probe at `2026-12-20T00:13:30Z`, cache `MISS` with a fresh `X-Vercel-Id`, so it is not
a cached response:

```
HTTP/2 200
age: 0
date: Sun, 20 Dec 2026 00:13:30 GMT
server: Vercel
x-vercel-cache: MISS
x-vercel-id: sfo1::iad1::m2rht-1797725610550-9bc40885fdd1
24397 bytes

count[84532]=1
count[0x3d47126774E5B1E10d4Bf2093A52A1F0b2C6044F]=1
count[<title>W07 Chain Observatory</title>]=1
```

This run changed only documentation, so the served page is byte-similar to the pre-push probe
(24,399 → 24,397 characters, differing only by the request-scoped payload).
