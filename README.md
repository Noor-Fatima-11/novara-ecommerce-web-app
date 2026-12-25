# NOVARA — Sustainable Marketplace

**A web-based marketplace for buying, selling, renting, and repairing products.**

NOVARA aims to encourage reuse and extend the life of products by connecting buyers, sellers, renters, and repair service providers through one platform.

<p align="center">
  <a href="https://novara.infinityfree.me/"><strong>🌐 View Live Website</strong></a>
  &nbsp; • &nbsp;
  <a href="https://www.linkedin.com/in/noor-fatima-2aa96335b/"><strong>LinkedIn</strong></a>
</p>

---

## 📸 Project Screenshots

Add 2–3 screenshots of your actual website in the `screenshots` folder. Use the filenames below, or update the image paths to match your filenames.

| Homepage | Dashboard | Marketplace |
|---|---|---|
<img width="958" height="428" alt="Screenshot 2026-12-25 130707" src="https://github.com/user-attachments/assets/c520c43f-45ec-4157-8b38-8d873e7b2f8b" /> | <img width="959" height="475" alt="Screenshot 2026-12-25 130625" src="https://github.com/user-attachments/assets/50acbb79-b6e0-48c8-a6d9-dfe5ee933d81" /> | <img width="959" height="435" alt="Screenshot 2026-12-25 130738" src="https://github.com/user-attachments/assets/663571bb-41d8-4eb9-8e03-f316dd0b5c5b" /> |
<img width="959" height="434" alt="Screenshot 2026-12-25 130723" src="https://github.com/user-attachments/assets/f5fee3c5-f627-43d9-8578-0a4aec39a854" />


<img width="929" height="448" alt="Screenshot 2026-12-25 130646" src="https://github.com/user-attachments/assets/c04a06e3-2aa6-4df6-8726-15fb16f027fa" />

---

## ✨ Main Features

- **User accounts:** Registration, login, logout, and session handling.
- **Buyer and seller profiles:** Supports Buyer, Seller, Buyer & Seller, and Service Provider account types.
- **Product marketplace:** Browse, search, filter, sort, and paginate product listings.
- **Product listings:** Create, update, publish, deactivate, and delete listings.
- **Buying and renting:** Submit purchase requests and rental requests with dates.
- **Repair services:** Browse repair providers and submit repair booking requests.
- **Wishlist:** Save and remove products from a personal wishlist.
- **Transactions:** View purchase, sales, rental, and repair requests and manage their statuses.
- **Messaging:** User-to-user conversations and NOVARA Assistant messaging.
- **Notifications:** View notifications and mark them as read.
- **Impact tracker:** Display estimated waste and CO₂ impact information.
- **Admin tools:** Admin views for users, listings, and orders, with administrative actions.

## 🧰 Technologies Used

| Area | Technologies |
|---|---|
| Frontend | HTML, CSS, JavaScript |
| Backend | PHP 8+ |
| Database | MySQL / MariaDB |
| Database connection | PHP PDO |
| Local development | XAMPP / Apache |
| Hosting / live demo | InfinityFree |
| Version control | Git and GitHub |

## 🗂️ Project Structure

```text
NOVARA/
├── api/                    PHP API endpoints
│   └── auth/               Registration, login, logout, session
├── config/                 Database connection and safe config template
├── includes/               Shared bootstrap, security, and helper functions
├── sql/
│   └── novara_schema.sql   Database schema and seed data
├── tools/                  Project utility scripts
├── uploads/
│   └── products/           Product image upload directory
├── screenshots/            Add 2–3 project screenshots here
├── index.html               Frontend entry point
├── .gitignore               Excludes private configuration
└── README.md                Project documentation
```

## ⚙️ Local Setup

### Requirements

- PHP 8.0 or newer
- MySQL 8.0+ or MariaDB 10.4+
- Apache server (XAMPP, WAMP, or Laragon can be used)
- PHP extensions: `pdo_mysql`, `mbstring`, `fileinfo`, and `session`

### Installation

1. Clone or download this repository.
2. Place the project folder inside your local web server directory, for example `htdocs`.
3. Start Apache and MySQL from the XAMPP Control Panel.
4. Open phpMyAdmin and import `sql/novara_schema.sql`.
5. Copy `config/config.example.php` to `config/config.php`.
6. Open `config/config.php` and enter your own database host, port, database name, username, and password.
7. Open the project in your browser through your local server, for example `http://localhost/NOVARA/`.

**Important:** `config/config.php` contains private database credentials and is intentionally excluded from GitHub. Never publish real passwords, API keys, or hosting credentials.

## 🔐 Security Notes

The backend documentation and implementation include measures such as:

- PDO prepared statements for database queries.
- Password hashing with PHP password functions.
- Session cookie security settings and session ID regeneration.
- CSRF token checks for POST requests.
- Login, admin-role, and resource-ownership checks.
- Product image type and size validation.
- Server-side error logging rather than exposing stack traces to visitors.

## 🗃️ Database

The database schema is available at:

`sql/novara_schema.sql`

The schema includes tables for users, product categories and listings, repair providers and services, transactions, wishlists, notifications, and messages.

## 🔗 Project Links

- **Live Website:** https://novara.infinityfree.me/
- **LinkedIn:** https://www.linkedin.com/in/noor-fatima-2aa96335b/
- **GitHub Repository:** Add your repository URL here after copying it from GitHub.

## 📁 Source Code

The complete source code is stored in this GitHub repository. Open the repository's green **Code** button and choose **Download ZIP** to download the project files.

## 👩‍💻 Project 

**NOVARA — Sustainable Marketplace**

Developed as a web technology project using HTML, CSS, JavaScript, PHP, and MySQL.

---

*If you use or build on this project, review the configuration and update it with your own secure database credentials before deployment.*
