## 2026-03-04 - Hardcoded Database Credentials
**Vulnerability:** MySQL root credentials ('root', '1234') were hardcoded directly in the PySpark script `first_pass_code`.
**Learning:** Legacy scripts used for rapid prototyping often bypass standard secret management. The `.options()` method in PySpark JDBC readers is a common hiding place for these credentials.
**Prevention:** Database credentials must always be injected via environment variables (e.g., `MYSQL_USER`, `MYSQL_PASSWORD`) and explicitly validated to fail fast and securely before executing PySpark jobs.
