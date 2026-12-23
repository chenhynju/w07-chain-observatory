# Daily automation run — 2026-12-23

Run window: `2026-12-23T00:04Z` – `2026-12-23T00:20Z` (UTC)
Repository HEAD at start: `04239b5` (local `main`, identical to remote)
Remote `main` at start: `04239b5` (read with `git ls-remote`, see "1b")
Working tree at start: one pre-existing untracked path (`evidence/closeout-20261114/`), left untouched.

Summary: **5 PASS, 1 BLOCKED, 1 N/A**. Local `main` already matched the remote, so nothing had to be
fast-forwarded. Both indexer instances answered `200` with the expected chain ids on the first probe, so
no restart was needed. The Vercel production page answered `200` through the working proxy and served
the expected chain id and pair address. Both testnet fixtures still carry runtime code and both deployer
balances are unchanged, so nothing was redeployed. The carried-over blocker stands: the repository is
still `PUBLIC` although the runbook says private.

No transaction was signed or broadcast. No indexer was restarted. No fixture was redeployed.

| Step | Result |
| --- | --- |
| 1a. GitHub identity check (`gh`, account `chenhynju`) | PASS |
| 1b. Local `main` in sync with remote `main` | PASS (no-op, already at `04239b5`) |
| 1c. Repository visibility = private | BLOCKED (repository is **PUBLIC**) |
| 2. Server indexers, both instances (Base + Ethereum Sepolia) | PASS |
| 3. Server indexer restart | N/A (both instances healthy, nothing to restart) |
| 4. Vercel production deployment (HTTP + HTML content) | PASS |
| 5. Testnet fixture + deployer state | PASS |
| 6. Report committed and pushed | PASS (see "Push verification") |

## 1. GitHub

### Egress — the runbook port is dead again, `6382` carries the traffic

The runbook says to export `http://127.0.0.1:8899`. That port has no listener today (it was also dead on
2026-12-21 and 2026-12-22). `6382` is live and proxies GitHub, the indexer host and `vercel.app`:

```
$ for p in 8899 6382 6383 19191; do timeout 2 bash -c "exec 3<>/dev/tcp/127.0.0.1/$p" \
    && echo "port $p OPEN" || echo "port $p CLOSED"; done
port 8899 CLOSED
port 6382 OPEN
port 6383 CLOSED
port 19191 OPEN

$ curl -s -o /dev/null -w '%{http_code}' --max-time 12 -x http://127.0.0.1:6382 <url>
200 <- https://api.github.com/rate_limit
200 <- https://onchaindata.purelamp.uk/metadata
200 <- https://w07-chain-observatory.vercel.app
404 <- https://base-sepolia.gateway.tenderly.co           # plain GET on a JSON-RPC root
301 <- https://ethereum-sepolia-rpc.publicnode.com        # plain GET on a JSON-RPC root
```

The `404`/`301` are the expected answers for an HTTP `GET` against a JSON-RPC endpoint that only accepts
`POST`; both RPCs served real state in section 5. `19191` also has a listener but was not used — the
session proxy stayed on `6382` for the whole run. Every network step below ran with
`https_proxy=http://127.0.0.1:6382`.

Direct egress is split: the indexer host answers without a proxy (`200`), while `vercel.app` does not
(`000`, see section 4).

### 1a. Identity — PASS

`gh` is not on the non-login `PATH`; it lives at `$HOME/.local/bin/gh` and works once prepended:

```
$ PATH="$HOME/.local/bin:$PATH" gh auth status
github.com
  ✓ Logged in to github.com account chenhynju (/home/chenhy/.config/gh/hosts.yml)
  - Active account: true
  - Git operations protocol: https
  - Token: gho_************************************
  - Token scopes: 'gist', 'read:org', 'repo', 'workflow'
```

The token is masked by `gh`; no credential file was read and nothing sensitive was printed.

### 1b. Remote sync — PASS (no-op)

Local and remote `main` were already the same commit, so no fetch-and-merge was required:

```
$ git ls-remote --heads origin
04239b5a8d12d3ee03b0dde12b633ef44e7a56af	refs/heads/main
$ git rev-parse HEAD
04239b5a8d12d3ee03b0dde12b633ef44e7a56af

$ git log --oneline -2
04239b5 docs(deployment): append push verification for 2026-12-22
46d2943 docs(deployment): record 2026-12-22 automation run
```

`git status` reports only the pre-existing untracked snapshot directory:

```
$ git status --short
?? evidence/closeout-20261114/
```

### 1c. Repository visibility — BLOCKED

