# Daily automation run — 2026-12-14

Run window: `2026-12-14T00:05Z` – `2026-12-14T00:14Z` (UTC)
Repository HEAD at start: `b577c2f` (`b577c2fa2621753a4bc27419df70dda429c3f3e4`, local `main`)
Remote `main` at start: `b577c2f` (in sync; `git rev-list --left-right --count origin/main...HEAD` → `0 0`)
Working tree at start: only the two pre-existing untracked paths (`README.zh-CN.md`,
`evidence/closeout-20261114/`), left untouched by this run.

Summary: **5 PASS, 1 BLOCKED** (repository visibility). Both indexer instances answered on first
probe, the Vercel production page returned a fresh 200 with the expected chain id and pair address,
and both testnet fixtures still carry runtime code with unchanged deployer balances and nonces.
No transaction was signed or broadcast, no indexer was restarted and no fixture was redeployed.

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
$ wsl bash -c 'gh auth status'
bash: line 1: gh: command not found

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
$ export https_proxy=http://127.0.0.1:8899 http_proxy=http://127.0.0.1:8899   # prescribed in the runbook
$ Test-NetConnection 127.0.0.1 -Port 8899        -> False (no listener)

$ git ls-remote origin refs/heads/main           # using the login-shell proxy below
b577c2fa2621753a4bc27419df70dda429c3f3e4	refs/heads/main
$ git rev-list --left-right --count origin/main...HEAD
0	0
```

As on the previous two runs the prescribed `127.0.0.1:8899` proxy has **no listener** on this host.
What actually carries egress is the WSL login-shell environment, `https_proxy=http://127.0.0.1:6382`
(port `6382`, not `8899`). Non-login `wsl bash -c` invocations inherit no proxy and no working DNS for
`*.vercel.app` (see §3), which is why every network probe below runs through `bash -lc`.

No divergence, so no fetch/merge or backup ref was required.

### 1c. Repository visibility — BLOCKED

```
$ gh repo view chenhynju/w07-chain-observatory --json name,visibility,defaultBranchRef,pushedAt
{"defaultBranchRef":{"name":"main"},"name":"w07-chain-observatory",
 "pushedAt":"2026-12-13T01:08:52Z","visibility":"PUBLIC"}
```

The runbook requests a private repository; GitHub still reports `PUBLIC`. Visibility is the owner's
decision, so it is reported and not changed. The tree contains no secrets: the keystore and the
password file live outside the repository and no `.env` file is tracked.

## 2. Server indexers — PASS

Fresh probes on both public hostnames and the sslip.io backup, no restart required and no
`docker compose ... --force-recreate` run.

| Endpoint | Status | Payload summary |
| --- | --- | --- |
| `https://onchaindata.purelamp.uk/metadata` | 200 | `chain: base-sepolia`, `chainId: 84532`, pair `0x3d47126774E5B1E10d4Bf2093A52A1F0b2C6044F`, `startBlock 55659119`, `coverage.complete: true`, `finality.rpcConfigured: true` |
| `https://onchaindata.purelamp.uk/latest` | 200 | block `55659158`, hash `0x66756c6d4e24bf68118fc9d69a8290f78b5561f4b2919e3c30802945e19d27ca`, `chainId 84532`, reserve0 `1001000000000000000000000`, reserve1 `1000000000000000000000000` |
| `https://onchaindata.purelamp.uk/eth/metadata` | 200 | `chain: ethereum-sepolia`, `chainId: 11155111`, pair `0x4A9c4C103EC26ED88528A9c8DAf032BEdB854999`, `startBlock 12083600`, `coverage.complete: true` |
| `https://onchaindata.purelamp.uk/eth/latest` | 200 | block `12083602`, hash `0x36209f588c91d449f75f13eaec20155a70844166dbb4a0ad7802fcc825731f19`, `chainId 11155111`, reserve0 `1001000000000000000000000`, reserve1 `1000000000000000000000000` |
| `https://43-130-127-57.sslip.io/metadata` (backup) | 200 | `chainId 84532`, same pair, `coverage.complete: true` |
| `https://43-130-127-57.sslip.io/latest` (backup) | 200 | same shape as the primary `/latest` |

Chain heads at `2026-12-14T00:11Z`: Base Sepolia `71,425,918` and Ethereum Sepolia `12,332,392`,
both ahead of the 2026-12-13 heads (`71,010,681` / `12,325,821`). `/latest` still returns each
fixture's last synthetic swap (`55659158` / `12083602`), i.e. the pair's last observed event, not a
stalled indexer.

Recovery path status (not needed, but exercised for readiness): `D:\appspace\w07_server_probe.py`
failed twice at the paramiko transport layer with `EOFError` during `start_client`, while a raw TCP
banner grab on `43.130.127.57:22` returned `SSH-2.0-OpenSSH_9.6p1 Ubuntu-3ubuntu13.18`. Port 22 is
therefore reachable and the failure is in the SSH handshake, not in reachability. This is logged as an
open item because the runbook relies on that probe when an indexer is down; both indexers were
healthy, so no container state was touched.

## 3. Vercel — PASS

Local DNS for `*.vercel.app` is currently hijacked on this host, which is why the first plain probes
returned `000`:

```
$ nslookup w07-chain-observatory.vercel.app            -> DNS request timed out (192.168.1.1)
$ curl "https://1.1.1.1/dns-query?name=w07-chain-observatory.vercel.app&type=A"
{"Answer":[{"data":"31.13.75.12"}]}                    # Facebook range, not Vercel
$ wsl bash -c 'getent hosts w07-chain-observatory.vercel.app'
2a03:2880:f10e:83:face:b00c:0:25de w07-chain-observatory.vercel.app
```

