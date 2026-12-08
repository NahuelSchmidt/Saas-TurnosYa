<div align="center">

# TurnosYa (early version of Turnify)

Multi-business appointment booking platform. This repo is the first version of what became Turnify.

<a href="https://www.turnify.pro/"><img src="https://img.shields.io/badge/Live_demo-111111?style=for-the-badge&logo=vercel&logoColor=white" alt="Live demo"/></a> <img src="https://img.shields.io/badge/Next.js-111111?style=for-the-badge&logo=nextdotjs&logoColor=white" alt="Next.js"/> <img src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript"/> <img src="https://img.shields.io/badge/Firebase-DD2C00?style=for-the-badge&logo=firebase&logoColor=white" alt="Firebase"/> <img src="https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white" alt="Tailwind CSS"/> 

<img src="docs/preview.jpg" alt="TurnosYa (early version of Turnify) preview" width="820"/>

</div>

## About

Every business gets its own booking link. Clients pick a service, a professional and a free slot; the business manages its schedule from a dashboard. The product evolved into [Turnify](https://www.turnify.pro/) (screenshot above), now with Mercado Pago deposits and WhatsApp confirmations and reminders.

## Features

- **Multi-tenant:** each business has its own ID and public booking link
- **Services:** name, price and duration
- **Professionals:** team members and their availability
- **Real-time booking** based on actual availability
- **Dashboard:** schedule, stats and business settings
- **Super admin** panel for the platform

## Tech stack

- Next.js 15 (App Router) + TypeScript
- Firebase: Firestore, Auth, security rules
- Tailwind CSS + shadcn/ui

## Getting started

```bash
npm install
npm run dev   # http://localhost:9002
```

## Author

Built by **Nahuel Schmidt**, full-stack developer · [Portfolio](https://portfolio-nahuelschmidt.vercel.app/) · [LinkedIn](https://www.linkedin.com/in/nahuel-schmidt-a248a426a/)
