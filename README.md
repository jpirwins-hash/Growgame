# GreenCare Tycoon

> A professional mobile-first medicinal cannabis cultivation and dispensary business simulator built with Phaser 3.

![Version](https://img.shields.io/badge/version-0.9.0--beta-green)
![Phaser](https://img.shields.io/badge/Phaser-3.60-blue)
![Platform](https://img.shields.io/badge/platform-Android%20%7C%20Browser-brightgreen)

---

## About

Start with a tiny licensed grow operation and expand into a massive cultivation and dispensary empire.

**Tone:** Realistic • Strategic • Relaxing • Rewarding • Addictive

---

## Features

- **5-stage plant growth** (Seed → Seedling → Vegetative → Flowering → Harvest)
- **Full environment control** — temperature, humidity, light cycles
- **Plant health system** — water, nutrients, disease, pests, mold
- **Quality grading** — D through SS grades affecting sell price
- **8 unique strains** with different rarities, effects, and genetics
- **Strain breeding** to create custom hybrids
- **Dynamic economy** with market price fluctuations
- **Supply contracts** with hospitals and dispensaries
- **Daily expenses** — electricity, water, wages, taxes, licensing
- **Financial analytics** with profit/loss charts
- **50 levels** with XP from every action
- **10-node research tree** unlocking automation, hydroponics, AI monitoring
- **15 achievements** with XP rewards
- **Prestige system** for long-term replayability
- **5 employee types** with morale, fatigue, and skill progression
- **Random events** — pest outbreaks, investor offers, market crashes
- **AI competitor** companies with market share simulation
- **In-game encyclopedia** with strain database and mechanics guide
- **Daily login rewards** with streak bonuses
- **3-slot save system** with auto-save every 60 seconds
- **Offline progress** — up to 8 hours calculated on return
- **Monetization hooks** — premium currency, ads, IAP, battle pass (stubs)

---

## Quick Start

### Browser (Instant)
```bash
# Just open index.html in any browser, OR:
npm install && npm start
# Opens at http://localhost:3000
```

### Replit
1. Upload all files
2. Run command: `npx serve . -p 3000`
3. Click Run

### Android APK
See [`docs/android-export.md`](docs/android-export.md)

```bash
npm install
npx cap add android
npx cap sync android
npx cap open android
# Build > Build APK in Android Studio
```

---

## Project Structure

```
src/
├── core/          # Constants, EventBus, SaveManager, AudioManager
├── managers/      # Economy, Plants, Genetics, Employees, Research...
├── ui/            # Shared Phaser drawing utilities
├── systems/       # Particles, Monetization, News, AI Competitors
└── scenes/        # 15 Phaser scenes
```

## Gameplay Loop

```
Buy Seeds → Plant → Care (Water/Feed/Environment) → Harvest
    ↓
Process → Sell (Retail/Wholesale/Contract) → Earn Cash
    ↓
Upgrade Rooms → Research Tech → Hire Staff → Breed Strains
    ↓
Expand Empire → Level Up → Prestige → Repeat
```

## Tech Stack

| Technology | Purpose |
|---|---|
| Phaser 3.60 | Game engine |
| Vanilla JS ES6+ | All game logic |
| LocalStorage | Save system |
| Capacitor 5 | Android/iOS export |
| Google Fonts | Rajdhani + Exo 2 |

---

© 2024 GreenCare Studios — MIT License
