# Job & Application Tracker Portal

A full-stack web application developed as part of the
Placement.pk Full-Stack Web Development Internship — Cohort 2027.

## Project Overview

The Job & Application Tracker Portal is designed to help job
seekers organize job opportunities, track submitted applications,
monitor application statuses, and manage their job search
through a centralized platform.

The project is being developed incrementally throughout
the six-week internship.

## Current Features

- User registration and authentication
- Secure login and logout
- Password reset functionality
- Email verification functionality
- Authenticated user dashboard
- User profile management
- Password management
- Account deletion
- Responsive frontend components
- MySQL database integration

## Planned Features

- Job opportunity management
- Job application tracking
- Application status management
- Company information management
- Interview scheduling
- Application search and filtering
- Dashboard analytics
- Application notes and reminders

## Technology Stack

The following versions were used and verified in the
local development environment.

| Technology | Version |
|---|---|
| PHP | 8.5.14 |
| Laravel | 13.49.0 |
| Composer | 2.11.3 |
| MySQL | 9.4.0 |
| Node.js | 22.23.1 |
| npm | 10.9.8 |
| Laravel Breeze | 2.4.3 |
| Vue.js | 3.5.48 |
| Inertia.js (Laravel) | 2.0.28 |
| Inertia.js (Vue) | 2.3.29 |
| Tailwind CSS | 3.4.19 |
| Vite | 8.4.6 |
| Git | 2.50.1 |

## Application Architecture

The application uses Laravel as the backend framework,
Vue.js for frontend components, Inertia.js to connect
the frontend and backend, Tailwind CSS for styling,
and MySQL for persistent data storage.

```text
User / Browser
       |
       v
Vue.js + Tailwind CSS
       |
       v
    Inertia.js
       |
       v
Laravel Routes and Controllers
       |
       v
 Laravel Models / Eloquent ORM
       |
       v
   MySQL Database
```

## Prerequisites

Before installing the application, ensure that the following
tools are installed:

- PHP 8.3 or newer, subject to the requirements in composer.json
  (PHP 8.5.14 was used and verified during development)
- Composer 2
- MySQL
- Node.js compatible with Vite 8
  (Node.js 22.12 or newer within the supported 22.x release)
- npm
- Git
- PHP extensions required by Laravel, including PDO MySQL
  and PDO SQLite for automated testing

Laravel Herd was used for the local PHP and Composer
development environment on macOS.

## Local Installation

### 1. Clone the repository

```bash
git clone https://github.com/halaawad010/placement-job-portal.git
cd placement-job-portal
git switch develop
```

### 2. Install PHP dependencies

```bash
composer install
```

### 3. Create the environment configuration

```bash
cp .env.example .env
php artisan key:generate
```

### 4. Configure MySQL

Ensure that your MySQL server is running.

Connect using a MySQL administrator account:

```bash
mysql -h 127.0.0.1 -P 3306 -u root -p
```

Create a dedicated development database and database user:

```sql
CREATE DATABASE placement_job_portal
CHARACTER SET utf8mb4
COLLATE utf8mb4_unicode_ci;

CREATE USER 'placement_dev'@'localhost'
IDENTIFIED BY 'YOUR_SECURE_PASSWORD';

GRANT ALL PRIVILEGES ON placement_job_portal.*
TO 'placement_dev'@'localhost';

EXIT;
```

Replace YOUR_SECURE_PASSWORD with a strong, unique
local development password before executing the SQL.

If the database and user already exist, reuse them
instead of recreating them.

### 5. Update the environment file

Open `.env` and configure the database connection:

```dotenv
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=placement_job_portal
DB_USERNAME=placement_dev
DB_PASSWORD="YOUR_SECURE_PASSWORD"
```

Use the password configured for your local MySQL user.

Never commit the actual `.env` file or database credentials.

### 6. Run database migrations

```bash
php artisan config:clear
php artisan migrate
```

### 7. Install frontend dependencies

```bash
npm install
```

### 8. Build frontend assets

```bash
npm run build
```

### 9. Start the application

```bash
php artisan serve
```

Open the application in your browser at:

http://127.0.0.1:8000

