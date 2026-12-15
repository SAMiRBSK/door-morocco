# Door Morocco

**A luxury tourism platform for discovering Moroccan cities, hotels and local guides — with prices compared across booking sites.**

Door Morocco is my final-year project (PFE) for my Web Developer diploma at École SAGIM, Marrakech. Visitors explore Moroccan cities and compare hotel and guide prices from different affiliate sites in one place, with the cheapest option highlighted. Hotels and guides can register as partners, and an admin approves them before they appear on the site.

## Cities

Marrakech · Chefchaouen · Fes · Essaouira · Merzouga · Tangier

## Features

**For visitors**
- City pages with photos and descriptions
- Hotels and guides listed by city
- Affiliate price comparison, with the cheapest link highlighted

**For partners (hotels and guides)**
- Registration and login with hashed passwords
- A dashboard to add and delete their own services, with image uploads
- New partners and services wait for admin approval before going live

**For the admin**
- Approve or reject new partners and services
- A notifications feed for new partners, new services and approvals

## Tech stack

| Part | Tools |
| --- | --- |
| Backend | Python, Flask, Jinja2 |
| Database | MySQL (`mysql-connector-python`) |
| Frontend | HTML, CSS, JavaScript |
| Other | Flask-Mail, python-dotenv, Gunicorn |

## Project structure

```
door-morocco/
├── app.py              # Flask application and routes
├── config.py           # App and database configuration
├── schema.sql          # MySQL database schema and seed data
├── requirements.txt    # Python dependencies
├── templates/          # Jinja2 HTML templates
└── static/             # CSS, JavaScript and images
```

## Getting started

You need Python 3 and MySQL installed.

```bash
# 1. Clone the repository
git clone https://github.com/SAMiRBSK/door-morocco.git
cd "door-morocco/PROJECT PFF SAGIM/door-morocco"

# 2. Create a virtual environment and install dependencies
python -m venv venv
source venv/bin/activate   # Windows: venv\Scripts\activate
pip install -r requirements.txt

# 3. Create the database (creates the door_morocco database,
#    its tables, and sample cities)
mysql -u root -p < schema.sql

# 4. Configure your database connection
#    Set your MySQL settings the way config.py expects
#    (see config.py — never commit real passwords).

# 5. Run the app
python app.py
```

Then open the local address Flask prints in your terminal.

## What I learned

Building Door Morocco taught me how a full-stack app fits together: designing a relational database with foreign keys, authentication with hashed passwords and user roles (admin / partner), approval workflows, file uploads, and server-side templates with Flask and Jinja2.

## Author

**Samir Bousouka** — Web Developer, École SAGIM (2026), based in Marrakech, Morocco.
GitHub: [@SAMiRBSK](https://github.com/SAMiRBSK)
