## 2024-05-18 - Hardcoded PySpark JDBC Credentials
**Vulnerability:** Database credentials (`user` and `password` properties) were hardcoded directly in `first_pass_code` for connecting to the local `Al` MySQL database with PySpark.
**Learning:** Hardcoded credentials are a critical security risk as they can be extracted directly from the codebase.
**Prevention:** Database credentials should always be loaded dynamically and securely via environment variables at runtime, and their presence explicitly checked and validated to prevent exposing unexpected context.