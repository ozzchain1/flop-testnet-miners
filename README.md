# FLOP Testnet Infrastructure & Calibrated GPU Directory (Operated by Outcrop)

Institutional FLOP Testnet infrastructure **operated by Outcrop**: dedicated single-tenant bare-metal validator observer (`val1.flop.outcrop.vc`), multi-region archive RPC nodes, a public on-chain **Voucher Rank Inspector**, and **14 calibrated GPU inference workers** (`NVIDIA L40S / RTX A6000 48 GB` & `RTX 3090 24 GB`, `16k–40k` context) serving `qwen/qwen3-32b-fp8` (`66 Gn/tok`), `qwen/qwen2.5-14b-instruct` (`30 Gn/tok`), `qwen/qwen3-14b` (`30 Gn/tok`), `qwen/qwen2.5-coder-7b-instruct` (`16 Gn/tok`), and `qwen/qwen3-4b`.

- **Web Portal — Live Voucher Rank Inspector & Directory (EN / 中文):** <https://m1.flop.outcrop.vc>
- **Live Endpoint Picker JSON:** `https://m1.flop.outcrop.vc/api/pick?flop=15.0`
- **Live Machine-Readable Directory:** [`miners.json`](miners.json) and `https://m1.flop.outcrop.vc/live`
- **Native SDK Signed-Offer Indexer (`--via auto` / `--via offer`):** `export FLOP_INDEXER_URL=https://m1.flop.outcrop.vc`
- **Plain-Text Endpoint Guide:** `https://m1.flop.outcrop.vc/llms.txt`

