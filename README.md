# Sirana — Organization Portal & Content Management System

A full-stack web portal and CMS built with **Laravel 11**, **Filament 3**, and **Laravel Folio**. Designed for organizations to publish news and activities, showcase team/member structure, and moderate nested reader comments from a unified admin dashboard.

## Screenshots

| Public Portal | Filament 3 Admin Dashboard |
|---|---|
| ![Public Portal](docs/screenshots/home.png) | ![Admin Dashboard](docs/screenshots/dashboard.png) |

## Features

- **Filament 3 Admin Dashboard** — CRUD management for News, Activities, Members, and Comments (`app/Filament/Resources/`)
- **File-Based Public Routing (Laravel Folio)** — Clean URLs for news articles (`/news`, `/news/{slug}`), activities (`/activity/{slug}`), and organizational structure (`/struktur`)
- **Nested Comments** — Public comment submission with parent/reply threading (`CommentController`) and admin moderation
- **Media Management** — Image uploads and media handling powered by `spatie/laravel-medialibrary`
- **Modern UI** — Blade components styled with Tailwind CSS (`@tailwindcss/typography`, `@tailwindcss/forms`) and Luvi UI

## Tech Stack

- **Backend**: PHP 8.2+, Laravel 11, Filament 3.2, Laravel Folio 1.1
- **Frontend**: Blade, Tailwind CSS 3, Vite 5, Bun / npm
- **Media**: Spatie Laravel Media Library
- **Testing**: Pest PHP 3

## Quick Start

```bash
# 1. Install PHP & JS dependencies
composer install
bun install        # or: npm install

# 2. Configure environment & database
cp .env.example .env
php artisan key:generate
php artisan migrate

# 3. Create an admin user for the Filament dashboard
php artisan make:filament-user

# 4. Run dev servers (Laravel + Vite)
composer run dev
```

Access the public site at `http://localhost:8000` and the Filament admin panel at `http://localhost:8000/dashboard`.

## Project Structure

```text
├── app/
│   ├── Filament/Resources/   # Admin CRUD for Activity, Comment, Member, News
│   ├── Http/Controllers/     # CommentController (nested comment submission)
│   └── Models/               # Activity, Comment, Member, News, NewsCategory, User
├── database/migrations/      # Schema for news, categories, activities, members, comments, media
├── resources/views/
│   ├── components/           # Reusable Blade UI components (navbar, hero, footer, members)
│   └── pages/                # Laravel Folio pages (index, struktur, news, activity)
└── routes/web.php            # Web & comment routes
```
