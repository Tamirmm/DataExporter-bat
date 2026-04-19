# logger.py — Explained

## What is this file?
This is the **main entry point** for the DataExporter Logger. When you run `logger.py` (or `logger.exe`), this is what starts everything.

## What does it do?
It orchestrates a **multi-process pipeline** that:
1. **Receives** DIS PDU packets from the network via UDP.
2. **Parses** them into structured Python objects.
3. **Exports** the data to a SQL Server database.
4. **Writes** the raw data to a compressed `.lzma` file for replay.

---

## Key Components

### `DataWriter` (class, line 81)
- Handles writing compressed PDU data to the `.lzma` logger file.
- Uses Python's `with` statement (`__enter__` / `__exit__`) to ensure the file is always properly closed.
- On exit, the file is moved from the local `logs/` directory to the network share (`data_team_dir`).

### `receiving_messages()` (function, line 174)
- Runs as a **separate process**.
- Opens a UDP socket on the configured port (default 3000).
- Receives raw DIS packets and writes them into a **shared memory ring buffer**.
- Each packet is stamped with a `packet_time` (seconds since logger started).
- **Why a ring buffer?** It's faster than `multiprocessing.Queue` because it avoids serialization overhead.

### `parsing_messages()` (function, line 226)
- Runs as **4 separate processes** (configurable).
- Each parser claims the next unread slot from the ring buffer using a `claim_lock`.
- Filters packets by PDU type (only keeps types 1, 2, 3, 21, 33).
- Creates `LoggerPDU` objects and checks exercise ID.
- Passes valid PDUs to `LoggerPduProcessor.process()`.

### `writing_messages()` (function, line 310)
- Runs as a **thread** (not a process).
- Reads from a `writing_queue` and writes to the `.lzma` file using `DataWriter`.
- Runs until a `stop_event` is set and the queue is empty.

### `check_loggerfile_name()` (function, line 331)
- Checks if the logger file name already exists in the database.
- Auto-increments the suffix (e.g., `exp_15_4_1` → `exp_15_4_2`).
- Asks for confirmation if the name changes.

### `export_process_func()` (function, line 400)
- Runs as a **separate process**.
- Reads from the `processing_queue` and calls `LoggerSQLExporter.export()` for each item.

---

## The Shared Memory Ring Buffer

This is the most complex part of the system:

```
Memory Layout:
[HEADER: 4096 bytes]
  bytes 0-7:   written_index (receiver writes here)
  bytes 8-15:  claim_index   (parsers claim from here)

[SLOT 0]  [SLOT 1]  [SLOT 2]  ... [SLOT 99,999]
  Each slot = 8192 bytes:
    bytes 0-7:   sequence number (0 = writing, N = ready)
    bytes 8-11:  data size
    bytes 12-19: packet_time (float64)
    bytes 20+:   raw PDU data
```

**Total size:** `4096 + 100,000 × 8,192 = ~781 MB`

---

## Startup Sequence (main block, line 429)

1. Load `DataExporterConfig.json`
2. Set up logging (`dis-logger.log`)
3. Validate logger file name against database
4. Create shared memory ring buffer
5. Start receiver process
6. Start 4 parser processes
7. Start writing thread
8. Start export process(es)
9. Insert a row into `dbo.Loggers` table
10. Enter main loop (`while not stop_writing_event.is_set()`)
11. On `Ctrl+C`: drain queues → terminate processes → close file → open error log

---

## Dependencies
- `multiprocessing` — for separate OS processes
- `shared_memory` — for the ring buffer (Python 3.8+)
- `threading` — for the writing thread
- `socket` — for UDP reception
- `lzma` — for file compression
- `LoggerPduProcessor` — for PDU parsing and formatting
- `LoggerSQLExporter` — for SQL database export
- `BatLab.Tools.sqlConn` — for SQL Server connection
- `win32con` — for minimizing Notepad++ window on exit
