# E-commerce Web App (MERN)

A full-stack online store built during my Software Engineering internship at Facilis.ai. It has a customer storefront, an admin panel and a REST API.

## Features

- Product catalog with categories, featured and trending products, and product detail pages
- Cart and checkout, with cash on delivery or Stripe card payments
- Order history for customers
- Sign up and login with JWT auth and bcrypt password hashing
- Admin panel to add and list products (image uploads with Multer), manage orders and update order and payment status, and view users

## Tech stack

- Frontend and admin: React, React Router, Tailwind CSS, Axios (Vite)
- Backend: Node.js, Express, MongoDB with Mongoose
- Payments and auth: Stripe, JWT, bcrypt

## Project structure

The current version of the project is in `E_commerce_MERN-main/`:

- `BackEnd/`: Express API (products, users, cart, orders)
- `FrontEnd/frontEnd/`: customer storefront
- `admin/`: admin dashboard

## Run locally

1. In `E_commerce_MERN-main/BackEnd`, create a `.env` with `MONGO_URI`, `JWT_SECRET`, `STRIPE_SECRET_KEY`, `ADMIN_EMAIL`, `ADMIN_PASSWORD` and `PORT`, then run `npm install`, optionally `npm run seed` for sample products, and `npm start`.
2. In `FrontEnd/frontEnd` and in `admin`, run `npm install` and `npm run dev`.
