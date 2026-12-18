# Task creation from HTTP to SQL

**Question**  Does the API persist the same task it returns?

On 18 December 2026, Newman ran the [Postman collection](STM.postman_collection.json) against a local FastAPI development copy of STM. The server used a fresh SQLite file and a simulated owner, following the project's test fixture. This run covers the write path. It excludes live authentication, PostgreSQL and the deployed site.

## Reproduce the check

1. Start STM against an isolated test database. Import the collection in Postman and set `baseUrl` to the test server. If authentication is enabled, configure a test user's bearer token locally. Keep it out of exports.
2. Send **Create a task** once. Each run inserts a new row. Check the HTTP status, ID and task fields in the response.
3. Open the same database in a separate SQL connection. Bind `:task_id` to the returned ID and compare all six fields. Compare the date portion of the stored timestamp.

```sql
SELECT id, title, description, status, estimated_time, deadline
FROM tasks
WHERE id = :task_id;
```

## Observed result

HTTP **200 OK**. All three Postman assertions passed. SQL returned exactly one matching row.

| Field | API | SQLite |
| --- | --- | --- |
| id | `4c0a17dc-c29a-4d9d-ad87-858a93a892d0` | `4c0a17dc-c29a-4d9d-ad87-858a93a892d0` |
| title | Review sprint notes | Review sprint notes |
| description | Check action items | Check action items |
| status | TODO | TODO |
| estimated_time | 15 | 15 |
| deadline | 2027-01-12 | 2027-01-12 00:00:00.000000 |
