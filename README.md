# kontakt-scripts

Small [KSP](https://www.native-instruments.com/en/specials/kontakt-ksp-reference-manual/) utilities for Native Instruments **Kontakt 8** (same ideas apply to other Kontakt versions).

## Scripts

| File | Use |
|------|-----|
| `transpose-octave-up.ksp` | Instrument script: transpose incoming notes up one octave. |
| `transpose-octave-up-multi.ksp` | Multi script: same at the MIDI level (see comments in file for port filtering). |

Paste into Kontakt’s script editor, or copy into your Kontakt `scripts` / `presets/multiscripts` folder as needed.

## Kontakt 8: standalone vs Reason 12 vs Digital Performer 11

KSP cannot read macOS Audio MIDI Setup device names; it only sees MIDI channels (and in a **multi** script, Kontakt’s four input **ports** encoded in `$MIDI_CHANNEL`). Match your keyboard by **routing**, not by name.

### Standalone

- **Instrument script** (`transpose-octave-up.ksp`): open the instrument → **Edit instrument** (wrench) → **Script** slot → paste. Only that instrument’s MIDI is transposed.
- **Multi script** (`transpose-octave-up-multi.ksp`): **File** → **Open multi** (or start from a multi) → **KSP** in the multi header → paste. Affects MIDI before all instruments in that multi. Use Kontakt **Options → MIDI** to assign your interface (for example **USB Midi**) to **Port A–D**, then set `$PORT_FILTER` in the script so only that port is transposed if you need isolation.

### Reason 12

Put **Kontakt** on an **instrument track** (or Combinator) whose **MIDI input** is only your EPS (or the merged port you use). Load `transpose-octave-up.ksp` on that Kontakt instance so other tracks or rack devices are unchanged.

### Digital Performer 11

Assign the track’s **MIDI input** to the EPS (or the correct port/cable). Insert **Kontakt 8** on that track and use the **instrument** script on the patch that should play transposed. For a single Kontakt multi processing several MIDI streams, use the **multi** script and Kontakt’s port routing instead.

## GitHub

After creating an empty repository on GitHub:

```bash
cd /Users/mikejennings/dev/kontakt-scripts
git remote add origin https://github.com/YOUR_USER/kontakt-scripts.git
git branch -M main
git push -u origin main
```

Replace `YOUR_USER/kontakt-scripts` with your repo path. Use SSH remote URL instead if you prefer.
