# Real-Time Technical Support Guide

This guide is designed for providing technical support and troubleshooting for the `DataExporter` system during live simulation runs.

---

## 1. Initial Health Check

### Is the system running?
The logger uses multiple processes. Open **Task Manager** and look for several `python.exe` (or `logger.exe`) processes. You should see at least **6**:
- 1 × Receiver process (listens on UDP)
- 4 × Parser processes (decode PDUs from shared memory)
- 1 × SQL Export process (batches inserts to SQL Server)

Also check for the **writing thread** — it runs inside the main process and writes to the `.lzma` file.

### Check the Logs
The most important file is **`dis-logger.log`** in the project directory.
- `"enter into parsing"` → parsers started successfully
- `"enter into export"` → SQL exporter started
- `"a message has been dropped"` → a packet was lost (see troubleshooting below)
- `"Writer closed"` → session ended, file being moved

---

## 2. Real-Time Troubleshooting

| Symptom | Probable Cause | Action |
|---|---|---|
| **No data appearing in SQL** | Wrong exercise ID | Check `"exercise_id"` in `DataExporterConfig.json`. Production = 21; dev = anything else. |
| **No data appearing in SQL** | SQL Server unreachable | Verify `sqldb` or `TAMIRLEP\SQLEXPRESS` is running and reachable. |
| **"missed message" in console** | Parsers can't keep up | The ring buffer wrapped before the parser read the slot. Reduce simulation load or add CPU cores. |
| **"Struct exception (shibolet)"** | Corrupt or unexpected PDU format | Usually harmless — one malformed packet. If it floods, check the network source. |
| **Database deadlock errors** | High concurrent INSERT load | The system retries up to 5 times automatically. If it keeps failing, check SQL Server performance. |
| **`.lzma` file not appearing in network dir** | Network path unavailable | Check `"data_team_dir"` in config. The directory must exist and be writable. |
| **Logger won't start** | Missing `DataExporterConfig.json` | The file must be in the same directory as `logger.py` or `logger.exe`. |
| **Logger won't start** | Missing `encoders/` directory | The encoder directory with `PduEncoder.json` must exist. |
| **Process count drops** | A parser crashed | Check `dis-logger.log` for tracebacks. Restart the logger. |

---

## 3. Configuration Verification Checklist

Before every live run, verify **`DataExporterConfig.json`**:

| Field | Expected Value | Notes |
|---|---|---|
| `exercise_id` | `21` (production) | Must match the simulation. Use a different ID for dev/testing. |
| `PORT` | `3000` | Standard DIS port. |
| `export_to_sql` | `true` | Must be `true` for live database updates. |
| `database_name` | Name of the target DB | Must already exist in SQL Server. |
| `new_database` | `false` (usually) | Only `true` when creating a brand new database with fresh tables. |
| `logger_file` | `"exp_DD_MM.lzma"` | Auto-incremented if a file with that name already exists. |
| `entity_locations_per_second` | `1` (recommended) | Controls how often entity positions are recorded. `0.01` = almost nothing. |
| `data_team_dir` | Network path | Where the `.lzma` file is copied after the run. |

---

## 4. Understanding the Data Flow

```
UDP Network (port 3000)
    │
    ▼
[Receiver Process] ──► Shared Memory Ring Buffer (~781 MB)
    │
    ▼
[4 × Parser Processes] ──► Filter by exercise_id + PDU type
    │
    ▼
[LoggerPduProcessor] ──► Format data for SQL tables
    │
    ├──► [SQL Export Process] ──► SQL Server (EntityLocations, Entities, FirePdu, DetonationPdu, ...)
    │
    └──► [Writing Thread] ──► .lzma compressed file
```

If a specific PDU isn't showing up in the database:
1. **Network** — Is the simulator broadcasting on the correct port?
2. **Exercise ID** — Does the PDU's exercise ID match the config?
3. **PDU Type Filter** — Is the PDU type in `pdu_type_list`? (See `logger.py`, line 468: `[1, 2, 3, 21, 33]`)
4. **Table Exists** — Does the target SQL table exist in the database?
5. **Exporter** — Check if the table name appears in `LoggerSQLExporter.starter_sql_tables`.

---

## 5. PDU Types Reference

| Type ID | Name | SQL Table(s) |
|---|---|---|
| 1 | EntityState | `EntityLocations`, `Entities` |
| 2 | Fire | `FirePdu` |
| 3 | Detonation | `DetonationPdu` |
| 21 | AggregateState | `AggregateLocations`, `Aggregates` |
| 33 | EventReport | (Currently disabled in code) |

---

## 6. Emergency Stop

### Graceful Shutdown (preferred)
1. Click inside the terminal window.
2. Press **`Ctrl+C`**.
3. Wait — the system will:
   - Stop parser processes
   - Drain all queues
   - Finish pending SQL inserts
   - Flush and close the `.lzma` file
   - Move the file to the network directory
   - Open the error log in Notepad++

### Forced Shutdown (data loss risk)
If the system is frozen and `Ctrl+C` does nothing:
1. Open **Task Manager**.
2. Kill all `python.exe` or `logger.exe` processes.
3. The `.lzma` file in `logs/` may be incomplete — do NOT rely on it.
4. SQL data up to the last successful batch insert will still be in the database.

---

## 7. Common Console Messages Explained

| Message | Meaning |
|---|---|
| `"rec <PID>"` | Receiver process started with this PID. |
| `"pars <PID>"` | Parser process started. |
| `"export <PID>"` | Export process started. |
| `"main <PID>"` | Main orchestrator process. |
| `"count_parsing: N"` | Parser has processed N entity locations so far. |
| `"count_export: N"` | N entity locations have been sent to SQL. |
| `"count_insert: N"` | N entity locations have been INSERTed into DB. |
| `"Exporting: TableName, ..."` | A batch is being sent to SQL for this table. |
| `"No data in TableName"` | No pending data for this table (normal during low activity). |
| `"missed message -----"` | A ring buffer slot was overwritten before being read. |
| `"PLEASE WAIT FOR THE WINDOW TO CLOSE ITSELF"` | Graceful shutdown in progress — do NOT close manually. |