```
$ gh repo view chenhynju/w07-chain-observatory \
    --json name,visibility,isPrivate,pushedAt,defaultBranchRef
{"defaultBranchRef":{"name":"main"},"isPrivate":false,"name":"w07-chain-observatory",
 "pushedAt":"2026-12-22T00:36:19Z","visibility":"PUBLIC"}
```

The runbook asks for a private repository; GitHub still reports `PUBLIC` / `isPrivate:false`. Visibility
is the owner's decision and is reported here, not changed. The committed tree contains no secrets: the
keystore and the password file live outside the repository, both mode `600` (section 5).

## 2. Server indexers — PASS

Both instances answered on the first attempt; no restart, no compose command, no SSH recovery.

```
$ curl -s -o /tmp/bm.json -w 'base_metadata:%{http_code}\n' https://onchaindata.purelamp.uk/metadata
base_metadata:200
{"service":"w07-chain-observatory","chain":"base-sepolia","chainId":84532,
 "pair":"0x3d47126774E5B1E10d4Bf2093A52A1F0b2C6044F",
 "explorer":"https://base-sepolia.blockscout.com","startBlock":"55659119",
 "pairCreationBlock":"55659119","coverage":{"complete":true,"reason":"complete",
 "configuredStartBlock":"55659119","pairCreationBlock":"55659119"},
 "limits":{"rateLimitPerMinute":120,"requestTimeoutMs":5000,"alertsWindowBlocks":7200},
 "finality":{"mode":"rpc-finalized","rpcConfigured":true}}

$ curl -s -o /tmp/em.json -w 'eth_metadata:%{http_code}\n' https://onchaindata.purelamp.uk/eth/metadata
eth_metadata:200
{"service":"w07-chain-observatory","chain":"ethereum-sepolia","chainId":11155111,
 "pair":"0x4A9c4C103EC26ED88528A9c8DAf032BEdB854999",
 "explorer":"https://eth-sepolia.blockscout.com","startBlock":"12083600",
 "pairCreationBlock":"12083600","coverage":{"complete":true,"reason":"complete",
 "configuredStartBlock":"12083600","pairCreationBlock":"12083600"},
 "limits":{"rateLimitPerMinute":120,"requestTimeoutMs":5000,"alertsWindowBlocks":7200},
 "finality":{"mode":"rpc-finalized","rpcConfigured":true}}
```

### 2a. State endpoints

```
$ curl -s -w '\nlatest:%{http_code}\n' https://onchaindata.purelamp.uk/latest
{"block":"55659158","hash":"0x66756c6d4e24bf68118fc9d69a8290f78b5561f4b2919e3c30802945e19d27ca",
 "timestamp":"1794053700","chainId":84532,"pair":"0x3d47126774E5B1E10d4Bf2093A52A1F0b2C6044F",
 "historyStartBlock":"55659138","reserve0":"1001000000000000000000000",
 "reserve1":"1000000000000000000000000","finality":"unverified","completeWindow":false,
 "volume24h":null,"spotTvlToken0":"2002000000000000000000000","annualizedGrossFeeBps":null,
 "coverage":{"complete":true,"reason":"complete","configuredStartBlock":"55659119",
 "pairCreationBlock":"55659119"}}
latest:200

$ curl -s -w '\nlatest:%{http_code}\n' https://onchaindata.purelamp.uk/eth/latest
{"block":"12083602","hash":"0x36209f588c91d449f75f13eaec20155a70844166dbb4a0ad7802fcc825731f19",
 "timestamp":"1794053748","chainId":11155111,"pair":"0x4A9c4C103EC26ED88528A9c8DAf032BEdB854999",
 "historyStartBlock":"12083601","reserve0":"1001000000000000000000000",
 "reserve1":"1000000000000000000000000","finality":"unverified","completeWindow":false,
 "volume24h":null,"spotTvlToken0":"2002000000000000000000000","annualizedGrossFeeBps":null,
 "coverage":{"complete":true,"reason":"complete","configuredStartBlock":"12083600",
 "pairCreationBlock":"12083600"}}
latest:200
```

`timestamp` `1794053700` / `1794053748` correspond to `2026-11-07T12:15Z`, i.e. the two synthetic fixture
events. These endpoints report the last observed pair state, not the indexer head, so an older timestamp
is expected for a fixture whose contracts never emit again. The reserves (`1,001,000` / `1,000,000`)
still match the two-event history in `deployments/base-sepolia.json`. The chain heads read in section 5
(`75312336`, `12392854`, both timestamp `1797984336` ≈ `2026-12-23T00:05Z`) are at the run clock, so the
API is live and simply has nothing newer to report.

### 2b. Backup route

