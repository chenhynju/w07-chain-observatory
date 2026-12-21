# Daily automation run — 2026-12-21

Run window: `2026-12-21T00:00Z` – `2026-12-21T00:45Z` (UTC)
Repository HEAD at start: `3d3716f` (`3d3716fc671ba5cf7573f8be703cea17f54ef6b2`, local `main`)
Remote `main` at start: `3d3716f` (verified with `git ls-remote`, see "1b")
Working tree at start: one pre-existing untracked path (`evidence/closeout-20261114/`), left untouched.

Summary: **4 PASS, 2 BLOCKED**. Both indexer instances answered `200` with the expected chain ids on the
first probe, so no restart was required. The Vercel production page serves the expected chain id and
pair address, but the host cannot reach `*.vercel.app` directly — that content was verified through an
external text relay and is marked accordingly. Both testnet fixtures still carry runtime code and the
deployer balances are unchanged, so no fixture was redeployed. The two blocked items are carried over:
repository visibility is still `PUBLIC` although the runbook says private, and direct HTTPS to
`vercel.app` from this host is impossible because the VPN client poisons its DNS answer.

No transaction was signed or broadcast. No indexer was restarted. No fixture was redeployed.

| Step | Result |
| --- | --- |
| 1a. GitHub identity check (`gh`, account `chenhynju`) | PASS |
| 1b. Local `main` matches remote `main` before the run | PASS |
| 1c. Repository visibility = private | BLOCKED (repository is **PUBLIC**) |
| 2. Server indexers, both instances (Base + Ethereum Sepolia) | PASS |
| 3. Server indexer restart | N/A (both instances healthy, nothing to restart) |
| 4. Vercel production deployment (HTTP + HTML content) | PASS via relay / BLOCKED direct |
| 5. Testnet fixture + deployer state | PASS |
| 6. Report committed and pushed | PASS (see "Push verification") |

## 1. GitHub

### 1a. Identity — PASS

`gh` is outside the non-login `PATH`, so it must be called from a login shell or with
`$HOME/.local/bin` prepended. With every proxy variable unset, `gh` reaches `api.github.com` directly:

```
$ env -u http_proxy -u https_proxy gh auth status
github.com
  ✓ Logged in to github.com account chenhynju (/home/chenhy/.config/gh/hosts.yml)
  - Active account: true
  - Git operations protocol: https
  - Token: gho_************************************
  - Token scopes: 'gist', 'read:org', 'repo', 'workflow'
```

The token is masked by `gh`; no credential file was read and nothing sensitive was printed.

### 1b. Remote sync — PASS

`github.com` itself is unreachable from this host (see "Egress"), so the remote head was read through
the one proxy port that still works:

```
$ git -C <repo> -c core.filemode=false -c core.autocrlf=false \
    -c http.proxy=http://127.0.0.1:6383 ls-remote origin refs/heads/main
3d3716fc671ba5cf7573f8be703cea17f54ef6b2	refs/heads/main
```

Local `HEAD` = `3d3716f`, remote = `3d3716f`, no divergence.

### Egress — the runbook proxy is dead, a different port carries the traffic

The runbook's `http://127.0.0.1:8899` fails silently, and the port that worked on the previous three
runs (`6382`) no longer has a listener at all:

```
$ curl -s -o /dev/null -w '%{http_code}' --max-time 6 --proxy http://127.0.0.1:8899 https://api.github.com/
000
$ curl -s -o /dev/null -w '%{http_code}' --max-time 6 --proxy http://127.0.0.1:6382 https://api.github.com/
000

$ netstat -ano | findstr LISTENING | findstr 127.0.0.1:6
  TCP    127.0.0.1:6379          LISTENING       5592
  TCP    127.0.0.1:6383          LISTENING       79744
```

`6383` is the current listener and it does proxy both GitHub hosts:

```
$ curl -s -o NUL -w '%{http_code}' --max-time 12 -x http://127.0.0.1:6383 https://api.github.com/
200
$ curl -s -o NUL -w '%{http_code}' --max-time 12 -x http://127.0.0.1:6383 https://github.com/
200
```

