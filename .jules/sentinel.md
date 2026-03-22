## 2024-05-24 - Hardcoded MySQL Credentials
**Vulnerability:** MySQL credentials (user='root', password='1234') were hardcoded in multiple JDBC connections in `first_pass_code`.
**Learning:** Legacy PySpark scripts in this repository often contain hardcoded credentials instead of using secure environment variables.
**Prevention:** Always load database credentials via environment variables (`os.environ.get`) and explicitly validate their presence before attempting connections.
