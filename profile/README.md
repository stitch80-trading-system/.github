# Trading signal system

> [!WARNING]
> **Portfolio project. Not for real trading.**
> This is a trading system built as a systems-engineering example. It is not financial advice
> and must not be used to trade real money. The strategy it implements was reviewed and
> **failed** its own pre-registered test. The system only generates signals; it contains no
> order-execution code.

An event-driven market-data and signal pipeline, built end to end by one engineer: exchange
feeds into Kafka, a Kotlin / Kafka Streams engine that computes indicators and signals,
TimescaleDB, a Python trade simulator, a Next.js chart viewer and Telegram delivery.

The strategy it runs has no demonstrated edge. The project found that out itself, with a
pre-registered experiment on every Binance USDT perpetual including the delisted ones, and
stopped. [The case study](https://github.com/stitch80-trading-system/docs/blob/main/case-study-ema-wave-stop.md)
tells that story; it is the best place to start.

## Architecture

```mermaid
flowchart LR
    EX["Binance, Hyperliquid,<br/>Yahoo Finance"] --> IN["Producers and<br/>historical loaders"]
    IN --> K[["Kafka<br/>raw, hist and proxy klines"]]
    K --> ENG["Signal engine<br/>Kotlin, Kafka Streams"]
    REG[("Instrument registry")] -.-> ENG
    ENG --> OUT[["Kafka<br/>enriched klines, signals"]]
    OUT --> TS[("TimescaleDB")]
    OUT --> NS["Notification service"] --> TG["Telegram"]
    TS --> BA["Backtest analyzer<br/>Python"]
    TS --> FE["Chart viewer<br/>Next.js"]
```

Full diagrams: [architecture-diagrams.md](https://github.com/stitch80-trading-system/docs/blob/main/architecture-diagrams.md).

## What to look at

| If you care about | Look at |
|---|---|
| Stream processing design and testing | [trading-data-processing-core](https://github.com/stitch80-trading-system/trading-data-processing-core): the Kafka Streams topology, its state stores, and a golden-file test that pins the full signal set |
| Specifying behaviour before coding it | [EXECUTION_MODEL.md](https://github.com/stitch80-trading-system/backtest-analyzer/blob/develop/ema_wave/EXECUTION_MODEL.md): the execution rules the simulators are specified against, and the test suite built on them (the review found the sweep path does not apply all of its data guards) |
| Architecture decisions | [ADR 0001](https://github.com/stitch80-trading-system/docs/blob/main/adr/0001-signal-engine-is-source-of-truth.md) (engine as source of truth) and [ADR 0002](https://github.com/stitch80-trading-system/docs/blob/main/adr/0002-instrument-registry-is-the-control-plane.md) (instrument registry as control plane) |
| Infrastructure | [devops](https://github.com/stitch80-trading-system/devops): Compose stacks, schema migrations, monitoring, operational scripts with database tests |
| Honest evaluation | [The go / no-go review](https://github.com/stitch80-trading-system/docs/blob/main/reports/2026-12-22-ema-wave-go-no-go-review.md) and [the experiment](https://github.com/stitch80-trading-system/backtest-analyzer/tree/develop/research/survivorship_free) with thresholds fixed before any result |
| How the work was planned | [The engineering log](https://github.com/stitch80-trading-system/docs/blob/main/plans/README.md): phase plans, designs and outcome handoffs, kept as written |

## Try it

The [demo stack](https://github.com/stitch80-trading-system/devops/tree/develop/demo) starts
the chart viewer over a small sample of pre-computed data with one Docker Compose command.

## Repositories

| Repository | Stack | Role |
|---|---|---|
| [trading-data-processing-core](https://github.com/stitch80-trading-system/trading-data-processing-core) | Kotlin, Kafka Streams | Signal engine: indicators, signals, stop-loss levels |
| [backtest-analyzer](https://github.com/stitch80-trading-system/backtest-analyzer) | Python | Trade simulator, sweep, selection, portfolio analysis, research |
| [trading-frontend](https://github.com/stitch80-trading-system/trading-frontend) | TypeScript, Next.js | Read-only chart and backtest viewer |
| [devops](https://github.com/stitch80-trading-system/devops) | Docker Compose, SQL, Python | Stacks, schema, monitoring, registry scripts, demo |
| [docs](https://github.com/stitch80-trading-system/docs) | Markdown | Architecture, decisions, engineering log, reports |
| [binance-kafka-producer](https://github.com/stitch80-trading-system/binance-kafka-producer) | Kotlin | Real-time Binance market data into Kafka |
| [hyperliquid-kafka-producer](https://github.com/stitch80-trading-system/hyperliquid-kafka-producer) | Kotlin | Real-time Hyperliquid market data into Kafka |
| [binance-historical-data-loader](https://github.com/stitch80-trading-system/binance-historical-data-loader) | Kotlin, Spring WebFlux | Backfills Binance klines |
| [hyperliquid-historical-data-loader](https://github.com/stitch80-trading-system/hyperliquid-historical-data-loader) | Kotlin, Spring WebFlux | Backfills Hyperliquid klines |
| [notification-service](https://github.com/stitch80-trading-system/notification-service) | Kotlin | Telegram signal delivery and subscriber management |
| [data-downloader](https://github.com/stitch80-trading-system/data-downloader) | Python | Yahoo Finance daily bars to CSV and Kafka |

Much of the code was written with AI coding agents under the author's direction, design and
review; the engineering log shows that process as it happened.
