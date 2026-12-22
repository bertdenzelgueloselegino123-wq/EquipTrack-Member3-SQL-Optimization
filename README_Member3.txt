# EquipTrack — Member 3 Deliverables
## SQL Queries and Optimization (Elegino)

### Files
- `07_queries.sql` — Five complex SELECT queries and an `EXPLAIN (ANALYZE, BUFFERS)` example for each.
- `08_views.sql` — `v_available_equipment` and `v_active_borrowings`.
- `09_indexes.sql` — `idx_requests_status_due` and `idx_equipment_category`.

### Prerequisites
1. PostgreSQL database `equiptrack_db` exists.
2. The `equiptrack` schema and all approved tables/columns have been created.
3. Sample data has been inserted.
4. Execute scripts using an account with the required schema/table privileges.

### Recommended execution order
1. `07_queries.sql`
2. `08_views.sql`
3. `09_indexes.sql`

The queries are read-only. `EXPLAIN ANALYZE` runs the SELECT being measured. The views and indexes are created by their respective scripts.

### Important implementation notes
- All identifiers follow the shared EquipTrack schema specification.
- Philippine-local calendar dates (`Asia/Manila`) are used for overdue-day calculations.
- Actual borrowing counts include requests in `released` or `returned` status; pending and rejected requests are not counted as completed borrowing activity.
- Availability is calculated from equipment service status, condition, and outstanding released loans.
- The two required indexes are implemented. The optional `borrow_items(equipment_id)` index is not added because the assigned deliverable specifies two indexes.
- Query plans and performance results depend on the actual dataset, PostgreSQL version, statistics, and hardware. Do not invent or pre-report execution times. Run the EXPLAIN statements in your own database and save the actual output as evidence.
