# AIFRED + FORGE SYNTH

AIFRED is a mix-analysis effect with native loudness, spectrum and stereo measurements, A/B captures and reference comparisons. FORGE Synth is a four-oscillator wavetable instrument with modulation, effects, preset management and a Neural Sound Lab for creating single-cycle waves. With both plugins open, AIFRED can inspect and control a selected FORGE instance.

**Public beta download pending.** The candidate targets AIFRED **4.0.0-alpha.7** and FORGE Synth **1.0.0**. A testable public installer and its checksum list will appear on the [Releases page](https://github.com/kaeganscott26/Aifred-ForgeSynth_DualInstalller/releases) when available.

## Windows requirements

The candidate declares Windows x64 build 19041 or later and uses a 64-bit DAW with VST3 support. Both plugins are VST3. FORGE also has a Windows standalone. Installation requires permission to approve the Windows prompt for protected locations. Minimum RAM, free disk space for installation and repair, and clean-machine compatibility for a public build are pending verification.

## Get started

1. Follow the [installation and checksum instructions](INSTALLATION.md) when the public package becomes available.
2. Rescan VST3 plugins in your DAW. Insert AIFRED as an effect on a track or bus and play audio. Open **Options → AI Services** to check local chat readiness.
3. Add FORGE Synth as an instrument, choose a factory preset, and play MIDI or the on-screen keyboard. Open **Sound Design → Neural Lab** to explore optional wavetable generation.

- [AIFRED producer manual](docs/AIFRED/User-Guide.md)
- [FORGE Synth user guide](docs/FORGE_SYNTH/User-Guide.md)
- [FORGE performance and automation](docs/FORGE_SYNTH/Performance.md)
- [Neural Sound Lab](docs/FORGE_SYNTH/Neural-Sound-Lab.md)

Use copies of sessions and presets for beta testing. Review the [known limitations](KNOWN_ISSUES.md), follow the [testing checklist](BETA_TESTING.md), and file reproducible problems through [GitHub Issues](https://github.com/kaeganscott26/Aifred-ForgeSynth_DualInstalller/issues/new?template=bug_report.yml). See [licensing and notices](LICENSES/README.md) for the current status.
