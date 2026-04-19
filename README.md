# ArbChain — Arbitrum Layer 2 Explorer

> A 4-page Web3 educational website built for the **Arbitrum Builder Pods** program by LamprosDAO.

A cohesive, interactive website explaining Arbitrum and core Web3 concepts through live data, visual comparisons, and hands-on blockchain simulation.

---

## Pages

| Page | File | Description |
|------|------|-------------|
| **Home / Landing** | `index.html` | Arbitrum/Layer 2 themed landing page with hero, L2 problem explanation, what Arbitrum is, real-world benefit comparison table, and feature cards |
| **Concepts** | `concepts.html` | Visual side-by-side comparison cards for: Web2 vs Web3, Ethereum vs Bitcoin, Public Key vs Private Key, Blockchain vs Traditional Database |
| **Live Prices** | `prices.html` | Real-time crypto dashboard fetching ETH, BTC, SOL, MATIC, ARB from CoinGecko API with 24h change indicators, auto-refresh, and error fallback |
| **Block Simulator** | `simulator.html` | Interactive 2-block mining simulator using real SHA-256 (Web Crypto API). Demonstrates proof-of-work, nonces, and chain immutability — tampering Block 1 invalidates Block 2 |

---

## Tech Stack

- **HTML5** — semantic structure, no frameworks
- **CSS3** — custom properties, grid, flexbox, animations, glassmorphism
- **Vanilla JavaScript** — fetch API, Web Crypto API (SHA-256), DOM manipulation
- **Google Fonts** — Orbitron, Rajdhani, Share Tech Mono
- **CoinGecko API** — free, no API key required

---

## Running Locally

### Option 1 — Open directly (simplest)
```bash
# Clone the repo
git clone https://github.com/YOUR_USERNAME/arbchain.git
cd arbchain

# Open index.html in your browser
open index.html        # macOS
start index.html       # Windows
xdg-open index.html    # Linux
```

> **Note:** The Live Prices page fetches from CoinGecko. For best results, use a local server (below) to avoid any CORS issues.

### Option 2 — Local server (recommended for prices page)
```bash
# Using Python (built-in)
python3 -m http.server 8080
# Then open: http://localhost:8080

# Using Node.js (npx)
npx serve .
# Then open the URL shown

# Using VS Code
# Install "Live Server" extension → right-click index.html → Open with Live Server
```

---

## Project Structure

```
arbchain/
├── index.html        # Page 1: Home / Landing (Arbitrum theme)
├── concepts.html     # Page 2: Web3 concept comparison cards
├── prices.html       # Page 3: Live crypto price dashboard
├── simulator.html    # Page 4: Block mining simulator
├── style.css         # Shared styles for all pages
└── README.md
```

---

## Features Implemented

- ✅ Responsive navigation with active page highlighting
- ✅ Consistent dark cyberpunk design (Orbitron + Rajdhani + Share Tech Mono)
- ✅ Arbitrum theme: Why L2, What is Arbitrum, Real-world benefit table
- ✅ 4 comparison cards with side-by-side layout (concepts page)
- ✅ Live CoinGecko API fetch (ETH, BTC, SOL, MATIC, ARB)
- ✅ Green ▲ / Red ▼ 24h price change indicators
- ✅ Manual refresh + auto-refresh (60s) + demo fallback on API error
- ✅ SHA-256 proof-of-work mining (Web Crypto API — no libraries)
- ✅ 2-block chain with immutability demonstration
- ✅ Tamper Block 1 → Block 2 auto-invalidates
- ✅ Mining log, nonce counter, time tracking
- ✅ Mobile responsive (all pages)
- ✅ CSS animations: glow, float, fade-in, shimmer, shake

---

## Known Issues / Future Improvements

- CoinGecko free API has rate limits (~10 req/min); fallback demo data shown when rate-limited
- Block simulator difficulty is set to `00` prefix for demonstration speed; real Bitcoin uses 19+ leading zeros
- Could add: more coins with search bar, historical price charts, longer blockchain with 5+ blocks, difficulty adjustment slider

---

## Screenshots

> *(Add screenshots of each page here — one per page, four total)*

---

**Built by:** Rudra  
**Program:** Arbitrum Builder Pods — LamprosDAO  
**Assignment:** Build a 4-page Web3 website (Arbitrum / Layer 2 theme)
