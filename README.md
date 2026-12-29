# BlazePlus

BlazePlus is a PHP and MySQL-based employee management and internal communication application. It is designed to help an organisation manage employee accounts, department information, announcements, and employee requests through separate employee and admin areas.

## Features

- Employee registration and sign-in.
- Employee verification workflow with admin approval or rejection.
- Employee directory with role-based contact visibility.
- Department-specific pages and announcements.
- Employee profiles.
- Admin dashboard for reviewing verification requests.
- Complaint handling and transfer-request workflows.
- Department chat functionality implemented in the project backend.

> Some parts of the application may require further setup or testing. Check the running application before assuming every feature is fully operational.

## Tech stack

- PHP
- MySQL
- HTML and CSS
- JavaScript
- Python configuration file is also present in the repository; the main application setup described here uses PHP and MySQL.

## Requirements

- PHP 8.x with the `mysqli` extension enabled
- MySQL or MariaDB
- XAMPP, WAMP, MAMP, or another local PHP/MySQL environment
- A modern web browser

## Installation (XAMPP)

1. Install and open XAMPP.
2. Start **Apache** and **MySQL**.
3. Copy the `blazeplus` project folder into XAMPP's `htdocs` directory.
4. Open phpMyAdmin at `http://localhost/phpmyadmin`.
5. Import the `schema.sql` file. It creates the `blazeplus` database and its tables.
6. Copy `config.example.php` and name the copy `config.php`.
7. Open `config.php` and set the database host, username, password, and database name to match your local MySQL setup.
8. Visit `http://localhost/blazeplus/signup.php` in your browser.

If you use a different local server, make sure its document root points to the project folder and that PHP can connect to your MySQL database.

## Configuration

Database settings are stored in `config.php`. This file should contain your local credentials and **must not be committed to a public repository**. The repository should contain `config.example.php` as the setup template instead.

Do not commit API keys, passwords, private user data, session files, or runtime uploads.

## Admin access

The supplied database schema includes a seeded admin account for local development. Change or replace the default admin credentials before using the application beyond a local test environment. Never reuse development credentials on a live deployment.

## Project status

BlazePlus is a development project. The repository contains the application source code and database schema. It is intended to be run locally; a public live backend is not included as part of this repository's setup.

## Project links

- **Know more about BlazePlus:** https://blaze-plus.vercel.app/
- **Want to test it? Try the demo:** https://blaze-plus-demo.vercel.app/

The demo showcases the frontend interface and should not be treated as proof that the live database or backend services are connected.

## Author

Developed by Aman Bhatt.
