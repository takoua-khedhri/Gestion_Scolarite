# Gestion Scolarité – School management web app (PHP / MySQL)

A PHP + MySQL web application with three spaces (administrator, teacher, student) to manage students, teachers, subjects and grades.

## Features

- **Home page** with access for teachers, students and the administrator
- **Administrator**: dashboard, manage students, teachers (passwords hashed with `password_hash`) and subjects (by field of study and year), view grades
- **Teacher**: login, list of students, enter and update grades (two continuous-assessment marks, CC1 and CC2, per subject)
- **Student**: login and list of their own grades
- **Sign-up forms** for teachers and students (the form processing is not implemented yet, see below)
- Responsive UI with Bootstrap 5 and Bootstrap Icons (CDN)

## Tech stack

- PHP with PDO (prepared statements, exceptions enabled)
- MySQL (`utf8mb4`)
- HTML, CSS, Bootstrap 5

## Project structure

```
CRUD/
├── Acceuil.php                 # home page
├── db.php                      # PDO connection settings
├── test_db.sql                 # table creation script
├── loginAdm.php, DashboardAdm.php
├── GestionEtuAdm.php, GestionEnsAdm.php, GestionMatiereAdm.php, ConsultNoteAdm.php
├── registerEns.php             # teacher login
├── DashboardEnseignat.php, GestionEtudiantEns.php, GestionNoteEns.php, notes.php
├── registerEtu.php             # student login
├── DashboardEtu.php, listeNoteEtu.php
├── authenEnseigant.php, authentEtudiant.php   # sign-up forms
├── logout.php, feuillecss.css
└── images/education.jpg
```

## Getting started

### Prerequisites

- PHP 7.4+ with `pdo_mysql`
- MySQL or MariaDB
- A local web server (XAMPP, WAMP or Apache)

### Database

1. Create the database used by `db.php` and import the script:

   ```bash
   mysql -u root -p -e "CREATE DATABASE examen CHARACTER SET utf8mb4;"
   mysql -u root -p examen < CRUD/test_db.sql
   ```

2. Note: in `test_db.sql` the `Educateur` table ends with a trailing comma after `departement VARCHAR(100)`. Remove it before importing, otherwise MySQL stops with a syntax error.

### Configuration

Edit `CRUD/db.php`: host `localhost`, port `3307` (custom port), user `root`, database `examen`. Change the port to `3306` if you use the MySQL default.

### Run

Copy the `CRUD/` folder into the web root (for example `htdocs/`) and open `http://localhost/CRUD/Acceuil.php`.

## What I'd improve

- Finish the sign-up pages (`authenEnseigant.php`, `authentEtudiant.php` still contain a placeholder instead of the form processing) and fix broken links: `matiere.php` does not exist, and `loginAdm.php` redirects to `dashboardAdm.php` while the file is `DashboardAdm.php` (this breaks on Linux, as do the mixed `apprenant` / `Apprenant` table names).
- Security: store the admin account in the database with a hashed password and protect every page with a role-based session check.
- Configuration: move the database settings out of `db.php` into environment variables and fix `test_db.sql` so the whole schema can be imported in one step.

---

*Author: Takoua Khedhri*
