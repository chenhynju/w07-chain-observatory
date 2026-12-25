# Daily automation run — 2026-12-25

Run window: `2026-12-25T00:05Z` – `2026-12-25T00:11Z` (UTC)
Repository HEAD at start: `b669411` (local `main`)
Remote `main` at start: `b669411` (read with `git ls-remote`, see "1b")
Working tree at start: one pre-existing untracked path (`evidence/closeout-20261114/`), left untouched.

Summary: **5 PASS, 1 BLOCKED, 1 N/A**. Local `main` already matched the remote, so nothing had to be
fast-forwarded. Both indexer instances answered `200` with the expected chain ids on the first probe, so
no restart was needed. The Vercel production page answered `200` through the working proxy and served the
expected chain id and pair address. Both testnet fixtures still carry runtime code and both deployer
balances are unchanged, so nothing was redeployed. The carried-over blocker stands: the repository is
still `PUBLIC` although the runbook says private.

No transaction was signed or broadcast. No indexer was restarted. No fixture was redeployed. No credential
was read.

| Step | Result |
| --- | --- |
| 1a. GitHub identity check (`gh`, account `chenhynju`) | PASS |
| 1b. Local `main` in sync with remote `main` | PASS (no-op, already at `b669411`) |
| 1c. Repository visibility = private | BLOCKED (repository is **PUBLIC**) |
| 2. Server indexers, both instances (Base + Ethereum Sepolia) | PASS |
| 3. Server indexer restart | N/A (both instances healthy, nothing to restart) |
| 4. Vercel production deployment (HTTP + HTML content) | PASS |
| 5. Testnet fixture + deployer state | PASS |
| 6. Report committed and pushed | PASS (see "Push verification") |

## 1. GitHub

### Egress — `6382` still carries the traffic, the runbook port `8899` is dead

The runbook says to export `http://127.0.0.1:8899`. That port has no listener today either (same on
2026-12-21 through 2026-12-24). `6382` is live:

```
$ for p in 8899 6382 6383 19191; do
    curl -s -o /dev/null -w "%{http_code}" -x http://127.0.0.1:$p https://api.github.com/rate_limit; done
proxy 8899  -> 000
proxy 6382  -> 200
proxy 6383  -> 000
proxy 19191 -> 000
```

Every network step below ran with `https_proxy=http://127.0.0.1:6382`. `19191` had a listener on the
Windows side at the start of this run (`Get-NetTCPConnection` showed `127.0.0.1:19191` and `127.0.0.1:6382`
listening) but does not proxy HTTPS, which is consistent with the VPN client rotating its local ports.

Direct egress is split again: `api.github.com` answered `200` without a proxy (so Git transport is not
hard-blocked), while `vercel.app` answered `000` (see section 4).

```
$ curl -s -o /dev/null -w '%{http_code}\n' --noproxy '*' https://api.github.com/rate_limit
200
$ curl -s -o /dev/null -w '%{http_code}\n' --noproxy '*' https://w07-chain-observatory.vercel.app
000
```

### 1a. Identity — PASS

`gh` is not on the non-login `PATH`; it lives at `$HOME/.local/bin/gh` and works once prepended:

```
$ PATH="$HOME/.local/bin:$PATH" gh auth status
github.com
  ✓ Logged in to github.com account chenhynju (/home/chenhy/.config/gh/hosts.yml)
  - Active account: true
  - Git operations protocol: https
  - Token: <masked>
  - Token scopes: 'gist', 'read:org', 'repo', 'workflow'
```

The token is masked by `gh`; no credential file was read and nothing sensitive was printed.

### 1b. Remote sync — PASS (no-op)

Local and remote `main` were already the same commit, so no fetch-and-merge was required:

```
$ git fetch origin            (exit 0, no refs to update)
$ git ls-remote --heads origin
b669411cefa846de10c6b5f430011fce74de5502	refs/heads/main
$ git rev-parse HEAD
b669411cefa846de10c6b5f430011fce74de5502

$ git log --oneline -4
b669411 docs(deployment): append push verification for 2026-12-24
c3768a9 docs(deployment): record 2026-12-24 automation run
96a8485 docs(deployment): append push verification for 2026-12-23
f5afc29 docs(deployment): record 2026-12-23 automation run
```

`git status` reports only the pre-existing untracked snapshot directory:

```
$ git status --short
?? evidence/closeout-20261114/
```

`core.hooksPath` is `/home/chenhy/workspace/web3-portfolio/portfolio-ops/hooks` (unchanged; this is why the
Windows-side push needs the WSL fallback described in section 7).

