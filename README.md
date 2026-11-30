# Laravel POS — TFA7

A Laravel POS application that displays customer and user accounts from an SQLite database. It includes forms for adding and editing records, with server-side validation.

## Requirements

- PHP
- Composer
- PHP SQLite support

## Set up and run

1. Install dependencies: `composer install`
2. In Windows PowerShell, copy the environment file: `Copy-Item .env.example .env`
3. Generate an application key: `php artisan key:generate`
4. Set `DB_CONNECTION=sqlite` in `.env`. Create an empty `database/database.sqlite` file if it does not exist.
5. Create the tables and sample records: `php artisan migrate --seed`
6. Start the server: `php artisan serve`
7. Open `http://127.0.0.1:8000` in a browser.

## Pages and forms

- `/` — Home
- `/about` — About
- `/customers` — Customer list with Add and Edit links
- `/customers/create` — Add customer with full name, email, and phone
- `/users` — User list with Add and Edit links
- `/users/create` — Add user with username, full name, email, and password

The customer and user Edit links open forms with the existing record already filled in. The controllers validate submitted data before saving it. Email addresses must be unique within their respective tables, and usernames must be unique.

The database migrations define the tables. `PosSampleSeeder` adds five sample customers and five sample users. The controllers retrieve records through Eloquent models.
