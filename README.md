# Adnavce Ecommerce System

<p align="center">
  <img src="docs/images/logos/logo.png" alt="Adnavce Ecommerce System Logo" width="200"/>
</p>

A fully-featured, production-ready e-commerce platform built with Django and a modern frontend stack. Designed to handle the complete lifecycle of online commerce — from product catalog browsing and cart management to secure checkout and order tracking — with a clean, responsive interface and a robust backend architecture.

---

## Table of Contents

- [Overview](#overview)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Screenshots](#screenshots)
- [Getting Started](#getting-started)
  - [Prerequisites](#prerequisites)
  - [Installation](#installation)
  - [Environment Configuration](#environment-configuration)
  - [Running the Project](#running-the-project)
- [Features](#features)
- [Dependencies](#dependencies)
- [Contributing](#contributing)
- [Author](#author)
- [License](#license)

---

## Overview

Adnavce Ecommerce System is a full-stack e-commerce application developed using Django on the backend and a Node.js-powered frontend toolchain with Tailwind CSS and vanilla JavaScript. It connects to a PostgreSQL database via psycopg2 and is structured for scalability, maintainability, and ease of deployment.

This project was built with real-world use cases in mind, including multi-product catalog management, user authentication, shopping cart functionality, and an admin panel for store management.

---

## Tech Stack

**Backend**
- Python 3.x
- Django
- PostgreSQL (via psycopg2-binary)

**Frontend**
- Node.js (build tooling)
- Tailwind CSS
- JavaScript (vanilla)
- HTML5

**Other Tools**
- Django REST Framework (API layer)
- Django Allauth (authentication)
- Pillow (image handling)
- Whitenoise (static file serving)
- django-crispy-forms (form rendering)

---

## Project Structure

```
Adnavce_Ecommerce_System/
├── core/                   # Main Django app
├── products/               # Product catalog and management
├── orders/                 # Order processing and tracking
├── users/                  # User authentication and profiles
├── cart/                   # Shopping cart logic
├── static/                 # Static assets (CSS, JS, images)
├── templates/              # HTML templates
├── docs/
│   └── images/
│       ├── screenshots/    # UI screenshots
│       └── logos/          # Project logos
├── requirements.txt        # Python dependencies
├── package.json            # Node.js dependencies
├── tailwind.config.js      # Tailwind CSS configuration
├── manage.py
└── README.md
```

---

## Screenshots

**Home Page**

![Home Page](docs/images/screenshots/home.png)

**Product Catalog**

![Product Catalog](docs/images/screenshots/catalog.png)

**Product Detail**

![Product Detail](docs/images/screenshots/product-detail.png)

**Shopping Cart**

![Shopping Cart](docs/images/screenshots/cart.png)

**Checkout**

![Checkout](docs/images/screenshots/checkout.png)

**Admin Dashboard**

![Admin Dashboard](docs/images/screenshots/admin.png)

---

## Getting Started

Follow the steps below to set up the project on your local machine for development and testing.

### Prerequisites

Make sure the following are installed on your system before proceeding:

- Python 3.8 or higher
- pip
- Node.js and npm
- PostgreSQL
- Git

### Installation

1. Clone the repository:

```bash
git clone https://github.com/MisganaShimelis/Adnavce_Ecommerce_System.git
cd Adnavce_Ecommerce_System
```

2. Create and activate a virtual environment:

```bash
python -m venv venv
source venv/bin/activate        # On Windows: venv\Scripts\activate
```

3. Install Python dependencies:

```bash
pip install -r requirements.txt
```

4. Install Node.js dependencies and build Tailwind CSS:

```bash
npm install
npm run build
```

### Environment Configuration

Create a `.env` file in the root directory and add the following variables:

```env
SECRET_KEY=your_django_secret_key
DEBUG=True
ALLOWED_HOSTS=localhost,127.0.0.1

DB_NAME=your_database_name
DB_USER=your_database_user
DB_PASSWORD=your_database_password
DB_HOST=localhost
DB_PORT=5432

EMAIL_HOST=smtp.your-email-provider.com
EMAIL_PORT=587
EMAIL_HOST_USER=your_email@example.com
EMAIL_HOST_PASSWORD=your_email_password
```

### Running the Project

1. Apply database migrations:

```bash
python manage.py migrate
```

2. Create a superuser for admin access:

```bash
python manage.py createsuperuser
```

3. Collect static files:

```bash
python manage.py collectstatic
```

4. Start the development server:

```bash
python manage.py runserver
```

Visit `http://127.0.0.1:8000` in your browser to access the application.
The admin panel is available at `http://127.0.0.1:8000/admin`.

---

## Features

- User registration, login, and profile management
- Product catalog with category filtering and search
- Product detail pages with image galleries
- Shopping cart with real-time quantity updates
- Secure checkout flow
- Order placement and order history tracking
- Admin dashboard for product, order, and user management
- Responsive design across all screen sizes
- Static file optimization with Whitenoise
- Form validation with django-crispy-forms

---

## Dependencies

The full list of Python dependencies is available in `requirements.txt`. Key packages include:

```
Django
psycopg2-binary
djangorestframework
django-allauth
django-crispy-forms
Pillow
whitenoise
python-decouple
```

Node.js dependencies are listed in `package.json` and primarily cover the Tailwind CSS build process.

---

## Contributing

Contributions are welcome. To contribute:

1. Fork the repository
2. Create a new branch: `git checkout -b feature/your-feature-name`
3. Commit your changes: `git commit -m "Add your feature"`
4. Push to the branch: `git push origin feature/your-feature-name`
5. Open a pull request

Please ensure your code follows the existing structure and is well documented.

---

## Author

**Misgana Shimelis**
GitHub: [MisganaShimelis](https://github.com/MisganaShimelis)

---

## License

This project is licensed under the MIT License. You are free to use, modify, and distribute this project with proper attribution.
