# Laravel CRUD Quest — Product CRUD, Step by Step

A gamified Laravel 12 live-coding project that teaches full CRUD (Create, Read, Update, Delete) on a `Product` entity through six guided steps, ending in a complete management page. Each step is a working page backed by `ProductController` and Eloquent.

## The six steps

1. **Migration** — static walkthrough page for creating the `products` table
2. **Create** — product creation form (validated) with the latest products listed
3. **Read** — product list with search by exact product name
4. **Update** — pick a product and edit it via an update form
5. **Delete** — delete products from the list
6. **Complete** — one master page combining create, update, and delete

Progress/unlock state on the home page is kept in the browser (`localStorage`).

## Tech stack

- PHP `^8.2`, Laravel `^12.0` (`laravel/framework`, `laravel/tinker`)
- Blade templates with inline CSS/JavaScript; Vite 7, Tailwind CSS 4, and Axios in `package.json`
- SQLite by default (`.env.example` sets `DB_CONNECTION=sqlite`)
- Eloquent ORM; `Product` mass-assignable fields: `name`, `description`, `price`, `stock`
- PHPUnit 11 (currently only the default example tests)

## Data model

`products` table (`database/migrations/2026_01_29_081840_create_products_table.php`): `id`, `name` (string), `description` (nullable text), `price` (decimal 8,2), `stock` (integer), timestamps.

## Routes

| Method | URI | Name | Purpose |
|---|---|---|---|
| GET | `/` | — | Quest home / step index |
| GET | `/crud-quest/step-1-migration` | — | Step 1: migration walkthrough |
| GET | `/crud-quest/step-2-create` | `products.create` | Step 2: create form |
| POST | `/products` | `products.store` | Store a product |
| GET | `/crud-quest/step-3-read` | `products.read` | Step 3: list + search |
| GET | `/crud-quest/step-4-update` | `products.edit` | Step 4: edit form |
| PUT | `/products/{id}` | `products.update` | Update a product |
| GET | `/crud-quest/step-5-delete` | `products.delete_page` | Step 5: delete page |
| DELETE | `/products/{id}` | `products.destroy` | Delete a product |
| GET | `/crud-quest/step-6-complete` | `products.master` | Step 6: complete CRUD page |
| POST | `/master/store` | `master.store` | Store from the master page |
| PUT | `/master/update/{id}` | `master.update` | Update from the master page |
| DELETE | `/master/destroy/{id}` | `master.destroy` | Delete from the master page |

## Project structure

```
app/Http/Controllers/ProductController.php  # All CRUD step actions
app/Models/Product.php                      # Product model ($fillable fields)
resources/views/crud-index.blade.php        # Quest home
resources/views/crud-step-1-migration.blade.php
resources/views/crud-step-2-create.blade.php
resources/views/crud-step-3-read.blade.php
resources/views/crud-step-4-update.blade.php
resources/views/crud-step-5-delete.blade.php
resources/views/crud-step-6-complete.blade.php
routes/web.php                              # All routes above
```

## Getting started

Requirements: PHP 8.2+, Composer, and Node.js/npm.

```bash
git clone https://github.com/Abd0id/CRUD-laravel.git
cd CRUD-laravel
composer install
cp .env.example .env
php artisan key:generate
php artisan migrate
npm install
npm run build
php artisan serve
```

Then open <http://127.0.0.1:8000> and start the quest. SQLite is used by default; to use another database, update `DB_CONNECTION` and the `DB_*` values in `.env` (see `.env.example`).

## Tests

```bash
php artisan test
```

## What this project demonstrates

- Routing to controller actions with named routes
- Eloquent create/read/update/delete with mass assignment and request validation
- Blade views, forms with CSRF protection and method spoofing (`PUT`/`DELETE`)
- Redirects with flash success messages
