# Criminal Database System

A college DBMS project for managing crime records, complaints, investigations, staff accounts, and case assignments.

## Features

- Role-based access for Admin, NCO, and CID users
- Staff account management
- Complaint and case management
- Case assignment
- Investigation records
- Crime type management
- Session-based authentication
- MySQL database integration
- PHP server-side processing
- HTML, CSS, JavaScript and Bootstrap frontend components

## Technology

- PHP
- MySQL
- HTML
- CSS
- JavaScript
- Bootstrap
- jQuery
- DataTables
- CKEditor

## Project Structure

- `admin/` administrative workflows
- `officer/` NCO/officer workflows
- `cid/` CID workflows
- `database/` reusable database connection classes
- `DB File/` database schema and demo data
- `assets/`, `css/`, `js/`, `images/` frontend resources

## Local Setup

1. Install XAMPP or another PHP/MySQL development environment.
2. Start Apache and MySQL.
3. Create a database named `criminaldatabasesystem`.
4. Import `DB File/criminaldatabasesystem.sql`.
5. Place the project inside the web server document root.
6. Open `http://localhost/CriminalDatabaseSystem/`.

The default database connection expects MySQL on `localhost` with the `root` user and an empty password. Update `dbconnect.php` and the relevant database connection class if your local MySQL configuration differs.

## Demo Accounts

All demo accounts use the password `demo123`.

| Staff ID | Role | Password |
| --- | --- | --- |
| 100 | Admin | demo123 |
| 101 | NCO | demo123 |
| 102 | CID | demo123 |

The SQL file contains an empty case/investigation dataset and fictional demo accounts rather than the original sample records.

## Notes

This is a college project intended for local development and demonstration. It is not intended as a production law-enforcement system.

The repository contains third-party frontend libraries distributed with the original project. Their respective license/readme files are retained where present.
