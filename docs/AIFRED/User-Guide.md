# AIFRED and FORGE Synth producer manual

This guide covers AIFRED **4.0.0-alpha.7** and FORGE Synth **1.0.0**. See the [Windows installation guide](../../INSTALLATION.md) for package status and prerequisites.

## 1. Install, open, and make sound

1. Save your DAW project and close the DAW. Run the complete Windows suite installer listed on the beta release page. Choose the installation or repair operation in its window. Do not mix plugins, DLLs, or hosts from different packages.
2. Open the DAW and scan `C:\Program Files\Common Files\VST3`. In FL Studio use **Options → Manage plugins → Find installed plugins**. FORGE is an instrument; AIFRED is an analysis effect. AIFRED appears under `AIFRED Official` in the installed bundle path.
3. Add FORGE to an instrument channel. Choose a preset and play MIDI or the on-screen keyboard. Put AIFRED on the channel, bus, or master you want to inspect. Start playback. It measures only audio reaching that instance; it does not automatically hear every track separately.
4. Save the DAW project. Save an edited FORGE sound under a new preset name as well if you want to reuse it elsewhere.

The complete installer is responsible for the private Sound Lab runtime, CPU training dependencies, host, local text-model runtime/model and applicable Windows prerequisites. Normal users do not install Python, run Ollama, install packages, or open a terminal. If a supplied package cannot do that, use its Repair operation or contact support; a source ZIP is not an installer.

Native metering, synth playback and saved imported waveforms work independently of AI. Opening a plugin requests the suite-managed shared endpoints in the background; inference/model loading is request-driven. **Options → AI Services** shows integrated services/models and individual Start/Stop controls. Stop affects other instances sharing the service. Finish or cancel training before restart or repair.

## 2. Read AIFRED's measurements

Audio passes through AIFRED unchanged. Choose a profile for the question:

| Profile | Use it for | Practical next step |
| --- | --- | --- |
| Mix Balanced | General tonal, level and stereo balance | Play a representative section before asking for an overview |
| Spectrum Surgical | Detailed spectral inspection | Inspect persistent peaks and compare equivalent passages |
| Mastering Precision | Programme loudness and dynamics | Run the programme, not just a transient, when judging integrated values |
| Stereo Phase Diagnostic | Correlation, stereo energy and balance | Check mono compatibility by listening in your DAW; AIFRED does not change routing |

Sample peak reports sample amplitude. True peak estimates reconstructed peaks. RMS reflects energy, crest compares peak and RMS, and LUFS reports weighted loudness over its own integration windows. A more negative LUFS number is quieter. LRA describes programme loudness variation. There is no single required loudness target for every record.

Spectrum, 30-band telemetry, stereo correlation, balance, mid/side energy, width and vectorscope describe different properties. Width is AIFRED's side-energy percentage, not a percentage of frequency bandwidth. Silence, insufficient coverage, and unavailable values are not zero or evidence of a defect. Open a meter's inspector for its unit, validity, source and profile. Use the profile table above to select an analysis mode for the material.

The dashboard, Babylon, Classic and native views present the same measurement authority. Display smoothing, viewport, colors and rounded labels do not modify the underlying analysis. Native RMS history and retained chat history are different histories.

## 3. Compare passages and references

Capture A, change the passage or production setting yourself, then capture B. Compare equivalent durations and the same analysis profile. Load a compatible reference to compare supplied reference measurements. A missing reference value is not a target; a mismatched profile or stale passage cannot justify an exact comparison. Capture and reference functions do not change your mix.

**Listen to My Mix** can analyze recent RAM capture or a supported selected file using native offline measurements. Do not interpret that button as proof that a text model identified instruments or listened to separated tracks. When a compatible audio capture is available, AudioPerception supplies four estimated stems. Separation can introduce leakage or artifacts. Use native meters, captures and reference comparison alongside listening.

## 4. Talk to AIFRED

Open chat and ask a question. Examples:

- “Explain the loudness and headroom of the current passage.”
- “Compare capture A and B and separate measurements from suggestions.”
- “Which available measurement should I check for a stereo problem?”
- “What changed since the anchor named Before chorus?”

