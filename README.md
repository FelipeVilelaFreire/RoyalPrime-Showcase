<p align="center">
  <img src="img/banner.png" alt="RoyalPrime: online store and admin for a premium meat boutique" width="100%">
</p>

<p align="center">
  <a href="https://royal-prime-club.vercel.app"><img src="https://img.shields.io/badge/live-royal--prime--club-e0a92b?style=for-the-badge&labelColor=100c09" alt="Live store"></a>
  <img src="https://img.shields.io/badge/status-in%20production-e0a92b?style=for-the-badge&labelColor=100c09" alt="Status">
  <img src="https://img.shields.io/badge/automated%20tests-570%2B-e0a92b?style=for-the-badge&labelColor=100c09" alt="Automated tests">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Django-092E20?style=flat-square&logo=django&logoColor=white" alt="Django">
  <img src="https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white" alt="Next.js">
  <img src="https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB" alt="React">
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript">
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white" alt="PostgreSQL">
  <img src="https://img.shields.io/badge/Cloudflare%20R2-F38020?style=flat-square&logo=cloudflare&logoColor=white" alt="Cloudflare R2">
  <img src="https://img.shields.io/badge/Vercel-000000?style=flat-square&logo=vercel&logoColor=white" alt="Vercel">
</p>

> **This is a showcase.** The source code is private. This page explains what the product does, how it is built and what it looks like.

## About the project

**RoyalPrime** is the e-commerce platform built for **Royal Carnes**, a premium meat boutique in Brazil. Customers browse the catalog, put together their selection and send the order; the store team confirms stock, delivery and payment, and runs the whole operation from an admin panel.

It is a real product in production, used by a real business.

## Features

**Store and customer portal**
- Landing page, product catalog with category filters and product details
- Cart drawer and a selection bar to build the order
- Customer accounts: sign-up, login, profile, saved addresses and security
- Orders saved to the account and continued on WhatsApp with the store team
- "My orders" history

**Admin panel**
- Dashboard, orders, deliveries and stock
- Payments ledger and customer management
- Users, organization settings and brand configuration

**Built and ready to switch on**
- Subscription club with plans, cycles and a monthly box
- Pix payments and delivery-time policies

## Screenshots

<table>
  <tr>
    <td width="66%"><img src="img/home.png" alt="Store landing page"><br><sub><b>Landing:</b> the store's first impression</sub></td>
    <td width="34%" rowspan="2"><img src="img/mobile-home.png" alt="Catalog on mobile"><br><sub><b>Mobile:</b> made for ordering from the phone</sub></td>
  </tr>
  <tr>
    <td><img src="img/cortes.png" alt="Product catalog with brand filters"><br><sub><b>Catalog:</b> 290+ products, filtered by brand</sub></td>
  </tr>
  <tr>
    <td colspan="2"><img src="img/produtos.png" alt="Product grid with filters and prices"><br><sub><b>Products:</b> filters by category, sale unit and price, with prices per kilo or unit</sub></td>
  </tr>
</table>

## Architecture

Built as a **white-label platform**: the client is configuration, not code. A new store is a new brand folder and a new seed, with the same engine.

```mermaid
flowchart LR
  subgraph Brand["Brand = configuration"]
    BR["brands/royal<br/>theme · texts · assets"]
    SD["seeds/royal<br/>catalog · settings"]
  end
  subgraph Clients["Clients (render only)"]
    ST["Storefront<br/>Next.js 16 · React 19"]
    AD["Admin<br/>React · Vite"]
  end
  SC["shared-core<br/>services · types · state"]
  API["Backend API<br/>Django 5 · DRF · JWT<br/>15 Django apps"]
  DB[("PostgreSQL")]
  R2[("Cloudflare R2<br/>images · published appearance")]
  BR --> ST
  BR --> AD
  ST --> SC
  AD --> SC
  SC --> API
  SD --> API
  API --> DB
  API --> R2
  R2 -.-> ST
```

- **Four layers:** backend → shared-core → screen configuration → render-only components. Business rules never live in the interface.
- **Multi-tenant:** one organization per client, selected on each request.
- **Launch switches:** modules like subscriptions and Pix are built but turned on per version, so the store goes live with exactly what the client needs.
- **Published appearance:** the backend publishes the store's theme as a static file and the storefront reads it on the server, with the code as fallback.
- Deployed on Vercel (storefront and admin), Render (API), Supabase (PostgreSQL) and Cloudflare R2 (media).

## In numbers

| | |
|---|---|
| **490+** | backend tests |
| **80+** | frontend tests |
| **15** | Django apps |
| **200+** | commits |

## Author

Developed by **Felipe Vilela Freire**.

[LinkedIn](https://www.linkedin.com/in/felipevilelafreire786721336) · [Portfolio](https://felipefreire-cv.vercel.app) · Happy to walk through the code in an interview.
