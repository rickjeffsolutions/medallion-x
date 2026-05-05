# MedallionX
> Bloomberg Terminal for taxi medallion portfolio managers who refuse to give up.

MedallionX is a real-time valuation, transfer-tracking, and distressed-loan management platform for the credit unions and community banks still holding depreciated taxicab medallion paper on their books. It pulls live auction data, rideshare saturation metrics, and municipal licensing records to generate mark-to-market valuations that regulators will accept without a six-month argument. If you're sitting on $40M in medallion exposure and marking it at 2014 prices, this software will end that fiction for you.

## Features
- Real-time mark-to-market valuations backed by live auction comps and city licensing feeds
- Distressed loan scoring engine calibrated against 14,000+ historical medallion transfer records
- Direct integration with NCUA and FDIC examination report templates
- Transfer chain reconstruction across borough and city boundaries — full provenance, no gaps
- Rideshare saturation overlays that actually account for TNC fleet density, not just app downloads

## Supported Integrations
Medallion Financial API, NYC TLC Open Data, MuniLedger, RideMetrix, Salesforce Financial Services Cloud, S&P Global Market Intelligence, PortfolioAxis, NCUA Call Report Gateway, VaultBase, ChainTitle, CoreLogic Collateral360, Bloomberg Data License

## Architecture
MedallionX is built on a microservices architecture with each valuation domain — auction ingestion, TNC saturation, regulatory export — running as an independently deployable service behind an internal gRPC mesh. Auction and transfer data lands in MongoDB for flexible document modeling across wildly inconsistent municipal record formats. Redis handles long-term historical valuation snapshots so time-series queries don't murder the primary store. The frontend is a Next.js dashboard that connects to a thin Node aggregation layer, and the whole thing deploys to a single hardened VPS because Kubernetes is not a personality.

## Status
> 🟢 Production. Actively maintained.

## License
Proprietary. All rights reserved.