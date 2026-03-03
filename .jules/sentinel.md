## 2025-03-03 - Database Credentials Hardcoded & Absolute File Paths

**Vulnerability:** Found hardcoded database credentials (`user='root'` and `password='1234'`) embedded directly in PySpark JDBC connections. Also found hardcoded absolute file paths matching legacy personal environments (`/Users/fanrui/Al/...`).

**Learning:** Legacy data processing code often ships with prototype environment settings. Hardcoding secrets in scripts creates significant security exposures when code is shared or version-controlled. Absolute paths inherently make the code non-portable.

**Prevention:** Always source sensitive parameters like database credentials from external configuration or environment variables. Enforce configuration-driven design and containerized/relative paths as part of the pipeline architecture from day one.
