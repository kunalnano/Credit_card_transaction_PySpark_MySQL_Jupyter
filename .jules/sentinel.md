## 2024-05-18 - Hardcoded Database Credentials in PySpark Data Pipelines
**Vulnerability:** Database credentials (root:1234) were hardcoded in multiple `jdbc` connection options in `first_pass_code`, exposing sensitive access to version control.
**Learning:** Legacy PySpark scripts often embed credentials directly to bypass local execution friction, violating secure configuration practices.
**Prevention:** Always source database credentials via environment variables (`MYSQL_USER`, `MYSQL_PASSWORD`) and raise an explicit error (e.g., `ValueError`) if missing to fail securely.