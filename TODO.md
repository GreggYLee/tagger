# TODO

## Goal: touch-first Spoolman client (requested 2026‑11‑20; scope reduced 2026‑11‑25, see below)
The Tagger UI should implement **all capabilities of the Spoolman web UI**
(`http://spoolman.local:7912`, Spoolman 0.27), touch-first with minimal text
entry, including **adding new spools** and **updating existing ones**.

Design rules:
- Pick from lists wherever Spoolman provides values (`/location`, `/material`,
  `/lot-number`, `/article-number`, extra-field values, vendors, filaments,
  `/external/filament` catalog). Numbers via keypad or ± steppers. Colour via
  palette. On-screen keyboard only for names, comments and search.
- UI is C++ (`esphome/components/tagger_app`), LVGL built in code; HTTP runs
  on a background task so the screen never blocks.
- Not feasible on the device: label/QR printing, CSV export (backup can be
  triggered).

**Scope decision (user, 2026‑11‑25): the device UI is the Scan screen (as
built) plus the spool list used to add tags to an existing spool ("Link to
spool…").** New spools are created on the Tagger and edited in the Spoolman web
UI. The earlier phases 2–5 (on-device spool/filament/vendor editors, search,
settings) are **cancelled**. Don't build them unless the user asks again.

Possible small improvements to the spool list (only if asked):
- Quick filter chips (material / vendor) or a "no tags yet" filter at the top.
- Sort by most recently used.

Decisions taken for phase 1 (the user said "continue with phase 1" without
answering; these were the stated defaults, so revisit if the user objects):
- Use **Spoolman's built-in tags** (`spool.tags`, `POST /spool/{id}/tag`,
  `POST /tag/scan`) instead of the `nfc_uid` extra field (it held no data).
- **Either tag identifies the spool.** Both should be linked, and the Scan screen
  offers "Link tag" for the one that isn't.
- **No deletion on the device** (user decision 2026‑11‑25): delete spools,
  filaments and vendors in the Spoolman web UI. The device can archive.

**Workflow change (2026‑11‑25):** new spools are created *on the Tagger* as
a bare record (placeholder filament + linked tags), and the paired Spoolman web
page opens for the details. Done and verified. This reduces the need for
on-device forms. Re-check with the user whether phases 2–5 are still wanted as
planned before building them.

Phase 1 behaviour as built (user-directed changes during testing):
- **Tags latch** in arrival order from either reader: the first UID is held
  until a second, *different* UID arrives, then both are held. Tags leaving a
  reader's field are ignored. (The first version cleared on removal, and the
  readers flicker or both see one tag.)
- **Reset:** the spool is lifted (weight above 30 g while latched, then below
  30 g for 1.5 s), or the **Clear** button.
- Both tags unknown → **Link to spool…** opens a scrollable spool list
  (non-archived, sorted by vendor/material), and tap + confirm links both tags.
  One tag known → **Link tag** links the other to the same spool.

## Two-tag spool capture with a single Send weight (done in phase 1)

**Goal (requested 2026‑11‑19).** Each spool carries **two tags**, read at the
same time by reader 1 and reader 2. The device captures both tags, then the
spool's weight, and then queries or updates Spoolman. The UI has **one**
Send weight button instead of one per reader.

### Flow
1. **Capture tags.** Wait until *both* readers report a tag. Treat the pair of
   UIDs as one spool. If only one reader has a tag, show "waiting for second
   tag" (not an error).
2. **Capture weight.** Once both tags are read, wait for a *stable* scale
   reading (e.g. within ±2 g for 2 s) and freeze it as the captured weight.
   Show it on screen with a "stable" indicator.
3. **Query Spoolman.** Look up the spool by the tag UIDs (`nfc_uid` field;
   see open question 1).
   - Found: show the spool (vendor, material, name, remaining) with the
     captured weight and the computed remaining filament.
   - Not found: offer to link the pair to a spool (see open question 2).
4. **Send weight.** A single button sends
   `remaining_weight = captured weight − empty-spool weight` to that spool
   (PATCH `/api/v1/spool/{id}`). The update is sent only on button press.
5. **Reset** when the spool is lifted (both tags gone). Ready for the next spool.

### UI changes
- Replace the two per-reader Send weight buttons with one button.
- Combine the two reader cards into one spool card. Keep a small per-reader
  tag indicator (✔ / waiting).
- Disable Send weight until: both tags read, spool identified, weight stable.

### Open questions (settle before implementing)
1. ~~How to store two UIDs.~~ Resolved: Spoolman 0.27 supports several native
   tags per spool, and either tag identifies the spool.
2. ~~"Updated" when the spool isn't found.~~ Link to an existing spool is done
   (picker); creating a new spool is phase 3.
3. **Mismatched tags.** If the two UIDs belong to *different* Spoolman spools,
   block Send weight and show a warning (proposed).
4. **Stability threshold.** ±2 g / 2 s is a proposal. Confirm against real
   spool placement.

### Done when
- Placing a two-tag spool shows "tags 2/2 → weight stable → spool #N"
  without any taps.
- One Send weight tap updates Spoolman, and the new remaining weight is visible
  in Spoolman.
- Lifting the spool resets the screen.

