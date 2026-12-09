[tanjo_library_kiosk_readme.md](https://github.com/user-attachments/files/36112701/tanjo_library_kiosk_readme.md)
# TANJO Library Kiosk

> **An offline-first, self-contained smart book-lending kiosk built with MicroPython on the YD-RP2040.**  
> Built under **TANJO / Tanjo Labs Inc.**

---

## Overview & Vision

The **TANJO Library Kiosk** is a compact, standalone book-lending station designed to make borrowing, returning, and browsing classroom books fast, reliable, and distraction-free—eliminating paper registers while demonstrating modular Computer Science engineering on embedded hardware.

* **100% Offline-First:** Runs locally on an RP2040 microcontroller with zero cloud servers, zero external APIs, and zero recurring costs. All book records, student holdings, star ratings, and transaction logs persist directly on flash storage in `library_db.json` (with optional local-only JSON telemetry to an ESP-01 SoftAP at `192.168.4.1`).
* **Strict Two-Step RFID Security:** Borrowing and returning require physically scanning **both** the book's 13.56 MHz RFID tag and the borrower's student RFID card. Touch-screen quick-return shortcuts are intentionally disabled so no one can falsely return another student's book.
* **Interactive Touch Dashboard:** A 320×240 color TFT display (dark purple/gold theme) provides a live home dock, catalog browser, post-return 5-star ratings, read-only student shelves with elapsed hold durations, paginated activity logs, leaderboard bar charts, a "Surprise Me" random book picker, and an auto-activating Desk Clock screensaver with live room temperature.

---

## Hardware Architecture & Verified Pinout

All peripherals are wired across dedicated RP2040 buses (`SPI0`, shared `SPI1`, `I2C0`, `UART0`, and interrupt-capable GPIO) and coordinated inside a non-blocking **15 ms cooperative event loop**.

| Subsystem | Component / Spec | Bus & Verified RP2040 Pins | Role in Kiosk |
| :--- | :--- | :--- | :--- |
| **Core MCU** | YD-RP2040 (MicroPython) | Dual-core ARM, Local Flash | Runs 15 ms event loop, 11-mode FSM & `library_db.json` |
| **RFID Reader** | MFRC522 (13.56 MHz) | `SPI0` (1 MHz): `SCK=GP2`, `MOSI=GP3`, `MISO=GP0`, `CS=GP7` | Reads 4-byte UID hex tags on books & student cards |
| **Touch Display** | ILI9341 TFT + XPT2046 (320×240) | Shared `SPI1`: `SCK=GP10`, `MOSI=GP11`, `MISO=GP12`; `TFT_CS=GP13`, `DC=GP14`, `RST=GP15`; `T_CS=GP8`, `IRQ=GP22` | Interactive UI (20 MHz TFT / 1 MHz Touch switching) & 5×7 font |
| **Clock & Temp** | DS3231 Battery-Backed RTC | `I2C0` (100 kHz): `SDA=GP4`, `SCL=GP5`, Addr `0x68` | Timestamps, borrow duration epoch & room temp (`°C`) |
| **LED Ticker** | 8×32 MAX7219 (4-Panel Matrix) | GPIO Bit-Bang: `DIN=GP17`, `CS=GP18`, `CLK=GP19` | Non-blocking scrolling ticker (`TANJO LIBRARY`, `HI TANMAY`) |
| **User Feedback** | Piezo Buzzer, NeoPixel, Blue LED, USR Btn | Buzzer `GP9`/`GP6` (Push-Pull), NeoPixel `GP23`, Blue LED `GP25`, USR IRQ `GP24` | Distinct audio melodies, color states & hardware admin trigger |
| **Local Wi-Fi** | ESP-01 SoftAP Bridge | `UART0` (115200): `TX=GP16`, `RX=GP1`, `RST=GP27` (`GPIO0=GP21`*) | Pushes JSON event packets to local `192.168.4.1` portal |

> **Hardware Notes:**
> 1. **Shared `SPI1`:** `screen.py` dynamically switches `SPI1` between `20 MHz` (ILI9341 rendering) and `1 MHz` (XPT2046 touch sampling) with strict chip-select isolation.
> 2. **`GP21` Contention:** Because `GP21` is shared with ESP-01 `GPIO0`, the kiosk polls the MFRC522 every `250 ms` so RFID reads remain reliable even when `esp.py` is active.

---

## Modular Python Software Architecture

The codebase separates core data structures from business logic and hardware drivers so `main.py` stays concise (~110 lines) and easy to audit.

```text
├── main.py              # ~110 lines: BOOKS, STUDENTS, LOGS dicts & 15 ms cooperative loop
├── kiosk_helpers.py     # 11-mode FSM, HardwareBridge, borrow/return rules, ratings & JSON DB
├── screen.py            # ILI9341 + XPT2046 driver, 5x7 font dict & all 11 UI screens
├── board_io.py          # InterruptManager (150 ms debounce), PushPullBuzzer, NeoPixel & BlueLED
├── matrix.py            # 8x32 MAX7219 driver with 90° rotation & non-blocking tick() scroller
├── rfid.py              # Low-level SPI0 MFRC522 register driver (REQIDL + anticollision + BCC)
├── rtc.py               # I2C0 DS3231 BCD clock & built-in temperature sensor (get_temp_c)
├── esp.py               # UART0 bridge to ESP-01 local web portal (send_line JSON sync)
├── calibrate.py         # Standalone RC522 diagnostic monitor & 8-tag enrollment utility
├── set_rtc.py           # Auto-syncs DS3231 clock from host PC via Thonny / mpremote
└── library_db.json      # Auto-generated offline flash database (self-healing on corruption)
```

---

## 11-Mode Finite State Machine (FSM)

The kiosk runs as a deterministic 11-mode FSM tracked via `state["mode"]`:

1. **`IDLE`** — Home dashboard with live header clock, 5 color-coded book status pills (`#0`–`#4`), and a 5-button dock (`CATALOG`, `STUDENTS`, `LOGS`, `STATS`, `SURPRISE ME`).
2. **`CATALOG`** — Lists all 5 books with green (Available) or red (Borrowed) borders.
3. **`OVERVIEW`** — Displays book category, wrapped summary, current holder/timestamp, and average 5-star rating.
4. **`WAIT_CARD`** — Triggered by scanning a book RFID tag; prompts `SCAN YOUR CARD` with a 15-second auto-timeout.
5. **`RATE_BOOK`** — Opens immediately after a verified RFID return; lets the student tap `1`–`5` stars (or `SKIP`).
6. **`STATUS`** — 2.5-second confirmation/error banner (`BOOK ASSIGNED!`, `THANKS!`, `NOT YOUR BOOK`, `UNKNOWN TAG`).
7. **`STUDENTS`** — Read-only Student Shelf with tabs for `Tanmay`, `Shiv`, and `Rithvik`, showing held books and live elapsed hold duration (`<1M`, `2H 15M`, `1D 3H`). Also opens automatically when a student taps their card in `IDLE`.
8. **`LOGS`** — Paginated newest-first activity feed (5 entries/page with `< PREV` / `NEXT >`), color-coded green (`BORROW`) and gold (`RETURN`).
9. **`STATS`** — Live horizontal bar charts for **Top Readers** (gold bars) and **Most Borrowed Books** (purple bars).
10. **`SCREENSAVER`** — Activates after 50 seconds of inactivity in `IDLE`; displays a large scale-5 digital clock, date, live DS3231 room temperature (`°C`), and 5 colored book badges. Tap anywhere or scan any tag to wake.
11. **`ADMIN_ENROLL`** — Triggered by the physical `USR` button (`GP24`); sequential 8-tag enrollment wizard (5 books + 3 students) with a duplicate-UID guard.

---

## Multi-Sensory Feedback Mapping

| Event / State | Status NeoPixel | Push-Pull Piezo Buzzer (`2000 Hz` Base) | 8×32 MAX7219 LED Matrix |
| :--- | :--- | :--- | :--- |
| **System Boot / Idle** | Soft Blue | 3-note ascending chime (`85% -> 100% -> 115%`) | Scrolling: `TANJO LIBRARY - SCAN RFID \| HH:MM` |
| **Tag / Button Scan** | White Flash | Crisp 65 ms confirmation beep | Scrolling: `BOOK #X - SCAN CARD` / `HI <NAME>` |
| **Book Assigned** | Green | 2-note upbeat tone (`90% -> 115%`) | Scrolling: `BOOK ASSIGNED!` |
| **Book Returned** | Amber | 2-note resolving tone (`115% -> 90%`) | Static: `RATE` -> Scrolling: `THANKS!` |
| **Admin Mode** | Purple | Admin toggle cue + Blue LED blink | Static: `ADD 1` .. `ADD 8` |
| **Error / Wrong Card** | Red | Double low alert tone (`2 × 140 ms @ 80%`) | Scrolling: `UNKNOWN TAG` / `NOT YOUR BOOK` |
| **Screensaver (50s)** | Off | Silent | Static live clock: `HH:MM` |

---

## Persistent Data Model (`library_db.json`)

```json
{
  "books": {
    "0": {
      "title": "The Sage with Two Horns",
      "uid": "A1B2C3D4",
      "status": "BORROWED",
      "holder": "Tanmay",
      "time": "09/12/26 14:20",
      "borrow_epoch": 1796826000,
      "borrow_count": 3,
      "rating_sum": 14,
      "rating_count": 3
    }
  },
  "students": {
    "Tanmay": {
      "uid": "9F8E7D6C",
      "borrowed": ["0"],
      "borrow_count": 4
    }
  },
  "logs": [
    "09/12/26 14:20 | BORROW | #0 | Tanmay"
  ]
}
```

* `load_db()` catches both `OSError` and `ValueError` so an accidentally deleted or truncated JSON file automatically regenerates a clean database instead of crashing.
* `LOGS` is capped at the latest 50 entries (`LOGS[-50:]`) to prevent flash bloat.

---

## Setup & Calibration

1. **Upload all `.py` files** to the root of your RP2040 running MicroPython.
2. **Sync the DS3231 Clock automatically:**
   * In **Thonny**, enable *Tools → Options → Interpreter → Synchronize device's real time clock* and run `set_rtc.py`, **or** run:
     ```bash
     mpremote rtc --set run set_rtc.py
     ```
3. **Verify RC522 & Enroll RFID Tags:**
   * Run `calibrate.py` (option `1` for live UID testing, option `2` to enroll all 5 books + 3 students into `library_db.json`), or press the physical `USR` button (`GP24`) while `main.py` is running.
4. **Launch the Kiosk:**
   * Run `main.py` (it will also auto-start on boot when saved as `main.py`).

---

## Backing Up & Restoring Your RP2040

### Option A: One-Command Backup with `mpremote` (Recommended)
Install `mpremote` once (`pip install mpremote`), plug in your RP2040, and copy every file—including `library_db.json`—into a local `backup/` folder:

```bash
mkdir -p backup
mpremote cp -r :. ./backup/
```

To restore everything back onto the board later:
```bash
mpremote cp -r ./backup/* :
```

### Option B: Backup Using Thonny (No Terminal Needed)
1. Connect your RP2040 in **Thonny** and open **View → Files**.
2. In the **This computer** pane (top), open or create a folder (e.g., `tanjo_backup`).
3. In the **MicroPython device** pane (bottom), select all files (`Ctrl+A` / `Cmd+A`), right-click, and choose **Download to...**.

---

## Core CS Concepts Demonstrated

* **Nested Dictionaries & `O(1)` Lookups:** `BOOKS`, `STUDENTS`, and `state` map keys to structured records.
* **Lists, Slicing & Dynamic Sorting:** `LOGS[-50:]`, `reversed(LOGS)` pagination, and `sorted(..., key=lambda ..., reverse=True)` leaderboards.
* **String Normalization & Wrapping:** `.strip().upper().replace()` UID sanitization and 46-character word wrapping.
* **File I/O, JSON Serialization & Error Handling:** `json.dumps()` / `json.loads()` with `try`/`except (OSError, ValueError)` self-healing persistence.
* **Non-Blocking Event-Driven Programming:** Hardware falling-edge IRQs with 150 ms software debounce, wrap-safe `time.ticks_diff()` timers, and periodic `gc.collect()` memory hygiene.
