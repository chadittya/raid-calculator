# ⚔️ Raid Loot Share Calculator

A lightweight, single-file web app for fairly distributing raid earnings among party members — including stamp contributor bonuses.

> 🐉 Built for **Dragon Nest / Dragon Nest Classic** raid groups. If your game uses a similar stamp-based trading hall system, you're welcome to use this too!

[![Live Demo](https://img.shields.io/badge/Live%20Demo-GitHub%20Pages-blue?style=flat-square)](https://chadittya.github.io/raid-calculator/)
[![License](https://img.shields.io/badge/License-MIT-green?style=flat-square)](#license)
![No Dependencies](https://img.shields.io/badge/Dependencies-None-brightgreen?style=flat-square)
![Single File](https://img.shields.io/badge/Build-Single%20File-orange?style=flat-square)

---

## 📖 Overview

After a Dragon Nest raid, distributing loot fairly can get complicated — especially when some players contribute stamps to list items on the Trading Hall. This tool automates the entire calculation in a clean, step-by-step interface.

**No backend. No database. No installation. Just open and use.**

> 💡 **For other games:** The core logic — sell items, deduct stamp/listing costs, split the net pool, reimburse stampers — is generic enough to work for any game with a similar trading system. Feel free to fork and adapt it.

---

## ✨ Features

- **Step-by-step flow** — guided UI across 4 clear steps
- **Dynamic party size** — supports 1 to 8 players per raid
- **Multiple drop items** — add as many items as dropped
- **Stamp contributor bonuses** — players who stamp items receive their stamp cost back as a bonus on top of their base share
- **Live payout breakdown** — full summary showing deductions, net pool, base share, and individual totals
- **Zero dependencies** — pure HTML, CSS, and vanilla JavaScript
- **No data stored** — everything stays in-memory, nothing leaves the browser

---

## 🧮 Calculation Logic

```
Total Sold        = sum of all item sold prices
Stamp Deduction   = total stamps used × stamp price per stamp
Net Pool          = Total Sold − Stamp Deduction
Base Share        = Net Pool ÷ number of players

Player Payout     = Base Share + (player's stamps × stamp price per stamp)
```

### Example

| Input                    | Value |
| ------------------------ | ----- |
| Players                  | 8     |
| Item A sold              | 500G  |
| Item B sold              | 2000G |
| Stamp price              | 3G    |
| Player 1 stamps (Item A) | 3     |
| Player 2 stamps (Item B) | 20    |

```
Total Sold      = 2500G
Stamp Deduction = 23 × 3G = 69G
Net Pool        = 2500G − 69G = 2431G
Base Share      = 2431G ÷ 8 = 303.875G

Player 1 payout = 303.875 + (3 × 3)  = 312.875G
Player 2 payout = 303.875 + (20 × 3) = 363.875G
Others          = 303.875G each
```

---

## 🚀 Usage

### Option A — GitHub Pages (recommended)

Visit the live deployment link at the top of this README.

### Option B — Run locally

No build step required. Just open the file in any browser:

```bash
git clone https://github.com/chadittya/raid-calculator.git
cd raid-calculator
open index.html        # macOS
start index.html       # Windows
xdg-open index.html    # Linux
```

---

## 🗺️ App Flow

```
Step I   →  Add party members (1–8) and set stamp price per stamp
Step II  →  Add dropped items and their sold prices
Step III →  Assign stamp contributors per item
Step IV  →  View full payout breakdown per player
```

---

## 🛠️ Tech Stack

| Layer   | Technology                              |
| ------- | --------------------------------------- |
| Markup  | HTML5                                   |
| Styling | CSS3 (custom properties, grid, flexbox) |
| Logic   | Vanilla JavaScript (ES6+)               |
| Fonts   | Google Fonts — Cinzel, Rajdhani         |
| Hosting | GitHub Pages                            |

---

## 📁 Project Structure

```
raid-calculator/
└── index.html      # Entire app — markup, styles, and logic in one file
```

---

## 🤝 Contributing

Contributions are welcome. To propose a change:

1. Fork this repository
2. Create a feature branch (`git checkout -b feature/your-feature`)
3. Commit your changes (`git commit -m 'Add your feature'`)
4. Push to the branch (`git push origin feature/your-feature`)
5. Open a Pull Request

---

## 📄 License

This project is licensed under the [MIT License](LICENSE).

---

> Built for **Dragon Nest / Dragon Nest Classic** raid groups who value fair and transparent loot distribution. Similar stamp-based systems in other games? You're welcome to use and adapt this freely.
