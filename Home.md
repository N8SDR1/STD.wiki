**Shift, Tone, Decode.** Software in testing. Version 0.1.28. Around the shack it also answers to **Sending Transmittal Disease**.

The real expansion is Shift, Tone, Decode. The other one is the joke. STD is a 64-bit Windows application, a Qt 6.11.1 MSVC digimode console for a TCI radio, currently in the contagious stage: it keys on the bench, it has not finished making the rounds, and the recommended treatment is another shot of bourbon while the modes get proved on the air.

**STD: Help keep the infections spreading and buy us a shot of bourbon.**

[☕ Donate via PayPal](https://www.paypal.com/donate/?business=NP2ZQS4LR454L&no_recurring=0&item_name=STD%3A+Help+keep+the+infections+spreading+and+buy+us+a+shot+of+bourbon.&currency_code=USD)

Copyright (C) 2026 Rick Langford (N8SDR). License: GPL-3. Source: [N8SDR1/STD](https://github.com/N8SDR1/STD). Web: [n8sdr1.github.io/STD](https://n8sdr1.github.io/STD/).

STD is GPL v3.

<img src="https://n8sdr1.github.io/STD/untreated.png" alt="And Untreated!" width="460">

## Companions

[Lyra](https://n8sdr1.github.io/Lyra-SDR-cpp/) is the transceiver. [SDRLogger+](https://n8sdr1.github.io/SDRLoggerPlus/) is the logbook. STD is the digimode console on the same TCI desk. CW stays in Lyra.

## Screenshots

![STD on 20 m FT8](https://n8sdr1.github.io/STD/screenshots/std-ft8.png)

![STD transmitting on 20 m FT8](https://n8sdr1.github.io/STD/screenshots/std-ft8-tx.png)

![Feld Hell test](https://n8sdr1.github.io/STD/screenshots/std-hell.png)

## Modes that key

TX sends one of these when the operator presses TX or Tune. Opening the radio does not key. The text command START is never sent. The full list is on the [Modes](Modes) page.

| Mode | What this build sends |
| --- | --- |
| FT8, FT4, FT2 | 15 s, 7.5 s, and 3.75 s. DIGU. MSHV generator. Decode rows sit under the Receive column titles. The Tx line that goes out next is a green biohazard sign. |
| JT65 | JT65A, JT65B, and JT65C. 60 s. Tone 0 stays near 1270 Hz. DIGU. |
| Q65 | Q65A, Q65B, Q65C, and Q65D. 30 s. The tone follows the cursor. DIGU. |
| Hell | Feld, Slow, X5, X9, FSK, FSK-105, and Hell 80. Feld Hell's raised-cosine edge is then limited to the 245 Hz channel. The marker is centered on the carrier. Reverse video flips the tape. The tape is a draggable pane over the RX log. CLR RX clears the tape; CLR SENT clears the sent text. Save tape writes a PNG. See [Hell](Hell). |
| RTTY | One row. Shift, baud, shaped keying, Reverse, and ITA-2 are on the transmit pane. 45.45 baud and 170 Hz are selected. Mark is high unless Reverse is on. |
| BPSK | PSK31, 63, 125, 250, 500, 1000. |
| QPSK | QPSK31 through QPSK500. K=5. 8PSK is not in this build. |
| Olivia and Contestia | 4/250, 8/250, 8/500, 16/500, 16/1000, 32/1000. |
| MFSK | 4, 8, 11, 16, 22, 31, 32, 64, 64L, 128, 128L. The L rows use the long interleaver. |
| DominoEX | Micro, 4, 5, 8, 11, 16, 22. FEC off. Micro is 2 baud. |
| Thor | 4, 5, 8, 11, 16, and 22 are K=7. 25x4, 50x1, 50x2, and 100 are K=15. Thor Micro is not in this build. |
| MT63 | 500S, 500L, 1000S, 1000L, 2000S, 2000L. 64 carriers, Walsh code. |
| JS8 | JS8Call-improved Normal. 15 s, 50 Hz. Band activity, the conversation, and call activity, with HB, CQ, Reply, SNR?, INFO?, STATUS?, GRID?, Directed, and Deselect. Heartbeat, CQ, and directed frames go out at the next 15 s UTC period, one frame each. A longer message continues on the following periods. Reply and Deselect do not key. Receive searches a fraction of a symbol, corrects the frame with the LDPC code, and prints every JS8 signal in the passband. |
| WSPR | WSPR-2 from WSJT-X and JTDX. Even UTC minutes. The locator is Options → User. Column titles stay above the scrolling rows. Decodes stay in the receive colour, and a rule separates the periods. Heard stations can be posted to WSPRnet, and those messages show only while WSPR is the mode. |

JS8 receive follows the 15 s period, searches a fraction of a symbol and a couple of hertz, corrects the frame with the LDPC code, and prints every JS8 signal it hears in the passband. Olivia and Contestia find the FEC block on their own and look a few tone spacings either side of the cursor. DominoEX and Thor still print when the cursor is a fraction of a tone off. MFSK ignores a carrier that sits on one tone. Olivia, Contestia, MFSK, DominoEX, and Thor keep a received line break and print Latin-1. SQL and AFC for those modes are on the status row. AFC stays off until you turn it on. Start tones on the transmit row sends the Olivia, Contestia, and MT63 tuning tones and stays on until you turn it off. MT63 keeps a line break and prints Latin-1. The waterfall uses Floor, Range, Auto, and Flatten. Options → Graphics Auto uses Direct3D 11 on Windows. Vulkan is optional and restarts STD. The picture updates once per turn, so a quiet band does not keep the CPU and the GPU busy. On Hell, RTTY, PSK, QPSK, Olivia, Contestia, MFSK, DominoEX, Thor, and MT63, a finished pass takes the sent text off the front of the transmit box, as Fldigi does. A stopped pass takes the characters that already went out. JS8 keeps its own queue. START is never sent.

## Pictures

**SSTV** receives and sends pictures. The VIS header picks the mode: Robot 36 and 72, Martin M1 and M2, Scottie S1, S2 and DX, PD-50 to PD-290, and Wraase SC2-180. Tuning errors and a fast or slow sound card are corrected, and finished pictures save as PNGs to an RX folder shown beside the picture, optionally filed by day, week, month or year. Replies go out in the mode of the picture received (Match RX), and the SSTV panes wrap to fit a smaller window. To send, pick a picture or a template and a mode; TX keys only when you press it and drops when the picture ends. Templates add text with fonts, outlines and fields such as your call, their call and the report, plus their received picture in a reply, and an optional FSK ID and CW ID follow the picture. A received FSK ID fills in their call. Band chips go to the SSTV calling dials, DIGL on 80 and 40 m and DIGU above. Log writes the QSO as mode SSTV, with both RSV reports, to the ADIF log and SDRLogger+. START is never sent.

**WEFAX-576** receives only (IOC 576, 120 lines per minute). Stations are listed by ITU region, with NOAA hours on the frequencies that have them. A click sets the dial 1.9 kHz under the assigned frequency, USB, marker 1900 Hz. Start opens a chart already running, aligned to the top under the toolbar. A click sets the left edge, and Fit, Auto save, and Open folder are on that screen. A 300 Hz start tone opens the picture, a 450 Hz stop tone saves it, and Slant corrects the clock in parts per million, 10 ppm a step. It does not key, and it does not send START.

## QRV

In this build. Options → Network Configuration → QRV is Off until On is selected. On tells [qrvsdr.cc](https://qrvsdr.cc) that this station is QRV: the callsign from Options → User, the band, and the Mode menu (FT8 stays FT8). It posts only while the radio is connected, and sends QRT when you turn it off, disconnect, or quit. Share exact frequency is off until ticked. Options → QRV board lists who is on. There is no second callsign. It does not key, and START is never sent. Details: [QRV](QRV).

## PSK Reporter

In this build. The map uses the callsign already saved under Options → User. Upload after a decode stays off until Enable is checked under Options → Network Configuration. Antenna is the description sent with each spot. Also send WSPR spots to PSK Reporter stays off until checked. There is no second callsign. It does not send START.

Options → Network Configuration → Show who heard me (PSK Reporter; WSPRnet in WSPR), off until ticked, puts a chip on the status bar: HEARD, the number of stations that reported hearing your callsign (from Options → User) in the last 15 minutes on the band you are on, and the farthest of them, for example "HEARD 23 · 20m · best VK3XX 16400 km". In WSPR the reports come from WSPRnet instead (read through wspr.live), where WSPR receivers send their spots; few send them to PSK Reporter. WSPR looks back 30 minutes, since you transmit only one period in several, and a spot reaches WSPRnet a few minutes after the period ends. It is green when someone heard you and grey when nobody has. Click it for the list, farthest first: call, country, band, mode, the SNR they heard you at, distance, and time. STD asks PSK Reporter every five minutes, as PSK Reporter asks, and only while you have transmitted in the last half hour; listening sends nothing. Changing band redraws the chip at once for the new band, and the Need column with it.

## WSPRnet

In this build. Options → WSPRnet reports opens the page of stations reported by the callsign already saved under Options → User. Options → Network Configuration can post each WSPR station STD decodes. That post stays off until WSPRnet is set to On. WSPRnet does not ask for a password or a key. There is no second callsign or locator. It does not post your own transmission. It does not send START, and it does not key.

## DXpeditions and the hot list

View → DXpeditions lists announced DX operations from NG3K, filtered to digital modes. A double-click moves STD to that DXpedition's band and digital mode over the existing TCI dial. Tick a call for the hot list on the top bar; Visual or Visual + Voice marks it when STD decodes it. Nothing keys, and START is never sent. Mark spotted DXpeditions, off until ticked, adds digital cluster spots from Spothole (every 90 or 180 s, kept 10, 20, or 30 minutes): a spotted DXpedition reads SPOTTED with its band and mode, and a double-click goes to the spot. Also check hot list calls does the same for every hot list call, digital spots only, so an SSB or CW station never alerts. Details: [DXpeditions](DXpeditions).

## My call in a decode

Options → Decode List Options → **Color my call in a decode** is on until you turn it off. A line on the FT8, FT4, FT2, JT65, Q65, and MSK list is colored when it contains the callsign from Options → User, as a whole call. **My call color…** picks that color. The first color is magenta, and it is the one shown when that line is also a needed station. It does not key.

With **TX Confirmation If 73 Or RR73** on, the 73 that answers their RR73 is not written to the log a second time, and it is not sent a second time to SDRLogger+. A later QSO with that station still logs when it has its own start time and a report you sent.

## RX Frequency list

Options → Decode List Options → **Two decode lists** is off until ticked. The second list sits on the right of the Receive pane, beside Transmit. A line is copied there when its audio frequency is within 10 Hz of the RX marker, or the message contains the callsign from Options → User. **CLR RX FREQ** clears that list and leaves the band list. A click moves to that audio frequency. A double-click answers the station. It does not key.

## Line between periods

Options → Decode List Options → **Line between periods** is off until ticked. The list keeps earlier periods, and a line is drawn when the next period starts, with that period's time on it, so the slots stay apart. It is the other choice from **New period clears the message list**: turning one on turns the other off. The same line is drawn on the RX Frequency list. A click on the line does nothing. It does not key.

## Needed stations

Details: [Needed](Needed). Options → Decode List Options → **Mark Needed Stations**, off until ticked, adds a Need column to the FT8, FT4, FT2, JT65, and Q65 list: **NEW** (deep red) a DXCC entity never worked, **BAND** (amber) an entity not worked on the band you are on, **GRID** (blue) a grid never worked, **GRID+BAND** (light blue) a grid worked but not on this band, **B4** (dim) a call already worked on this band. Worked QSOs count; confirmations do not. Entities come from AD1C's cty.dat, built in; a newer cty.dat in %APPDATA%\N8SDR\STD is used instead.

The worked list is set in Options → Log Options → Log file and logger → **Worked list**:

- **STD's ADIF file only** (the default).
- **STD's ADIF file + another ADIF file**: read, never written. WSJT-X's wsjtx_log.adi, or an export from Log4OM, DXKeeper, N1MM, and others. Read again whenever it changes.
- **STD's ADIF file + SDRLogger+ (live)**: STD asks SDRLogger+ on this PC (127.0.0.1, port 5050 unless changed) for its whole log every five minutes and ten seconds after each QSO, and keeps the last copy so the marks work while SDRLogger+ is closed. Always in step with SDRLogger+, nothing to export.

The same list drives Hide QSO B4. Nothing keys.

## Clock check

When STD starts, it asks a time server (time.cloudflare.com, with time.windows.com as a second opinion or a fallback) how far off this PC's clock is. If it is off by more than 1 s (0.5 s in FT4, 0.3 s in FT2), the status bar shows **Clock 3.5 s fast** (or slow) in the modes that run on the UTC clock: FT8, FT4, FT2, JT65, Q65, JS8, WSPR, and MSK. This works with no decodes at all. It asks again only when FT8 signals show for about 2 minutes and nothing decodes; if the clock is right, the status line points to NR, auto notch, and DIGU instead. Click the chip to check again. It also clears by itself a few seconds after the clock is synced. Nothing about the station is sent. Options → Time Synchronization has the switch (on until turned off), Check now, and the last result.

STD also watches the DT of the FT8, FT4, and FT2 decodes. When the middle of the last few minutes of them is off by more than 1 s (FT8), 0.5 s (FT4), or 0.3 s (FT2), the status bar shows **Clock 1.3 s fast** (or slow) and the status line says so once. It needs eight decodes from two periods. STD does not change the clock: sync it with Windows time, Meinberg NTP, or BktTimeSync.

## File, Halt, and decode

File → Backup settings saves layouts and the callsign and locator already stored under Options → User. It does not copy the TCI host or port. File → Import settings restores that file. File → Backup logbook copies the ADIF file. File → Export ADIF writes a copy another logger can import. Halt ends a transmission immediately and does not key when nothing is on the air. Tx1 through Tx6 stay as they are. Options → Decode → JT65 and Q65 holds averaging, auto clear, Clear Averaging Now, Q65 single signal, EME delay, drift correction, JT65 VHF/UHF, deep search against the ADIF log, and the JT65 signal cap. Fast, Normal, Deep, and AP reach Q65, and AP reaches JT65. DIST is miles or kilometers from Options → Decode List Options. None of this sends START.

## Still in progress

**8PSK** is not on the menu, and it does not key. CW stays in Lyra.

FLD-88 is queued. JS8 Fast, Turbo, Slow, and Ultra are not on the menu. Thor Micro is not in this build.

## Macros, speech, and the log

A macro's own tags decide the click. TX keys when Macros key is on. A macro without TX adds to the transmit box so macros chain. WX sends local weather from Open-Meteo, an NWS station, or an Ambient or Ecowitt station. Details are on the [Macros](Macros) page.

Options → Speech has Receive and Transmit. Talk holds on the transmit panel and puts the words in the transmit box. It uses the PC microphone, never the radio, and it does not key. Receive reads the keyboard modes aloud with a Windows voice, not through the radio. Hell, JS8, and the FT8 family are not read. Read received text aloud is off until you turn it on. START is never sent.

Options → Lookup can add a second ADIF file and HamQTH or QRZ. They fill empty QSO-bar fields, and in RADE show the name and town of the station you click or hear. The RADE screen also has a Map of the listed stations. Contest mode is off until you tick it. The list is ARRL RTTY Roundup, CQ WW RTTY, NA RTTY Sprint, ARRL Field Day, Feld Hell sprint, Serial number, and Custom. Run and S&P each have F1 to F8. A message keys only when Macros key is on. START is never sent. RTTY, PSK, and QPSK send live. Options → TX Confirmation If 73 Or RR73, on by default, answers their RR73 with 73 in MA Std and MA DX.

Options → Log Options can link a logger over WSJT-X UDP. It sends decodes and Status. Accept requests lets a click in the logger work that station. The link does not log by itself. See [Connect](Connect).

Keyboard modes have a QSO bar for the station being worked. Auto RST can fill the report you send from the S-meter. Log writes the ADIF file.

STD is a 64-bit Windows application. The kit is Qt 6.11.1 MSVC (`C:\Qt\6.11.1\msvc2022_64`).

## Safe radio

Practice safe radio. Wrap your connectors.

<img src="https://n8sdr1.github.io/STD/screenshots/hermes-lite-std.png" width="480" alt="A Hermes-Lite 2+ on the bench, wrapped">