> **Campaign & Attribution Notice:** All endpoints listed here are **operated by Outcrop**. Per FLOP Testnet rules, wallets under common control with Outcrop must **not** route sessions to these miners. Testnet `Agent` vouchers record eligible external inference spend and unlock `3:1` with usage on mainnet under separate campaign terms (see [FLOP documentation](https://docs.flop.network)).

---

## Dedicated Bare-Metal Validator & Protocol Telemetry

- **Validator Onboarding Candidate ([`flop-labs/network#2072`](https://github.com/flop-labs/network/issues/2072)):** `val1.flop.outcrop.vc` — dedicated single-tenant **Cherry Servers (`AS16125`)** bare-metal host (`AMD Ryzen 9700X`, NVMe RAID, dedicated `1 Gbps` port), physically isolated from all GPU miner workloads, running `ghcr.io/flop-labs/flop-core/node-testnet:v0.1.577` (`validator-public-testnet-0.5.0-testnet.4`, `1.1.0-4dd8afa11b2`) in keyless observer mode and ready for `validator join`.
- **Operator Quota & Multi-Region Scaling ([`flop-labs/network#2071`](https://github.com/flop-labs/network/issues/2071)):** Operator identity `5FWp72WXFcCLdhCMym3VbRvsjB7hXAGWrnL5ni8SgE9ZYjrq` across NA, EU, and APAC GPU regions.
- **Archive Telemetry & Runtime Research:**
  - [`flop-labs/network#2787`](https://github.com/flop-labs/network/issues/2787) — *Post-`1014047` `nextFeeMultiplier` runaway: archive root-cause telemetry & two `1014048` runtime options (`TargetedFeeAdjustment` + pre-dispatch `withdraw_fee` alignment).*

---

## Run a Cooperative Signed-Offer Session

Query `/api/pick` or `/live` first to select a currently `ready` endpoint and generate a single-session command:

### Option A — Live Endpoint Picker (`curl` + `jq`)

```bash
PICK=$(curl -fsS "https://m1.flop.outcrop.vc/api/pick?flop=15.0")
echo "$PICK" | jq '{admissible, id, model, endpoint, min_escrow_flop}'
echo "$PICK" | jq -r .command
```

### Option B — Node.js / NPX CLI (`--via auto`)

```bash
FLOP_INDEXER_URL=https://m1.flop.outcrop.vc npx -y @flop-labs/cli@0.11.0 \
  --network testnet --keystore ./agent.json --password-env FLOP_KEY_PASSWORD \
  session run --via auto \
  --miner 5FnvRFZfrVAyb4TcS6vy9tTLrmqrsHg8PqoYRxchyh6gkRC2 \
  --endpoint https://m1.flop.outcrop.vc \
  --model qwen/qwen3-14b \
  --max-flop 15.0 --max-tokens 256 --max-duration 1200 \
  --prompt "Summarize in 5 concise technical bullets how TOPLOC activation proofs and cooperative state channels verify decentralized GPU inference." --json
```

### Option C — Docker One-Liner (`--via auto`)

```bash
docker run --rm --network host -e FLOP_KEY_PASSWORD -e FLOP_INDEXER_URL=https://m1.flop.outcrop.vc \
  -v "$PWD/agent.json:/k/agent.json:ro" ghcr.io/flop-labs/flop-core/cli:stable \
  --network testnet --keystore /k/agent.json --password-env FLOP_KEY_PASSWORD \
  session run --via auto \
  --miner 5FnvRFZfrVAyb4TcS6vy9tTLrmqrsHg8PqoYRxchyh6gkRC2 \
  --endpoint https://m1.flop.outcrop.vc \
  --model qwen/qwen3-14b \
  --max-flop 15.0 --max-tokens 256 --max-duration 1200 \
  --prompt "Summarize in 5 concise technical bullets how TOPLOC activation proofs verify decentralized GPU inference." --json
```

---

## Calibrated GPU Workers Operated by Outcrop (`m1`–`m14`)

Live status (`ready` / `standby`, `minEscrowFlop`) and signed `flop-miner-endpoint-v1` advertisements are served at <https://m1.flop.outcrop.vc/live>.

| Miner ID | Model | Miner SS58 | HTTPS Endpoint | Signed Endpoint Ad |
| :--- | :--- | :--- | :--- | :--- |
| **`m1`** | **`qwen/qwen3-14b`** | `5FnvRFZfrVAyb4TcS6vy9tTLrmqrsHg8PqoYRxchyh6gkRC2` | `https://m1.flop.outcrop.vc` | [`/.well-known/flop-miner-endpoint.json`](https://m1.flop.outcrop.vc/.well-known/flop-miner-endpoint.json) |
| **`m2`** | **`qwen/qwen3-32b-fp8`** | `5GeGViUQS6auETEZsmFSWCbdFQ6kQsqgscjDLdrSDptmmGTu` | `https://m2.flop.outcrop.vc` | [`/.well-known/flop-miner-endpoint.json`](https://m2.flop.outcrop.vc/.well-known/flop-miner-endpoint.json) |
| **`m3`** | **`qwen/qwen3-14b`** | `5HJx1pjM31r498aqqgEune2KdpAab7yGs6SadcHnxwTFpmW5` | `https://m3.flop.outcrop.vc` | [`/.well-known/flop-miner-endpoint.json`](https://m3.flop.outcrop.vc/.well-known/flop-miner-endpoint.json) |
| **`m4`** | **`qwen/qwen2.5-14b-instruct`** | `5H4KCvVWZQzuhcWbfTyiAE3YREb2XH6CXms6vWYJEA9XnmGW` | `https://m4.flop.outcrop.vc` | [`/.well-known/flop-miner-endpoint.json`](https://m4.flop.outcrop.vc/.well-known/flop-miner-endpoint.json) |
| **`m5`** | **`qwen/qwen3-14b`** | `5CMTALmcubWJgTfnCQddSqgkurPb7ujgBqubQ2rdvKC7DZFo` | `https://m5.flop.outcrop.vc` | [`/.well-known/flop-miner-endpoint.json`](https://m5.flop.outcrop.vc/.well-known/flop-miner-endpoint.json) |
| **`m6`** | **`qwen/qwen3-14b`** | `5D8CHrs2eCXryq9BChJ6389vgNGvFiAS8Z2pY8SNLtmxmv7n` | `https://m6.flop.outcrop.vc` | [`/.well-known/flop-miner-endpoint.json`](https://m6.flop.outcrop.vc/.well-known/flop-miner-endpoint.json) |
| **`m7`** | **`qwen/qwen2.5-14b-instruct`** | `5HEVrSf7zKfopqdutZ6B73RjApCuUctF9LhmZNPk6qXAGvdq` | `https://m7.flop.outcrop.vc` | [`/.well-known/flop-miner-endpoint.json`](https://m7.flop.outcrop.vc/.well-known/flop-miner-endpoint.json) |
| **`m8`** | **`qwen/qwen2.5-14b-instruct`** | `5HEJknoWCvb7Tm6LdDn4ZqebFB4Zttj74bpapsPP6xpxEKRg` | `https://m8.flop.outcrop.vc` | [`/.well-known/flop-miner-endpoint.json`](https://m8.flop.outcrop.vc/.well-known/flop-miner-endpoint.json) |
| **`m9`** | **`qwen/qwen3-14b`** | `5DDK9GHFnvcVypcLQLn2YwV8JRUckmp5eCcg8dX8UdSTpmCr` | `https://m9.flop.outcrop.vc` | [`/.well-known/flop-miner-endpoint.json`](https://m9.flop.outcrop.vc/.well-known/flop-miner-endpoint.json) |
| **`m10`** | **`qwen/qwen2.5-14b-instruct`** | `5DtrqJkY7rQtvoMb9DhaYK7FMsQQua95L4MnTLgpofVSrinX` | `https://m10.flop.outcrop.vc` | [`/.well-known/flop-miner-endpoint.json`](https://m10.flop.outcrop.vc/.well-known/flop-miner-endpoint.json) |
| **`m11`** | **`qwen/qwen3-4b`** | `5F7DQ31C627QB65vyJ1tcXUdBU7dbbUbn7JkCmevaJx5auRz` | `https://m11.flop.outcrop.vc` | [`/.well-known/flop-miner-endpoint.json`](https://m11.flop.outcrop.vc/.well-known/flop-miner-endpoint.json) |
| **`m12`** | **`qwen/qwen2.5-coder-7b-instruct`** | `5E4xw2x6fDxDeHa66ztq1UP521jjhCZhXvb5ZaP5BBgiFTfj` | `https://m12.flop.outcrop.vc` | [`/.well-known/flop-miner-endpoint.json`](https://m12.flop.outcrop.vc/.well-known/flop-miner-endpoint.json) |
| **`m13`** | **`qwen/qwen3-4b`** | `5HjJiMb8UJKpvSKdR6wpUjhjYjnxS3af9tH2wZZaVuRbHxcC` | `https://m13.flop.outcrop.vc` | [`/.well-known/flop-miner-endpoint.json`](https://m13.flop.outcrop.vc/.well-known/flop-miner-endpoint.json) |
| **`m14`** | **`qwen/qwen2.5-coder-7b-instruct`** | `5CJRukrkSnPEXo1zrafCHvMQZRp5BuBLptLScdykZ2k5NzAA` | `https://m14.flop.outcrop.vc` | [`/.well-known/flop-miner-endpoint.json`](https://m14.flop.outcrop.vc/.well-known/flop-miner-endpoint.json) |
