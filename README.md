# Amazonia — Responsive Amazon-style Shopping Website

This is a responsive, browser-runnable e-commerce learning project built after inspecting `flutterzon_bloc-main.zip`. The uploaded project is a **Flutter mobile app** with a Node.js/Express/MongoDB server; it does not contain a ready-made website frontend. This folder is a new responsive web frontend inspired by the same marketplace features.

## Features included

- Responsive home page, product cards, category pills and search
- Category dropdown, search by product title/category/description, and sort by price/rating
- Product details, product ratings and written reviews
- Signup and sign-in demo flow
- Persistent cart, quantity updates, delete and save-for-later/wishlist
- Checkout form, simulated payment choices, stock checks and order creation
- Order history for customers; order list/status updates for admin
- Admin dashboard with overview metrics, product create/edit/delete, orders and customer list
- Browser persistence using `localStorage`

## Run locally

### Simplest method

1. Extract the ZIP.
2. Open `index.html` in a modern browser. Most features work without a build step.
3. For a local web server (recommended), install Node.js 18+ and run these commands from this folder:

```bash
npx serve .
```

Then open the local URL printed in the terminal (usually `http://localhost:3000`). If `npx` asks to install `serve`, approve it.

You can also use VS Code's **Live Server** extension and choose **Open with Live Server** on `index.html`.

## Demo admin account

- Email: `admin@amazonia.local`
- Password: `Admin123!`

Use **Account & Lists** to sign in. The Admin button will appear after admin sign-in.

## Important limitations before production

This is a functional **front-end demo**, not a secure production commerce system. It stores users (including demo passwords), products, carts, orders and reviews in this browser's `localStorage`. Anyone with access to the browser can inspect or alter that data. There is no shared database, server-side authorization, email verification, shipping integration, tax calculation, or real payment processing. UPI/card choices are explicitly simulated; no payment details are collected and no money is charged. Product photos load from Unsplash and therefore need an internet connection.

For a real public launch, add a server API (Express/Nest/Fastify), MongoDB or PostgreSQL, hashed passwords (Argon2/bcrypt), secure HttpOnly sessions or carefully managed tokens, server-side role checks, validation/rate limiting, image upload storage, order/inventory transactions, HTTPS, privacy/terms, and a payment gateway such as Razorpay/Stripe in test mode first. Never rely on client-side admin checks for security.

## Project relationship

The supplied `flutterzon_bloc-main.zip` README describes a Flutter + BLoC app with a Node/Express/MongoDB backend. The web project here is standalone and does not change the uploaded ZIP or automatically connect to its backend. A follow-up integration can adapt the existing server routes to a browser API, but backend configuration and credentials will be required.
