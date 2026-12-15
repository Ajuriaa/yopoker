# Yopoker

A local multiplayer Texas Hold'em app. The table runs on a TV connected to a laptop, each player sees only their own cards on their phone, and the dealer runs the game from theirs. No internet needed, only a local WiFi network. The interface is in Spanish.

![The table on the TV](docs/yopoker-tv.png)

| Player phone | Dealer phone |
|---|---|
| <img src="docs/yopoker-player.png" width="260"> | <img src="docs/yopoker-dealer.png" width="260"> |

**Stack:** Node.js, WebSockets, vanilla JavaScript.

## Features

- No-Limit Texas Hold'em for up to 8 players. The server handles turns, blinds, minimum raises, all-ins and side pots, and decides the winner
- Private cards: each phone receives only its own 2 cards, revealed by press and hold
- Actions: fold, check, call and raise, with shortcuts for minimum, half pot, pot and all-in
- Turn timer (60 s by default) and optional auto-deal between hands
- Dealer tools: act for an absent player, cancel a hand and refund chips, rebuys
- Table state saved to disk: a restart resumes where it left off

## Getting started

```bash
npm install
npm start
```

| Screen | Device | How |
|---|---|---|
| TV | Laptop connected to the TV | Opens automatically at `http://localhost:3100/tv` |
| Dealer | Your phone | Scan the QR code printed in the terminal (it carries the dealer key) |
| Players (up to 8) | Each player's phone | Scan the QR code on the TV and enter a name |

All devices must be on the same WiFi as the laptop.

## Troubleshooting

| Problem | Fix |
|---|---|
| A player stepped away or their phone died | Dealer → check/fold for them, or remove them |
| Something went wrong in a hand | Dealer → Cancel hand (refunds chips) |
| A phone locked | Unlock it, it reconnects with the same cards |
| Terminal closed | Run `npm start` again, the table resumes |
| A player ran out of chips | Dealer → player menu → Rebuy |

## Tests

```bash
npm test
```

Includes a simulation of 3,000 random hands that checks chips are never created or lost.
