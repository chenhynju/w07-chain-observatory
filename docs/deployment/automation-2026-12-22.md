# Daily automation run — 2026-12-22

Run window: `2026-12-22T00:05Z` – `2026-12-22T00:35Z` (UTC)
Repository HEAD at start: `3d3716f` (local `main`, two commits behind remote)
Remote `main` at start: `100c958` (read with `git ls-remote`, see "1b")
Working tree at start: one pre-existing untracked path (`evidence/closeout-20261114/`), left untouched.

Summary: **5 PASS, 1 BLOCKED**. Local `main` was two commits behind and was fast-forwarded. Both indexer
instances answered `200` with the expected chain ids on the first probe, so no restart was needed. The
Vercel production page was reachable **directly through the working local proxy** for the first time in
several runs and served the expected chain id and pair address. Both testnet fixtures still carry runtime
code and the deployer balances are unchanged, so nothing was redeployed. The single blocked item is
carried over: the repository is still `PUBLIC` although the runbook says private.

No transaction was signed or broadcast. No indexer was restarted. No fixture was redeployed.

| Step | Result |
| --- | --- |
| 1a. GitHub identity check (`gh`, account `chenhynju`) | PASS |
| 1b. Local `main` fast-forwarded to remote `main` | PASS |
| 1c. Repository visibility = private | BLOCKED (repository is **PUBLIC**) |
| 2. Server indexers, both instances (Base + Ethereum Sepolia) | PASS |
| 3. Server indexer restart | N/A (both instances healthy, nothing to restart) |
| 4. Vercel production deployment (HTTP + HTML content) | PASS |
| 5. Testnet fixture + deployer state | PASS |
| 6. Report committed and pushed | PASS (see "Push verification") |

## 1. GitHub

### Egress — the runbook port is dead, `6382` carries the traffic today

The runbook says to export `http://127.0.0.1:8899`. That port has no listener; `6382` (the port that was
also live on 2026-12-20, dead on 2026-12-21) is back and proxies GitHub, the RPCs and `vercel.app`:

```
$ for p in 8899 6382 6383 19191 7890; do curl -s -o /dev/null -w '%{http_code}' \
    -x http://127.0.0.1:$p --max-time 3 https://api.github.com/rate_limit; echo " <- $p"; done
000 <- 8899
200 <- 6382
000 <- 6383
000 <- 19191
000 <- 7890

$ curl -s -o /dev/null -w '%{http_code}\n' --max-time 5 https://api.github.com/rate_limit   # no proxy
000
```

Direct egress is unavailable today even for `api.github.com`, which was reachable yesterday. Every step
below therefore ran with `https_proxy=http://127.0.0.1:6382`. Because the VPN client hands out a fake
address (`198.18.1.148`) for proxied hostnames, "directly through the proxy" means the proxy tunnel
resolved and fetched the name on this host's behalf — it is this host's own fetch, not a third-party
relay, and it is labelled that way in section 4.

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

### 1b. Remote sync — PASS

`main` was two commits behind, so the run started by syncing. The local untracked copy of
`docs/deployment/automation-2026-12-21.md` was byte-identical to the remote blob
(`sha256 de9ac5d32a2728e8575df99e46bdad2d057bdab07448250f2d75171c6d039da8` on both sides), so it was
dropped and the branch fast-forwarded rather than merged:

```
$ git fetch origin
   3d3716f..100c958  main       -> origin/main

$ sha256sum docs/deployment/automation-2026-12-21.md
de9ac5d32a2728e8575df99e46bdad2d057bdab07448250f2d75171c6d039da8
$ git show origin/main:docs/deployment/automation-2026-12-21.md | sha256sum
de9ac5d32a2728e8575df99e46bdad2d057bdab07448250f2d75171c6d039da8

$ rm -f docs/deployment/automation-2026-12-21.md && git merge --ff-only origin/main
 docs/deployment/automation-2026-12-21.md | 348 +++++++++++++++++++++++++++++++
 1 file changed, 348 insertions(+)

$ git log --oneline -2
100c958 docs(deployment): append push verification for 2026-12-21
5a7f49c docs(deployment): record 2026-12-21 automation run
```

Cross-checked against the remote ref after the sync:

```
$ git -c http.proxy=http://127.0.0.1:6382 ls-remote origin refs/heads/main
100c958e9dbff9e6458aeecfef5d0180f560ca30	refs/heads/main
$ git rev-parse HEAD
100c958e9dbff9e6458aeecfef5d0180f560ca30
```

Local and remote `main` are identical; nothing was force-pushed and no remote commit was discarded.

Note for the record: the two commits that had landed remotely were uploaded through the GitHub Git Data
API on 2026-12-21 while the git transport was down, so their SHAs (`5a7f49c`, `100c958`) differ from the
locally created objects although the trees are identical. This run confirms the remote tree is the one
this working copy contains.

