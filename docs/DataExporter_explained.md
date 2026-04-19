# DataExporter.py — Explained

## What is this file?
This is the **Player GUI** — a PyQt5 desktop application that replays recorded `.lzma` logger files back onto the DIS network so analysts can re-watch simulations.

## What does it do?
- Opens a `.lzma` logger file.
- Displays a visual timeline showing the duration of the recording.
- Allows play, pause, stop, and seek operations.
- Replays the recorded PDUs to the network at the original (or adjusted) speed.
- Supports playback speed from 1x to 5x.

---

## Key Classes

### `FileLoader` (QThread, line 20)
Loads a `.lzma` file in a background thread so the GUI doesn't freeze.

- Takes a file path, exercise ID, and a `SimpleQueue` for returning the result.
- Creates a `PlaybackLoggerFile` instance (from `logger_jumping.py` — external dependency).
- When done, the main window picks it up from the queue.

### `DataExporter` (QMainWindow, line 42)
The main GUI window. Inherits from both `QtWidgets.QMainWindow` and the auto-generated `DataExporterUi.Ui_MainWindow`.

---

## Key Methods

### `_choose_file()` (line 363)
- Opens a file picker dialog.
- Resets all buttons and the timeline.
- Starts the `FileLoader` thread.

### `_loading_finished()` (line 131)
Called when the file is fully loaded:
- Creates the timeline widget.
- Sets up the position/time mappers.
- Enables the Play button.

### `_play()` / `_pause()` / `_stop()` / `_jump()` (lines 209-265)
Standard media controls:
- **Play**: Starts playback and a 10ms timer for timeline updates.
- **Pause**: Freezes playback at the current position.
- **Stop**: Stops playback and removes entities from the field.
- **Jump**: Jumps back to the start (time 0).

### `_increase_speed()` / `_decrease_speed()` (lines 278-303)
Adjusts playback speed from 1x to 5x.

### `_connect_ui()` / `_playback_connect()` / `_playback_disconnect()` (lines 181-334)
Manages connecting/disconnecting from the network. You can change the exercise ID and reconnect, which changes what exercise ID the replayed PDUs are tagged with.

### Timeline Mapping (line 59)
Uses `scipy.interpolate.interp1d` to map between:
- **Pixel positions** on the timeline widget ↔ **Seconds** in the logger file.

```python
position_mapper = interp1d([0, pixel_width], [0, total_seconds])   # pixels → seconds
time_mapper = interp1d([0, total_seconds], [0, pixel_width])       # seconds → pixels
```

---

## Missing External Dependencies
This file **cannot run standalone** from this repository. It imports:
- `logger_jumping.PlaybackLoggerFile` — handles the actual network replay
- `DataExporterUi.Ui_MainWindow` — auto-generated UI from Qt Designer
- `timeline._Timeline` — the visual timeline widget

These files exist on the lab machines but are not in this repo.

---

## Session History
The player saves the last-used exercise ID to `C:/DataPlayer/session.json` and restores it on next launch.
