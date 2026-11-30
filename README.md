# Couture

Couture is a Brazilian luxury clothing brand that turns designs by
independent designers (fashion students, artists and independent creators)
into made-to-order pieces in numbered limited editions. Designers keep their
authorship, are always credited, and earn a royalty on every piece sold.

**Status: Phase 0 (validation).** A static storefront (`vitrine/`) presents
the pieces. Orders are closed over WhatsApp and paid through a Mercado Pago
link, and each piece is produced only after payment. The original hackathon
MVP (a Solana registry of design fingerprints plus cNFT certificates) is
frozen until Phase 2.

## Read first

| File | What it is |
|---|---|
| [`SPEC.md`](SPEC.md) | Product and business spec, the source of truth (Portuguese). |
| [`GROWTH.md`](GROWTH.md) | Growth plan: diagnosis, metrics, experiments and next steps (Portuguese). |
| [`CLAUDE.md`](CLAUDE.md) | Agent harness and the binding security rules. |
| [`PRODUCT.md`](PRODUCT.md), [`DESIGN.md`](DESIGN.md) | Product principles and the "Maison Archive" design system. |
| [`docs/architecture.md`](docs/architecture.md) | How the storefront and the registry module work. |

## Storefront (Phase 0)

Requirements: Python 3.12+ (standard library only).

```bash
python vitrine/build.py            # writes vitrine/site/
python vitrine/build.py --strict   # exits 1 while anything blocks publishing
```

- Edit `vitrine/catalog.json` (instructions in its `_leia_me` field). Photos go
  in `vitrine/fotos/`.
- The build refuses broken input (bad slugs, unknown designers, missing photo
  files) and lists what still blocks publishing: example content, pieces
  without photos, missing supplier data (company name, CNPJ, address, e-mail),
  shipping terms, and legal texts not yet reviewed by a lawyer. While anything
  blocks publishing, every page carries `noindex`.
- GitHub Pages serves the repository root, so the storefront is at
  `/vitrine/site/`. The root still redirects to the frozen registry demo in
  `frontend/`.
- Campaign links: add `utm_source` (and optionally `utm_campaign`) to any
  storefront URL, e.g. `.../vitrine/site/?utm_source=instagram&utm_campaign=bio`.
  The order message sent over WhatsApp then ends with `Ref.: instagram/bio`,
  so every order records its channel. No cookies are used.

## Registry module (frozen until Phase 2)

What it does:

1. **Register:** a designer uploads a design. It is fingerprinted with SHA-256
   (in the browser and again on the server) and the fingerprint is written to
   Solana with the SPL Memo program. The interface streams each step live:
   received, fingerprinted, submitted (with the transaction link), sealed. The
   record is a dated proof that the file was held at that time, not proof of
   authorship.
2. **Display with friction:** the collection is rendered on HTML5 canvas from a
   shuffled tile sprite. Canvas read-back is disabled, saving, dragging, copying
   and printing of the open work are blocked, the view blurs when the window
   loses focus, and every view carries a per-session watermark. The original
   upload never leaves the server. This deters casual saving and generic
   scrapers; it cannot stop screenshots or a determined scraper.
3. **Verify:** anyone can drop a file (hashed locally, never uploaded) or paste
   a fingerprint to check it against the registry.
4. **Certify:** on purchase, the brand mints a compressed NFT (Metaplex
   Bubblegum V2) to the buyer's wallet as a certificate of authenticity linked
   to the registration.

On-chain memo format: `couture:ip:v1 sha256=<hex> ref=<design id>`. No personal
data goes on-chain.

### Repository structure

```
vitrine/              Phase 0 storefront: catalog.json -> build.py -> site/
backend/
  app/
    main.py           FastAPI app (API + serves the frontend in development)
    registration.py   registration/certification workflows, crash recovery
    imaging.py        previews, shuffled tile sprites, thumbnails
    storage.py        SQLite records + private file store
    cli.py            operator commands (wallet, airdrop, create-tree, register, reconcile)
    solana/
      rpc.py          resilient JSON-RPC client: failover, backoff, safe rebroadcast
      memo.py         possession registry (SPL Memo v2)
      cnft.py         certificate minting, driving the Metaplex sidecar
      wallet.py       platform fee-payer keypair
  metaplex/cnft.mjs   Bubblegum V2 sidecar (official Metaplex JS SDK)
  tests/
frontend/             registry UI, static (GitHub Pages compatible)
docs/
```

### Running locally

Requirements: Python 3.12+, Node.js 20+. On Windows, use `.venv\Scripts\`
instead of `.venv/bin/` in the commands below.

```bash
python3 -m venv .venv
.venv/bin/pip install -r requirements-dev.txt
(cd backend/metaplex && npm ci)

cd backend
cp .env.example .env
../.venv/bin/python -m app.cli wallet --create   # prints the platform wallet address
```

#### Option A: local validator (recommended for development)

Unlimited SOL and no faucet limits. Install the Solana CLI once (`sh -c "$(curl -sSfL https://release.anza.xyz/stable/install)"`), then in one terminal:

```bash
backend/scripts/localnet.sh        # clones the Metaplex programs from devnet; --reset wipes the chain
```

and in `backend/.env` set `SOLANA_CLUSTER=localnet` and `COUTURE_DATA_DIR=data/localnet`. Then:

```bash
../.venv/bin/python -m app.cli airdrop 100
../.venv/bin/python -m app.cli create-tree
../.venv/bin/uvicorn app.main:app_factory --factory --port 8000
```

Explorer links open explorer.solana.com in custom-cluster mode, pointed at your local node.

The local ledger grows by about 100 MB per minute, even when idle. The script stops the validator once the ledger passes 2 GB (`LEDGER_MAX_MB` to change). Stop it when you are not using it, and restart with `--reset` to reclaim the space.

#### Option B: devnet

Fund the wallet with devnet SOL at https://faucet.solana.com (the RPC airdrop and the faucet are rate-limited per IP/account), then:

```bash
../.venv/bin/python -m app.cli wallet            # confirm the balance
../.venv/bin/python -m app.cli create-tree       # once, enables certificates (~0.25 SOL of rent on devnet)
../.venv/bin/uvicorn app.main:app_factory --factory --port 8000
```

Open http://localhost:8000. The API reference is at http://localhost:8000/api/docs.

Tests: `cd backend && ../.venv/bin/python -m pytest`.

### Deployment notes

- **Frontend:** GitHub Pages serves `frontend/` (the repository root and the old `frontend_poc/` redirect there). Without a backend it runs in demo mode. Point `frontend/config.js` at a deployed API and add the Pages origin to `COUTURE_CORS_ORIGINS`.
- **Backend:** any host that runs Python and Node (a container, Fly.io, Render, a VM). Persist `COUTURE_DATA_DIR`, inject the wallet via `COUTURE_KEYPAIR`, set `COUTURE_API_KEYS` as one `principal=key` pair per designer (see `backend/.env.example`), and list a dedicated RPC provider first in `SOLANA_RPC_URLS`. Put a reverse proxy in front with a body-size limit and per-IP rate limiting (see `CLAUDE.md` §3.2).
- **Mainnet:** set `SOLANA_CLUSTER=mainnet-beta`. The server refuses to start there without access keys.

### Not built yet

Arweave storage for encrypted originals and certificate metadata (metadata is currently served by the API), and LangChain-drafted DMCA notices. Both are planned on top of the existing registry records, in Phase 2.
