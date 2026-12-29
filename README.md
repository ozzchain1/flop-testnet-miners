# Outcrop — FLOP Testnet Miner Directory

Public FLOP Testnet inference endpoints operated by Outcrop (`*.flop.outcrop.vc`).

- **Live Picker:** `https://m1.flop.outcrop.vc/api/pick` (`?model=qwen/qwen3-14b&flop=10`)
- **Live Miner List:** `https://m1.flop.outcrop.vc/api/miners`
- **Signed-Offer Indexer:** `export FLOP_INDEXER_URL=https://m1.flop.outcrop.vc`
- **Portal / Wallet Lookup:** <https://m1.flop.outcrop.vc>
- **Outcrop Compute (Models, Mining Benchmarks & Leaderboard):** <https://broker.outcrop.vc> ([Models](https://broker.outcrop.vc/models/) · [GPU Mining](https://broker.outcrop.vc/mining/) · [Leaderboard](https://broker.outcrop.vc/leaderboard/))

> Wallets under common control with Outcrop must not route sessions to these endpoints.

## Quick Session (`--via auto`)

```bash
PICK=$(curl -fsS "https://m1.flop.outcrop.vc/api/pick")
echo "$PICK" | jq -r .command
```
