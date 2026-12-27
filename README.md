# Mantis – Fintech Dashboard Demo App

**Mantis** is a **React Native + Expo (Web)** application built as a **demo-only fintech dashboard**.  
It simulates mobile financial operations such as payments, cable TV subscriptions, and balance management — but **no real financial transactions** occur.

## ⚠️ Important Notice
This app is for **demonstration purposes only**.  
All financial activities shown (e.g. account balance, transactions, or payments) are **mocked and simulated**.  
**Do not use this app for real financial operations.**

## Features
- Mobile-first fintech dashboard (Expo web build)
- Payment simulation (Cable TV, airtime, etc.)
- Dynamic provider list (e.g., DSTV, GOTV, Showmax)
- Custom styling (not Tailwind)
- Mock login with PIN-based access
- Organized folder structure with mock data under `/data/`

## Tech Stack
- **React Native (Expo Web)**
- **React Navigation (Stack + Bottom Tabs)**
- **Expo Vector Icons** for icons
- **Custom UI Components**
- **Deployed on Vercel**

---

## Project Structure
```text
mantis/
│
├── App.js
├── app.json
├── package.json
├── vercel.json
│
├── /components/ → Reusable UI elements
├── /screens/ → App screens (Dashboard, Payments, etc.)
├── /data/ → Mock data for users, transactions, etc.
├── /assets/ → Images, logos, and fonts
└── /navigation/ → Stack & Tab navigators
```

## License
This project is licensed under the MIT License.
See the LICENSE file for details.

## Authorship

- **Author:** Abiodun Ojo
- **Company:** PHENOMENAL SOFTWARES NIG. LTD (RC 9615166)
- **Website:** https://phenomenalproductions.com.ng
- **Date:** October 27, 2025