Questions can be conversational when playback is stopped. Stopped playback does not make old readings fresh. AIFRED's native observation supplies measured evidence; its selected provider explains that evidence. Advice is not an automatic DAW action. It does not change your channel gain, mixer, routing, automation, or third-party plugins.

In Options select local Ollama or a supported cloud/OpenAI-compatible provider, its endpoint, model and authentication, then Save and **Test Provider**. A healthy server is not proof a model can answer. Cloud providers receive the text/context you send and require their own availability and credentials; raw captured PCM is not sent to the text endpoint. A cold CPU model can take longer than a warm reply. Keep the existing working provider if it meets your needs.

## 5. Every implemented memory command

Type these into AIFRED chat, not a terminal. Replace text in angle brackets with your own words; omit the brackets.

| Command | What it does | Example |
| --- | --- | --- |
| `/memory help` | Lists the implemented command family | `/memory help` |
| `/memory status` | Shows retained count, session state, project label and anchors | `/memory status` |
| `/memory project <label>` | Labels this session for matching retained project history | `/memory project Bass sound study` |
| `/memory decision <text>` | Records your production decision | `/memory decision Keep the current bass envelope` |
| `/memory intent <text>` | Records your intended next step | `/memory intent Compare chorus stereo image` |
| `/memory anchor <name>` | Saves a named fresh measurement anchor | `/memory anchor Before chorus` |
| `/memory compare <name>` | Compares with that retained anchor | `/memory compare Before chorus` |
| `/memory end` | Closes session recording | `/memory end` |
| `/memory continue` | Resumes recording for that session | `/memory continue` |
| `/memory forget` | Removes this session from active memory | `/memory forget` |

Memory holds the current session plus the previous nine. Historical recall never makes old measurements current. Anchor creation needs fresh sufficient measurements. Project labels have a 128-character limit, anchor names 80, decision/intent text 1,024. Forget is an intentional memory operation; it is not a library-cleaning command.

## 6. Observe and control FORGE from AIFRED

Open FORGE and choose **FORGE sound design** in AIFRED. Refresh discovery, select the intended instance and inspect its patch. The instance identifier and revision distinguish different instruments and patch edits. AIFRED exposes current native-unit parameter choices, preset actions, wavetable creation/import/load and the sixteen modulation slots. This is synth state, not proof of which DAW track owns it or how the resulting sound measures.

With one compatible fresh instance, explicit chat actions can run automatically. With several, select the exact target. Use concrete requests, one audible goal at a time:

| Request | Intended operation |
| --- | --- |
| “Set cutoff to 1200 in FORGE.” | Set a validated native-unit synth parameter |
| “Create a dark bass preset called Night bass.” | Plan/create a sound, apply receipted operations and save when requested |
| “Generate a bright pluck sound.” | Generate a candidate cycle and planned patch changes |
| “Save preset Current sound.” | Save this synth's current supported state |
| “Load preset Night bass.” | Recall the identified owned preset |

Natural-language requests are examples, not fixed slash-command syntax or guarantees of exact timbre. The manual **Describe a sound → Propose changes** workspace uses bounded keyword recipes with **Approve and apply**; explicit chat automation is a separate path. A proposed plan is not an applied result. Its recipe vocabulary is limited; it cannot reconstruct an arbitrary famous patch from its title.

Preset creation does not automatically load it, and waveform creation/import does not sound until loaded/applied. Deletion uses FORGE-owned recoverable preset trash.

After a concurrent patch edit, inspect again. If the outcome is unknown, recover the **original request's receipt** rather than repeating it. Earlier successful steps in a sequence are not rolled back automatically. Save success requires a successful asset receipt, not just plausible chat text. Do not resend blindly after a timeout.

## 7. Make, move and save FORGE sounds

FORGE has four wavetable oscillators A–D, sub/noise, voice envelopes, filtering, FM/AM and performance controls. The main timbre map is deterministic unless an imported table/selected learned generator is explicitly involved. Sound Design contains oscillator/routing, expression/macros, mixer, effects, modulation and Neural Lab pages.