Two independent access paths were used instead of trusting DNS:

```
$ curl -sS -o /tmp/vercel-plain.html -w 'HTTP:%{http_code}\n' \
    https://w07-chain-observatory.vercel.app/          # through https_proxy=127.0.0.1:6382
HTTP:200
size: 24351
84532 hits: 2
pair hits: 2
chain line: chain <strong>base-sepolia</strong> · id <strong>84532</strong>

$ for ip in 76.76.21.21 76.76.21.9 216.150.16.1 216.150.1.1; do
    curl -s -o /dev/null -w "$ip -> %{http_code}\n" --max-time 15 \
      --resolve w07-chain-observatory.vercel.app:443:$ip https://w07-chain-observatory.vercel.app/
  done
76.76.21.21 -> 200
76.76.21.9 -> 200
216.150.16.1 -> 200
216.150.1.1 -> 200
```

Response headers confirmed a fresh render, not a stale edge copy:

```
HTTP/2 200
age: 0
x-vercel-cache: MISS
x-vercel-id: sfo1::iad1::97wwv-1797207078013-88fbbadd8dd5
server: Vercel
$ grep -o '<title>[^<]*</title>' /tmp/vercel-plain.html
<title>W07 Chain Observatory</title>
```

As a third, network-independent check the page was read through the WebFetch tool (external
infrastructure, no local DNS), which rendered Base Sepolia data: pair `0x3d47…044F`, start block
`55,659,119`, reserve0 `1,001,000`, reserve1 `1,000,000`, 1 indexed LP holder, 2 reserve points,
`coverage reason: complete`.

## 4. Testnet fixtures — PASS

`deployments/base-sepolia.json` and `deployments/ethereum-sepolia.json` both report
`status: DEPLOYED`, `sourceVerification: VERIFIED_SOURCIFY`. Read-only `cast` checks confirm the
records match the live chains, so nothing was redeployed. RPC endpoints were
`https://base-sepolia.gateway.tenderly.co` (Base Sepolia; no `sepolia.base.org`) and
`https://ethereum-sepolia-rpc.publicnode.com` (Ethereum Sepolia).

| Network | PairFixture | Recorded block | Deploy tx | Runtime code | Deployer balance | Nonce |
| --- | --- | --- | --- | --- | --- | --- |
| Base Sepolia (84532) | `0x3d47126774E5B1E10d4Bf2093A52A1F0b2C6044F` | 55659119 | `0x5ef93f92db959be2146c34b71f12f34d4dc16fb53e8e99e8ab188f501200d692` | 9,163 hex chars, `0x60806040523480156100…` | 26,671,609,333,828,371 wei ≈ 0.0266716 ETH | 50 |
| Ethereum Sepolia (11155111) | `0x4A9c4C103EC26ED88528A9c8DAf032BEdB854999` | 12083600 | `0x5b67c56b5c6789ea6bc3b5e007f9e4171d8fa1a4314d7aca8692c5c9d2a0f05a` | 9,163 hex chars, `0x60806040523480156100…` | 98,339,098,586,003,849 wei ≈ 0.0983391 ETH | 7 |

Both balances and both nonces are byte-identical to the 2026-12-13 record, confirming that no
transaction has been sent from the deployer since then, and both pair addresses still return runtime
code with the previously recorded `0x6080604052…` prefix. Synthetic event transactions (already on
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
2. The runbook's `127.0.0.1:8899` proxy is stale: no process is listening there. Working egress is
   `https_proxy=http://127.0.0.1:6382` from the WSL login shell. The runbook should be corrected.
3. Local DNS for `*.vercel.app` is hijacked (public DoH through `1.1.1.1` also returns a Facebook
   address). Use the login-shell proxy or `--resolve` against a Vercel anycast IP; a plain `curl`
   from a non-login shell will report `000`.
4. `D:\appspace\w07_server_probe.py` fails with `EOFError` inside paramiko `start_client` although
   port 22 answers with an OpenSSH banner. Investigate before the next run that actually needs a
   container restart.
5. The two untracked paths (`README.zh-CN.md`, `evidence/closeout-20261114/`) remain uncommitted;
   decide whether they belong in the archived tree.

## Push verification

Local `main` and remote `main` were identical at the start (`b577c2f`), so this run's only new commit
is this report. It is committed and pushed from the canonical WSL checkout, so the repository hook
and file modes stay consistent with the rest of the tree.

The exact pushed SHA, remote re-read and post-push Vercel probe are appended below in a follow-up
commit, as in previous runs.

## Push verification (completed)

```
$ git -C ~/workspace/web3-portfolio/w07-chain-observatory push origin main
To https://github.com/chenhynju/w07-chain-observatory.git
   b577c2f..35f6dcf  main -> main

$ git ls-remote origin refs/heads/main
35f6dcfd4ff0bfc67d90dea3f25a6200c1e2772d	refs/heads/main

$ git ls-files -s docs/deployment/automation-2026-12-14.md
100644 93fd9d66094e146f252b12892143d1d15eca24f6 0	docs/deployment/automation-2026-12-14.md
```

The report commit is `35f6dcf` (`35f6dcfd4ff0bfc67d90dea3f25a6200c1e2772d`), mode `100644`, verified
on the remote above.

Post-push Vercel probe at `2026-12-14T00:13:22Z`: HTTP/2 200, 24,351 bytes, `84532` present twice and
`0x3d47126774E5B1E10d4Bf2093A52A1F0b2C6044F` present twice. This follow-up section is committed
separately as the usual "record verified push outcome" step.
