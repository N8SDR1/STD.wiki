Software in testing. STD is a 64-bit Windows application, Qt 6.11.1 MSVC. The rows below are what the Mode menu actually does in this tree. A mode is listed as keying only when TX builds its audio. On-air proof is still in progress.

Connect sends `AUDIO_START:0`. The text command START is never sent. CW stays in Lyra.

## Keying

| Menu | Rows | On the air path |
| --- | --- | --- |
| FT8, FT4, FT2 | one each | MSHV generator. 15 s, 7.5 s, 3.75 s. DIGU. Decode rows sit under the Receive column titles. The Tx line marker is a biohazard sign, glowing green on the line that goes out next. Multi works the queue and rebuilds the next pass after each one. DIST is miles or kilometers from Options → Decode List Options. Options → Decode List Options → Mark Needed Stations (off until ticked) adds a Need column against your ADIF log: NEW entity, BAND (entity new on this band), GRID, GRID+BAND, or B4 (worked on this band, dim), using AD1C's cty.dat. The worked list is STD's ADIF, plus another logger's ADIF or SDRLogger+ (live) if chosen in Log file and logger. A Clock chip on the status bar says when the decode DTs put this PC's clock more than 1 s (FT8), 0.5 s (FT4), or 0.3 s (FT2) off. Changing band redraws HEARD and Need at once. Color my call in a decode (on until you turn it off) colors a line that contains the callsign from Options → User; My call color… picks that color, and it wins over the Need tints. The confirmation 73 is logged once, and sent once to the logger. |
| Hell | Feld Hell, Slow Hell, Feld Hell X5, Feld Hell X9, FSK Hell, FSK Hell-105, Hell 80 | Fldigi column rates. Feld Hell's raised-cosine edge is then limited to the 245 Hz channel. The marker is centered on the carrier. Reverse video flips the tape. The tape is a draggable pane over the RX log. CLR RX clears the tape; CLR SENT clears the sent text. [Hell notes](Hell). |
| RTTY | one row, labeled RTTY | The transmit pane has Shift, Baud, Shape, Reverse, and ITA-2. Shape is on, Reverse is off, and ITA-2 is off. 45.45 baud and 170 Hz are selected. The lists are Fldigi's: baud 45, 45.45, 50, 56, 75, 100, 110, 150, 200, 300, and shift 23, 85, 160, 170, 182, 200, 240, 350, 425, 850. Fldigi lists 45 baud first; 45.45 is the usual amateur speed. Five bits, 1.5 stop, mark high unless Reverse is on. US TTY figures unless ITA-2 is on. USOS: a space sends LTRS, then the space. Squelch gates the print on the signal-to-noise meter. AFC, off until you turn it on, moves the waterfall cursor. |
| PSK | PSK31, PSK63, PSK125, PSK250, PSK500, PSK1000 | BPSK. Symbol rates 31.25, 62.5, 125, 250, 500, 1000 baud. A zero reverses the phase. The preamble is reversals and the tail is steady carrier, so the other station can open and close DCD. Latin-1 characters above ASCII 127 are sent. Squelch and AFC are the same switches as RTTY. |
| QPSK | QPSK31, QPSK63, QPSK125, QPSK250, QPSK500 | K=5 convolutional code. One dibit per varicode bit. The phase blend covers the whole symbol. 8PSK is not on the menu. |
| Olivia | 4/250, 8/250, 8/500, 16/500, 16/1000, 32/1000 | Gray-coded tones. Baud 62.5, 31.25, 62.5, 31.25, 62.5, 31.25. |
| Contestia | the same six | Same shape as Olivia, Contestia scramble. |
| MFSK | MFSK4, 8, 11, 16, 22, 31, 32, 64, 64L, 128, 128L | NASA K=7, varicode, diagonal interleaver. The L rows use the long interleaver. |
| DominoEX | Micro, 4, 5, 8, 11, 16, 22 | 18-tone incremental keying. FEC is off. Micro is 2 baud. |
| Thor | 4, 5, 8, 11, 16, 22, 25x4, 50x1, 50x2, 100 | Slow speeds are NASA K=7. 25x4, 50x1, 50x2, and 100 are IEEE K=15. 18-tone incremental keying. |
| MT63 | 500S, 500L, 1000S, 1000L, 2000S, 2000L | 64 carriers, Walsh code, short or long interleave. Centered on the cursor. |
| JT65 | JT65A, JT65B, JT65C | MSHV generator. 60 s. Tone 0 stays near 1270 Hz. DIGU. |
| Q65 | Q65A, Q65B, Q65C, Q65D | MSHV generator. 30 s. The tone follows the cursor. DIGU. |
| JS8 | one row, labeled JS8 | JS8Call-improved Normal. 15 s, 50 Hz, JS8 Costas. The screen is band activity, the conversation, and call activity, with HB, CQ, Reply, SNR?, INFO?, STATUS?, GRID?, Directed, and Deselect. Heartbeat, CQ, and directed frames go out at the next 15 s UTC period, one frame each, starting half a second in. A longer message continues on the following periods. Reply and Deselect do not key. Band buttons QSY to the suggested calling dials, 160 m through 6 m. 2 m is in that guide and is not on the row. Changing mode clears the receive and transmit panes. |
| RADE V1 | one row, labeled RADE V1 | FreeDV RADE digital voice from the FreeDV rade_c library, about 1500 Hz wide. Mic 16 kHz, modem 8 kHz, speech 48 kHz. DIGL on 160, 80, and 40 m, DIGU on 60 m and 30 m and up. Both stations must be on the same sideband. Gain is -10 to 30 dB before the speech bar. Show columns or Show rows. The reporter table has Filter, All or This band, row tints, double-click tune, and Request QSY. The top bar shows the dial, green on receive and red on transmit, with DIGU or DIGL. End-of-over carries the callsign from Options → User. Halt is hidden. [RADE notes](RADE). |
| RADE V2 | one row, labeled RADE V2 | Experimental FreeDV RADE, about 860 Hz. It does not talk to V1. Same audio rates and sideband convention as V1. BPF is V2 only. [RADE notes](RADE). |
| WSPR | one row, labeled WSPR | WSPR-2 from WSJT-X and JTDX. Even UTC minutes. Band buttons QSY to the WSPR dials. Tx power, Tx Pct, Band Hopping. No macro bar. Locator is Options → User. Receive titles stay above the scrolling rows: Time, dB, DT, Frequency, Drift, Call, Locator, Report. A rule separates the periods. DT is the time offset. Report is the dBm in the message. Decodes stay in the receive colour after a red TX echo. Options → Network can post each heard station to WSPRnet. That post is off until WSPRnet is set to On, and those messages show only while WSPR is the mode. WSPRnet does not ask for a password. The reports page lists stations this callsign reported. |

