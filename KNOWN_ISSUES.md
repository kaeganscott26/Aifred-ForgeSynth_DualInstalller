# Known limitations

- The public package is pending. Clean-machine install, DAW playback, session recall and protected uninstall need external validation against the exact public release.
- The internal Windows candidate is unsigned. Managed Windows environments may require a signed installer.
- The Windows candidate uses VST3 for both plugins and includes a FORGE standalone. Other platforms and plugin formats require separate releases and qualification.
- AIFRED’s Windows candidate covers native audio analysis. Learned listening and stem separation are unavailable.
- The candidate’s local language model runs on the CPU. First responses may take longer. Cloud provider options require internet access and may require a separate account.
- The intended FORGE factory collection contains original presets and original waves. Converted third-party content is excluded.
- Use the installed service controls to check readiness. See [FORGE troubleshooting](docs/FORGE_SYNTH/Troubleshooting.md) for practical checks.
