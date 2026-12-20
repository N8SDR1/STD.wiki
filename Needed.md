Options → Decode List Options → **Mark Needed Stations**, off until ticked, adds a Need column to the FT8, FT4, FT2, JT65, and Q65 list. Worked QSOs count; confirmations do not. Nothing here keys the radio. The text command START is never sent. Callsign and locator stay in Options → User.

## Marks

- **NEW** (deep red) — a DXCC entity never worked.
- **BAND** (amber) — that entity worked, but not on the band you are on.
- **GRID** (blue) — a grid never worked.
- **GRID+BAND** (light blue) — that grid worked, but not on this band.
- **B4** (dim) — that call already worked on this band.

The station is the one sending: the call after CQ, or the second call in a reply. Entities come from AD1C's cty.dat (country-files.com), built in. A newer `cty.dat` in `%APPDATA%\N8SDR\STD` is used instead.

Changing band redraws the Need column at once (with the HEARD chip).

## Worked list

What counts as worked is set in Options → Log Options → Log file and logger → **Worked list**:

1. **STD's ADIF file only** (the default).
2. **STD's ADIF file + another ADIF file**, read, never written. WSJT-X's `wsjtx_log.adi`, or an export from Log4OM, DXKeeper, N1MM, and others. Read again whenever it changes.
3. **STD's ADIF file + SDRLogger+ (live).** STD asks SDRLogger+ on this PC (`127.0.0.1`, port **5050** unless changed) for its whole log every five minutes and ten seconds after each QSO, and keeps the last copy so the marks still work while SDRLogger+ is closed. Always in step with SDRLogger+, nothing to export. STD only reads.

The same list drives Hide QSO B4.

## Better with SDRLogger+

Point STD's worked list at SDRLogger+ and the NEW / BAND / GRID marks always match your whole SDRLogger+ log, no export needed. STD only reads it, on your own PC. The UDP logger link (port 2237) is a different setting; see [Connect](Connect).

## Clock check

When STD starts, it asks a time server (time.cloudflare.com, with time.windows.com as a second opinion or a fallback) how far off this PC's clock is. If it is off by more than 1 s (0.5 s in FT4, 0.3 s in FT2), the status bar shows **Clock 3.5 s fast** (or slow) in the modes that run on the UTC clock: FT8, FT4, FT2, JT65, Q65, JS8, WSPR, and MSK. This works with no decodes at all. It asks again only when FT8 signals show for about 2 minutes and nothing decodes; if the clock is right, the status line points to NR, auto notch, and DIGU instead. Click the chip to check again. It also clears by itself a few seconds after the clock is synced. Nothing about the station is sent. Options → Time Synchronization has the switch (on until turned off), Check now, and the last result.

STD also watches the DT of the FT8, FT4, and FT2 decodes. When the middle of the last few minutes of them is off by more than 1 s (FT8), 0.5 s (FT4), or 0.3 s (FT2), the status bar shows **Clock 1.3 s fast** (or slow) and the status line says so once. It needs eight decodes from two periods. STD does not change the clock: sync it with Windows time, Meinberg NTP, or BktTimeSync.

## Who heard me

Options → Network Configuration → **Show who heard me** (PSK Reporter; WSPRnet in WSPR), off until ticked, puts a HEARD chip on the status bar: how many stations reported hearing your callsign (from Options → User) in the last 15 minutes on this band, and the farthest. In WSPR the reports come from WSPRnet instead (read through wspr.live), where WSPR receivers send their spots; few send them to PSK Reporter. WSPR looks back 30 minutes, since you transmit only one period in several, and a spot reaches WSPRnet a few minutes after the period ends. Green when heard, grey when not. Click it for the list. STD asks PSK Reporter only while you have transmitted in the last half hour. Changing band redraws the chip at once.
