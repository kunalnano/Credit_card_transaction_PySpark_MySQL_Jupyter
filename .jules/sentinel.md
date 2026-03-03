## 2024-05-24 - Hardcoded Database Credentials
**Vulnerability:** Hardcoded database credentials (`root` / `1234`) were found in `first_pass_code`.
**Learning:** Hardcoding secrets directly in the code makes them visible to anyone with access to the source code repository, increasing the risk of unauthorized database access.
**Prevention:** Always retrieve database credentials and other secrets dynamically from the environment (e.g., using `os.environ.get('MYSQL_USER')`), and ensure the application fails securely (e.g., raises a `ValueError`) if they are missing.
