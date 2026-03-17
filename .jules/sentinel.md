## 2024-03-17 - Hardcoded Database Credentials

**Vulnerability:** Hardcoded MySQL username and password ('root' and '1234') were found directly in the PySpark data pipeline script (`first_pass_code`) when establishing JDBC connections.
**Learning:** Hardcoded credentials are a critical security risk as they expose the database to unauthorized access if the codebase is compromised or exposed.
**Prevention:** Always use environment variables (e.g., `os.environ.get('MYSQL_USER')`) or a secure secrets management system to provide credentials to the application at runtime, and include explicit validation to fail securely if these are missing.
