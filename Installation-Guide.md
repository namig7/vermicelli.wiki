# Installation Guide

Follow these steps to set up the Vermicelli application on your system.

## Prerequisites
- Python 3.8 or higher
- PostgreSQL
- Git
- Node.js (for frontend)
- Docker (optional)

## Steps

### 1. Clone the Repository
```bash
git clone <repository-url>
cd vermicelli

### 2. Set Up the Virtual Environment
```bash
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt

### 3. Configure the Database
Create a PostgreSQL database and update the main.py configuration:
```bash
app.config['SQLALCHEMY_DATABASE_URI'] = 'postgresql://<username>:<password>@localhost/<database_name>'

Run migrations:
```bash
flask db init
flask db migrate
flask db upgrade

4. Start the Server
```bash
flask run
Access the app at http://127.0.0.1:5000.

