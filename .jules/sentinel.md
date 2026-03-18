## 2024-05-20 - Hardcoded Database Credentials in Spark Script
**Vulnerability:** Found hardcoded database credentials (`user='root'`, `password='1234'`) directly in the source code of `first_pass_code`.
**Learning:** Hardcoded secrets allow anyone with read access to the source code to potentially access the database, circumventing all access controls.
**Prevention:** Database credentials must be provided via environment variables (e.g., `MYSQL_USER`, `MYSQL_PASSWORD`) or a secure secret management system, and should never be checked into version control.
