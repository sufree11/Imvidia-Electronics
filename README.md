![Imvidia Electronics](assets/gitbanner3.png)
# Imvidia Electronics
"Powering Lives, at a Better Price."

[![PHP Version](https://img.shields.io/badge/PHP-8.x-777bb4?style=for-the-badge&logo=php)](https://www.php.net/)
[![MySQL](https://img.shields.io/badge/MySQL-8.0-4479a1?style=for-the-badge&logo=mysql)](https://www.mysql.com/)
> ⚠️ **Project Status Notice:** The live deployment of this website at `imvidia.systems` has been discontinued. You can still view, test, and run this project by hosting it on your own local development server. Please refer to the [Local Environment Setup](#local-environment) instructions below.
> **Powering Lives, at a Better Price.**

---

## About ImVidia

Welcome to ImVidia! Founded in 2015 as a local business specialising in kitchen equipment, it later rebranded into ImVidia Electronics after recognising the anti-consumerism market of electronic appliances, stepping up to bridge the gap between price and quality. Since then, ImVidia has expanded its product range and evolved into a trusted brand committed to enhancing everyday comfort and improving lives.

This repository is for ImVidia's upcoming dynamic web application.

Our team:
- Project Manager - Mohd Imran Shakir
- Database Designer - Putera Mikhail Fallon
- Lead Programmer - Mohammad Sufree
- Programmer - Muhammad Firas Faiq

## Vision

ImVidia Electronics aims to deliver a responsive e-commerce experience that combines product discovery, secure checkout, and user account management into a polished web storefront. The platform targets reliability, ease of use, and strong customer trust for everyday appliance shopping.

## Key Features

- **Responsive Marketplace:** Product catalog browsing, cart management, and checkout flows.
- **User Authentication:** Login, registration, and profile management for customers.
- **Admin Dashboard:** Admin-level product and user oversight through dedicated controls.
- **Product Listings:** Showcases electronics with pricing, descriptions, and image support.
- **Secure Checkout:** Basic shopping cart workflow with total calculation and order readiness.
- **File Uploads:** Local upload handling for product images and user avatars.
- **Review Handling:** Users can leave reviews that're updated realtime, react to other reviews, or reply to reviews. Admin can manage and delete any reviews for moderation.

## Tech Stack & Infrastructure

| Component | Technology | Role |
| :--- | :--- | :--- |
| **Backend** | PHP 8.x | Core application logic and page controllers |
| **Frontend** | HTML5, CSS3, Vanilla JS | UI layout, interactions, and client-side behavior |
| **Database** | MySQL 8.0 | Data persistence for users, products, carts, and sessions |
| **Styling** | CSS | Responsive layout and visual design |
| **Storage** | Local file uploads | Image and media storage in `/uploads` |
| **Hosting** | Heroku | PHP application runtime environment |

## Project Structure

```text
├── admin-products.php
├── admin-profile.php
├── admin.php
├── cart.html
├── checkout.html
├── composer.json
├── index.php
├── login.php
├── logout.php
├── product.html
├── profile.php
├── README.md
├── register.php
├── assets/
│   ├── css/
│   ├── img/
│   └── js/
├── db/
│   ├── database.php
│   └── session.php
├── includes/
│   ├── auth.php
│   ├── db-helpers.php
│   ├── footer.php
│   ├── head.php
│   ├── helpers.php
│   ├── navbar-admin.php
│   └── navbar-customer.php
├── posts/
├── uploads/
│   └── avatars/
└── vendor/
```

## Installation & Setup

### Local Environment
1. Install a PHP-compatible environment such as XAMPP, WAMP, or Laragon with PHP 8.0+.
2. Create a MySQL database for the application.
3. Update `db/database.php` with your database credentials.
4. Place the repository in your web server document root.
5. Open the site in your browser and register a user account.

### Production Deployment
1. Provision a Heroku app with PHP buildpack.
2. Configure database credentials and PHP settings in `db/database.php` or via Heroku config vars.
3. Ensure `uploads/` are persisted or handled with a cloud storage add-on.
4. Enable HTTPS and secure the application before public launch.

## Security & Reliability

- **Prepared Statements:** Use PDO in PHP for safer database queries.
- **File Validation:** Uploaded images are saved under `uploads/` and should be validated by file type.
- **Session Management:** User sessions are managed in `db/session.php` and authenticated in `includes/auth.php`.
- **Content Structure:** Modular includes support consistent page headers, footers, and navigation.

## Important Notices
- **RTX Support:** This website does not support Ray Tracing. If your browser starts fans at 100%, please check if you've accidentally opened 500 Chrome tabs instead.

<div align="center">
  <p><i>Developed as part of the <b>CSC264 and ISP250 group project</b> for <b>ImVidia</b>.</i></p>
  <img src="https://img.shields.io/badge/Status-Discontinued-red?style=flat-square" />
</div>
