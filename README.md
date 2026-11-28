# Amazonia — Responsive Amazon-style Shopping Website

A responsive, browser-runnable e-commerce front-end built by **Yaswanth Infotech** as a learning project. It recreates the core shopping flow of an Amazon-style marketplace: browsing, search, cart, checkout, orders and an admin dashboard.

## Features

- Responsive home page, product cards, category pills and search
- Category dropdown, search by title/category/description, and sort by price or rating
- Product details, ratings and written reviews
- Sign-up and sign-in demo flow
- Persistent cart with quantity updates, delete and save-for-later/wishlist
- Checkout form, simulated payment choices, stock checks and order creation
- Order history for customers; order list and status updates for admins
- Admin dashboard with overview metrics, product create/edit/delete, orders and customer list
- Browser persistence using `localStorage`

## Project structure

```
.
├── index.html          # Main shopping page
├── app.js              # Application logic (cart, checkout, admin, storage)
├── styles.css          # Styling
├── developer.html      # Developer page
├── amazon-logo.png     # Logos
├── amazon-black-logo.png
├── package.json
└── README.md
```

## Run locally

No build step is needed.

1. Clone the repository:
   ```bash
   git clone https://github.com/KoriviYaswanth2005/amazon_clone_web.git
   cd amazon_clone_web
   ```
2. Open `index.html` in a modern browser. Most features work without a server.
3. For a local server (recommended), with Node.js 18+ installed:
   ```bash
   npx serve .
   ```
   Then open the URL shown in the terminal, usually `http://localhost:3000`.

You can also use VS Code's **Live Server** extension and choose **Open with Live Server** on `index.html`.

## Demo admin account

- Email: `admin@amazonia.local`
- Password: `Admin123!`

Sign in through **Account & Lists**. The Admin button appears after an admin signs in. These credentials exist only in the browser's local demo data.

## Limitations

This is a **front-end demo**, not a secure production shop.

- Users (including demo passwords), products, carts, orders and reviews are stored in the browser's `localStorage`. Anyone with access to the browser can read or change them.
- There is no shared database, no server-side authorisation, no email verification, no shipping or tax calculation, and no real payment processing. UPI and card options are simulated; no payment details are collected.
- Product photos load from Unsplash, so an internet connection is needed.

## Before a production launch

- Add a server API (Express, Nest or Fastify) with a database such as MongoDB or PostgreSQL.
- Hash passwords (bcrypt or Argon2) and use secure HttpOnly sessions or managed tokens.
- Enforce role checks on the server, and validate input and rate-limit requests.
- Store product images on a file service, and make order and stock updates transactional.
- Serve over HTTPS, add privacy and terms pages, and test a payment gateway such as Razorpay or Stripe in test mode first.

## Licence

Created for educational and learning purposes. © Yaswanth Infotech. All rights reserved.
