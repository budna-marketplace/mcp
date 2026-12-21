# Runbook: Guarded MCP Distribution Release (`Budna Dist`)

## Scope & Preconditions
* **Bot**: `Budna Dist` (rung: **`draft`** — hard human approval gate; hosted on Budna Mac mini).
* **Vault Secrets Allowed**: Distribution-only (`github-release-token`, `crates-io-token`, `npm-token`, `homebrew-tap-token`).
* **Required input**: `RELEASE_TAG` (`vX.Y.Z` matching `Cargo.toml` workspace version, pointing to an ancestor of `origin/main`).

### Phase 1: Preflight, Full CI & Artifact Build (No Public Publishing Yet)
```sh
git fetch origin main --tags
version="$(python3 -c 'import tomllib; print(tomllib.load(open("Cargo.toml", "rb"))["workspace"]["package"]["version"])')"
test "$RELEASE_TAG" = "v$version"
test "$(git rev-parse HEAD)" = "$(git rev-parse "refs/tags/$RELEASE_TAG^{commit}")"
git merge-base --is-ancestor HEAD origin/main
```

1. Run **every check** in `ops/runbooks/ci.md`.
2. Build and smoke-test release archives (cargo-dist / npm package `budna-mcp.tgz` + checksums):
```sh
npm install --prefix /tmp/budna-mcp-smoke --no-audit --no-fund ./budna-mcp.tgz
test "$(npm exec --prefix /tmp/budna-mcp-smoke --no -- budna-mcp --version)" = "budna-mcp ${RELEASE_TAG#v}"
mcp-publisher validate
```

### Phase 2: Mandatory Human Space-Admin Approval Gate (`draft` Rung)
**STOP BEFORE PUBLISHING TO ANY PUBLIC REGISTRY.**
```sh
peerbot draft act "Publish budna-mcp ${RELEASE_TAG} (GitHub Release, crates.io, npm, MCP Registry, homebrew-tap)" \
  --why "CI green, tag matches Cargo.toml & server.json, npm smoke test & mcp-publisher validate passed"
```
Wait for `[Draft … approved]` from a Budna space admin (Marcus, Lukas, or Rasmus).

### Phase 3: Publish & Verify (Only After Approval)
Execute with isolated Distribution Vault secrets (`--with ...`):
1. Publish workspace crates (`cargo publish --locked`)
2. Publish npm package (`npm publish ./budna-mcp.tgz --access public`)
3. Publish MCP Registry entry (`mcp-publisher publish`)
4. Update `homebrew-tap` formula (`budna-mcp` → `${RELEASE_TAG}`) and trigger `homebrew-tap` verification (`ops/runbooks/ci.md`)
5. Independently verify live versions on crates.io, npm (`latest`), MCP Registry, and `brew info`, then post receipt to `#releases` with verdict **`PASS`**.
*(Never unpublish versions or overwrite release assets on retry — inspect partial publication state first.)*
