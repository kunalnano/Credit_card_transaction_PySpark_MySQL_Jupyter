## 2024-05-18 - Hardcoded Database Credentials in Data Pipelines
**Vulnerability:** Hardcoded database credentials (`user='root'`, `password='1234'`) were found scattered across PySpark data pipeline code, making secrets easily accessible in the codebase.
**Learning:** Initial prototypes or legacy data pipeline scripts frequently hardcode database connection properties to bypass authentication setup, leaving secrets scattered across the repository.
**Prevention:** Enforce fetching database credentials via environment variables (`MYSQL_USER`, `MYSQL_PASSWORD`) with strict validation to fail fast if missing, and avoid hardcoding secrets directly in the source code.