Use attack/decay/sustain/release for note shape; cutoff/resonance/filter envelope for brightness; detune/width and extra source levels for texture. Mono legato/glide, velocity, CC1/mod wheel, pressure, performance axes, macros, LFOs, Rhythm Gate and the implemented arpeggiator controls shape performance. A waveform alone does not encode those choices or the notes you play.

Right-click a compatible control to enter an exact value, reset, or assign modulation. Use positive/negative depth in the sixteen-slot matrix. Host base values remain distinct from effective modulation. Mixer source sends feed delay/reverb; master affects total output. Save a working patch before high-depth or discrete modulation. [Full synthesis manual](../FORGE_SYNTH/User-Guide.md) covers the rack and [performance guide](../FORGE_SYNTH/Performance.md) explains movement in detail.

Native Load WT supports up to 64 successive 2,048-sample WAV/AIFF frames with A+B or separate A/B/C/D targets; frame position can be modulated. The AIFRED manual import path has its own single-cycle WAV limit. Do not assume every client exposes every native format. Save a `.forgepreset` and your project to retain embedded supported waveforms and routes.

In **Neural Lab**, choose the model, click **Use model**, explore X/Y, Generate, Audition, then **Apply to FORGE**, choose the oscillator target, and Save Preset. Audition is a quiet independent 220 Hz preview, not the patch played through its full envelope, FX and MIDI. Choose the bundled Original Harmonics decoder, the deterministic generator, or a model you trained in Sound Lab. Verify the active selection before comparing.

To train, import WAV/AIFF into a collection, inspect the proposed cycle/channel, preview, keep at least eight useful distinct cycles, then train and explicitly activate the validated result. Training reconstructs single-cycle waveforms, not song labels, full presets or MIDI. [Training walkthrough](../FORGE_SYNTH/Neural-Sound-Lab.md) covers defaults, checkpoints and cancellation.

For recording-based matching, follow [the training guide](../FORGE_SYNTH/Neural-Sound-Lab.md). The current **WAV to model preset** action approximates one cycle. Use the synth controls and effects to shape it into a patch.

## 8. Provider privacy

Cloud provider requests use the account and settings you choose. Keep credentials and private audio out of public issue reports.

## 9. Fix a problem without a terminal

| Symptom | First checks | Recovery |
| --- | --- | --- |
| No plugin in DAW | Correct complete installer, DAW closed during install, VST3 scan path | Repair from the suite installer, reopen and rescan |
| FORGE makes no sound | MIDI input, source levels, envelope, filter, output, DAW channel | Load a known working factory patch; save your edits first |
| AIFRED meters empty | Playback and audio reaching this exact effect instance; validity/coverage | Check channel placement; restart playback |
| Chat unavailable | AI Services host/Ollama rows, saved provider/model, Test Provider | Start the required row; allow cold inference time; Repair if verified program files are damaged |
| FORGE not discovered | Live compatible instance, selected target, bridge | Refresh and inspect; resolve stale revision before edits |
| Generated sound is a fuzzy sine | Active generator/model and imported-table mode; correct oscillator target | Audition other map points or a useful curated cycle; design envelope/modulation/FX separately |
| Perception has no useful result | Playback, capture length, and AI Services status | Retry on a fresh capture or use native meters, captures and reference comparison |
| Training cannot stop/start | Active job status, dataset and required cycle count | Finish/cancel using Neural Lab; keep checkpoints |
| AI uses too much RAM | Active text model, training job, Sound Lab and other applications | Finish/cancel training and Stop unused owned services; do not delete models |
| Action timed out | Original operation/request identifier | Recover its receipt, inspect actual state, avoid duplicate submission |

Repair preserves producer libraries and uses verified retained program files. Never delete Ollama's model store, datasets, presets or AIFRED memory as a generic repair. Use the matching installer and leave Windows protection enabled. For support provide product versions, OS/DAW, the steps, visible error and request ID where available; omit credentials and private audio unless intentionally shared.

## 10. Platform and release boundaries

See [known limitations](../../KNOWN_ISSUES.md) for beta platform and verification status.
