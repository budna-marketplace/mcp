# Runbook: MCP CI Verification (`Budna CI`)

## Scope & Preconditions
* **Bot**: `Budna CI` (rung: `investigate` — read-only, zero Vault secrets, runs on Budna Mac mini).
* **Auto-fix loop**: On `FAIL`, `Budna Fixer` fixes the branch and `RepeatStep` (max 3×) re-runs this runbook. Never weaken tests or metadata checks.

---

## Exact Commands

### 1. Public Surface & MCP Registry Metadata
```sh
python3 scripts/check_public_surface.py
python3 - <<'PY'
import json, tomllib
from pathlib import Path

workspace = tomllib.loads(Path("Cargo.toml").read_text())["workspace"]
server = json.loads(Path("server.json").read_text())
assert server["name"] == "io.github.budna-marketplace/mcp"
assert len(server["description"]) <= 100
assert server["repository"]["url"] == workspace["package"]["repository"]
assert server["version"] == workspace["package"]["version"]
assert server["packages"] == [{
    "registryType": "npm",
    "identifier": "@budna-marketplace/mcp",
    "version": server["version"],
    "transport": {"type": "stdio"},
}]
PY
```

### 2. Marketplace Explorer UI & Generated Assets
```sh
(cd ui/marketplace-explorer && npm ci && npm audit --audit-level=high && npm run check && npm run build)
git diff --exit-code -- crates/budna-mcp-server/assets
test "$(wc -c < crates/budna-mcp-server/assets/marketplace-explorer-v1.html)" -le 307200
test -s crates/budna-mcp-server/assets/THIRD_PARTY_NOTICES.txt
```

### 3. Rust Quality Suite
```sh
cargo fmt --all -- --check
cargo check --workspace --all-targets --all-features --locked
cargo clippy --workspace --all-targets --all-features --locked -- -D warnings
cargo test --workspace --all-features --locked
cargo doc --workspace --all-features --no-deps --locked
```

---

## Verdict
Report commit SHA, each section’s status, exact error output on failure, and final **`PASS`** or **`FAIL`**.
