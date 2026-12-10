# Hi, I'm Saulo

I build and run trading products for on-chain markets, deep in Hyperliquid, Polymarket and launchpad trading. My main project is Ktrade, a multichain web trading terminal I took from idea to live trading on my own: market discovery, signals, wallet tracking and one-tap execution. Alongside it I built an on-chain intelligence stack for fund tracing across bridges and intents and coordinated-wallet detection. I'm also heavily into automated trading and AI agents. Before crypto, 13 years running business development and a P&L.

I'm not a software engineer by training. I build with AI-assisted tools (Claude Code, Cursor) and ship what I need as a trader.

Dubai, UAE (GMT+4) · Open to product and on-chain intelligence roles

---

### What I'm building now

**[Ktrade](https://github.com/Kowalskk/ktrade-showcase)** · multichain web trading terminal · live

Ktrade started as a tool to act on an edge I built over time: seeing new chains, wallets and launches early. It grew out of separate tools I made over months, all sharing one hub for data and wallet labels.

The terminal has market discovery, token pages with charts and trades, a portfolio, an entity view and a live alert feed. It is one web app for many chains, with a chain selector and its own engine per chain: live trading on Elysium, new chains in testnet and pre-launch monitoring. I built custom tools into it: bundle detection that draws a wallet graph per token, an X tracker and a live wallet tracker. Every order is simulated on-chain before it is sent, with spending caps, a kill switch and a closed list of venues.

![Ktrade Pulse](https://raw.githubusercontent.com/Kowalskk/ktrade-showcase/main/img/pulse.png)

The code is private because it holds wallet custody. A read-only guest demo is available on request.

---

### Products

| Product | What it does | Status |
|---|---|---|
| **[Ktrade](https://github.com/Kowalskk/ktrade-showcase)** | Web trading terminal: discovery, signals, wallet tracking, live execution | Live |
| **[Markets Portfolio](https://portfolio.ktradeapp.xyz)** | Live portfolio per entity across HyperCore, HyperEVM and Elysium, a global feed of how tracked entities are positioned, and lists of traders with large perps open in apps like pump.fun and FOMO | Live demo (read-only), in development |
| **Trading Bot** | Multichain Telegram bot to trade early markets and new venues | Live, private |
| **[OpenInterest](https://openinterest.vercel.app/markets)** | Open interest, funding and turnover across 1,280+ perp markets on 9 DEXs | Live |
| **[KNTQ Dashboard](https://saulo-build.vercel.app/kntq)** | Tracks KNTQ buybacks, burns and supply from on-chain data, with flow charts | In development |
| **Funding Radar** | Funding and order book cost across 12 perp exchanges, for hedged airdrop farming | Monitor live, executor in design |
| **Watch Hub** | Watches exchange listings, launchpads, contract changes, websites and X accounts | Live 24/7, private |
| **Cross-Chain Watcher** | Flags bridged tokens trading away from their origin price | Live 24/7, private |
| **Alert Feeds** | Launch, listing, unlock and smart-money alerts for trader groups | Live 24/7, private |
| **On-Chain Intelligence** | Traces funds through exchanges, bridges, intents and mixers, groups coordinated wallets, fingerprints bot contracts and writes case reports | Live, private |

Earlier work: [ProphetLabs](https://prophetlabs.vercel.app/) (prediction-market comparison, paused), [Prophet Strategies](https://github.com/Kowalskk/prophet_strategies) and [Solarized](https://github.com/Kowalskk/Solarized).

---

### How I work

- I build what I need as a trader. Most of these started because the tool I wanted didn't exist.
- I ship in phases: read-only first, then paper trading, then real money with limits.
- I write down what the chain proves and what I'm inferring, and keep the two apart.

### Elsewhere

[Portfolio](https://saulo-build.vercel.app) · [CV (PDF)](https://saulo-build.vercel.app/assets/Saulo_Torrado_CV.pdf) · [X @K0walskixd](https://x.com/K0walskixd) · [Telegram @kowalski659](https://t.me/kowalski659) · saulotorrado@gmail.com
