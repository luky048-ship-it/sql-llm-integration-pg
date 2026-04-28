## 2025-05-15 - Information Leakage in PL/Python Functions
**Vulnerability:** Detailed internal error messages and stack traces from Python libraries (groq, sentence-transformers) were returned directly to database users.
**Learning:** Default exception handling in PL/Python3u can expose internal system details, environment variables, and library-specific metadata to any user capable of executing the function.
**Prevention:** Wrap all logic in try-except blocks. Log the full exception to the PostgreSQL server log using `plpy.log()` and return or raise a sanitized, generic error message to the user.
