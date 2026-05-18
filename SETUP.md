# Project Care — Setup Guide

## Demo Accounts
| Role  | Email                       | Password   |
|-------|-----------------------------|------------|
| Admin | admin@projectcare.org       | admin123   |
| User  | user@projectcare.org        | user123    |

---

## Quick Start (5 steps)

### 1. Install PHP dependencies
```bash
composer install
```

### 2. Generate app key
```bash
php artisan key:generate
```

### 3. Run migrations & seed demo data
```bash
php artisan migrate --seed
```

### 4. Start the development server
```bash
php artisan serve
```

### 5. Open your browser
Visit: http://localhost:8000

---

## What's Included

### Authentication
- Login & Register pages
- Role-based access (admin / user)
- Sessions with remember-me

### Admin Panel (`/dashboard`) — admin only
- **Dashboard** — stats, donation chart, recent activity, critical inventory alerts
- **Beneficiaries** — full CRUD with search & status filter
- **Inventory** — full CRUD with low-stock threshold alerts
- **Donations** — record, update status, delete

### Donor Portal — any logged-in user
- **Home** — public landing with programs and stats
- **About** — mission, vision, core programs
- **Donate** — donation form with preset amounts, impact breakdown
- **Contact** — contact information

---

## Database
Uses **SQLite** (`database/database.sqlite`) — no MySQL setup needed.  
To switch to MySQL, update `DB_CONNECTION` in `.env`.

## Tech Stack
- Laravel 11 · PHP 8.3
- SQLite (bundled, no setup)
- Tailwind CSS (CDN)
- Material Symbols (Google Fonts CDN)