### 1c. Repository visibility — BLOCKED

```
$ gh repo view chenhynju/w07-chain-observatory --json name,visibility,pushedAt,defaultBranchRef
{"defaultBranchRef":{"name":"main"},"name":"w07-chain-observatory",
 "pushedAt":"2026-12-21T00:30:20Z","visibility":"PUBLIC"}
```

The runbook asks for a private repository; GitHub still reports `PUBLIC`. Visibility is the owner's
decision and is reported here, not changed. The committed tree contains no secrets: the keystore and the
password file live outside the repository, both mode `600` (section 5).

## 2. Server indexers — PASS

Both instances answered on the first attempt; no restart, no compose command, no SSH recovery.

```
$ curl -s -o /tmp/bm.json -w 'base_metadata:%{http_code}\n' https://onchaindata.purelamp.uk/metadata
base_metadata:200
{"service":"w07-chain-observatory","chain":"base-sepolia","chainId":84532,
 "pair":"0x3d47126774E5B1E10d4Bf2093A52A1F0b2C6044F",
 "explorer":"https://base-sepolia.blockscout.com","startBlock":"55659119",
 "pairCreationBlock":"55659119","coverage":{"complete":true,"reason":"complete",...}}

$ curl -s -o /tmp/em.json -w 'eth_metadata:%{http_code}\n' https://onchaindata.purelamp.uk/eth/metadata
eth_metadata:200
{"service":"w07-chain-observatory","chain":"ethereum-sepolia","chainId":11155111,
 "pair":"0x4A9c4C103EC26ED88528A9c8DAf032BEdB854999",
 "explorer":"https://eth-sepolia.blockscout.com","startBlock":"12083600",
 "pairCreationBlock":"12083600","coverage":{"complete":true,"reason":"complete",...}}
```

### 2a. State endpoints

```
$ curl -s -w '\nlatest:%{http_code}\n' https://onchaindata.purelamp.uk/latest
{"block":"55659158","hash":"0x66756c6d...","timestamp":"1794053700","chainId":84532,
 "pair":"0x3d47126774E5B1E10d4Bf2093A52A1F0b2C6044F","historyStartBlock":"55659138",
 "reserve0":"1001000000000000000000000","reserve1":"1000000000000000000000000",
 "finality":"unverified","completeWindow":false,"volume24h":null,
 "spotTvlToken0":"2002000000000000000000000","annualizedGrossFeeBps":null}
latest:200

$ curl -s -w '\nlatest:%{http_code}\n' https://onchaindata.purelamp.uk/eth/latest
{"block":"12083602","hash":"0x36209f58...","timestamp":"1794053748","chainId":11155111,
 "pair":"0x4A9c4C103EC26ED88528A9c8DAf032BEdB854999","historyStartBlock":"12083601",
 "reserve0":"1001000000000000000000000","reserve1":"1000000000000000000000000",
 "finality":"unverified","completeWindow":false,"volume24h":null,
 "spotTvlToken0":"2002000000000000000000000","annualizedGrossFeeBps":null}
latest:200
```

`timestamp` `1794053700` / `1794053748` correspond to `2026-11-07T12:15Z`, i.e. the two synthetic fixture
events. These endpoints report the last observed pair state, not the indexer head, so an older timestamp
is expected for a fixture whose contracts never emit again. The reserves (`1,001,000` / `1,000,000`)
still match the two-event history in `deployments/base-sepolia.json`. The chain heads read in section 5
(`74886120`, `12386287`) are at the run clock, so the API is live and simply has nothing newer to report.

### 2b. Backup route

```
$ curl -s -o /dev/null -w 'base:%{http_code}\n' https://43-130-127-57.sslip.io/metadata
base:200
$ curl -s -o /dev/null -w 'eth:%{http_code}\n' https://43-130-127-57.sslip.io/eth/metadata
eth:404
```

The backup host answers for the Base paths but does not route `/eth/*`; the primary hostname covers both.
Recorded as-is, not worked around.

## 3. Indexer restart — N/A

Both instances returned `200` with the correct chain ids on the first probe, so the documented recovery
path (`python D:\appspace\w07_server_probe.py ...` → `docker compose --env-file ../../.env up -d
--force-recreate indexer indexer-eth` in `/opt/w07-chain-observatory/deploy/server`) was not executed.
No compose command was run, so the `--env-file` requirement was not exercised today.

## 4. Vercel — PASS

This is the first run in several days in which the production page could be fetched by this host itself.
`*.vercel.app` resolves to the VPN client's fake address, and only the proxy tunnel reaches the real edge:

