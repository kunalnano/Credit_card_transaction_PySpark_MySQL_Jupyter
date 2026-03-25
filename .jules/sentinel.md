## 2024-03-25 - Hardcoded Database Credentials
**Vulnerability:** Hardcoded database credentials (`root` and `1234`) were found in multiple places in `first_pass_code` when establishing JDBC connections to MySQL.
**Learning:** Hardcoding credentials in source code exposes sensitive information to anyone with access to the codebase, which can lead to unauthorized database access.
**Prevention:** Database credentials should be provided via environment variables (e.g., `MYSQL_USER` and `MYSQL_PASSWORD`) or a secure secrets management system to avoid hardcoding them in the source code.
