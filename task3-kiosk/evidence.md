# Task 3: Kiosk Flow Redesign from Research
**Prerana Bhosale · Torodo UI/UX Design Internship**

## Research and data findings
Source: supplied Torodo task kit, kiosk_sessions.csv (2–15 Nov 2026), kiosk_events_st01.csv (11–12 Nov).

### Cleaning approach
- Removed 31 duplicated session rows by session_id, retaining one row per ID.
- Excluded 46 technician test rows (driver_ref TEST-TECH).
- Excluded 14 rows with missing outcome and duration.
- Normalised QR_CARD to QR and MOBILE_NO to mobile + PIN.
- Excluded 5 unique sessions with duration above 3,600 seconds as impossible kiosk-session durations.
- Corrected ST-03 timestamps by +6 hours based on field note O-15, which reports the kiosk clock was wrong and fixed on 16 Nov.
- Clean analysis set: 2,080 sessions.

### Six evidence answers
1. 2,080 real sessions; 1,433 completed; completion rate 68.9%.
2. QR: 830/1,062 = 78.2%. Mobile + PIN: 603/1,018 = 59.2%.
3. Non-completed last screen (n=647): insert_battery 239 (36.9%); identify 185 (28.6%); pin 119 (18.4%); battery_check 82 (12.7%); payment 16 (2.5%); collect_battery 6 (0.9%).
4. E21 appeared in 162 sessions; 109 (67.3%) still completed. E52 appeared in 130; 115 (88.5%) required attendant override. Median E52 duration: 287.5 seconds.
5. Median completed duration: 88 seconds after excluding impossible durations above one hour.
6. Busiest start hour: ST-01 19:00 (84); ST-02 07:00 (87); ST-03 08:00 (61) after +6h correction; ST-04 18:00 (61).

### Event log · ST-01
74 sessions had slot_door_open. 64 reached battery_inserted; median open-to-insert time 14 seconds (range 6–20s). 10 sessions timed out at 30 seconds. Recommend a 70-second insertion window with a 20-second warning, based on O-02 (30–70 seconds to carry an 18kg battery) and the observed 30-second timeouts.

## Top five problems and design response
1. Battery insertion timeout: 239 failed sessions ended at insert_battery (36.9% of failures); O-01/O-02 describe early door closure and 30–70s carrying time. Use 70s timer, countdown, spoken prompt and 20s warning.
2. Identification friction: 185 failures ended at identify (28.6%); O-17 reports mistyped/old numbers and 15–30s entry. Make QR primary; provide large keypad, edit and clear unregistered-number recovery.
3. PIN friction: 119 failures ended at pin (18.4%); O-03/O-10 report forgotten PINs and glove mistaps. Use spaced keypad, tries-left feedback and clear attendant unlock after 3 wrong attempts.
4. E21 unclear recovery: 162 E21 sessions, 67.3% completed; O-04 says drivers retry without pushing. Replace code with “Push until it clicks”, show action, then retry or ask attendant.
5. Late low-balance surprise: 130 E52 sessions; 88.5% required attendant override; O-08 says E52 appears after battery collection. Check ₹55 before any door opens; offer cash counter confirmation or UPI +₹100.

## Flow and state handling
K01 Welcome → K02 Identify → QR success or K03 PIN → K04 wrong PIN (tries left) → K05 locked (attendant unlock) → K06 balance check. Low balance: cash counter confirmation or UPI ₹100 confirmation (up to 60s), then re-check. Only then K07 insert empty battery → K08 20s warning / request more time → K09 E21 retry / attendant → K10 E34 return battery / attendant → K11 E40 step back / attendant handles hot battery → K12 collect charged battery → K13 E61 retry door / attendant → K14 receipt and done. All error states have retry, safe return or attendant path. E40 tells the driver not to touch the battery.

## Timer and accessibility decisions
- K07 insertion: 70 seconds; warning at 20 seconds remaining. Supported by O-02 and 30-second event-log timeouts.
- UPI: up to 60 seconds per brief; show progress and allow cancel without opening doors.
- 800×1280 portrait; headings 48px+, body 32px+, door number 120px, buttons 96px minimum, high contrast and pictograms. Meaning never depends on colour alone.
- Voice prompt per state, 12 words or fewer; drivers look toward slot wall while handling batteries (O-11).

## Usability test honesty
The three journeys are simulated in the clickable prototype. A real participant test has NOT been conducted here. Before submission, ask one person to click through, record the observed problem, and document the change. Do not claim a test that did not happen.