### 1c. Repository visibility — BLOCKED

```
$ gh repo view chenhynju/w07-chain-observatory \
    --json name,visibility,isPrivate,pushedAt,defaultBranchRef
{"defaultBranchRef":{"name":"main"},"isPrivate":false,"name":"w07-chain-observatory",
 "pushedAt":"2026-12-24T00:10:17Z","visibility":"PUBLIC"}
```

The runbook asks for a private repository; GitHub still reports `PUBLIC` / `isPrivate:false`. Visibility
is the owner's decision and is reported here, not changed. The committed tree contains no secrets: the
keystore and the password file live outside the repository, both mode `600` (section 5).

## 2. Server indexers — PASS

Both instances answered on the first attempt; no restart, no compose command, no SSH recovery.

```
$ curl -s -w 'base_metadata http:%{http_code} size:%{size_download}\n' \
    https://onchaindata.purelamp.uk/metadata
base_metadata http:200 size:487
{"service":"w07-chain-observatory","chain":"base-sepolia","chainId":84532,
 "pair":"0x3d47126774E5B1E10d4Bf2093A52A1F0b2C6044F",
 "explorer":"https://base-sepolia.blockscout.com","startBlock":"55659119",
 "pairCreationBlock":"55659119","coverage":{"complete":true,"reason":"complete",
 "configuredStartBlock":"55659119","pairCreationBlock":"55659119"},
 "limits":{"rateLimitPerMinute":120,"requestTimeoutMs":5000,"alertsWindowBlocks":7200},
 "finality":{"mode":"rpc-finalized","rpcConfigured":true}}

$ curl -s -w 'eth_metadata http:%{http_code} size:%{size_download}\n' \
    https://onchaindata.purelamp.uk/eth/metadata
eth_metadata http:200 size:493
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
$ curl -s -w '\nbase_latest http:%{http_code}\n' https://onchaindata.purelamp.uk/latest
{"block":"55659158","hash":"0x66756c6d4e24bf68118fc9d69a8290f78b5561f4b2919e3c30802945e19d27ca",
 "timestamp":"1794053700","chainId":84532,"pair":"0x3d47126774E5B1E10d4Bf2093A52A1F0b2C6044F",
 "historyStartBlock":"55659138","reserve0":"1001000000000000000000000",
 "reserve1":"1000000000000000000000000","finality":"unverified","completeWindow":false,
 "volume24h":null,"spotTvlToken0":"2002000000000000000000000","annualizedGrossFeeBps":null,
 "coverage":{"complete":true,"reason":"complete","configuredStartBlock":"55659119",
 "pairCreationBlock":"55659119"}}
base_latest http:200 size:549

$ curl -s -w '\neth_latest http:%{http_code}\n' https://onchaindata.purelamp.uk/eth/latest
{"block":"12083602","hash":"0x36209f588c91d449f75f13eaec20155a70844166dbb4a0ad7802fcc825731f19",
 "timestamp":"1794053748","chainId":11155111,"pair":"0x4A9c4C103EC26ED88528A9c8DAf032BEdB854999",
 "historyStartBlock":"12083601","reserve0":"1001000000000000000000000",
 "reserve1":"1000000000000000000000000","finality":"unverified","completeWindow":false,
 "volume24h":null,"spotTvlToken0":"2002000000000000000000000","annualizedGrossFeeBps":null,
 "coverage":{"complete":true,"reason":"complete","configuredStartBlock":"12083600",
 "pairCreationBlock":"12083600"}}
eth_latest http:200 size:552
```

`timestamp` `1794053700` / `1794053748` correspond to `2026-11-07T12:15Z`, i.e. the two synthetic fixture
events. These endpoints report the last observed pair state, not the indexer head, so an older timestamp
is expected for a fixture whose contracts never emit again. The reserves (`1,001,000` / `1,000,000`) still
match the two-event history in `deployments/base-sepolia.json`. The chain heads read in section 5
(`76177057`, `12406206`, timestamps `1798157281` / `1798157280` ≈ `2026-12-25T00:08Z`) are at the run
clock, and both chain heads moved *during* this run (`76176046` → `76177057` on Base Sepolia), so the RPCs
serve live state and the API simply has nothing newer to report.

### 2b. Backup route

```
$ curl -s -o /dev/null -w 'base:%{http_code}\n' https://43-130-127-57.sslip.io/metadata
base:200
$ curl -s -o /dev/null -w 'eth:%{http_code}\n' https://43-130-127-57.sslip.io/eth/metadata
eth:404
```

