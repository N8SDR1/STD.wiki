**Shift, Tone, Decode.** Software in testing. Version 0.1.0. Around the shack it also answers to **Sending Transmittal Disease**.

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
| FT8, FT4, FT2 | 15 s, 7.5 s, and 3.75 s. DIGU. MSHV generator. |
| Hell | Feld, Slow, X5, X9, FSK, FSK-105, and Hell 80, each at its Fldigi column rate. See [Hell](Hell). |
| RTTY | One row. 45.45 baud, 170 Hz, mark high. |
| BPSK | PSK31, 63, 125, 250, 500, 1000. |
| Olivia and Contestia | 4/250, 8/250, 8/500, 16/500, 16/1000, 32/1000. |
| MFSK | 4, 8, 11, 16, 22, 31, 32, 64, 128. |
| DominoEX | 4, 5, 8, 11, 16, 22. FEC off. |
| Thor | 4, 5, 8, 11, 16, 22. K=7. |
| MT63 | 500S, 500L, 1000S, 1000L, 2000S, 2000L. 64 carriers, Walsh code. |

## Receive only

**WEFAX-576** receives (IOC 576, 120 lines per minute). It does not key, and it does not send START.

## Still in progress

**QPSK** and **8PSK** are not in this build. CW stays in Lyra.

JS8Call is later ([JS8Call-improved](https://js8call.com/JS8Call-improved/)). FLD-88 is queued.

## Macros

Supports importing Fldigi custom macros. Details are on the [Macros](Macros) page.

STD is a 64-bit Windows application. The kit is Qt 6.11.1 MSVC (`C:\Qt\6.11.1\msvc2022_64`).

## Safe radio

Practice safe radio. Wrap your connectors.

<img src="https://n8sdr1.github.io/STD/screenshots/hermes-lite-std.png" width="480" alt="A Hermes-Lite 2+ on the bench, wrapped">
