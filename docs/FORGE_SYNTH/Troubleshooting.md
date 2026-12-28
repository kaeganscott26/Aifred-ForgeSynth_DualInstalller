# FORGE Synth troubleshooting

- **Plugin missing.** Close the DAW, check the matching installer and rescan the standard 64-bit VST3 path. See [Windows installation](../../INSTALLATION.md).
- **No audio.** Load an original factory preset. Check MIDI input, output routing, oscillator level, envelope and filter. Try the on-screen keyboard.
- **Sound Lab offline.** Open **Sound Design → AI Services** and choose Start. If that fails, try Repair from the matching installer after closing the DAW and standalone. Finish or cancel active training first.
- **Training failed.** Review the job’s visible diagnostic and keep its checkpoint. Resume with the original examples and settings. See the [training guide](Neural-Sound-Lab.md).
- **Audition silent.** Check the Windows default output device. A DAW in exclusive mode can make it unavailable. Apply a generated wave only after confirming your intended target.
- **Apply rejected.** Refresh and inspect the exact FORGE instance. Generate a fresh candidate after intervening edits. When an action times out, check the actual patch state before retrying.
- **Provider test failed.** Check the saved model and provider settings. Allow for a cold local start. Confirm optional cloud credentials privately.
- **Imported bank has no audible effect.** Confirm the oscillator target, imported-bank switch and oscillator level. Sweep Frame Position on a bank with multiple complete frames.
