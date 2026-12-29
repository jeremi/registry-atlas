# Run Registry Atlas locally

Use this page to get the Atlas SPA and its fetch proxy running on your laptop so you can
inspect a registry or explore the bundled demo fixtures.

## When to use this

Use these steps when you want to:

- Explore the bundled Registry Relay demo fixtures without a live registry.
- Point Atlas at a Registry Relay or other DCAT-compliant registry metadata endpoint.
- Verify a discovery report against a running Registry Relay instance.

## Prerequisites

- Node.js 22 or later and `pnpm` installed.
- Rust toolchain (`cargo` on PATH).
  The first `pnpm dev` compiles Rust components to WebAssembly; without Rust installed you
  will get a `cargo not found` error.
  Install Rust from [rustup.rs](https://rustup.rs/).
- `wasm-pack` on `PATH`. Install it with `cargo install wasm-pack --locked`
  if needed, then check `wasm-pack --version`.
- Optional: a running Registry Relay instance if you want to inspect live metadata.
  Atlas is run separately and is not in the Registry Lab compose topology at v0.1.

## Steps

### 1. Clone the repository

```sh
git clone https://github.com/jeremi/registry-atlas.git
cd registry-atlas
```

### 2. Install dependencies

```sh
pnpm install
```

This installs the Node dependencies.
The `semantic-asset-discovery-wasm` crate is compiled during the next step.

### 3. Start the development server

```sh
pnpm dev
```

`pnpm dev` builds the WASM artifacts from the Rust crates and then starts two processes
concurrently:

- The Vite dev server on `http://127.0.0.1:5177`.
- The Express fetch proxy on `http://127.0.0.1:3717`.

Both processes must be running for Atlas to function.
The first run compiles `semantic-asset-discovery-wasm` from Rust; expect several minutes on
a cold machine.
Subsequent runs use the Rust incremental cache and finish much faster.

If you want the proxy alone (for example, to drive it from another tool), run:

```sh
pnpm server
```

### 4. Verify the proxy is healthy

```sh
curl -s http://127.0.0.1:3717/api/health
```

Expected output:

```json
{"ok": true, "status": "ok"}
```

## Production build

`pnpm dev` is for local development.
If you need a static production build (for example, to serve Atlas from a web server without
running the Vite dev server), run:

```sh
pnpm build
```

This type-checks, compiles WASM, and emits a production bundle into `dist/`.
Serve `dist/` from any static file server alongside the proxy (`pnpm server`).

## Verification

Open `http://127.0.0.1:5177` in a browser.

The Atlas workspace loads with an empty URL field.
You can explore the bundled example without a running registry.

1. Select **Bundled Registry Relay discovery**, then press **Discover**.
2. Check the **Overview** summary.
3. Open **Semantic assets** and select a dataset to see its access methods.
4. Open **Evidence** and expand **Semantic discovery report**.
   The bundled report contains 29 artifacts and 168 semantic assets.

Run the strict capability query separately from the repository root.

```sh
cargo run -q -p system-capability-discovery --bin system-capability-query -- \
  --envelope fixtures/system-capability/registry-relay-all-standards.envelope.json \
  --demo-social-protection --pretty
```

Check the candidate routes for `farmer_status`, `disability_status`, and
`school_attendance`. Review the evidence, gaps, and review flags before using a route.

## Troubleshooting

### WASM build fails with "wasm-pack not found"

The build script invokes `wasm-pack` directly. Check the prerequisites above,
then run `pnpm build:wasm` before running tests on a fresh checkout.

### Proxy returns `private_network_blocked`

The proxy blocks private-network targets (RFC 1918 ranges, loopback) in production mode.
For local development, `NODE_ENV` is not `production` by default, so `pnpm dev` starts the
proxy with local access enabled.
If you override `NODE_ENV=production` manually, set `ATLAS_PROXY_ALLOW_LOCAL=1` to permit
localhost targets.

### Port conflict on 5177 or 3717

Vite and Express use fixed ports in v0.1.
Stop any other process listening on those ports before running `pnpm dev`.

### `pnpm dev` hangs after "Starting Rust build"

The first WASM compilation can take several minutes on a cold machine.
Subsequent runs use the Rust incremental cache and finish faster.
Wait for the Vite dev server banner before opening the browser.

## Next

- [Inspect a registry](./inspect-a-registry.md)
- [Registry Atlas reference](./reference.md)
- [Registry Atlas overview](./overview.md)
