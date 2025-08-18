# Feasibility Study Project

This repository contains a Laravel and React starter kit for building modern single-page applications. It couples the Laravel back end with a React front end using Inertia.js, providing a productive, full-stack development environment out of the box.

## Requirements

- PHP 8.2 or newer
- Node.js 18 or newer and npm
- SQLite (default) or another database supported by Laravel

## Installation

1. Clone the repository and change into the project directory.
2. Install PHP dependencies:
   ```bash
   composer install
   ```
3. Install JavaScript dependencies:
   ```bash
   npm install
   ```
4. Copy the example environment file and configure your environment:
   ```bash
   cp .env.example .env
   php artisan key:generate
   ```
5. Create the database and run migrations:
   ```bash
   php artisan migrate
   ```
6. Start the development servers:
   ```bash
   php artisan serve
   npm run dev
   ```

## Developer Tooling

- **Linting:** `npm run lint`
- **Formatting:** `npm run format`
- **Type Checking:** `npm run types`
- **PHP Tests:** `composer test`

These scripts help maintain code quality and consistency throughout the project.