```
$ curl -s -o /dev/null -w 'base:%{http_code}\n' https://43-130-127-57.sslip.io/metadata
base:200
$ curl -s -o /dev/null -w 'eth:%{http_code}\n' https://43-130-127-57.sslip.io/eth/metadata
eth:404
```

Unchanged from 2026-12-22: the backup host answers for the Base paths but does not route `/eth/*`; the
primary hostname covers both. Recorded as-is, not worked around.

## 3. Indexer restart — N/A

Both instances returned `200` with the correct chain ids on the first probe, so the documented recovery
path (`python D:\appspace\w07_server_probe.py ...` → `docker compose --env-file ../../.env up -d
--force-recreate indexer indexer-eth` in `/opt/w07-chain-observatory/deploy/server`) was not executed.
No compose command was run, so the `--env-file` requirement was not exercised today.

## 4. Vercel — PASS

`*.vercel.app` resolves to the VPN client's fake address and only the proxy tunnel reaches the real edge,
as on the previous run:

```
$ curl -s -o /dev/null -w 'direct:%{http_code}\n' --max-time 15 --noproxy '*' \
    https://w07-chain-observatory.vercel.app
direct:000

$ curl -s -o /tmp/v23.html -D /tmp/v23-head.txt -w 'http:%{http_code} size:%{size_download}\n' \
    --max-time 30 https://w07-chain-observatory.vercel.app     # via http://127.0.0.1:6382
http:200 size:24351
```

Response headers come from Vercel itself:

```
HTTP/2 200
age: 0
cache-control: private, no-cache, no-store, max-age=0, must-revalidate
content-type: text/html; charset=utf-8
date: Wed, 23 Dec 2026 00:05:11 GMT
server: Vercel
strict-transport-security: max-age=63072000; includeSubDomains; preload
vary: rsc, next-router-state-tree, next-router-prefetch, next-router-segment-prefetch
x-matched-path: /
```

Content assertions, repeated twice to rule out a flapping edge:

```
$ sha256sum /tmp/v23.html          -> eba038bc99d15993b2cba7190249e1d4801d0a2fe1396e765326b6244f4e6c71
$ second fetch (same URL)          -> http:200 size:24351
$ sha256sum /tmp/v23b.html         -> eba038bc99d15993b2cba7190249e1d4801d0a2fe1396e765326b6244f4e6c71

$ grep -o '<title>[^<]*</title>' /tmp/v23.html
<title>W07 Chain Observatory</title>
$ grep -o '84532' /tmp/v23.html | wc -l
2
$ grep -oi '0x3d47126774E5B1E10d4Bf2093A52A1F0b2C6044F' /tmp/v23.html | wc -l
2
```

The response is `24351` bytes — the same size as the page served on 2026-12-22 — but its digest differs
from that run's `2abb8d19…`: the two pushes on 2026-12-22 (`46d2943`, `04239b5`) triggered a rebuild, so
the Next.js build references inside the HTML changed while the rendered size happened to stay equal. The
two fetches within this run are byte-identical, so the current edge is serving one stable build. No
deployment was triggered from here; the project deploys from GitHub pushes, and today's push contains
documentation only.

## 5. Testnet fixture + deployer state — PASS

Records are present and match the runbook, so nothing was redeployed.

```
$ ls -1 deployments/*.json
deployments/base-sepolia.json
deployments/ethereum-sepolia.json
deployments/local-anvil-simulation.json

base-sepolia:     chainId 84532     PairFixture 0x3d47126774E5B1E10d4Bf2093A52A1F0b2C6044F
                  tx 0x5ef93f92db959be2146c34b71f12f34d4dc16fb53e8e99e8ab188f501200d692  block 55659119  gas 1042673
ethereum-sepolia: chainId 11155111  PairFixture 0x4A9c4C103EC26ED88528A9c8DAf032BEdB854999
                  tx 0x5b67c56b5c6789ea6bc3b5e007f9e4171d8fa1a4314d7aca8692c5c9d2a0f05a  block 12083600  gas 7289537
```

Runtime code, chain heads and balances, read through the runbook RPCs
(`https://base-sepolia.gateway.tenderly.co`, `https://ethereum-sepolia-rpc.publicnode.com`):