## ~~Scale (HX711) dropouts~~: RESOLVED 2026‑12‑17
Root cause: a **badly soldered ground wire** in the HX711 circuit, found and
fixed by the user with the help of the live debug log on the new web page
(no USB data cable attached). Symptom for future reference: bursts of
`HX711 DOUT pin not high after reading (data 0x0)`, the screen stuck on
"settling…", and corrupt weights. The audio, tones, dimming and the computer
USB connection were red herrings: they only changed whether the bad joint held.

Still worth doing (firmware hardening, not urgent):
- After N consecutive failed reads, reset the HX711 (SCK high > 60 µs) and
  show "Scale error" instead of "settling…".

## Open issue: battery runs only minutes; percentage unreliable (reported 2026‑12‑17)

**Symptom (user).** On USB the screen and web page show **100 %**. Unplugged,
the Tagger runs for only **a few minutes** and then shuts down. The reading was
about 10 % just before shutdown.

**Findings (read-only AXP2101 dump, via the web page log, 2026‑12‑17):**

| Setting | Tagger (chip defaults, firmware writes nothing) | Waveshare factory firmware |
|---|---|---|
| Charge current (0x62) | 200 mA | 200 mA |
| Charge target voltage (0x64) | **4.20 V** | 4.10 V |
| Pre-charge / termination current | 125 mA / 125 mA | 50 mA / 25 mA |
| Battery temperature (TS) measurement (0x30 bit1) | **ON** (TS_CTRL 0x50 = 0x12) | **disabled**: "otherwise it will cause abnormal charging" |
| USB input limit / power-off voltage | 1500 mA / 2.6 V | same |
| Status while on USB | "charge done" at ~4.08 V | – |

**Interpretation:**
1. The battery is probably never fully charged. The charger reports "done" at
   ~4.08 V despite a 4.20 V target. That is consistent with the TS input enabled
   on a board with no thermistor: the floating TS reads as out of temperature
   range, so the charger reduces or terminates early.
2. The gauge percentage (0xA4) is unreliable. It has no battery model, and on
   USB it just reports 100 %.
3. Minutes of runtime from "100 %" also suggests a small or worn cell. The
   capacity is unknown.

**Proposed fix (needs the user's OK: PMU writes, see agent.md):**
- At every boot, apply Waveshare's charger setup: clear 0x30 bit1 (disable TS
  measurement); pre-charge 50 mA, termination 25 mA; charge target 4.1 V
  (Waveshare) or 4.2 V for a standard 4.2 V LiPo; charge current suited to the
  cell (200 mA is fine for ≥ 400 mAh).
- Then a **discharge test without USB**: charge fully, unplug, and log
  `/sensor/Battery%20voltage` and `/sensor/Battery` every 10 s from the web page
  until shutdown. The curve gives the real capacity and health.
- Consider showing a voltage-based percentage, or calibrating it (the battery
  calibration requested for the settings page), instead of the gauge value.

**Waiting on the user:**
1. Permission to write the charger settings at boot.
2. Battery type: capacity (mAh) and nominal or charge voltage printed on the cell.

**Done when:** the battery charges to its proper full voltage, the runtime matches
its capacity, and the percentage tracks the voltage sensibly on and off USB.

The read-only 60 s `charger` log dump in `esphome/tagger.yaml` (marked TEMP)
stays until this is resolved.

## Next: on-device Wi-Fi screen (requested 2026‑11‑25)

**Goal.** Change the Tagger's Wi-Fi network from the touchscreen, at any time,
without flashing. This is the one addition to the agreed UI scope (Scan screen +
spool list).

**Why.** The ESPHome fallback hotspot ("Tagger Setup" + captive portal at
192.168.4.1) already works without flashing, but it only starts when the
saved network has been unreachable for 90 s, so it can't switch networks
while the current one still works.

### Flow
1. A **Wi-Fi button** (icon) in the Scan screen top bar opens a Wi-Fi screen.
2. The screen shows the current network, signal and IP, plus a **scrollable
   list of nearby networks** from a scan (SSID, signal bars, lock icon),
   sorted by signal, with a Rescan button.
3. Tap a network → password entry with the **on-screen keyboard** (show/hide
   toggle). Open networks skip this step.
4. **Connect** → save the credentials to flash and reconnect. Show progress, then
   success (new IP) or failure. On failure, offer "Back to previous network".
5. Back → Scan screen.

### Implementation notes
- ESPHome: `wifi::global_wifi_component` (`start_scanning()`,
  `get_scan_result()`, `save_wifi_sta(ssid, password)`, which persists to
  preferences and overrides the compiled `secrets.yaml` credentials).
  Check the exact API in the installed ESPHome version before coding.
- Keyboard + textarea widgets are already enabled via the YAML `_uses` page.
- Never log or display the password. Mask it by default.
- Keep the captive-portal fallback hotspot as a safety net.
- The Spoolman URL stays compiled in (not part of this screen).

### Done when
- Switching to a different working network from the touchscreen works, and
  the Tagger comes back on the new network after a reboot.
- A wrong password shows an error, and the device recovers (old network or
  hotspot) without needing USB.

## Backlog
- Wire PN532 RSTPDN (side-row pad) to GPIO39/40 and add hard reset on hang.
- Test OpenSpool NDEF tags (NTAG215) end to end.
- Write tags from the touchscreen.
- Optional: OpenSpool's Bambu printer link (not currently a goal).
