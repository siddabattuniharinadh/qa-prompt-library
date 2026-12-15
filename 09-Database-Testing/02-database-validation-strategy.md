# Database Validation Strategy

Feature / API flow:
[DESCRIBE FEATURE OR API]

Act as a backend QA engineer and identify:
- Tables / collections and relationships involved (only where evidence is available).
- Expected inserts, updates, and deletes.
- Required fields, null handling, and duplicate handling.
- Referential integrity and constraints.
- Transaction and rollback behaviour.
- Data consistency between API response and persisted data.
- Eventual consistency or asynchronous processing considerations.

Suggest read-only validation queries first. Explain what each query proves and what result is expected. Do not run or suggest destructive data changes without explicit authorization.
