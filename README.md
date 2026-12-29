# PaperTrades

A free, browser-only paper-trading MVP for trying familiar stock tickers with virtual money. No brokerage connection, account signup, external market-data feed, or JavaScript dependency is required.

## What it does

- Starts with $100,000 in virtual cash.
- Shows simulated prices for AAPL, MSFT, NVDA, VOO, JPM, and BRK.B.
- Supports simulated market and limit buy/sell orders, working-order cancellation, holdings, and unrealized profit/loss.
- Saves the practice account locally in the current browser. It is not synced to a server.
- Keeps the repository browser available at [`/explorer/`](explorer/).

Quotes update from an in-page random simulation. They are not real-time or executable market data. Orders never leave the browser. This educational demo is not investment advice, a broker, an investment adviser, or a claim of fiduciary or regulatory compliance. Do not enter personal or brokerage information.

## Run locally

Open `index.html` in a modern browser. No build step or package installation is required.

## Publish with GitHub Pages

In repository **Settings → Pages**, choose **Deploy from a branch**, select `main` and `/ (root)`, then save. The paper-trading page will be served from the repository root, with the repository explorer at `/explorer/`.

## Product feedback

This draft has no account system or visitor analytics. Share feedback through the repository's [issue tracker](https://github.com/rahimkickz-byte/loomamind-cloud/issues/new?title=Paper%20trading%20MVP%20feedback). To measure site usage, decide on privacy-conscious analytics and any required notice or consent before adding tracking.