Hell, RTTY, PSK, QPSK, Olivia, Contestia, MFSK, DominoEX, Thor, and MT63 show a QSO bar for the station being worked: Call, Name, QTH, St, Pr, Loc, RST in, Out, and Notes. Right-click a received word to fill a field. Double-click a callsign to fill Call. Auto RST fills Out from the TCI S-meter and stays off until you turn it on. Log writes ADIF. JS8, WSPR, WEFAX, and the FT8 family do not show the bar. The Feld Hell tape is a draggable pane over the RX log, CLR RX clears the tape, CLR SENT clears the sent text, and Save tape writes a PNG under Documents\STD\hell. On those keyboard modes a finished pass takes the sent text off the front of the transmit box, as Fldigi does, so the next TX sends only new text. A stopped pass takes the characters that already went out. Text changed during the pass is left alone. JS8 keeps its own queue. RTTY, PSK, and QPSK send live: text typed while on the air goes out as it is typed, and an empty box sends idle. Press TX once to end after the box, twice to stop at once. Back to RX after is on, 25 seconds by default. MFSK64L and MFSK128L skip the zero lead-in. Options → Speech Receive reads those keyboard modes aloud with a Windows voice, not through the radio. Hell, JS8, and the FT8 family are not read. Talk holds on the transmit panel, records the PC microphone, and does not key. Contest mode is off until you tick it: ARRL RTTY Roundup, CQ WW RTTY, NA RTTY Sprint, ARRL Field Day, Feld Hell sprint, Serial number, and Custom, with Run and S&P messages on F1 to F8. A contest message keys only when Macros key is on. START is never sent. Options → Lookup fills empty QSO-bar fields from a second ADIF file and from HamQTH or QRZ. Options → TX Confirmation If 73 Or RR73, on by default, answers their RR73 with 73 in MA Std and MA DX.

