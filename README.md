# Royal Touch Salon

Royal Touch Salon is a Django-based salon website for showcasing services, managing home-service appointments, and selling salon products online.

## Features

- Salon services, gallery, about, and contact pages
- Home-service appointment booking with date and time-slot validation
- Email notifications for new bookings and contact messages
- Product catalog organized by category
- User registration and login
- Shopping cart with quantity management
- Razorpay payment integration for checkout
- Django admin dashboard for products, categories, bookings, and orders

## Tech Stack

- Python and Django
- SQLite
- HTML, CSS, Bootstrap, and JavaScript
- Pillow for image handling
- Razorpay Python SDK
- Gmail SMTP for email notifications

## Project Structure

```text
royaltouchsalon/
├── app1/                 # Salon pages, bookings, and contact forms
├── products/             # Products, cart, orders, and authentication
├── royaltouchsalon/      # Django project settings and URLs
├── static/               # CSS, JavaScript, fonts, and images
├── templates/            # HTML templates
└── manage.py
```

## Local Setup

### 1. Clone the repository

```bash
git clone https://github.com/Khushisen/royal-touch-salon.git
cd royal-touch-salon/royaltouchsalon
```

### 2. Create and activate a virtual environment

```bash
python -m venv venv

# macOS/Linux
source venv/bin/activate

# Windows
venv\Scripts\activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure environment variables

Create a `.env` file inside `royaltouchsalon/`:

```env
API_KEY=your-django-secret-key
EMAIL_HOST_USER=your-email@gmail.com
EMAIL_HOST_PASSWORD=your-email-app-password
RAZOR_KEY_ID=your-razorpay-key-id
RAZOR_KEY_SECRET=your-razorpay-key-secret
GOOGLE_MAPS_API_KEY=your-google-maps-api-key
```

For Gmail, use an app password rather than your normal account password.

### 5. Apply database migrations

```bash
python manage.py migrate
```

### 6. Create an admin account

```bash
python manage.py createsuperuser
```

### 7. Start the development server

```bash
python manage.py runserver
```

Open `http://127.0.0.1:8000/` in your browser.

## Main Routes

| Route | Purpose |
| --- | --- |
| `/` | Home page |
| `/services/` | Salon services and appointment booking |
| `/gallery/` | Salon gallery |
| `/about/` | About page and location |
| `/contact/` | Contact form |
| `/products/` | Product catalog |
| `/products/login/` | User login |
| `/products/signup/` | User registration |
| `/products/view-cart/` | Shopping cart |
| `/admin/` | Django administration |

## Environment Variables

| Variable | Description |
| --- | --- |
| `API_KEY` | Django secret key |
| `EMAIL_HOST_USER` | Gmail account used for sending email |
| `EMAIL_HOST_PASSWORD` | Gmail app password |
| `RAZOR_KEY_ID` | Razorpay API key ID |
| `RAZOR_KEY_SECRET` | Razorpay API secret |
| `GOOGLE_MAPS_API_KEY` | Google Maps JavaScript API key |

## Production Notes

Before deploying, update `DEBUG`, `ALLOWED_HOSTS`, `SECRET_KEY`, static-file configuration, email settings, and database configuration. Keep payment credentials and email app passwords outside source control.
