# THE GRAND — VIP Baccarat R3F demo

## Requirements
- Node.js 18.18+ (Node 20 LTS recommended)
- npm

## Run
```bash
npm install
npm run dev
```
Open the local URL printed by Vite (usually http://localhost:5173).

## Production build
```bash
npm run build
npm run preview
```

## Included
- Emerald-green felt table with black/gold VIP trim
- Top-down 3D scene using React Three Fiber
- Player / Tie / Banker betting zones
- Animated card deal and reveal
- Baccarat point display (modulo 10)
- Demo chip selector, demo balance, and road-history panel
- Responsive web layout

## Important demo notes
This is a front-end visual prototype. It uses a local shuffled deck and a simplified demonstration deal flow. It is not a certified baccarat engine, does not connect to a server, and does not process real-money wagers. For production, move deck generation, dealing, settlement, and balance updates to a trusted server; use a cryptographically secure RNG, independent game audit, and jurisdiction-specific compliance review.
