# Option Replay

Option Replay is a Go-based options strategy backtesting engine.

It enables:
- Structured multi-leg options strategies
- Deterministic entry scheduling
- Rule-based exits
- Backtesting using historical market data
- JSON and CSV trade exports

---

## Quick Start

```bash
go mod download
export POLYGON_API_KEY=your_key
go run ./cmd/option-replay -config config.json
