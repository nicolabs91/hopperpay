# 🪂 HopperPay

**Pay up to 20 wallets from one multi-hop Solana route** — a front-end for the [MultiHopper](https://multihopper.com) transfer API, built for the MultiHopper developer bounty.

🔗 **Live demo:** https://nicolabs91.github.io/hopperpay/

## What it does

HopperPay turns a MultiHopper transfer into a point-and-click payout tool:

1. **Connect** with Phantom, or paste a base58 secret key (demo mode).
2. **Create a payout** — a single recipient, or a **split payment to up to 20 destinations** (the multi-destination feature: one route, many payees, each share computed so the raw amounts sum exactly).
3. **Run the full lifecycle in the browser**:
   `POST /transfers` → `POST /transfers/:id/prepare` → sign & broadcast `keeperFundingTx` → `routeInitTxs` → `orchestratorInitTx` → `sessionInitTxs` → `dispersionInitTxs` → `confirm-broadcast` (twice, per the API spec) → live status polling with per-destination payout tracking.

No backend, no build step: one static HTML file calling the MultiHopper REST API and Solana RPC directly from the browser.

## The hard part: signing

MultiHopper's `/prepare` returns transactions that the server **partially pre-signs with ephemeral keypairs** (a second required signer you don't hold). Naively calling `sign()` or rebuilding the transaction drops the server's signatures and the transaction fails with *"not enough signers"*. HopperPay follows the documented rule:

> Add your signature to the **correct slot** in the existing signatures array. Do **not** replace all signatures.

- Versioned transactions (v0): the signing payload is `0x80 || message-bytes`; only the slot matching your pubkey is replaced, existing (ephemeral) signatures are preserved.
- The legacy `orchestratorInitTx` uses `partialSign`.
- Groups are broadcast **in order**, each confirmed before the next, with the mandated 3-second propagation delays; `keeperFundingTx` goes first and is recorded via an intermediate `confirm-broadcast` to prevent double-funding.

## Try it on devnet

The embedded key is a **devnet test key** (`mh_test_…`), so anyone can try the full flow:

1. Get devnet SOL for your wallet (e.g. from a faucet) — enough for the transfer plus ~0.01 SOL of fees.
2. Open the page, connect Phantom (or paste the secret key of a devnet-funded keypair).
3. wSOL is the default token; 0.005 wSOL over 5 hops is a cheap end-to-end test (minimum per-hop wrap is ~2.039280 lamports × hops — the API rejects smaller amounts with `MH_012`).

### Verified end-to-end

Transfer `#2145` (0.005 wSOL, 5 hops, devnet) was completed through this exact flow on 30 Dec 2026: all 6 hops executed and the recipient received **0.004975 SOL** after fees. Transactions: `4X9Aqu7DDwv6i5yUFWMZ…` (route init), `y1kTJiHFpdKMQaSz85Kw…` (orchestrator).

## Going live (mainnet)

Same code, different base URL and a live `mh_live_` key:

| | Devnet | Mainnet |
|---|---|---|
| API | `https://devnet.multihopper.com/api/v1` | `https://multihopper.com/api/v1` |
| RPC | `https://api.devnet.solana.com` | `https://api.mainnet-beta.solana.com` |

Prize eligibility for the bounty requires **≥ $100k production (mainnet) volume** through an integrated app; HopperPay is built so switching environments is a two-constant change (plus swapping the test key for a live key issued by the MultiHopper team).

## Stack

- Single `index.html` — vanilla JS (ES module), no framework, no bundler.
- [`@solana/web3.js`](https://github.com/solana-labs/solana-web3.js) v1.95 via CDN for transaction types and signing.
- MultiHopper REST API (REST + `Idempotency-Key` on every mutation) and raw Solana JSON-RPC.

## License

MIT