## 2024-05-24 - Hardcoded MySQL Credentials
**Vulnerability:** MySQL credentials (`user='root'`, `password='1234'`) were hardcoded in `first_pass_code`.
**Learning:** The legacy script `first_pass_code` contained hardcoded credentials for local MySQL development, which presents a critical risk if this code were deployed or shared.
**Prevention:** Use environment variables (e.g., `os.environ.get('MYSQL_USER')`, `os.environ.get('MYSQL_PASSWORD')`) to pass credentials dynamically to PySpark jobs.
