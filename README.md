# 2026 Archive — Diaz

A personal archive of 2026, built for the [DEV New Year Challenge: Build Your 2026 Archive](https://dev.to/challenges/new-year-2026-12-30).

I live in a small village in West Java, Indonesia. No PC, no home WiFi — two phones, a mobile hotspot, and an AI agent I work with every day. This single-page site is the year in entries: a Pi ecosystem shop app, hackathon builds, a Solana due-diligence agent, first steps in bug bounty, a first X Article, and the ordinary life underneath all of it.

## The Solana corner

The page reads my public Solana wallet live from the chain in the visitor's browser — `getBalance` and `getSignaturesForAddress` over JSON-RPC against a public mainnet endpoint. No backend, no API key. The address is public; the keys never left my phone.

## Run it

It is one static HTML file. Open `index.html`, or serve the folder with any static host.

## License

MIT