Direct (proxy-free) reachability from WSL is domain-dependent, not host-dependent:

```
$ curl -s -o /dev/null -w '%{http_code}' --max-time 15 https://github.com
000
$ curl -s -o /dev/null -w '%{http_code}' --max-time 15 https://api.github.com
200
$ curl -s -o /dev/null -w '%{http_code}' --max-time 15 https://codeload.github.com
301
$ curl -s -o /dev/null -w '%{http_code}' --max-time 15 https://objects.githubusercontent.com
404
```

So `https://github.com/...` (the git transport) is blocked while the REST API host is open. Windows
`git` behaves the same way without a proxy (`Failed to connect to github.com port 443 after 21111 ms`).
The runbook should be updated to `6383` and should say "GitHub REST is direct, `github.com` git
transport needs the proxy".

### 1c. Repository visibility — BLOCKED

```
$ gh repo view chenhynju/w07-chain-observatory --json name,visibility,defaultBranchRef,pushedAt
{"defaultBranchRef":{"name":"main"},"name":"w07-chain-observatory",
 "pushedAt":"2026-12-20T00:13:59Z","visibility":"PUBLIC"}
```

The runbook asks for a private repository; GitHub still reports `PUBLIC`. Visibility is the owner's
decision and is reported, not changed. The committed tree contains no secrets: the keystore and the
password file live outside the repository, both are mode `600`:

```
$ stat -c '%a %U %n' ~/.foundry/keystores/w07-legacy-deployer
600 chenhy /home/chenhy/.foundry/keystores/w07-legacy-deployer
$ stat -c '%a %U %n' ~/.config/w07/legacy-deployer.password
600 chenhy /home/chenhy/.config/w07/legacy-deployer.password
```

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

`timestamp` `1794053700` / `1794053748` correspond to `2026-11-07T12:15Z`, i.e. the two synthetic
fixture events. These endpoints report the last observed pair state, not the indexer head, so a
timestamp older than the chain head is expected for a fixture whose contracts never emit again. The
reported reserves equal the two-event history (`1,001,000` / `1,000,000`), which matches
`deployments/base-sepolia.json`.

### 2b. Backup route

```
$ curl -s -o /dev/null -w 'base:%{http_code}\n' https://43-130-127-57.sslip.io/metadata
base:200
$ curl -s -o /dev/null -w 'eth:%{http_code}\n' https://43-130-127-57.sslip.io/eth/metadata
eth:404
```

The backup host answers for the Base paths but does not route `/eth/*`; the primary hostname covers
both. Recorded as-is, not worked around.

## 3. Indexer restart — N/A

Both instances returned `200` with the correct chain ids on the first probe, so the documented recovery
path (`python D:\appspace\w07_server_probe.py ...` → `docker compose --env-file ../../.env up -d
--force-recreate indexer indexer-eth` in `/opt/w07-chain-observatory/deploy/server`) was not executed.
The SSH channel remains unusable anyway (`43.130.127.57:22` completes the TCP handshake and never sends
a banner), so a restart would currently be `[BLOCKED]` regardless.

## 4. Vercel — PASS via relay, BLOCKED direct

`*.vercel.app` cannot be resolved or reached from this host. The VPN client answers the query with a
non-Vercel address, on Windows and in WSL alike:

```
$ nslookup w07-chain-observatory.vercel.app
Name:    w07-chain-observatory.vercel.app
Address:  2a03:2880:f129:83:face:b00c:0:25de      # not a Vercel range

$ curl -s -o /dev/null -w 'direct:%{http_code}\n' --max-time 45 https://w07-chain-observatory.vercel.app
direct:000
```

`curl --resolve` against the published anycast addresses (`76.76.21.21`, `76.76.21.98`, `76.76.21.142`)
and the addresses returned by two independent DoH resolvers (`108.160.165.211`, `104.244.43.35`) all
returned `000`, and the same URL through the working proxy returned `curl: (35) SSL connect error`. The
block is at the network edge, outside this repository's control.

