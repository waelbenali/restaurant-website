# Restaurant Website Management System

A full-stack restaurant web application built with PHP and MySQL, featuring customer-facing pages and a secure admin panel.

---

## Features

**Customer Side**
- Home page with background video
- Menu page displaying food items with images and prices
- Online table reservation system
- Contact form for customer messages

**Admin Panel**
- Secure login with hashed passwords
- View and manage reservations
- Read customer contact messages
- Protected pages (session-based auth)

---

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Frontend | HTML5, CSS3 |
| Backend | PHP |
| Database | MySQL |
| Dev Environment | XAMPP (Apache + PHP + MySQL) |

---

## Project Structure

```
restaurant-website/
├── index.php              # Home page
├── menu.php               # Menu display
├── reservation.php        # Reservation form
├── submit-reservation.php # Reservation handler
├── submit-contact.php     # Contact form handler
├── submit-form.php        # General form handler
├── login.php              # Admin login
├── dashboard.php          # Admin dashboard
├── logout.php             # Admin logout
├── db_config.php          # Database connection
├── database.sql           # Database schema + seed data
├── style.css              # Stylesheet
├── script.js              # JavaScript
├── pizza.jpg              # Menu images
├── pasta.jpg
├── burger.jpg
├── dessert.jpg
└── hero.mp4               # Home page background video
```

---

## Setup & Installation

### Prerequisites
- [XAMPP](https://www.apachefriends.org/) (or any Apache + PHP + MySQL stack)

### Steps

1. **Clone the repository**
   ```bash
   git clone https://github.com/waelbenali/restaurant-website.git
   ```

2. **Copy to XAMPP's web root**
   ```
   C:\xampp\htdocs\restaurant-website\
   ```

3. **Start XAMPP** — enable Apache and MySQL.

4. **Set up the database**
   - Open [phpMyAdmin](http://localhost/phpmyadmin)
   - Create a new database named `restaurant`
   - Select the database, go to the **Import** tab
   - Import `database.sql` and click **Go**

5. **Configure the database connection**
   - Edit `db_config.php` with your MySQL credentials if needed

6. **Open in browser**
   ```
   http://localhost/restaurant-website/index.php
   ```

---

## Admin Access

| Field | Value |
|-------|-------|
| URL | `http://localhost/restaurant-website/login.php` |
| Username | `admin` |
| Password | `admin123` |

> Passwords are stored using PHP's `password_hash()` (bcrypt).

---

## Security

- Prepared SQL statements (prevents SQL injection)
- `password_hash()` / `password_verify()` for credential storage
- Session-based authentication for admin pages
- `htmlspecialchars()` output escaping

---

## Course Information

| Field | Detail |
|-------|--------|
| Course | Web Applications Development (FEE421) |
| Instructor | Prof. Osman Şirvan |
| Academic Year | 2025–2026 |
| Status | Completed |