Register a test account using synthetic data to verify
that authentication and dashboard access work correctly.

## Running Automated Tests

Run the Laravel test suite:

```bash
php artisan test
```

The automated tests use an isolated SQLite in-memory
database, preventing changes to the MySQL development
database.

### Verified Test Results

| Verification | Result |
|---|---|
| Composer dependency installation | Passed |
| npm dependency installation | Passed |
| Frontend production build | Passed |
| MySQL database migrations | Passed |
| Manual user registration | Passed |
| Manual login and logout | Passed |
| Dashboard access | Passed |
| Automated tests | 25 passed |
| Assertions | 61 |
| Failed tests | 0 |
| npm audit at installation | 0 vulnerabilities reported |

## Project Structure

```text
placement-job-portal/
├── app/                 # Backend application logic
├── bootstrap/           # Application initialization
├── config/              # Application configuration
├── database/            # Migrations, factories and seeders
├── public/              # Public application entry point
├── resources/
│   ├── css/             # Application styling
│   ├── js/
│   │   ├── Components/  # Reusable Vue components
│   │   ├── Layouts/     # Application layouts
│   │   └── Pages/       # Vue application pages
│   └── views/           # Blade templates
├── routes/              # Application routes
├── storage/             # Application-generated files
├── tests/               # Automated tests
├── .env.example         # Sanitized environment template
├── composer.json        # PHP dependency configuration
├── composer.lock        # Locked PHP dependencies
├── package.json         # Frontend dependency configuration
├── package-lock.json    # Locked frontend dependencies
└── README.md            # Project documentation
```

## Git Branching Strategy

| Branch | Purpose |
|---|---|
| main | Stable application baseline |
| develop | Integration of development changes |
| feat/w1-project-bootstrap | Week 1 configuration and documentation |

Feature changes are developed on separate branches
and integrated into develop through pull requests.

Commit messages follow a conventional commit style.

Examples:

```text
chore: initialize Laravel project with Breeze and Vue
chore: configure sanitized MySQL environment template
docs: add project setup and verification instructions
```

## Security Practices

- Real environment credentials are excluded from Git.
- The environment template contains no real passwords
  or application keys.
- A dedicated MySQL user is used for the application.
- Laravel provides password hashing and CSRF protection.
- Generated dependencies are excluded from version control.
- Dependency lock files are committed for reproducibility.
- Automated tests use an isolated testing database.
- Only synthetic data is used during development and testing.
- Debug mode is intended for local development only.

The following files and directories are excluded from Git:

```text
.env
vendor/
node_modules/
public/build/
```

## Troubleshooting

### Insufficient Disk Space

During the initial setup, npm dependency installation
failed with an ENOSPC error because the local development
machine had insufficient available disk space.

The issue was resolved by:

1. Inspecting available storage using df and du.
2. Removing unnecessary application cache files.
3. Removing the incomplete node_modules directory.
4. Verifying the npm cache.
5. Reinstalling frontend dependencies.
6. Successfully rebuilding the production assets.

### MySQL Connection

The initial MySQL client was associated with an Anaconda
installation rather than the active Homebrew MySQL server.

The issue was resolved by correcting the shell PATH,
using a TCP connection through 127.0.0.1, and configuring
a dedicated application database and user.

### Verification

After resolving these issues, Composer installation,
npm installation, the production build, database migrations,
manual authentication checks, and all 25 automated tests
completed successfully.

## Development Status

Week 1 — Project Bootstrap

- [x] Configure local development environment
- [x] Initialize Laravel project
- [x] Install Breeze authentication scaffolding
- [x] Configure Vue.js, Inertia.js and Tailwind CSS
- [x] Configure MySQL database
- [x] Run database migrations
- [x] Verify dependency installation
- [x] Verify production build
- [x] Test authentication functionality
- [x] Run automated tests
- [x] Initialize Git repository
- [x] Create main and develop branches
- [x] Create Week 1 feature branch
- [x] Configure sanitized environment template
- [x] Document installation and verification procedures
- [x] Create pull request template
- [ ] Merge Week 1 feature branch into develop

## Author

Hala Awad

Full-Stack Web Developer Intern

Placement.pk — Cohort 2027