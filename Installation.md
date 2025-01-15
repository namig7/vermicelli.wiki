
Vermicelli is a Python (Flask) + PostgreSQL application for tracking and incrementing software versions using Semantic Versioning principles. This guide covers both **Docker** and **Non-Docker** setups.

---

## 1. Prepare the `.env` File

Create (or copy) a file named **`.env`** in the project root:

```bash
JWT_SECRET_KEY=your_jwt_secret_key
SECRET_KEY=your_secret_key
SESSION_TYPE=filesystem

DB=verdb
DB_USER=postgres
DB_PASSWORD=postgres
DB_HOST=localhost
DB_PORT=5432

# Multiple users (username:password pairs separated by semicolons)
USERS=admin:password;testuser:testpass
```

* JWT_SECRET_KEY / SECRET_KEY: For Flask security and JWT authentication.
* DB / DB_USER / DB_PASSWORD: PostgreSQL database settings.
* USERS: Semicolon-separated credentials for Vermicelli.

## 2. Docker Installation

### 2.1 Using Docker Compose

Copy .env to your working directory.

Run:
```bash
docker-compose up -d
```
postgres (database) will start.
vermicelli container will launch on port 8000 (mapped to host’s 8000:8000).

### 2.2 Using Dockerfile Directly
Build the image:
```bash
docker build -t vermicelli:latest
```
Run the container:
```bash
docker run -d --name vermicelli \
  --env-file .env \
  -p 8000:8000 \
  vermicelli:latest
```
Vermicelli is now available at http://localhost:8000.

## 3. Non-Docker Installation

Install Python 3.10+ and PostgreSQL.

Clone or download the project:
```bash
git clone https://github.com/namig7/vermicelli.git
cd vermicelli
```
Create a virtual environment (recommended):
```bash
python -m venv venv
source venv/bin/activate  # Linux/Mac
# or: venv\Scripts\activate  # Windows
```
Install dependencies:
```bash
pip install -r requirements.txt
```
Set up .env with your custom credentials.
Run migrations (if needed):
flask db upgrade
Start the app:
python main.py
The server listens on http://0.0.0.0:8000 by default (you can change this in your code if needed).