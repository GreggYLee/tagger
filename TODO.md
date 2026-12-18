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

## Open issue: scale (HX711) dropouts (reported 2026‑12‑17, still open)

**Symptom.** The log shows bursts of
`HX711 DOUT pin not high after reading (data 0x0)`. The screen shows
"-- g / settling…", and readings that do arrive can be corrupt: the same
spool was captured at 146.9 g, 183.8 g and −0.1 g.

**What is known so far:**
- It first appeared right after the audio (chime) was added. It persisted
  after reverting the audio and in the non-audio `tools/system_check`
  firmware, until a full power-off (PWR button). Then it worked briefly and
  failed again.
- 5-minute log watch (on computer USB): failures came in bursts **not**
  correlated with tones or dimming. Clean for 40 s after power-on, then
  on and off.
- The user saw failures on a computer USB data connection but not on a
  charger or battery (2026‑12‑17). The user now reports it **may still occur**,
  so the USB explanation is not confirmed as the whole story.
- "data 0x0 with DOUT held low" means the HX711 signals "ready" but its data
  never clocks out: SCK not arriving, a supply/ground problem, or interference.

**Hypotheses (most to least likely):**
1. Intermittent connection: SCK (header pin 7 / GPIO38), DT (pin 5 / GPIO21),
   HX711 VCC or GND, or the load-cell wires. Possibly disturbed when the
   speaker and enclosure were fitted.
2. Electrical interference on long, high-gain lines: computer USB ground loop,
   the class-D speaker amplifier (on all the time since the chime was added),
   backlight PWM while dimmed, or charger noise.
3. HX711 module supply (3.3 V from header pins 31/32) sagging or noisy.

**Diagnostic plan:**
1. Get logs **without** a USB data cable: the planned web interface (live log
   over Wi-Fi) makes this possible. Until then, judge on the screen.
2. Wiggle test with the live log: move each HX711 wire in turn and watch
   good/failed reads per second.
3. Test matrix, counting failed reads per 10 min: power {battery, charger,
   computer USB} × amplifier {always on, on only during tones (patch in
   the discarded-volume-amp experiment)} × screen {full, dimmed}.
4. Hardware fixes to try: reseat or replace the jumper wires, shorter or
   twisted SCK/DT wires, 100 nF + 10 µF across HX711 VCC/GND, route the HX711
   wires away from the speaker and amplifier, a ferrite on the USB cable.

**Firmware mitigations (independent of the root cause):**
- After N consecutive failed reads, reset the HX711 (SCK high for > 60 µs,
  then low) and show "Scale error" on screen instead of "settling…".
- Reject implausible jumps and only capture weights from consecutive valid
  reads (the stability window already helps).

**Done when:** zero failed reads over 30 minutes in normal use (battery and
charger), with the audio enabled.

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
