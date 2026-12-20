# Chorder

A MIDI chord-prediction machine for the Freenove FNK0104S (ESP32-S3, 4" 480x320 touch display).
It suggests the next chord, plays it over USB and Bluetooth MIDI, follows your gear's clock, and comes with 24 harmony styles that each have their own screen design.

Install, guide and updates: https://plorpenorch.github.io/chorder/

Ideas and bugs: open an issue (Suggestion or Something's wrong).

## Files

- `firmware/Chorder-full.bin` — first install, flashed at 0x0 (the web installer does this)
- `firmware/chorder.bin` — app-only image for SD-card updates
- `firmware/Chorder-SD-card.zip` — fonts for the SD card plus the current `chorder.bin`

Fonts are from Google Fonts under the SIL Open Font License or Apache 2.0.
