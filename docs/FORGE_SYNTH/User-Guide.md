# FORGE Synth producer guide

This guide covers FORGE Synth 1.0.0 on Windows. See the [Windows installation guide](../../INSTALLATION.md) for package status.

Play factory or saved patches with MIDI or the on-screen keyboard. Python, ONNX, providers and internet are optional; the instrument owns its oscillators, effects, modulation and embedded imported cycles.

On Windows, SOUND DESIGN → AI Services shows the shared local AI status and
Start, Stop, Restart and Repair controls. These affect FORGE Synth and AIFRED
together. Native synth audio continues if AI services are unavailable.

SOUND DESIGN → AI Provider edits the same IntelligenceHost settings used by
AIFRED. Wait for saved settings to load, choose the provider, base URL and exact
model name, then save. **Test saved model** runs real inference through the host;
it stays disabled while edits are unsaved. For an optional local OpenAI-compatible provider, use its configured URL and loaded model name.
Response detail, tone and recommendations are shared preferences.

Leave the API key blank to retain it when provider settings are unchanged;
**Clear the saved API key** explicitly clears it. IntelligenceHost clears old
credentials when the provider/endpoint changes and owns credential storage.
The synth does not store another copy. Reload after an unconfirmed save rather
than assuming it succeeded. Settings changes affect both plugins; synth audio
continues while a provider is unavailable.

## Play and shape a patch

The timbre pad morphs the deterministic sine/saw/triangle/square map. Detune, sub, noise and width shape the voice. Attack, decay, sustain and release control note shape. Filter cutoff, resonance and envelope amount shape brightness. Rhythm Gate follows host tempo/play position, with internal BPM fallback; swing moves alternate steps. Panic clears voices and effect tails.

Open SOUND DESIGN for oscillators 3/4, FM/AM, filter modes/high-pass, EQ, compressor, expander, oversampled distortion and sixteen modulation routes. The 224 controls retain the original 218 IDs and order; four frame positions and two C/D import switches are appended. Extra oscillators begin at zero level; neutral FX remain neutral in migrated presets. High-depth modulation can sound abrupt; audition it. See [performance controls](Performance.md) for the modulation and LFO editor.

The Windows candidate carries original factory patches and four original wavetables. Save/Load use portable `.forgepreset` files. Schema 8 embeds up to 64 consecutive 2,048-sample cycles per oscillator. Older presets migrate with frame positions at zero and C/D import switches off.

The main wavetable import loads A+B. For an independent bank, open SOUND DESIGN → Oscillators & routing, select OSC A/B/C/D, and choose **Import oscillator bank**. Supply mono/stereo WAV or AIFF containing complete cycles; partial cycles, silent frames and banks over 64 frames are rejected without changing the patch. Each frame is centered, normalized and band-limited. **Frame Position** scans the bank and accepts automation or modulation. C/D imports enable their own bank switches; raise the corresponding oscillator level to hear them. B follows A when no separate B bank is present; B can also hold a bank with A empty. An A+B import resets B to follow A and preserves C/D.

Saving a preset or DAW project embeds every bank, including C/D. Presets and host state are bounded to 4 MiB. A single-frame bank remains a fixed cycle when Frame Position moves. Learned map generation and preset saving remain available through AIFRED's typed tools.

## Neural Sound Lab

Open SOUND DESIGN → Neural Lab. Choose a model, explore X/Y, Generate, Audition, then Apply to Synth. The independent quiet preview leaves the patch untouched. Save Wavetable writes a new cycle in the local library; Save Preset stores the resulting patch. Applied sounds remain playable after the backend stops.

Follow [the training walkthrough](Neural-Sound-Lab.md): import sounds, prepare at least eight distinct cycles, train, test and explicitly activate the model. Automatic extraction is a suggestion; unsuitable samples must be trimmed or rejected. The model learns waveform reconstruction, not musical labels.

## AIFRED integration

AIFRED 4.0 chat executes explicit FORGE sound-design requests without a confirmation dialog. Ask it to generate/load a sound, set a parameter, or save/recall a preset. A sole fresh instance is discovered automatically; select the exact target when several instruments are open. Inspected synth settings remain separate from measured mix evidence. The manual proposal workspace still offers reviewable keyword recipes. Neither path changes the DAW mixer, routing or other plugins.

Allow time for local inference and audition the result before saving it.

AIFRED's Neural Sound Lab uses the same datasets, models and training engine. Generate and audition candidates, then apply to the inspected instance. A stale revision or disconnected instrument stops the operation. Check the original receipt after an unknown outcome. Use SAVE CURRENT to save the patch. AIFRED cannot change the DAW mixer, routing or other plugins.

See [installation](../../INSTALLATION.md), [troubleshooting](Troubleshooting.md), and the [AIFRED producer manual](../AIFRED/User-Guide.md).

## Sound design and mixing

Open Sound Design for Oscillators & routing, Expression & macros, Mixer, Effects
rack, Modulation and Neural Lab. Mono legato keeps the envelope running while held
notes slide; glide applies between overlapping notes and the most recent held note
wins. The XY pad has Timbre, Warp A/B and Performance modes. Choose warp modes on
A/B before using the warp pad. Each oscillator has its own warp amount and starting
phase. B can follow A timbre for old patches or use independent timbre.

Right-click a knob for numerical entry, reset or modulation assignment. The blue
dot marks an assigned destination; the blue position marker shows its effective
value while audio runs. Macros accept multiple routes with positive or negative
depth. The keyboard wheel is the same global source as incoming MIDI CC1.

Mixer faders use dB while retaining the original source-gain automation parameters.
Mute/solo affect audible sources without disabling their modulation outputs. Source
meters and D/R sends are before the shared voice filter. D feeds the new delay; R
feeds the new reverb. Lower their sends to keep selected sources dry. The FX return
fader changes those two returns; master changes the entire output.

Effects rack contains separate delay, reverb, distortion and multiband modules.
Mix at zero is dry; bypass retains settings. Delay can follow tempo or free time,
filter its feedback, ping-pong and duck behind the dry sound. Reverb has pre-delay,
damping, width and ducking. Distortion has three curves, bias, tone, trim and 4x
oversampling. Multiband splits the signal into three stereo-linked bands; ratios
of 1 preserve magnitude, while the active crossovers change phase. EQ has low/high
shelves and an adjustable mid bell. Original dynamics/saturation and Legacy space
remain available. Inserts use fixed reported latency, including when bypassed.

In the preset browser, try the original factory patches and their macro assignments. Save edited patches under a new name.

Neural Lab opens in Create. Drop WAV/AIFF files or click Import sounds; a collection
is created when needed. Read the per-file import report, preview and audition a
detected cycle, Keep this cycle, then Train model. Advanced reveals frame/channel,
epoch, seed, batch, learning-rate and recovery controls. When training completes,
select the new sound space, click Use model and switch to Explore. Generate and
audition a candidate before applying it; Save Preset embeds the applied waveform.
The default deterministic map does not imply a trained model.

The original A–D layer gain compensation remains for recall compatibility. Raising C/D also changes that layer bus compensation; versioned independent bus gain and per-source inserts remain future mixer work. Source meters display the resulting signal.
