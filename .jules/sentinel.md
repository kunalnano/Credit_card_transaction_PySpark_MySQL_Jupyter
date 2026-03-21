## 2024-05-24 - Hardcoded Database Credentials in Python Script
**Vulnerability:** Found hardcoded database credentials (`user='root'`, `password='1234'`) in `first_pass_code` for connecting to the MySQL database.
**Learning:** These credentials were kept directly in source code instead of using a configuration file or environment variables, potentially exposing the database to unauthorized access.
**Prevention:** Always use environment variables (e.g., `os.environ.get('MYSQL_USER')`) or a secure secrets management service to load sensitive credentials. Additionally, validate that the environment variables exist during startup and fail securely if missing.
