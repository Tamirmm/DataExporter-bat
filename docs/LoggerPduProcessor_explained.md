# LoggerPduProcessor.py — Explained

## What is this file?
This file is the **brain** of the data processing pipeline. It takes raw DIS PDU objects and converts them into SQL-ready dictionaries that can be inserted into the database.

## What does it do?
- Receives parsed `LoggerPDU` objects from the parser processes.
- Routes each PDU to the correct handler based on its type (EntityState, Fire, Detonation, AggregateState).
- Formats the data into dictionaries matching SQL table schemas.
- Applies **throttling** (for EntityLocations) and **deduplication** (for Entities) to avoid flooding the database.
- Puts the formatted data onto a `multiprocessing.Queue` for the SQL exporter.

---

## Key Classes

### `LoggerPDU` (class, line 19)
A wrapper around any DIS PDU that adds `packet_time` (seconds since logger started).

**Constructor:** Takes raw bytes in the logger format:
```
[raw PDU bytes] + b"line_divider" + [8-byte packet_time]
```

**Key fields:**
- `self.pdu` — The parsed DIS PDU object (from `opendis.PduFactory.createPdu()`)
- `self.packet_time` — Float, seconds since the logger started

---

### `EventReportInterpreter` (class, line 49)
Decodes custom EventReport PDUs using the `PduEncoder.json` encoder file.

> **Note:** This is currently **disabled** in the code — the EventReport processing is commented out in `LoggerPduProcessor.process()`.

---

### `LoggerPduProcessor` (class, line 133)
The main processor. One instance is created per parser process.

**Constructor parameters:**
- `queue` — The `multiprocessing.Queue` where formatted data is sent
- `n_of_entity_location_per_sec` — Throttle rate for location updates
- `logger_file` — Name of the current logger file
- `start_time` — Unix timestamp of when the logger started
- `process_entities` — Whether to process Entities table data
- `process_aggregates` — Whether to process Aggregates table data

---

## Key Methods

### `process()` (line 176)
The main router. Checks the PDU type and calls the appropriate handler:
- `EntityStatePdu` → `_process_entity_state()`
- `FirePdu` → `_process_fire_pdu()`
- `DetonationPdu` → `_process_detonation_pdu()`
- `AggregateStatePdu` → `_process_aggregateState_pdu()`

### `_process_entity_state()` (line 243)
Handles EntityState PDUs. This is the most common PDU type (entities broadcast their position many times per second).

Creates base data dict with:
- `EntityId` — Format: `site:application:entityNumber` (e.g., `1:3101:42`)
- `PacketTime`, `LoggerFile`, `ExporterMarkingText`

Then calls:
- `_entity_locs()` — for the `EntityLocations` table
- `_entities()` — for the `Entities` table

### `_entity_locs()` (line 278) — **Throttling Logic**
This is critical for performance. Without throttling, the `EntityLocations` table would get hundreds of rows per second per entity.

```python
seconds_partition = math.floor(self.n * packet_time)
```

If `n = 1` (1 location per second), then:
- At t=0.0s → partition 0
- At t=0.5s → partition 0 (same — skip)
- At t=1.1s → partition 1 (new — insert)

Only inserts when the partition number increases for that entity.

### `_entities()` (line 313) — **Deduplication Logic**
The Entities table stores metadata (type, force, marking text). This data rarely changes, so:

```python
hashed_data = str([{k: d[k] for k in (d.keys() ^ {"PacketTime"})} for d in overall_dicts])
```

It hashes all fields except `PacketTime`. If the hash hasn't changed since the last insert for this entity, it skips the insert.

### `_process_fire_pdu()` (line 344)
Creates a dictionary for the `FirePdu` table with attacker, target, munition, location, and weapon details.

### `_process_detonation_pdu()` (line 372)
Creates a dictionary for the `DetonationPdu` table with impact location, munition type, and result code.

### `_process_aggregateState_pdu()` (line 408)
Handles group/unit PDUs. Creates data for both `AggregateLocations` and `Aggregates` tables. One row per member entity in the aggregate.

---

## Entity ID Format
Throughout the code, entity IDs are formatted as strings: `"site:application:entityNumber"`

Example: `"1:3101:42"` means Site 1, Application 3101, Entity 42.

---

## NaN Handling
DIS can send `NaN` for coordinates (entity not yet positioned). The `replace_nans()` method converts these to `None` for SQL compatibility.

---

## Dependencies
- `opendis.dis7` — DIS protocol classes
- `opendis.PduFactory.createPdu()` — Parses raw bytes into PDU objects
- `encoders/PduEncoder.json` — Loaded by `read_encoder()` for EventReport decoding
