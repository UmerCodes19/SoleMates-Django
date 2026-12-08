<div align="center">
  <img src="docs/assets/solemates-logo.jpeg" width="120" alt="SoleMates Logo" />

  <h1>SoleMates — Django Footwear Storefront</h1>

  **A full-stack e-commerce footwear platform built with Django and Microsoft SQL Server, featuring catalog browsing, cart & checkout, inventory management, and audit trails.**

  ![Django](https://img.shields.io/badge/Django-Backend-092E20?style=for-the-badge&logo=django&logoColor=white)
  ![Python](https://img.shields.io/badge/Python-Web_App-1E3A5F?style=for-the-badge&logo=python&logoColor=white)
  ![MSSQL](https://img.shields.io/badge/Database-MSSQL-B91C1C?style=for-the-badge&logo=microsoftsqlserver&logoColor=white)

  <p>
    <a href="#storefront--admin-features">Features</a> &bull;
    <a href="#data-model--audit-trail">Data Model</a> &bull;
    <a href="#project-layout">Layout</a> &bull;
    <a href="#local-setup">Setup</a>
  </p>
</div>

---

## Storefront & Admin Features

**SoleMates-Django** extends the static SoleMates storefront into a database-backed Django web application with custom user authentication, product variant management, shopping cart & billing workflows, and an admin dashboard.

<div align="center">
  <img src="docs/assets/solemates-preview.png" alt="SoleMates Storefront Preview" width="800" />
</div>

- **Catalog & Discovery:** Product listings (`Product`, `ProductDetails`), `NewArrival`, `BestSeller`, `RelatedProducts`, and `SearchProduct` views.
- **Cart & Orders:** Persistent `Cart` / `CartItem` management, `Customer` & `BillingDetails` capture, and `Order` / `OrderItem` processing.
- **Inventory & Auditing:** Live `Stock` tracking paired with `ProductAudit`, `StockAudit`, and `OrderAudit` records.
- **Admin Dashboard:** Custom dashboard integration (`store/dashboard.py`, `django-jet` / admin assets).

---

## Data Model & Audit Trail

```mermaid
flowchart LR
    Customer["Customer & User"] --> Cart["Cart / CartItem"]
    Cart --> Order["Order & OrderItem"]
    Order --> Billing["BillingDetails"]
    Product["Product & ProductDetails"] --> Stock["Stock"]
    Product --> Order
    Product --> Audit["ProductAudit / StockAudit / OrderAudit"]
```

---

## Project Layout

```text
SoleMates-Django/
├── shoestore/          # Django project settings (MSSQL engine), root URLs, WSGI/ASGI
├── store/              # Core app: models, views, signals, context_processors, dashboard, admin
├── templates/          # HTML storefront & dashboard templates
├── static/             # CSS, JS, fonts, and storefront assets
├── media/              # Uploaded media
└── manage.py
```

---

## Local Setup

**Prerequisites:** Python 3.x, Django, Microsoft SQL Server (plus ODBC Driver & `mssql-django` / `pyodbc` matching `shoestore/settings.py`).

```bash
git clone https://github.com/UmerCodes19/SoleMates-Django.git
cd SoleMates-Django
```

1. Configure your MSSQL database credentials in `shoestore/settings.py`.
2. Run migrations and start the development server:
   ```bash
   python manage.py migrate
   python manage.py createsuperuser
   python manage.py runserver
   ```
