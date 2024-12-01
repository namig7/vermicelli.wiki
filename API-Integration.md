
---

### **Page 4: API Integration**
**Title:** `API Integration`

**Content:**
```markdown
# API Integration

Vermicelli provides a REST API for programmatic control.

## Authentication
Authenticate with the API using a JWT token:
```bash
curl -X POST -H "Content-Type: application/json" \
-d '{"username": "admin", "password": "password"}' \
http://localhost:8000/api/login
