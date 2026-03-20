## 2024-03-20 - Remove Hardcoded Database Credentials
**Vulnerability:** Hardcoded MySQL database credentials (`user='root'`, `password='1234'`) were found directly in the PySpark script (`first_pass_code`).
**Learning:** Hardcoded credentials in source code (especially big data scripts) pose a critical risk of exposing database access to anyone with read access to the repository.
**Prevention:** Database credentials must always be provided via environment variables (e.g., `MYSQL_USER` and `MYSQL_PASSWORD`) or a secure secret management system, and never committed to version control. Always explicitly validate their presence and fail securely if missing.
