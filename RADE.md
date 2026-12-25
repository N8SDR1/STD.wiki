Software in testing. RADE keys. RADE is digital voice from the FreeDV project, using its rade_c 2.0 library. Mode → RADE V2 is the current mode, used by FreeDV 3.0. Mode → RADE V1 is the older mode, for stations still on FreeDV 2; FreeDV 3.0 no longer has it. The two do not talk to each other.

Connect sends `AUDIO_START:0`. The text command START is never sent. CW stays in Lyra. Your own callsign and locator stay the two rows in Options → User.

![RADE V1](https://n8sdr1.github.io/STD/screenshots/std-rade-v1.png)

## What it sends

V1 is about 1500 Hz wide. V2 is about 860 Hz. The mic is 16 kHz, the modem is 8 kHz, and decoded speech plays at 48 kHz. Mic and speaker are the Speech devices.

The band chips use the FreeDV dials and set the sideband over TCI. V2 is DIGU on every band: 1.867, 3.640 (also 3.622, 3.690, 3.694, 3.800), 7.174 (also 7.194), and the V1 dials on the other bands. V1 is DIGL on 160, 80, and 40 m, 3 kHz higher, and DIGU on 60 m and 30 m and up. Both stations must be on the same sideband. 20 m starts at 14.236 and also has 14.240. 14.236 is digital voice, not SSTV.

TX waits for 240 ms of modem before it plays. The microphone is levelled toward -23 LUFS with a -1 dBFS limiter. Your callsign from Options → User goes out coded the way FreeDV codes it: V2 repeats it all through the over, about every 4.5 seconds, and V1 sends it once in the end-of-over. 200 ms of silence follows it before TX drops. RX is green while receiving. TX shows ON AIR. Clicking RX (or TX again) ends the over with the end-of-over and your callsign. Halt is hidden in RADE because it would drop without them.

Heard shows the other station's callsign. On V2 it fills in after about 5 to 10 seconds. On V1 it is sent only once, in the end-of-over when that station stops talking, so Heard stays blank until they unkey. A callsign read this way goes to FreeDV Reporter with the SNR from while the signal was in sync; while in sync with no callsign yet, STD reports an empty call, as the FreeDV app does. Offset shows how far that station is from where it should be, in Hz. On V2, Tune up or Tune down in that place means a station is there but too far off to lock on to: turn the dial that way until Sync.

Drive 50 is the FreeDV app's level at 0 dB TX attenuation; 100 is 6 dB more. Set it so ALC barely moves. BPF is the V2 modem band-pass. V1 sends without one. Mic NR runs RNNoise on the microphone before the encoder. BW expand runs the Opus bandwidth expander on decoded speech. Both are on by default.

## Dial and the microphone

The top bar shows the radio dial in every mode, including JS8. The border is green while receiving, red while transmitting, and gray when the radio is not connected. The digits are centered. DIGU or DIGL is in the box. The box does not tune and does not key.

Under the band chips the row is Mic, Gain, the speech-level bar, Drive, Mic NR, Speaker, Volume, BW expand, then Analog. Gain is -10 to 30 dB before the leveler. 0 leaves the microphone as Windows set it. The bar shows speech peaks after the leveler, from 0 to 1, with a mark at half scale. The trace beside SNR is the last 3 minutes, from -10 to 35 dB. Drive is the modem level and does not move the bar.

## Layout

Show columns places Audio, Status, and Waveform side by side. Show rows stacks them, and a narrow window wraps the status row and the audio row. The choice is remembered. Dwell stays beside Stay on sync. RX and TX sit on the waveform row.

The waterfall overlay shows sync, SNR, the RX level, and CLIP. Auto RX is on the audio row.

## Reporter table

The RADE screen lists FreeDV Reporter stations. Columns are Station, Grid, kHz, Mode, SNR, and Message. Filter keeps rows whose station, grid, mode, or message contains the text, and the Filter caption stays while the cursor is in the box. All lists every station. This band keeps the dial's band. A transmitting station moves to the top of the list, in red and bold, whichever column is sorted, and a receiving row is a soft green tint for about 10 seconds. With Options → Lookup set to HamQTH or QRZ.com, a line above the list shows the name and town of the station you click, or of a new call heard; a portable call shows only the name, unless you changed that in Lookup. It asks the callbook once per call and is hidden while Lookup is Off. SNR is a dash until that station receives something, and goes back to a dash when it changes frequency; Mode stays. Double-click a row to tune there. Request QSY asks the selected station to move to this dial. Ignore requests drops inbound QSY requests. Log contact writes the selected row. Saved messages keeps up to 15 reporter messages. TX limit stops a transmit at 3 minutes; 0 leaves it unlimited, and the default is 180 seconds.

## Map

Map, beside Show columns at the top, opens the listed stations on a world map in its own window: red is on the air, green is receiving, blue is the rest. Click one to select its row and see the path, distance, and heading from your locator in Options → User. The wheel zooms, dragging moves the map, and World shows all of it again. It follows Filter and All or This band, needs no internet, and is off each time STD starts. Distance is miles or kilometers as set in Options → Decode List Options. A station with no usable grid is counted but not drawn. The outline is Natural Earth data (public domain).

## Scan

Scan steps the FreeDV Reporter calling dials from 160 m to 10 m. Dwell is 5 to 30 seconds. Stay on sync stops on the first RADE station heard. Right-click Scan to pick the bands: This band follows the dial, so the button reads Scan 20 m on 20 and scans only that band; or uncheck it and pick All bands or any of 160, 80, 60, 40, 20, 17, 15, 12, and 10 m. Extra dials on a band are scanned after that band's reporter dials. A band click, TX, or a mode change stops it. Scan only moves the dial.

## FreeDV Reporter

Options → Network Configuration has FreeDV Reporter, Off until you choose On. On connects to qso.freedv.org only while RADE is the mode.

## Lyra

RADE over Lyra needs Lyra v0.25.36. That build holds the ALC to a peak limiter and keeps the Leveler off in DIGU and DIGL. Earlier Lyra builds reshape the RADE waveform, and other stations cannot decode it.
