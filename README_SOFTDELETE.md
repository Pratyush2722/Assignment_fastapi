
# NoteVault – Soft Delete Notes Implementation

## Overview

This enhancement introduces **Soft Delete functionality** to the NoteVault application.

Instead of permanently removing notes from the database when a user deletes them, notes are marked as deleted using a `deleted_at` timestamp.

This allows users to:

- Soft delete notes without permanently removing them.
- View deleted notes in a dedicated Trash section.
- Restore previously deleted notes.
- Permanently delete notes when they are no longer needed.

The implementation also ensures that all note operations remain scoped to the authenticated user, maintaining data ownership and security.

---

## Database Changes

### Notes Table

A new column has been added to the `notes` table:

| Column | Type | Description |
| --- | --- | --- |
| `deleted_at` | `DATETIME NULL` | Timestamp indicating when a note was soft deleted. |

### Soft Delete States

Notes can exist in two states:

| State | `deleted_at` Value | Description |
| --- | --- | --- |
| Active Note | `NULL` | Note is active and accessible. |
| Deleted Note | Timestamp | Note has been soft deleted. |

---

## Database Migration

Alembic is used to manage database schema changes.

### 1\. Generate Migration

Generate a migration file for the new `deleted_at` column:

bash

```bash
uv run alembic revision --autogenerate -m "add deleted_at to notes"
```

### 2\. Apply Migration

Apply the migration to the database:

bash

```bash
uv run alembic upgrade head
```

### 3\. Verify Current Revision

Check the current database migration revision:

bash

```bash
uv run alembic current
```

### 4\. Rollback One Revision

To revert the most recent migration:

bash

```bash
uv run alembic downgrade -1
```

---

## API Endpoints

The following endpoints are available for managing active and deleted notes.

### 1\. List Active Notes

**Endpoint:** `GET /notes`

- Returns all active notes belonging to the authenticated user.
- Deleted notes are excluded from the response.

**Filter condition:**

python

```python
note.deleted_at is None
```

### 2\. Create Note

**Endpoint:** `POST /notes`

- Creates a new note.
- Newly created notes are active by default.
- The `deleted_at` field is initialized to `NULL`.

### 3\. Get Note

**Endpoint:** `GET /notes/{note_id}`

- Retrieves a specific active note.
- Only notes belonging to the authenticated user can be accessed.
- Deleted notes return `404 Not Found`.

### 4\. Update Note

**Endpoint:** `PATCH /notes/{note_id}`

- Updates an existing active note.
- Deleted notes cannot be updated.
- Returns `404 Not Found` if the note is deleted or does not belong to the authenticated user.

### 5\. Soft Delete Note

**Endpoint:** `DELETE /notes/{note_id}`

- Marks a note as deleted without permanently removing it from the database.
- Sets the `deleted_at` field to the current UTC timestamp.

**Implementation:**

python

```python
note.deleted_at = datetime.now(UTC)
```

**Response:**

http

```http
204 No Content
```

### 6\. View Deleted Notes (Trash)

**Endpoint:** `GET /notes/trash`

- Returns all soft-deleted notes belonging to the authenticated user.
- Only notes with a non-NULL `deleted_at` value are included.

**Filter condition:**

python

```python
note.deleted_at is not None
```

### 7\. Restore Note

**Endpoint:** `POST /notes/{note_id}/restore`

- Restores a previously soft-deleted note.
- Changes the `deleted_at` field back to `NULL`.
- The restored note becomes available in the active notes listing.

**Implementation:**

python

```python
note.deleted_at = None
```

**Response:**

http

```http
200 OK
```

### 8\. Permanently Delete Note

**Endpoint:** `DELETE /notes/{note_id}/permanent`

- Permanently removes a soft-deleted note from the database.
- This operation cannot be undone.
- Only notes belonging to the authenticated user can be permanently deleted.

**Implementation:**

python

```python
db.delete(note)
```

**Response:**

http

```http
204 No Content
```

---

## Service Layer Enhancements

The service layer has been enhanced with helper methods to separate active and deleted note retrieval.

### 1\. `get_active_note()`

- Retrieves only active notes.
- Ensures that `deleted_at` is `NULL`.
- Prevents deleted notes from being accessed through regular note operations.

**Condition:**

python

```python
note.deleted_at is None
```

### 2\. `get_deleted_note()`

- Retrieves only soft-deleted notes.
- Ensures that `deleted_at` is not `NULL`.
- Used for restoring and permanently deleting notes.

**Condition:**

python

```python
note.deleted_at is not None
```

---

## Ownership and Security

All note operations remain scoped to the authenticated user through JWT authentication.

Users can only perform operations on their own notes.

### Security Rules

- Users can view only their own active notes.
- Users can view only their own deleted notes.
- Users can update only their own active notes.
- Users can restore only their own deleted notes.
- Users can permanently delete only their own deleted notes.

### Unauthorized Access

If a user attempts to access or modify another user's note, the API returns:

http

```http
404 Not Found
```

This ensures that users cannot access other users' data through note IDs.

---

## Manual Verification

The implementation was manually tested using Swagger UI and an API client.

### 1\. Active Notes

- [x]Create a new note.
- [x]List all active notes.
- [x]Retrieve a specific note.
- [x]Update an existing note.

### 2\. Soft Delete

- [x]Soft delete a note.
- [x]Verify that the deleted note no longer appears in `GET /notes`.
- [x]Verify that accessing the deleted note through `GET /notes/{note_id}` returns `404 Not Found`.

### 3\. Trash

- [x]Verify that deleted notes appear in `GET /notes/trash`.
- [x]Verify that only the authenticated user's deleted notes are returned.

### 4\. Restore

- [x]Restore a previously deleted note.
- [x]Verify that its `deleted_at` value becomes `NULL`.
- [x]Verify that the restored note appears again in `GET /notes`.

### 5\. Permanent Delete

- [x]Soft delete a note.
- [x]Permanently delete the note.
- [x]Verify that the note is removed from the database.

### 6\. Authorization

- [x]Verify that one user cannot access another user's notes.
- [x]Verify that one user cannot restore another user's notes.
- [x]Verify that one user cannot permanently delete another user's notes.

---

## Technology Stack

The NoteVault application uses the following technologies:

| Technology | Purpose |
| --- | --- |
| **FastAPI** | Backend REST API framework |
| **SQLAlchemy 2.0** | ORM and database operations |
| **Alembic** | Database migration management |
| **MySQL** | Relational database |
| **Pydantic v2** | Data validation and serialization |
| **JWT Authentication** | Authentication and authorization |
| **uv** | Python package and environment management |

---

## Summary

The Soft Delete enhancement introduces a complete note deletion lifecycle to NoteVault.

### Key Features

- **Soft Delete:** Notes are marked as deleted using the `deleted_at` timestamp instead of being immediately removed from the database.
- **Trash Management:** Users can view all their deleted notes through a dedicated trash endpoint.
- **Restore Notes:** Users can restore deleted notes and make them active again.
- **Permanent Delete:** Users can permanently remove notes from the database.
- **Ownership Protection:** All operations enforce authenticated user ownership.
- **Backward Compatibility:** Existing note functionality continues to work for active notes.

With this enhancement, NoteVault provides a safer and more flexible note management experience while maintaining data integrity and user-level access control.