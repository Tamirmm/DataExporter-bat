# LoggerSQLExporter.py — Explained

## What is this file?
This file handles **all communication with SQL Server**. It receives formatted data dictionaries from `LoggerPduProcessor` and inserts them into the correct database tables.

## What does it do?
- Manages a pool of `Exporter` instances — one per database table.
- Each `Exporter` runs its own **thread** for non-blocking inserts.
- Batches `EntityLocations` inserts for performance.
- Handles SQL deadlocks with automatic retries.

---

## Key Classes

### `Exporter` (class, line 40)
One instance per SQL table (e.g., one for `EntityLocations`, one for `Entities`, one for `FirePdu`, etc.).

**How it works:**
1. Data arrives via `add_data()` — appended to an internal list (thread-safe with a `Lock`).
2. The `export()` method runs on a **timer thread** — periodically checks if there's data to flush.
3. When data is ready, it calls `insert()` which does the actual `connection.execute(table.insert(), data)`.

**Special behavior for `EntityLocations`:**
- Waits until the batch reaches `export_size` (default: 1500 rows) before flushing.
- This dramatically improves SQL INSERT performance.

**Deadlock handling (line 128):**
- If SQL returns a deadlock error, it rolls back and retries up to 5 times.
- After 5 failures, the data is lost and logged.

### `LoggerSQLExporter` (class, line 186)
The manager class. Routes data to the correct `Exporter`.

**On startup, creates exporters for these tables:**
- `EntityLocations`
- `Entities`
- `FirePdu`
- `DetonationPdu`

**`export()` method (line 242):**
- If the table is `Loggers` (start-of-session record), creates a one-time exporter with `dbo` schema.
- If the table already has an exporter, calls `add_data()`.
- If no exporter exists yet (e.g., a new EventReport table), creates one on-the-fly.

---

## SQL Connection

The connection string is defined in `sql_engine()` (line 23):
```
SERVER=sqldb
DATABASE=<config database_name>
UID=noam / PWD=noam
```

Uses `sqlalchemy` with `pyodbc` driver (`SQL Server Native Client 11.0`).

**Connection pool:** `pool_size=5000` — allows many concurrent threads.

---

## Database Schema

Two schemas are used:
- **`dbo`** — for the `Loggers` table (session metadata)
- **`dis`** — for all data tables (EntityLocations, Entities, FirePdu, DetonationPdu, Aggregates, AggregateLocations)

---

## Data Flow

```
LoggerPduProcessor
    │
    ├── queue.put(("EntityLocations", [dict]))
    ├── queue.put(("Entities", [dict]))
    ├── queue.put(("FirePdu", [dict]))
    └── queue.put(("DetonationPdu", [dict]))
         │
         ▼
export_process_func()  ──►  LoggerSQLExporter.export(table, data)
                                    │
                                    ▼
                            Exporter.add_data(data)
                                    │
                                    ▼ (on timer thread)
                            Exporter.insert(data)
                                    │
                                    ▼
                            SQL Server INSERT
```

---

## Important Notes

1. **The `ExportTimeToDb` field** is added by the `Exporter` right before insertion — it records the delay between receiving the PDU and inserting it into SQL.
2. **Thread safety**: Each `Exporter` uses a `threading.Lock` to protect the internal data list.
3. **The `tracked_tables` config**: Tables listed here will print detailed progress messages to the console (useful for monitoring).
