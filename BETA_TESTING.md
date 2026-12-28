# Beta testing checklist

Use a clean Windows x64 machine or a fresh snapshot and a copy of a test DAW session. Record the Windows build, DAW version and plugin versions. Use the exact assets from the public release and record their SHA-256 checksums. Mark each item Pass, Fail or Skipped and capture any error text with credentials and personal paths removed.

## Core checks

- [ ] Verify the installer and all payload parts. Install as a normal Windows user and record the Windows approval prompt and installer result.
- [ ] Rescan VST3s. Find AIFRED as an effect and FORGE as an instrument. Open each. Repeat with the opposite launch order on a fresh snapshot if possible.
- [ ] Check AIFRED’s local readiness under **AI Services**. Try a short local chat question using the included provider and record time to first answer.
- [ ] Run **Listen to My Mix** on a clip you have permission to use. Confirm a native capture and a Perception result when requested.
- [ ] Play controlled stereo audio through AIFRED. Confirm meter movement, capture A/B from comparable passages, and open a compatible reference. Check that the interface reflects quiet or paused input correctly.
- [ ] Load a FORGE factory preset and play MIDI. Change cutoff and envelope, then save and recall a copy of the preset.
- [ ] Create and play back automation for a FORGE control such as cutoff or Frame Position. Confirm audible movement and recall.
- [ ] Save and reopen the DAW session with both plugins present. Verify settings, automation and embedded waves survive reopening.
- [ ] Run playback with both plugins open, change presets, stop and restart transport, and reopen plugin windows. Record crashes, hangs, audio dropouts and any repeatable delays.
- [ ] On a disposable snapshot, close the DAW and run the matching installer’s **Uninstall** action. Check plugin discovery after rescanning and confirm user presets, projects and other software are intact.

## Optional feature checks

- [ ] Test an optional custom local or cloud provider. Save the provider and exact model, run its test and record success or the visible error. Keep credentials out of the issue.
- [ ] Open FORGE Neural Lab, generate and audition a wave, apply it to an oscillator and play the resulting patch. Save it and confirm it plays after reopening.
- [ ] With both plugins open, select the intended FORGE instance in AIFRED, inspect a parameter, ask AIFRED to change it, and restore it. Verify the change in FORGE.
- [ ] Run the [Neural Sound Lab training workflow](docs/FORGE_SYNTH/Neural-Sound-Lab.md) with samples you have permission to use.

Report reproducible problems using the [bug report form](https://github.com/kaeganscott26/Aifred-ForgeSynth_DualInstalller/issues/new?template=bug_report.yml).
