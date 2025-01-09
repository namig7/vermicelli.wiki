Vermicelli provides a REST API integration.

## Authentication
Authenticate with the API using a JWT token:
```bash
curl -X POST -H "Content-Type: application/json" \
-d '{"username": "admin", "password": "password"}' \
http://localhost:8000/api/login

## Version Update
