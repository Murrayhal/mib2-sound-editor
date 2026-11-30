# MIB2 Sound Dataset Editor (0x3000)

A browser-based editor for the sound tuning dataset of the MIB2 head unit's internal amplifier (module **5F**, dataset **0x3000**). You paste in the hex you read from the car, adjust the settings with sliders, and export the edited hex. The export comes with a recalculated checksum, ready to write back.

It is a single HTML file. It needs no install or server, and your data never leaves your browser.

**Use it online:** https://murrayhal.github.io/mib2-sound-editor/

**Or offline:** download [`index.html`](index.html) and open it in any modern browser.

## What you can edit

- **Signal flow:** the amplifier channel mode, for example 4 channels, or 6 channels (5.1) with centre and subwoofer.
- **Subwoofer tone max:** the ceiling for the subwoofer dial in the MMI.
- **Per channel** (front L/R, rear L/R, centre, subwoofer):
  - Gain, delay (time alignment) and phase invert.
  - Up to 7 filters each: high/low pass, peak, shelf, notch or bypass, with frequency, Q and gain.
  - Dynamic range compression (speaker protection): threshold, attack, hold and release.
- **Speaker presets:** one-click starting points for door, mid/woofer, tweeter, sub, centre or flat.
- **Profiles:** edits can be mirrored to Profile 2, so both stored profiles stay in step.

A live graph shows the approximate EQ response of each channel. Every setting has a **?** button that explains what it does.

## How to use it

1. Read dataset `0x3000` from module 5F with your diagnostic tool (the editor was built for use with Car Scanner). You should get 1330 bytes, which is 2660 hex characters.
2. **Save a copy of that original hex somewhere safe.** It is your way back.
3. Paste the hex into the editor and press **Parse hex**. The status line tells you whether the stored checksum is valid.
4. Make your changes.
5. Press **Export hex + checksum**. The edited hex goes back into the text box and is also downloaded as `0x3000_edited.txt`.
6. Write the exported hex back to `0x3000` with your diagnostic tool.

Press **Load sample (A3 9VD)** to try the editor without a car. It loads a reference dataset from an Audi A3 8V with the Audi Sound System (9VD).

## Data format

The dataset is 1330 bytes, big-endian. Its last 2 bytes are a CRC-16/CCITT checksum (initial value `0xFFFF`, polynomial `0x1021`) over the first 1328 bytes. The editor only changes the bytes behind the controls you touch. Every other byte is passed through unchanged, so exporting without edits gives back exactly what you pasted in.

The byte layout follows Alex Strelets' 010 Editor template (v0.6) for this dataset.

## Disclaimer

This is an independent community tool. It is not affiliated with or endorsed by Audi, Volkswagen Group, or the makers of any diagnostic tool.

Writing bad data to your car's modules can make the audio misbehave and, at extreme settings, can damage speakers. Always keep a backup of your original dataset, change things in small steps, and use it at your own risk. See the [licence](LICENSE).

## Licence

[MIT](LICENSE): free for anyone to use, modify and share.