TX or Tune is what sends `trx`. An empty line does not key.

## Receive only

**WEFAX-576.** IOC 576, 120 lines per minute. Switching to it hides the Hell box, the TX buttons, and the macros. Black is 400 Hz below the cursor and white is 400 Hz above it, about 1 kHz wide around the 1900 Hz marker. A 2.4 kHz USB filter passes it. Reception mixes to the cursor, filters, then reads the FM. The stations pane lists assigned frequencies by ITU region. Auto uses the locator in Options → User. NOAA hours are marked on the frequencies that have them. A click sets the dial 1.9 kHz under the assigned frequency, USB, marker 1900 Hz, and does not key. A 300 Hz start tone opens a picture and a 450 Hz stop tone saves it. Start opens a chart that is already running, aligned to the top under the toolbar. A click on the picture sets the left edge, and a right-click puts it back. Slant, next to Save, is parts per million, 10 ppm a step. Zero is 120 lines per minute. Fit sizes the chart to the pane. Auto save, Open folder, and Save write PNGs. TX does not send this mode, and START is never sent.

## PSK Reporter

Options → Network Configuration. Enable PSK Reporter style spots is off until checked. Antenna is the description sent with each spot. Also send WSPR spots to PSK Reporter is a separate checkbox and stays off. The map uses the callsign already saved under Options → User. There is no second callsign or locator. It does not send START, and it does not key.

Options → Network Configuration → Show who heard me (PSK Reporter), off until ticked, puts a chip on the status bar: HEARD, the number of stations that reported hearing your callsign (from Options → User) in the last 15 minutes on the band you are on, and the farthest of them, for example "HEARD 23 · 20m · best VK3XX 16400 km". It is green when someone heard you and grey when nobody has. Click it for the list, farthest first: call, country, band, mode, the SNR they heard you at, distance, and time. STD asks PSK Reporter every five minutes, as PSK Reporter asks, and only while you have transmitted in the last half hour; listening sends nothing. Changing band redraws the chip at once for the new band, and the Need column with it.

## WSPRnet

Options → Network Configuration. Off and On. On posts each WSPR station STD decodes. Off posts nothing. WSPRnet does not ask for a password. It does not post your own transmission. Options → WSPRnet reports opens the page of stations reported by the callsign in Options → User. There is no second callsign or locator. It does not send START, and it does not key.

## DXpeditions and the hot list

View → DXpeditions lists the announced DX operations from NG3K, filtered to digital modes. A double-click moves STD to that DXpedition's band and digital mode: FT8 (Super Hound when the listing says Fox/Hound), then FT4, RTTY, and PSK (PSK31 unless another rate is named). Tick a call to put it on the hot list, which shows on the top bar right of the dial, marks a call when STD decodes it, and can say it with its own voice on the Options → Speech output device. Click a hot call to put it in the QSO bar; double-click it to tune to where it was heard. Only the dial and mode move. Nothing keys, and START is never sent. Mark spotted DXpeditions, off until ticked, adds digital cluster spots from Spothole (every 90 or 180 s, kept 10, 20, or 30 minutes): a spotted DXpedition reads SPOTTED with its band and mode, and a double-click goes to the spot. Also check hot list calls does the same for every hot list call, digital spots only, so an SSB or CW station never alerts. The whole description is in [DXpeditions](DXpeditions).

## Needed stations

Details: [Needed](Needed). Options → Decode List Options → **Mark Needed Stations**, off until ticked, adds a Need column to the FT8, FT4, FT2, JT65, and Q65 list: **NEW** (deep red) a DXCC entity never worked, **BAND** (amber) an entity not worked on the band you are on, **GRID** (blue) a grid never worked, **GRID+BAND** (light blue) a grid worked but not on this band, **B4** (dim) a call already worked on this band. Worked QSOs count; confirmations do not. Entities come from AD1C's cty.dat, built in; a newer cty.dat in %APPDATA%\N8SDR\STD is used instead.

