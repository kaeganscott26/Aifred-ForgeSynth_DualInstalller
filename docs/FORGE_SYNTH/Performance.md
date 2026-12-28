# FORGE SYNTH performance controls

Open **Sound Design > Modulation** for the X/Y performance wheels, shared pad, both LFO designers and sixteen route slots. Original parameter IDs, their order and LFO shape choices remain unchanged. Schema 8 has 224 parameters: the previous 218 plus four frame positions and two C/D import switches. Frame Position scans the corresponding imported bank and accepts the same modulation sources. Legacy FM/AM sine selections remain the migration default. Earlier schemas migrate with neutral performance values, original LFO mode and compatible imported-cycle defaults.

## Perform and automate

`performanceX` and `performanceY` are separate host-automatable 0 to 1 parameters. Drag either wheel, type a precise value, or use the shared pad. The white pad ring represents host base values; the filled point and feedback show effective values and modulation offsets. Host automation never receives DSP offsets.

- Independent: the pad controls both absolute coordinates and each wheel controls its own value.
- Relative drag: equal deltas preserve the axes' starting separation until a boundary clamps.
- Inverted drag: opposite deltas provide contrary movement.
- Set Y = X: explicitly align the base values.

Linking applies to performance gestures; host automation remains independently addressable. Pad arrow keys move one axis, linked modes move the other by the same/opposite delta, and Shift gives finer movement. Record/playback through an actual FL Studio automation clip still requires host acceptance; native VST3 gesture/state tests do not certify that workflow.

## Assign movement

Right-click a compatible knob to copy its stable address, inspect values, assign an available source, or edit/remove a route. Initial assignment uses +0.25; the route workspace accepts precise signed amounts from -1 to +1. An active route marks its knob. Existing eight-route patches retain every route; new patches have sixteen fixed slots. Supported sources are LFO 1/2, velocity, MIDI mod wheel, channel pressure and both performance wheels. `performanceLink` is a gesture mode, not a DSP destination.

Both wheels and LFO controls can receive modulation. Modulating a parameter leaves its base automation value intact.

## LFO design

The displayed waveform and audio use the same bounded evaluator. Original Sine/Triangle/Square choices preserve older automation. Designer mode adds Saw, Steps and Custom. Sixteen fixed phase points support drawing and keyboard editing, with bounded curvature interpolation. Rate, beat division, depth, phase, polarity and note-on/free-running modes are automatable and saved with routes and the patch. The moving position comes from the audio engine. Sync follows published host/internal tempo, with at most one control quantum of latency.

## Signal flow and learning

OSC A/B form the original pair; SUB is a separate octave-down sine. OSC C/D are the additional layers. The legacy selection uses C's sine for A frequency modulation and D's sine for A/B amplitude modulation, independent of their audible levels. Select B/C/D/sub/noise sources in Audio routing & filters for other textures. Stable internal `osc3*` / `osc4*` parameter addresses remain unchanged.

Neural Lab remains available in the same Sound Design selector. Its existing import, preparation, curation, training, model activation, audition and apply/save backend is preserved. Models and user libraries are not retrained or removed by these controls. Full real dataset/training and FL Studio acceptance are reported separately from native fixtures.

## Expression and mixer routing

Four global macros join the existing global LFOs, CC1, pressure, last-note velocity
and performance axes. Use right-click assignment or Modulation for signed depth.
New oscillator, mixer-send and FX parameters use the same normalized-offset system;
base automation values are retained. Audio-rate FM/AM/ring source selection is a
separate, feed-forward path, with no oscillator feedback loops.

Mono glide interpolates MIDI pitch continuously in semitones, retains last-note
priority and honors sustain. Polyphonic mode preserves the original voice allocation.
The new insert rack reports fixed latency across mix/bypass changes. Source sends
are before shared voice filtering; modulation does not convert global FX into
per-voice effects.