Unchanged from 2026-12-22 / 2026-12-23 / 2026-12-24: the backup host answers for the Base paths but does
not route `/eth/*`; the primary hostname covers both. Recorded as-is, not worked around.

## 3. Indexer restart — N/A

Both instances returned `200` with the correct chain ids on the first probe, so the documented recovery
path (`python D:\appspace\w07_server_probe.py ...` → `docker compose --env-file ../../.env up -d
--force-recreate indexer indexer-eth` in `/opt/w07-chain-observatory/deploy/server`) was not executed.
No compose command was run, so the `--env-file` requirement was not exercised today.

## 4. Vercel — PASS

`*.vercel.app` resolves to the VPN client's fake address and only the proxy tunnel reaches the real edge,
as on the previous runs:

```
$ curl -s -o /dev/null -w 'direct:%{http_code}\n' --max-time 15 --noproxy '*' \
    https://w07-chain-observatory.vercel.app
direct:000

$ curl -s -D /tmp/v25h1.txt -o /tmp/v25a.html -w 'http:%{http_code} size:%{size_download}\n' \
    --max-time 40 https://w07-chain-observatory.vercel.app     # via http://127.0.0.1:6382
fetch1 http:200 size:24351
fetch2 http:200 size:24351
```

A first attempt inside the evidence script without the proxy variables exported also returned `000`, which
confirms the proxy is what makes the edge reachable — the page itself is not flapping.

Response headers come from Vercel itself:

```
HTTP/2 200
age: 0
cache-control: private, no-cache, no-store, max-age=0, must-revalidate
content-type: text/html; charset=utf-8
date: Fri, 25 Dec 2026 00:08:30 GMT
link: </_next/static/css/e0e4a4b4f33fafed.css>; rel=preload; as="style"
server: Vercel
strict-transport-security: max-age=63072000; includeSubDomains; preload
vary: rsc, next-router-state-tree, next-router-prefetch, next-router-segment-prefetch
x-matched-path: /
x-vercel-cache: MISS
x-vercel-id: sfo1::iad1::7vdpk-1798157310151-cde476940467
```

Content assertions, repeated twice to rule out a flapping edge:

```
$ sha256sum /tmp/v25a.html -> d090d5fb78d275a5c58074ec430d9b17740abe84fa5ecd4a1804408bd757d2f8
$ sha256sum /tmp/v25b.html -> d090d5fb78d275a5c58074ec430d9b17740abe84fa5ecd4a1804408bd757d2f8

$ grep -o '<title>[^<]*</title>' /tmp/v25a.html
<title>W07 Chain Observatory</title>
$ grep -o '84532' /tmp/v25a.html | wc -l
2
$ grep -oi '0x3d47126774E5B1E10d4Bf2093A52A1F0b2C6044F' /tmp/v25a.html | wc -l
2
$ grep -o '11155111' /tmp/v25a.html | wc -l
0
```

The response is `24351` bytes — the same size as 2026-12-22 through 2026-12-24 — but the digest differs
from 2026-12-24's `34e18dd6…` because the 2026-12-24 push-verification commit `b669411` landed at
`00:10:17Z`, after that run sampled the page at `00:05Z`, so Vercel rebuilt once more. The two fetches
within this run are byte-identical, so the current edge serves one stable build. No deployment was
triggered from here; the project deploys from GitHub pushes, and today's push contains documentation only.

The page renders the Base Sepolia pair and chain id only (`11155111` appears zero times), which matches the
home page's Base-first layout — it is not a regression and is not treated as a failure of this step.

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
$ cast block-number --rpc-url $BASE_RPC             76177057     (head timestamp 1798157281)
$ cast codesize --rpc-url $BASE_RPC 0x3d47...044F   4580
$ cast balance --rpc-url $BASE_RPC 0x0118e172324801a6333e7d0fAF7f9BB4ED72628F
                                                    26671609333828371   (0.026671609333828371 ETH)

$ cast chain-id --rpc-url $ETH_RPC                  11155111
$ cast block-number --rpc-url $ETH_RPC              12406206     (head timestamp 1798157280)
$ cast codesize --rpc-url $ETH_RPC 0x4A9c...4999    4580
$ cast balance --rpc-url $ETH_RPC 0x0118e172324801a6333e7d0fAF7f9BB4ED72628F
                                                    98339098586003849   (0.098339098586003849 ETH)
