# kontakt-scripts-for-ensoniq

Small [KSP](https://www.native-instruments.com/en/specials/kontakt-ksp-reference-manual/) utilities for Native Instruments **Kontakt 8** (same ideas apply to other Kontakt versions).

## Scripts

| File | Use |
|------|-----|
| `transpose-octave-up.ksp` | Instrument script: transpose incoming notes up one octave. |
| `transpose-octave-up-multi.ksp` | Multi script: same at the MIDI level (see comments in file for port filtering). |

Paste into Kontakt’s script editor, or copy into your Kontakt `scripts` / `presets/multiscripts` folder as needed.

## Kontakt 8: standalone vs Reason 12 vs Digital Performer 11

Limit transpose to one controller by **MIDI routing** (which track or Kontakt port hears it). In a **multi** script, `$MIDI_CHANNEL` (0–63) encodes Kontakt’s four input **ports** and sixteen channels per port.

### Standalone

- **Instrument script** (`transpose-octave-up.ksp`): open the instrument → **Edit instrument** (wrench) → **Script** slot → paste. Only that instrument’s MIDI is transposed.
- **Multi script** (`transpose-octave-up-multi.ksp`): **File** → **Open multi** (or start from a multi) → **KSP** in the multi header → paste. Affects MIDI before all instruments in that multi. In **Options → MIDI**, assign sources to **Port A–D** as needed, then set `$PORT_FILTER` in the script so only one port is transposed when you want the rest left alone.

### Reason 12

Put **Kontakt 8** on an **instrument track** (or Combinator) and set that device’s **MIDI input** to the controller you want transposed. Load `transpose-octave-up.ksp` on that Kontakt instance so other tracks stay untransposed.

### Digital Performer 11

Set the track’s **MIDI input** to the desired controller, insert **Kontakt 8**, and use the **instrument** script on the patch that should play transposed. If one Kontakt **multi** handles several streams, use the **multi** script and match `$PORT_FILTER` to Kontakt’s port layout.

## GitHub

Repository: **`kontakt-scripts-for-ensoniq`**. After creating it on GitHub (or if this is already your clone):

```bash
cd /path/to/this/repo
git remote add origin https://github.com/YOUR_USER/kontakt-scripts-for-ensoniq.git
git branch -M main
git push -u origin main
```

Replace `YOUR_USER` with your GitHub username or organization. If `origin` already exists from the old name, run:

`git remote set-url origin https://github.com/YOUR_USER/kontakt-scripts-for-ensoniq.git`

Use an SSH remote URL instead of `https://` if you prefer.
