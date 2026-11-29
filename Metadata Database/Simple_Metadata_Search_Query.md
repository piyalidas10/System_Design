# Simple Metadata Search Query Example

A simple example using the Enterprise RAG application.

---

## 1. Sample metadata records

PostgreSQL `documents` table:

| document_id | file_name       | department | year | file_type |
|-------------|-----------------|------------|------|-----------|
| DOC101      | Banking.pdf     | Banking    | 2026 | PDF       |
| DOC102      | HR_Policy.pdf   | HR         | 2026 | PDF       |
| DOC103      | Security.pdf    | IT         | 2025 | PDF       |
| DOC104      | Banking_FAQ.pdf | Banking    | 2025 | PDF       |

---

## 2. Simple metadata search query

**Requirement:** Find all documents belonging to the Banking department.

```sql
SELECT *
FROM documents
WHERE department = 'Banking';
```

**Result:**

| document_id | file_name       | department |
|-------------|-----------------|------------|
| DOC101      | Banking.pdf     | Banking    |
| DOC104      | Banking_FAQ.pdf | Banking    |

---

## 3. Search using multiple metadata fields

**Requirement:** Find Banking documents uploaded in 2026.

```sql
SELECT *
FROM documents
WHERE department = 'Banking'
  AND year = 2026;
```

**Result:** `Banking.pdf`

---

## 4. Search using partial file name

**Requirement:** Find documents whose names contain the word *Banking*.

```sql
SELECT *
FROM documents
WHERE file_name ILIKE '%Banking%';
```

**Result:**

- `Banking.pdf`
- `Banking_FAQ.pdf`

---

## 5. Metadata search using Qdrant

The same kind of filtering can happen in the AI search system.

Qdrant stores payloads like this:

```json
{
  "document_id": "DOC101",
  "file_name": "Banking.pdf",
  "department": "Banking",
  "year": 2026
}
```

A Qdrant metadata filter:

```python
from qdrant_client.models import Filter, FieldCondition, MatchValue

metadata_filter = Filter(
    must=[
        FieldCondition(
            key="department",
            match=MatchValue(value="Banking")
        ),
        FieldCondition(
            key="year",
            match=MatchValue(value=2026)
        )
    ]
)
```

This filter can be passed to a Qdrant vector search to restrict the search to matching records.

---

## 6. Understand the difference

| | Normal metadata search | AI semantic search + metadata filter |
|---|---|---|
| Example | `SELECT * FROM documents WHERE department = 'Banking';` | Question: *"What are the bank account opening rules?"* |
| Metadata filter | `department = 'Banking'` | `department = Banking` |
| Search method | Search by metadata fields | Vector search: find semantically relevant chunks |
| Finds | Records by descriptive fields | Content by meaning + metadata |

> **Remember:** Metadata search finds records using their descriptive fields. AI semantic search finds relevant content based on meaning. You can combine both to build powerful enterprise search systems.