```
$ cast chain-id --rpc-url $BASE_RPC                 84532
$ cast block-number --rpc-url $BASE_RPC             75312336     (head timestamp 1797984336)
$ cast code --rpc-url $BASE_RPC 0x3d47...044F       non-empty, 4580 bytes
$ cast balance --rpc-url $BASE_RPC 0x0118e172324801a6333e7d0fAF7f9BB4ED72628F
                                                    26671609333828371   (0.026671609333828371 ETH)

$ cast chain-id --rpc-url $ETH_RPC                  11155111
$ cast block-number --rpc-url $ETH_RPC              12392854     (head timestamp 1797984336)
$ cast code --rpc-url $ETH_RPC 0x4A9c...4999        non-empty, 4580 bytes
$ cast balance --rpc-url $ETH_RPC 0x0118e172324801a6333e7d0fAF7f9BB4ED72628F
                                                    98339098586003849   (0.098339098586003849 ETH)
```

Both balances are identical to the 2026-12-22 run — no gas was spent, which is consistent with no
deployment and no transaction being sent. Chain heads advanced by `426,216` blocks on Base Sepolia
(`74886120` → `75312336`) and `6,567` blocks on Ethereum Sepolia (`12386287` → `12392854`), so the RPCs
serve live state rather than a cache.

Credentials were not touched: only file modes were inspected, the password was never read, printed or
copied, and the deprecated deployer `0xA6755ec7C3f626a4C4c0D30803CE95D025D12d1B` was not used (it appears
only in the historical `local-anvil-simulation.json`).

```
$ stat -c '%a %U %n' ~/.foundry/keystores/w07-legacy-deployer
600 chenhy /home/chenhy/.foundry/keystores/w07-legacy-deployer
$ stat -c '%a %U %n' ~/.config/w07/legacy-deployer.password
600 chenhy /home/chenhy/.config/w07/legacy-deployer.password
```

Because both records exist and both addresses carry code, `W07_CHAIN=base-sepolia npm run deploy:testnet`
and `W07_CHAIN=ethereum-sepolia npm run deploy:testnet` were deliberately **not** run.

## 6. Working tree and commit

Committed in this run:

- `docs/deployment/automation-2026-12-23.md` (this file)

Not committed: `evidence/closeout-20261114/` — pre-existing untracked snapshot directory, unrelated to
this run, left untouched for the owner to decide.

## 7. Push verification

The runbook's Windows-git push was attempted first and failed on the hook path, not on the network — the
same failure mode as 2026-12-22:

```
PS> git -C \\wsl.localhost\Ubuntu-24.04\home\chenhy\workspace\web3-portfolio\w07-chain-observatory ^
      -c core.filemode=false -c core.autocrlf=false ^
      -c http.proxy=http://127.0.0.1:6382 push origin main
sh: /home/chenhy/workspace/web3-portfolio/portfolio-ops/hooks/pre-push: No such file or directory
error: failed to push some refs to 'https://github.com/chenhynju/w07-chain-observatory.git'
```

`core.hooksPath` is set to `/home/chenhy/workspace/web3-portfolio/portfolio-ops/hooks`; that path exists
inside WSL but is meaningless to the Windows `sh` that Git for Windows uses to run hooks, so the push
aborted before contacting GitHub. The hooks were not bypassed. The push was then issued from WSL, where
both the hook directory and the proxy exist:

```
$ export https_proxy=http://127.0.0.1:6382 http_proxy=http://127.0.0.1:6382
$ git -c core.filemode=false -c core.autocrlf=false push origin main
To https://github.com/chenhynju/w07-chain-observatory.git
   04239b5..f5afc29  main -> main
```

Post-push verification (remote ref, blob and tree all match the local commit):

```
$ git ls-remote origin refs/heads/main
f5afc29f7a7f004985b39425dea56a27645527cd	refs/heads/main
$ git rev-parse HEAD
f5afc29f7a7f004985b39425dea56a27645527cd

$ gh api /repos/chenhynju/w07-chain-observatory/contents/docs/deployment/automation-2026-12-23.md \
    --jq '[.sha,.size,.encoding]|@tsv'
b70ef505adb9bf53496072feff37ae17ffa40c65	13801	base64
$ git rev-parse HEAD:docs/deployment/automation-2026-12-23.md
b70ef505adb9bf53496072feff37ae17ffa40c65

$ gh api /repos/chenhynju/w07-chain-observatory/commits/main \
    --jq '[.sha,.commit.message,.commit.author.date,.commit.tree.sha]|@tsv'
f5afc29f7a7f004985b39425dea56a27645527cd	docs(deployment): record 2026-12-23 automation run	2026-12-23T00:07:33Z	611bef2818e0a167f018cccd24731606ea306145
$ git rev-parse HEAD^{tree}
611bef2818e0a167f018cccd24731606ea306145
```

The commit SHA is the same on both sides: the push went through the git transport, so no GitHub-API object
rewriting was involved. No force push was used and no remote commit was discarded. This push is
documentation only, so the Vercel deployment served in section 4 is unchanged by it.
