# Skin Disease Diagnosis Decision Support System (SAW) — Ermust Clinic

A web-based clinical decision support system (DSS) built for **Ermust Clinic** to assist with skin disease diagnosis using the **Simple Additive Weighting (SAW)** multi-criteria method.

## Screenshots

![SPK SAW Dashboard](docs/screenshots/dashboard.png)
![Skin Disease Diagnosis Form](docs/screenshots/diagnosis.png)

## Features

- **SAW Diagnosis Engine**: Evaluate patient symptoms against weighted criteria to rank candidate skin diseases with transparent scoring details.
- **Symptoms & Diseases Management**: Full CRUD management for skin disease records (`penyakit`) and clinical symptoms (`gejala`).
- **Suitability Matrix (`nilai-kecocokan`)**: Batch matrix editor to configure suitability weights between symptoms and diseases.
- **Diagnosis History**: Browse, inspect, and manage past patient diagnosis records.
- **Role-Based Access & Account Security**: Super Admin and Admin roles (with Super Admin user management), plus profile and password updates.

## Tech Stack

- **Backend**: PHP 8.2+, Laravel 12, Laravel Sanctum, Ziggy
- **Frontend**: Vue 3, Inertia.js, Tailwind CSS, Lucide Icons, Vite
- **Database**: MySQL 8.0
- **Containerization**: Docker & Docker Compose (PHP-FPM + Nginx + MySQL)

## Getting Started

### Prerequisites
- Git
- Docker & Docker Compose (Docker Desktop on Windows/macOS, or Docker Engine on Linux)

### 1. Clone and prepare environment
```bash
git clone https://github.com/Feyr9z/spk-diagnosis-penyakit-kulit.git
cd spk-diagnosis-penyakit-kulit
cp .env.example .env
```
The default values in `.env.example` are ready for the bundled Docker Compose setup.

### 2. Build and start containers
```bash
docker compose up -d --build
```

### 3. Install dependencies, run migrations, and build frontend assets
```bash
docker compose exec app composer install
docker compose exec app php artisan key:generate
docker compose exec app php artisan migrate --seed
docker compose exec app npm install
docker compose exec app npm run build
```

### 4. Open the application
Visit `http://localhost:8000` in your browser.

To stop or restart containers later:
```bash
docker compose stop
docker compose up -d
```

## Default Credentials

| Role | Username | Password |
|---|---|---|
| Super Admin | `superadmin` | `password` |
| Admin | `admin` | `password` |

> Change these default passwords after first login via **Profile → Change Password**.

## Troubleshooting

- **Port 8000 already in use**: Change `"8000:80"` to `"8080:80"` in `docker-compose.yml`, then open `http://localhost:8080`.
- **Port 3308 already in use**: Change `"3308:3306"` to `"3309:3306"` in `docker-compose.yml`.
- **Reset seeded accounts**: Run `docker compose exec app php artisan db:seed --class=UserSeeder --force`.

---

Built by Muhammad Arief Prasmari — https://prasmari.my.id
