# ArbChain - Arbitrum Layer 2 Explorer

Modern 4-page Web3 educational website built for the Arbitrum Builder Pods program.

ArbChain teaches core blockchain ideas with interactive UI, live crypto market data, and a hands-on proof-of-work simulator.

## Live Project Overview

- `Home`: Why Layer 2 is needed + how Arbitrum helps
- `Concepts`: Visual comparisons of important Web3 fundamentals
- `Live Prices`: Real-time prices for major cryptocurrencies
- `Block Simulator`: Mine blocks and see blockchain immutability in action

## Visual Site Map

```mermaid
flowchart LR
    A[index.html<br/>Home] --> B[concepts.html<br/>Web3 Concepts]
    A --> C[prices.html<br/>Live Prices]
    A --> D[simulator.html<br/>Block Simulator]
    B --> A
    C --> A
    D --> A
```

## Feature Highlights

### Core Experience
- Responsive multi-page navigation
- Consistent cyberpunk UI theme across all screens
- Smooth animations and modern gradient styling
- Mobile-friendly layout on all pages

### Educational Content
- Web2 vs Web3 comparison
- Ethereum vs Bitcoin comparison
- Public key vs Private key explanation
- Blockchain vs Traditional database overview

### Live Data Dashboard
- CoinGecko API integration (no API key required)
- Live prices for `ETH`, `BTC`, `SOL`, `MATIC`, `ARB`
- 24h change indicators (up/down)
- Manual refresh and periodic auto-refresh
- Graceful fallback data when API fails or is rate-limited

### Blockchain Simulation
- Real SHA-256 hashing via Web Crypto API
- Nonce-based mining demonstration
- Two-block chain validity logic
- Tamper Block 1 -> Block 2 becomes invalid
- Mining logs and time/nonce feedback

## Website Pages

| Page | File | What user sees |
|---|---|---|
| Home | `index.html` | Hero section, Layer 2 problem, Arbitrum explanation, benefits |
| Concepts | `concepts.html` | Side-by-side educational concept cards |
| Live Prices | `prices.html` | Real-time crypto dashboard with API data |
| Block Simulator | `simulator.html` | Interactive proof-of-work mini blockchain |

## Tech Stack

- HTML5
- CSS3 (Grid, Flexbox, custom properties, animations)
- Vanilla JavaScript
- Web Crypto API (`SHA-256`)
- CoinGecko Public API
- Google Fonts (`Orbitron`, `Rajdhani`, `Share Tech Mono`)

## Project Structure

```text
web3-site/
|- index.html
|- concepts.html
|- prices.html
|- simulator.html
|- style.css
`- README.md
```

## Getting Started

### 1) Clone repository

```bash
git clone https://github.com/RudraMonpara/web3-site.git
cd web3-site
```

### 2) Run locally

Open directly:

```bash
start index.html
```

Or run with a local server (recommended):

```bash
python -m http.server 8080
```

Then visit:

```text
http://localhost:8080
```

## Screenshots

<p align="center">
  <img src="assets/screenshots/home.png" alt="Home Page" width="49%" />
  <img src="assets/screenshots/concepts.png" alt="Concepts Page" width="49%" />
</p>
<p align="center">
  <img src="assets/screenshots/prices.png" alt="Live Prices Page" width="49%" />
  <img src="assets/screenshots/simulator.png" alt="Block Simulator Page" width="49%" />
</p>

Optional extra (Home section):

`assets/screenshots/home-section.png`

## Why This Project Stands Out

- Combines theory + interactive practice in one website
- Uses live external data instead of static demo values only
- Demonstrates blockchain immutability visually, not just textually
- Clean architecture with zero framework dependency

## Known Limitations

- CoinGecko free tier has rate limits
- Mining difficulty is intentionally low for quick demos

## Future Improvements

- Add chart history for each coin
- Add search/filter in price dashboard
- Expand simulator to 5+ block chain
- Add adjustable mining difficulty slider

## Author

**Rudra**  
Arbitrum Builder Pods - LamprosDAO
