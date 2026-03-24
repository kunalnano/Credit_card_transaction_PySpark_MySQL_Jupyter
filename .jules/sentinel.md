## 2024-05-20 - Hardcoded Database Credentials in PySpark Script
**Vulnerability:** Hardcoded MySQL database credentials (`user='root'`, `password='1234'`) were found in multiple places in the `first_pass_code` PySpark script.
**Learning:** Hardcoding secrets directly in code makes them easily accessible to anyone who has access to the repository, potentially leading to unauthorized database access.
**Prevention:** Always retrieve database credentials and other sensitive information from environment variables or secure vault systems rather than hardcoding them in the source code.
