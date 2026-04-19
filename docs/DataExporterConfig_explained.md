# DataExporterConfig.json — Explained

## What is this file?
This is the **runtime configuration** for the DataExporter. Every setting that controls the logger's behavior is defined here.

---

## Field-by-Field Explanation

```json
{
    "exercise_id": 9,
```
**Exercise ID** — Only PDUs with this exercise ID will be captured. Production is usually `21`. Use a different number for development/testing.

```json
    "logger_file": "TestDataExporter_6_5_4.lzma",
```
**Logger File Name** — The name of the output `.lzma` file. If this name already exists in the database, the system will auto-increment it (e.g., `_4` → `_5`).

```json
    "data_team_dir": "//path",
```
**Network Directory** — After the logger stops, the `.lzma` file is copied here. This is typically a shared network folder where the data team can access recordings.

```json
    "notepad_path": "C://Program Files (x86)/NotePad++/notepad++.exe",
```
**Notepad++ Path** — When the logger finishes, it opens the error log (`dis-logger.log`) in Notepad++ for review.

```json
    "entity_locations_per_second": 1,
```
**Location Throttle** — How many location updates per second to record per entity.
- `1` = 1 update per second (recommended for production)
- `0.01` = 1 update per 100 seconds (basically off — for testing only)
- Higher values = more data, more DB load

```json
    "export_to_sql": true,
```
**SQL Export Toggle** — If `true`, data is written to SQL Server in real-time. If `false`, only the `.lzma` file is created.

```json
    "database_name": "noamtest",
```
**Target Database** — The SQL Server database name. Must already exist.

```json
    "tracked_tables": "",
```
**Tracked Tables** — Comma-separated list of table names that should print detailed status messages to the console (e.g., `"EntityLocations,FirePdu"`). Empty = no extra messages.

```json
    "new_database": false,
```
**New Database Flag** — If `true`, the system will run the SQL creation scripts to set up all tables. Only use this once when setting up a new database.

```json
    "message_length": 262144,
```
**UDP Buffer Size** — Maximum size of a single UDP packet. Can usually be ignored.

```json
    "Scenario": 3,
```
**Scenario Number** — Recorded in the `Loggers` table in the database. Used to identify which scenario was running.

```json
    "site_id": 1,
    "app_number": 3101,
```
**Site ID and Application Number** — DIS identifiers for this logger instance.

```json
    "export_delay": 0.01,
    "export_size": 1500,
```
**Export Batching** — For `EntityLocations`:
- `export_delay`: Seconds to wait before flushing a partial batch.
- `export_size`: Number of rows to accumulate before a batch INSERT (1500 rows).

```json
    "BatchSize": 256,
    "BatchTime": 0.03,
```
**Batch Parameters** — Additional batching controls for the exporter.

```json
    "HEADER_SIZE": 4096,
    "SLOT_SIZE": 8192,
    "N_SLOT": 100000,
    "SLOT_HDR": 20,
```
**Shared Memory Ring Buffer Configuration:**
- `HEADER_SIZE`: 4096 bytes for the ring buffer header (contains `written_index` and `claim_index`).
- `SLOT_SIZE`: 8192 bytes per slot (20 bytes header + up to 8172 bytes PDU data).
- `N_SLOT`: 100,000 slots total.
- `SLOT_HDR`: 20 bytes per slot header (sequence, size, time).
- **Total memory:** `4096 + 100,000 × 8,192 = ~781 MB`

```json
    "PORT": 3000
```
**UDP Port** — The port on which DIS packets are received. Standard DIS port is 3000.

---

## Quick Reference: Common Changes

| Scenario | What to Change |
|---|---|
| Starting a new experiment | Set `exercise_id`, `logger_file`, `database_name`, `Scenario` |
| Testing locally | Set `exercise_id` to something other than 21, `export_to_sql` to `false` |
| New database | Set `new_database` to `true` (only once!) |
| Too much data | Decrease `entity_locations_per_second` |
| Not enough data | Increase `entity_locations_per_second` |
