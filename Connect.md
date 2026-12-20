Software in testing. STD speaks TCI over one WebSocket. Radio → Connect uses the saved host and port. The default port is 50001.

## What Connect sends

Connect sends one command:

```text
AUDIO_START:0
```

Disconnect sends:

```text
AUDIO_STOP:0
```

That stop is for this socket. A band change, while the socket is already open, may send the dial and the sideband:

```text
modulation:0,digu
```

or `modulation:0,digl`. That sideband command is not START, and it does not key.

## Receive audio

Receive audio may be 16-bit, 24-bit, or 32-bit. The status line names the format when audio starts or changes, such as `TCI receive audio: 32-bit float, 48000 Hz, 2 channels`. STD reads receiver 0 and ignores a second receiver sent alongside it.

## Full waterfall, no decodes

1. **Check the PC clock.** FT8, FT4, FT2, JT65, Q65, JS8, and WSPR start on the UTC clock, and a clock about 2 seconds off stops FT8. Compare it with [time.is](https://time.is), or use **Sync now** in the Windows Date & time settings. With a good clock most FT8 stations show a DT near 0 to 0.5. STD asks a time server when it starts and shows **Clock 3.5 s fast** on the status bar when the PC clock is off.
2. **Turn off noise reduction (NR) and auto notch in the radio program.** They treat digital tones as noise, so the signals arrive weak and smeared.
3. **Use DIGU.** RX gain on the bottom bar changes the meter and the waterfall; it does not make FT8 decode more.

## What keys

`trx:0,true,tci` is sent when the operator presses TX or Tune. `trx:0,false` follows when that transmission ends. No other button sends `trx`.

The text command START is never sent.

## Logger link

Options → Log Options → Link to a logger over WSJT-X UDP sends decodes and a Status message the way WSJT-X does, so SDRLogger+, GridTracker, JTAlert, and Log4OM see STD. Accept requests, on by default with the link, hears Reply, Halt Tx, and Free Text on that socket. A click on a decode in the logger works that station in STD. Requests for another program are ignored. The link does not log by itself. Tick WSJT-X UDP logged QSO for SDRLogger+, and leave logged ADIF off. The first address is 127.0.0.1 port 2237. It stays off until you turn the link on. START is never sent.

For Mark Needed Stations, set Log file and logger → Worked list to **STD's ADIF file + SDRLogger+ (live)**. STD reads SDRLogger+'s whole log from 127.0.0.1 port 5050 every five minutes and after each QSO, and keeps the last copy for when SDRLogger+ is closed. It only reads.

## What this program does not do

CW stays in Lyra. STD does not send CW.

QPSK31 through QPSK500 key. 8PSK does not. WEFAX-576 receives and does not key.

Audio inside STD is 48 kHz. STD is a 64-bit Windows application, built with Qt 6.11.1 MSVC at `C:\Qt\6.11.1\msvc2022_64`.