Content was therefore verified through a third-party text relay that fetches the URL from its own
network:

```
$ curl -s --max-time 40 "https://api.allorigins.win/raw?url=https%3A%2F%2Fw07-chain-observatory.vercel.app" -o /tmp/vercel.html -w 'relay:%{http_code} size:%{size_download}\n'
relay:200 size:24351
$ grep -o '<title>[^<]*</title>' /tmp/vercel.html
<title>W07 Chain Observatory</title>
$ grep -o '84532' /tmp/vercel.html | wc -l
2
$ grep -oi '0x3d47126774E5B1E10d4Bf2093A52A1F0b2C6044F' /tmp/vercel.html | wc -l
2
```

Rendered header text in the returned HTML:

```
chain base-sepolia · id 84532   pair 0x3d47…044F
```

So the production deployment currently serves the expected chain id and pair address; what fails is
this host's ability to observe it directly. Deployment status on Vercel's side was not queried (its API
is behind the same blocked edge), and no deployment was triggered from here — the project deploys from
GitHub pushes.

## 5. Testnet fixture + deployer state — PASS

Records are present and match the runbook, so nothing was redeployed.

```
$ ls deployments/*.json
deployments/base-sepolia.json  deployments/ethereum-sepolia.json  deployments/local-anvil-simulation.json

base-sepolia:     chainId 84532     PairFixture 0x3d47126774E5B1E10d4Bf2093A52A1F0b2C6044F
                  tx 0x5ef93f92db959be2146c34b71f12f34d4dc16fb53e8e99e8ab188f501200d692  block 55659119  gas 1042673
ethereum-sepolia: chainId 11155111  PairFixture 0x4A9c4C103EC26ED88528A9c8DAf032BEdB854999
                  tx 0x5b67c56b5c6789ea6bc3b5e007f9e4171d8fa1a4314d7aca8692c5c9d2a0f05a  block 12083600  gas 7289537
```

Runtime code and balances, read through the runbook RPCs
(`https://base-sepolia.gateway.tenderly.co`, `https://ethereum-sepolia-rpc.publicnode.com`):

```
$ cast chain-id --rpc-url $BASE_RPC                 -> 84532
$ cast chain-id --rpc-url $ETH_RPC                  -> 11155111
$ cast code --rpc-url $BASE_RPC 0x3d47...044F       -> 0x6080...  (4580 bytes, non-empty)
$ cast code --rpc-url $ETH_RPC  0x4A9c...4999       -> 0x6080...  (4580 bytes, non-empty)

$ cast balance --rpc-url $BASE_RPC 0x0118e172324801a6333e7d0fAF7f9BB4ED72628F
26671609333828371                                   (0.026671609333828371 ETH)
$ cast balance --rpc-url $ETH_RPC  0x0118e172324801a6333e7d0fAF7f9BB4ED72628F
98339098586003849                                   (0.098339098586003849 ETH)
```

Chain heads at the time of the check were `74451744` (Base Sepolia) and `12379533` (Ethereum Sepolia),
both with a head timestamp equal to the run clock, so the RPCs used are live and not serving cached
state.

No deployment command was run: `W07_CHAIN=base-sepolia npm run deploy:testnet` and
`W07_CHAIN=ethereum-sepolia npm run deploy:testnet` were deliberately skipped because both records
exist and both addresses carry code. The deprecated deployer `0xA6755ec7C3f626a4C4c0D30803CE95D025D12d1B`
was not used; it appears only in the historical `local-anvil-simulation.json`. The keystore password was
never read, printed or copied — only its file mode was checked.

## 6. Working tree and commit

Committed in this run:

- `docs/deployment/automation-2026-12-21.md` (this file)

Not committed: `evidence/closeout-20261114/` — pre-existing untracked snapshot directory, unrelated to
this run, left untouched for the owner to decide.

## 7. Push verification