```

Both balances are identical to the 2026-12-23 and 2026-12-24 runs — no gas was spent, which is consistent
with no deployment and no transaction being sent. Chain heads advanced by `432,081` blocks on Base Sepolia
(`75,744,976` → `76,177,057`) and `6,723` blocks on Ethereum Sepolia (`12,399,483` → `12,406,206`), so the
RPCs serve live state rather than a cache. Both fixture addresses report `4580` bytes of runtime code, the
same size recorded on the previous runs.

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

- `docs/deployment/automation-2026-12-25.md` (this file)

Not committed: `evidence/closeout-20261114/` — pre-existing untracked snapshot directory, unrelated to
this run, left untouched for the owner to decide.

## 7. Push verification

The runbook's Windows-git push was attempted first and failed twice, for two different reasons.

First attempt, exactly as the runbook specifies (no proxy): the transport never reached GitHub —

```
PS> git -C \\wsl.localhost\Ubuntu-24.04\home\chenhy\workspace\web3-portfolio\w07-chain-observatory `
      -c core.filemode=false -c core.autocrlf=false push origin main
fatal: unable to access 'https://github.com/chenhynju/w07-chain-observatory.git/':
       Recv failure: Connection was reset
exit code 128
```

That is a new failure mode for this runbook step (2026-12-22 through 2026-12-24 failed on hooks, not on the
network). The Windows side reaches GitHub only through the local proxy, so the attempt was repeated with it:

```
PS> git -C \\wsl.localhost\Ubuntu-24.04\home\chenhy\workspace\web3-portfolio\w07-chain-observatory `
      -c core.filemode=false -c core.autocrlf=false `
      -c http.proxy=http://127.0.0.1:6382 -c https.proxy=http://127.0.0.1:6382 push origin main
sh: /home/chenhy/workspace/web3-portfolio/portfolio-ops/hooks/pre-push: No such file or directory
error: failed to push some refs to 'https://github.com/chenhynju/w07-chain-observatory.git'
exit code 1
```

With the proxy the connection succeeds and the failure moves to the hook path, the same mode as the
previous three runs: `core.hooksPath` points at
`/home/chenhy/workspace/web3-portfolio/portfolio-ops/hooks`, which exists inside WSL but is meaningless to
the Windows `sh` that Git for Windows uses to run hooks, so the push aborts before contacting GitHub. The
hooks were **not** bypassed. The push was then issued from WSL, where both the hook directory and the proxy
exist:

```
$ export https_proxy=http://127.0.0.1:6382 http_proxy=http://127.0.0.1:6382
$ git -c core.filemode=false -c core.autocrlf=false push origin main
To https://github.com/chenhynju/w07-chain-observatory.git
   b669411..ed39b97  main -> main
push_exit=0
```

The report file was staged as `100644` from the start this run (`git ls-files -s` printed
`100644 43cb3fed… 0 docs/deployment/automation-2026-12-25.md`), so no mode fix-up commit was needed.

Post-push verification (remote ref, blob and tree all match the local commit):

```
$ git ls-remote origin refs/heads/main
ed39b97d6b8da23fbd226d2ebc05bcf43ee291f2	refs/heads/main
$ git rev-parse HEAD
ed39b97d6b8da23fbd226d2ebc05bcf43ee291f2

$ gh api /repos/chenhynju/w07-chain-observatory/contents/docs/deployment/automation-2026-12-25.md \
    --jq '[.sha,.size,.encoding]|@tsv'
43cb3fedd4cc70607138a9ce05a2c6c62a0d7da3	15699	base64
$ git rev-parse HEAD:docs/deployment/automation-2026-12-25.md
43cb3fedd4cc70607138a9ce05a2c6c62a0d7da3

$ gh api /repos/chenhynju/w07-chain-observatory/commits/main \
    --jq '[.sha,.commit.message,.commit.author.date,.commit.tree.sha]|@tsv'
ed39b97d6b8da23fbd226d2ebc05bcf43ee291f2	docs(deployment): record 2026-12-25 automation run
	2026-12-25T00:10:00Z	e2631a62dc7b355cf7cba53adcaaab4f03bccd71
$ git rev-parse HEAD^{tree}
e2631a62dc7b355cf7cba53adcaaab4f03bccd71
```

The commit SHA is the same on both sides: the push went through the git transport, so no GitHub-API object
rewriting was involved. No force push was used and no remote commit was discarded. This push is
documentation only, so the Vercel deployment served in section 4 is unchanged by it.
This section documents the push of `ed39b97`; the commit that adds this section is pushed immediately
afterwards and changes only this document.
