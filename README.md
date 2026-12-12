# Digital Loyalty Wallet for Retail Shops

> **Status:** working and tested, no pilot customers yet · **Code:** private (possible commercial project), happy to show it in an interview

A digital loyalty card in the iPhone Wallet for small shops. Customers add the shop's card to Apple Wallet once, then shops can track loyalty points and send promotions straight to the card, with no extra app to install.

<p align="center">
  <img src="./docs/screenshots.png" alt="Shop dashboard, loyalty card in Apple Wallet, live points update and promotion notification" width="900" />
</p>

<sub>Demo shop with fictional branding.</sub>

## Features
- **Shop dashboard (web):** shops scan a customer's card to add a stamp and show a sign-up QR for new customers
- **Loyalty card as an Apple Wallet pass:** customers add it by scanning the QR, no app needed
- **Live updates:** points and the "buy X more" progress update on the card right after a scan
- **Promotions:** shops push offers that appear as a lock-screen notification

## Architecture
```
Shop dashboard  ──▶  Java backend  ──▶  Apple Wallet APIs (pass creation, updates, push)  ──▶  customer's iPhone
```

## Tech
Java (client-server backend) · Apple Wallet / PassKit APIs

Built on my own, April to September 2026.