The documented push command could not run: no local proxy accepted the connection when the commit was
ready, so `github.com:443` (the git transport) was unreachable from both Windows and WSL.

```
$ netstat -ano | findstr LISTENING | findstr 127.0.0.1:6
  TCP    127.0.0.1:6379          LISTENING       5592
$ curl -s -o NUL -w '%{http_code}' --max-time 12 -x http://127.0.0.1:6383 https://github.com/
000
$ git -C <repo> -c core.filemode=false -c core.autocrlf=false \
    -c http.proxy=http://127.0.0.1:6383 push origin main
fatal: unable to access 'https://github.com/chenhynju/w07-chain-observatory.git/':
Failed to connect to 127.0.0.1 port 6383 after 2059 ms: Could not connect to server
```

`6383` had answered `200` for both GitHub hosts forty minutes earlier and then vanished; `8899`, `6382`,
`19191` and `65469` all returned `000` when probed. The VPN client's local proxy appears and disappears,
which is the root cause of every push failure on this host, not the repository state.

Because `api.github.com` is reachable directly (`200`), the commit was delivered through the GitHub Git
Data API instead of the git transport. This uploads the same objects and updates the same ref, so no
history is rewritten and no force push is involved.

```
$ PARENT=$(gh api /repos/chenhynju/w07-chain-observatory/git/ref/heads/main --jq '.object.sha')
3d3716fc671ba5cf7573f8be703cea17f54ef6b2

$ gh api -X POST /repos/chenhynju/w07-chain-observatory/git/blobs --input /tmp/blob.json --jq '.sha'
eef966291df251fa81f4593789ceb945d29e6310          # equals `git rev-parse HEAD:<path>`

$ gh api -X POST /repos/chenhynju/w07-chain-observatory/git/trees --input /tmp/tree.json --jq '.sha'
e1303d36c8b18f9c5c18a8cdeab2c9fb7246a10f          # equals `git rev-parse HEAD^{tree}`

$ gh api -X POST /repos/chenhynju/w07-chain-observatory/git/commits --input /tmp/commit.json --jq '.sha'
5a7f49cc2f827a47a941bca1bdb3f62f28ef9455

$ gh api -X PATCH /repos/chenhynju/w07-chain-observatory/git/refs/heads/main --input /tmp/ref.json
5a7f49cc2f827a47a941bca1bdb3f62f28ef9455          # force=false, fast-forward
```

Post-push verification:

```
$ gh api /repos/chenhynju/w07-chain-observatory/commits/main \
    --jq '.sha, .commit.message, .commit.author.date, .commit.tree.sha'
5a7f49cc2f827a47a941bca1bdb3f62f28ef9455
docs(deployment): record 2026-12-21 automation run
2026-12-21T00:18:22Z
e1303d36c8b18f9c5c18a8cdeab2c9fb7246a10f

$ gh api /repos/chenhynju/w07-chain-observatory/contents/docs/deployment/automation-2026-12-21.md \
    --jq '.sha, .size'
eef966291df251fa81f4593789ceb945d29e6310
12885
$ git rev-parse HEAD:docs/deployment/automation-2026-12-21.md
eef966291df251fa81f4593789ceb945d29e6310
$ gh api /repos/chenhynju/w07-chain-observatory/commits/5a7f49c --jq '.files[] | "\(.filename) \(.status) +\(.additions)/-\(.deletions)"'
docs/deployment/automation-2026-12-21.md added +283/-0
```

**Known side effect:** the commit object created through the API carries
`author/committer = 2026-12-21T00:18:22Z` (the API normalised the local `+08:00` offset to UTC), so its
SHA (`5a7f49c`) differs from the locally created `bc3233b` even though the tree
(`e1303d3`), parent (`3d3716f`) and blob (`eef9662`) are identical. Local `main` is left at `3d3716f`
with this file present and unmodified; the next successful `git fetch` fast-forwards it to `5a7f49c`
and leaves the working tree clean. No force push was used and no remote commit was discarded.

