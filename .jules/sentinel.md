## 2025-03-10 - Hardcoded Database Credentials
**Vulnerability:** Found hardcoded database credentials (`user='root'` and `password='1234'`) in `first_pass_code` for connecting to the MySQL database.
**Learning:** Hardcoded secrets in code pose a severe security risk as they could be exposed when committing code, allowing unauthorized access to the database.
**Prevention:** Instead of storing credentials directly in the code, fetch them securely using environment variables or a secrets management system at runtime, explicitly handling cases where they are missing.
