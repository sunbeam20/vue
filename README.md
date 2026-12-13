# Final Year Project – Ecommerce (Vue + Laravel)

My final year project at Multimedia University (2023): an ecommerce web app with a **Vue 3** single-page front end and a **Laravel** REST API.

## Stack

- **Frontend (`fyp2/`):** Vue 3, Vue Router, Bootstrap 5, Axios, mitt (event bus), @vueuse/head
- **Backend (`fyp2_laravel/`):** Laravel, Eloquent, Sanctum, MySQL

## Features

- Storefront pages for products, cart, orders and the customer account
- REST API with CRUD for customers and products

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/customers` | List customers |
| POST | `/api/customer/store` | Add a customer |
| PUT / DELETE | `/api/customer/{id}` | Update or delete a customer |
| GET | `/api/products` | List products |
| POST | `/api/product/store` | Add a product |
| PUT / DELETE | `/api/product/{id}` | Update or delete a product |

## Run locally

```bash
# API (http://localhost:8000)
cd fyp2_laravel
composer install
cp .env.example .env
php artisan key:generate
php artisan migrate
php artisan serve

# Vue app
cd fyp2
npm install
npm run serve
```