```
$ getent ahosts w07-chain-observatory.vercel.app | head -1
198.18.1.148    STREAM w07-chain-observatory.vercel.app      # fake-ip handed out by the VPN client

$ curl -s -o /dev/null -w 'direct:%{http_code}\n' --max-time 20 --noproxy '*' \
    https://w07-chain-observatory.vercel.app
curl: (28) Connection timed out after 20783 milliseconds
direct:000

$ curl -s -o /tmp/v.html -D /tmp/v-head.txt -w 'http:%{http_code} size:%{size_download}\n' \
    --max-time 30 https://w07-chain-observatory.vercel.app     # via http://127.0.0.1:6382
http:200 size:24351
```

Response headers come from Vercel itself:

```
HTTP/2 200
content-type: text/html; charset=utf-8
date: Tue, 22 Dec 2026 00:28:00 GMT
server: Vercel
strict-transport-security: max-age=63072000; includeSubDomains; preload
x-matched-path: /
x-vercel-cache: MISS
x-vercel-id: sfo1::iad1::b4z57-1797899279944-49c5d7ecafe4
```

Content assertions, repeated twice to rule out a flapping edge:

```
$ sha256sum /tmp/v.html           -> 2abb8d19ab544aa5c73d3ac299c0019fe85105fe487e389c42f1e3b2aed584b0
$ second fetch (same URL)         -> http:200 size:24351
$ sha256sum /tmp/v2.html          -> 2abb8d19ab544aa5c73d3ac299c0019fe85105fe487e389c42f1e3b2aed584b0

$ grep -o '<title>[^<]*</title>' /tmp/v.html
<title>W07 Chain Observatory</title>
$ grep -o '84532' /tmp/v.html | wc -l
2
$ grep -oi '0x3d47126774E5B1E10d4Bf2093A52A1F0b2C6044F' /tmp/v.html | wc -l
2
```

Byte-identical to the page a third-party relay fetched yesterday (`24351` bytes), so the deployment has
not changed. No deployment was triggered from here; the project deploys from GitHub pushes, and today's
push contains documentation only.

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
$ cast block-number --rpc-url $BASE_RPC             74886120     (head timestamp 1797899361)
$ cast code --rpc-url $BASE_RPC 0x3d47...044F       0x608060405234801561...   (4580 bytes, non-empty)
$ cast balance --rpc-url $BASE_RPC 0x0118e172324801a6333e7d0fAF7f9BB4ED72628F
                                                    26671609333828371   (0.026671609333828371 ETH)

$ cast chain-id --rpc-url $ETH_RPC                  11155111
$ cast block-number --rpc-url $ETH_RPC              12386287     (head timestamp 1797899352)
$ cast code --rpc-url $ETH_RPC 0x4A9c...4999        0x608060405234801561...   (4580 bytes, non-empty)
$ cast balance --rpc-url $ETH_RPC 0x0118e172324801a6333e7d0fAF7f9BB4ED72628F
                                                    98339098586003849   (0.098339098586003849 ETH)
```

Both balances are identical to the 2026-12-21 run — no gas was spent, which is consistent with no
deployment and no transaction being sent. Chain-head timestamps equal the run clock, so these RPCs serve
live state rather than cache.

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

- `docs/deployment/automation-2026-12-22.md` (this file)

Not committed: `evidence/closeout-20261114/` — pre-existing untracked snapshot directory, unrelated to
this run, left untouched for the owner to decide.

## 7. Push verification

The runbook's Windows-git push was attempted first and failed on the hook path, not on the network:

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
   100c958..46d2943  main -> main
```

Post-push verification (remote ref, blob and tree all match the local commit):

```
$ git ls-remote origin refs/heads/main
46d2943a4c18d7adaf7da2a090c3fc570607de35	refs/heads/main
$ git rev-parse HEAD
46d2943a4c18d7adaf7da2a090c3fc570607de35

$ gh api /repos/chenhynju/w07-chain-observatory/contents/docs/deployment/automation-2026-12-22.md \
    --jq '[.sha,.size,.encoding]|@tsv'
af442f876a7e5acbe8aae687a9bbd7be309cf459	13677	base64
$ git rev-parse HEAD:docs/deployment/automation-2026-12-22.md
af442f876a7e5acbe8aae687a9bbd7be309cf459

$ gh api /repos/chenhynju/w07-chain-observatory/commits/main \
    --jq '[.sha,.commit.message,.commit.author.date,.commit.tree.sha]|@tsv'
46d2943a4c18d7adaf7da2a090c3fc570607de35	docs(deployment): record 2026-12-22 automation run	2026-12-22T00:31:43Z	2459669c8384701498b33831a9fe59e4508a6ae7
$ git rev-parse HEAD^{tree}
2459669c8384701498b33831a9fe59e4508a6ae7
```

This time the commit SHA is the same on both sides: the push went through the git transport, so no
GitHub-API object rewriting was involved. No force push was used and no remote commit was discarded.
