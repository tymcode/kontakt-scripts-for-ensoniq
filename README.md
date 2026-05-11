# kontakt-scripts

Small [KSP](https://www.native-instruments.com/en/specials/kontakt-ksp-reference-manual/) utilities for Native Instruments Kontakt.

## Scripts

| File | Use |
|------|-----|
| `eps16-plus-octave-up.ksp` | Instrument script: transpose incoming notes up one octave. |
| `eps16-plus-octave-up-multi.ksp` | Multi script: same at the MIDI level (see comments in file for port filtering). |

Paste into Kontakt’s script editor, or copy into your Kontakt `scripts` / `presets/multiscripts` folder as needed.

## GitHub

After creating an empty repository on GitHub:

```bash
cd /Users/mikejennings/dev/kontakt-scripts
git remote add origin https://github.com/YOUR_USER/kontakt-scripts.git
git branch -M main
git push -u origin main
```

Replace `YOUR_USER/kontakt-scripts` with your repo path. Use SSH remote URL instead if you prefer.
