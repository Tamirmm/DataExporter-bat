# dis7.py — Explained

## What is this file?
This is the **DIS Protocol v7 class definitions** file. It defines all the data structures used by the Distributed Interactive Simulation (DIS) standard (IEEE 1278.1a).

## What does it do?
- Provides Python classes for every PDU type in the DIS protocol.
- Each class can serialize (pack) and deserialize (unpack) itself from raw bytes.
- This is used by the `opendis.PduFactory.createPdu()` function to parse incoming network packets.

---

## Key PDU Types Used by This Project

| Class Name | PDU Type ID | Used For |
|---|---|---|
| `EntityStatePdu` | 1 | Entity position, velocity, orientation, marking text, entity type |
| `FirePdu` | 2 | Fire events — who shot, what, at whom |
| `DetonationPdu` | 3 | Detonation events — impact location, result |
| `AggregateStatePdu` | 21 | Group/unit state — members, formation, position |
| `EventReportPdu` | 33 | Custom simulation events (currently disabled in code) |

---

## Key Supporting Classes

| Class | Description |
|---|---|
| `EntityID` | A unique identifier: `simulationAddress.site : simulationAddress.application : entityNumber` |
| `EntityType` | Classification: `entityKind : domain : country : category : subcategory : specific : extra` |
| `Vector3Double` | 3D position (x, y, z) — used for geo-locations |
| `Vector3Float` | 3D vector (x, y, z) — used for velocities and orientations |
| `EulerAngles` | Orientation: psi, theta, phi |
| `Marking` | Entity name/callsign — array of characters |
| `AggregateMarking` | Group name — array of characters |
| `BurstDescriptor` | Munition details: type, warhead, fuse, quantity, rate |

---

## Size
This file is ~317 KB and ~8000 lines. It is auto-generated from the DIS specification and should **never be manually edited**.

---

## How It's Used

```python
from opendis.PduFactory import createPdu

# raw_bytes comes from the UDP socket
pdu = createPdu(raw_bytes)

# Now you can access:
pdu.pduType           # → 1 (EntityState)
pdu.exerciseID        # → 21
pdu.entityID          # → EntityID object
pdu.entityLocation.x  # → geocentric X coordinate
```
