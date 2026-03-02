## 2025-03-02 - [CRITICAL] Hardcoded Database Credentials in Codebase
**Vulnerability:** The `first_pass_code` script contained hardcoded MySQL database credentials (`user='root'`, `password='1234'`) used for JDBC connections.
**Learning:** Hardcoded secrets in version control pose a severe risk of exposing database access to unauthorized parties. The PySpark script lacked a secure configuration mechanism.
**Prevention:** Extract sensitive information into environment variables (e.g., `os.environ.get('MYSQL_USER')`) and raise a fail-fast error (like `ValueError`) if the required environment variables are not set during application startup.