The worked list is set in Options → Log Options → Log file and logger → **Worked list**:

- **STD's ADIF file only** (the default).
- **STD's ADIF file + another ADIF file**: read, never written. WSJT-X's wsjtx_log.adi, or an export from Log4OM, DXKeeper, N1MM, and others. Read again whenever it changes.
- **STD's ADIF file + SDRLogger+ (live)**: STD asks SDRLogger+ on this PC (127.0.0.1, port 5050 unless changed) for its whole log every five minutes and ten seconds after each QSO, and keeps the last copy so the marks work while SDRLogger+ is closed. Always in step with SDRLogger+, nothing to export.

The same list drives Hide QSO B4. Nothing keys.

## Clock check

STD watches the DT of the FT8, FT4, and FT2 decodes. When the middle of the last few minutes of them is off by more than 1 s (FT8), 0.5 s (FT4), or 0.3 s (FT2), the status bar shows **Clock 1.3 s fast** (or slow) and the status line says so once. It needs eight decodes from two periods. STD does not change the clock: sync it with Windows time, Meinberg NTP, or BktTimeSync.

## File

File → Backup settings saves layouts and the callsign and locator already stored under Options → User. It does not copy the TCI host or port. File → Import settings restores that file and leaves the TCI host and port as they are. File → Backup logbook copies the ADIF file and leaves the original in place. File → Export ADIF writes a copy another logger can import. None of this keys, and START is never sent.

## Halt

Halt ends the transmission immediately, even in the middle of a slot, turns TRX off, and stops the sequence. If nothing is transmitting, Halt does not key. Tx1 through Tx6 stay as they are.

## Decode

Options → Decode sets Fast, Normal, or Deep, and AP. Fast, Normal, Deep, and AP reach Q65. AP reaches JT65. Decode → JT65 and Q65 holds averaging, auto clear after a Q65 decode, Clear Averaging Now, Q65 single signal, EME delay, drift correction, JT65 VHF/UHF, deep search against the ADIF log, and the JT65 signal cap. Averages clear on a mode change or a dial move of more than 1 kHz. None of this keys.

## Waterfall

Floor is the palette bottom in dB. Range is how many dB the palette spans. A louder peak stretches that span, so the skirts of a strong trace stay colored. Auto sets the floor under the noise. Flatten levels the band slope. The picture updates once per turn, so a quiet band does not keep the CPU and the GPU busy. Options → Graphics Auto uses Direct3D 11 on Windows and Vulkan elsewhere, then Painter if that device fails. Vulkan is an explicit Graphics choice and restarts STD, and the choice is saved before it restarts. Only the window with the waterfall uses the GPU backend; menus, tooltips, and dialogs are drawn the ordinary way, so closing one leaves no GPU work running (on AMD cards, Vulkan used to keep a full CPU core busy after a menu closed). Hell, RTTY, PSK, QPSK, Olivia, Contestia, MFSK, DominoEX, Thor, MT63, WSPR, and WEFAX center the marker on the carrier. FT8, FT4, FT2, JT65, Q65, and JS8 start at the cursor. Speed, Start, and BW on the mode bar keep their last character. The Extra caption is the word Extra. View → Save layout stores Floor, Range, and Auto with that mode. None of this keys.

## Not on the menu

These do not key.

- **8PSK.** A different constellation from QPSK. Not on the menu.
- **Thor Micro.** Not in this build.
- MSHV modes still outside this program stay listed in the MSHV notes in the repository: MSK144, MSKMS, JTMS, FSK441, FSK315, ISCAT-A, ISCAT-B, JT6M, and PI4. They are leftover and not shipping. The 11025 Hz family cannot run on TCI (no 44100). JT65 and Q65 are on the menu.

CW stays in Lyra.

## Later

FLD-88 is queued. It is not in this build. JS8 Fast, Turbo, Slow, and Ultra are a different symbol clock and are not on the menu.
