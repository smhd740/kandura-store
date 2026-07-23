# 🛒 Kandura Store - E-Commerce Web API

An e-commerce backend platform built with **Laravel 12**. The application handles product management, user authentication, digital wallet operations, and Stripe payment integration.

---

## ✨ Features
* **User Authentication:** Secure login & registration using Laravel Sanctum.
* **Product & Category Management:** Full CRUD capabilities for store items and service listings.
* **Digital Wallet:** In-app balance system for fast and seamless checkout.
* **Payment Integration:** Secure online payment processing via Stripe Webhooks.
* **Order & Favorites System:** Managing client orders, purchase status, and user favorite selections.

---

## 🛠️ Tech Stack
* **Framework:** Laravel 12
* **Language:** PHP 8.x
* **Database:** MySQL
* **Tools:** Postman, Git, Composer

---

## 🚀 Getting Started

### Prerequisites
* PHP >= 8.2
* Composer
* MySQL Database

### Installation Steps

1. **Install dependencies:**

    composer install
    npm install

2. **Environment Setup:**
   Copy the `.env.example` file to `.env` and configure your database & Stripe credentials:

    cp .env.example .env
    php artisan key:generate

3. **Run Migrations & Seeders:**

    php artisan migrate --seed

4. **Start the local server:**

    php artisan serve
