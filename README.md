# AgriConnect Uganda

AgriConnect is a Django + MongoDB web application that connects Ugandan farmers directly with buyers for fresh agricultural produce, fair pricing, and streamlined ordering.

---

## Features

- **Public Pages**
  - Home page (`/`), Produce catalog (`/products/`), Market Prices (`/market-prices/`), and About (`/about/`)
- **Role-Based Authentication & Recovery**
  - Registration (`/register/`) and login (`/login/`) for **Farmers**, **Buyers**, and **Admins**
  - Security-question password recovery flow (`/api/password-reset/`)
- **Farmer Dashboard (`/farmer-dashboard/`)**
  - Add, edit, and delete produce listings (reviewed by Admin before appearing to buyers)
  - View incoming orders and update profile details / profile photo
- **Buyer Dashboard (`/buyer-dashboard/`)**
  - Browse approved produce listings, place orders, track order history, and manage profile
- **Admin Dashboard (`/admin-dashboard/`)**
  - Manage farmer and buyer accounts (approve, suspend, delete)
  - Approve, reject, or delete produce listings
  - Monitor platform orders, summary reports, and admin profile

---

## Tech Stack

- **Backend:** Django (`django-mongodb-backend`), PyMongo
- **Database:** MongoDB Atlas (`agriconnect` database)
- **Frontend:** Django Templates, HTML, CSS, Vanilla JavaScript
- **Static & Media:** WhiteNoise, Pillow
- **Server:** Gunicorn (for production deployment)

---

## Project Structure

```text
Agriconnect/
├── config/                 # Django project settings, URLs, WSGI/ASGI, Mongo admin apps
├── core/                   # Views, API endpoints, models, and admin config
├── mongo_migrations/       # MongoDB migrations for Django auth, admin, and contenttypes
├── static/                 # CSS stylesheets, JS (auth.js), and static images
├── templates/              # HTML templates and dashboards
├── .env.example            # Example environment variables
├── build.sh                # Deployment build script (collectstatic + migrate)
├── manage.py               # Django management CLI
├── Procfile                # Gunicorn web process definition
└── requirements.txt        # Python dependencies
```

---

## Local Setup

1. **Create and activate a virtual environment** (or use the existing `venv`):
   ```bash
   python -m venv venv
   # Windows
   venv\Scripts\activate
   ```

2. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

3. **Configure environment variables:**
   Copy `.env.example` to `.env` and fill in your values:
   ```env
   DJANGO_SECRET_KEY=your-secret-key
   DEBUG=True
   ALLOWED_HOSTS=localhost,127.0.0.1
   CSRF_TRUSTED_ORIGINS=http://127.0.0.1:8000,http://localhost:8000
   MONGODB_URI=mongodb+srv://<db_username>:<db_password>@<cluster>.mongodb.net/?retryWrites=true&w=majority
   MONGODB_DB_NAME=agriconnect
   ```

4. **Apply migrations and run the server:**
   ```bash
   python manage.py migrate
   python manage.py runserver
   ```
   Open `http://127.0.0.1:8000/` in your browser.

---

## Admin Credentials

Admin accounts authenticate against Django's `auth_user` collection (`is_staff` or `is_superuser` required) via the **Admin** tab on `/login/` and redirect to `/admin-dashboard/`.

- **Login URL:** `/login/` (select the **Admin** tab)
- **Username:** `Fahad`
- **Password:** `Fahadk0!`

> [!WARNING]
> Keep these credentials private or change the admin password if you make this repository public on GitHub.

### Creating or Resetting an Admin Account
If you need to create a new admin user or reset an existing admin's password, run:
```bash
# Create a new admin superuser
python manage.py createsuperuser

# Or reset an existing admin's password
python manage.py changepassword <username>
```

---

## Deployment (Render)

- **Build command:** `./build.sh`
- **Start command:** `gunicorn config.wsgi:application` (defined in `Procfile`)
- Set `DJANGO_SECRET_KEY`, `DEBUG=False`, `MONGODB_URI`, `MONGODB_DB_NAME`, `ALLOWED_HOSTS`, and `CSRF_TRUSTED_ORIGINS` in your hosting environment variables.
