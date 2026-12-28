# Neural Sound Lab

Sound Lab learns a two-dimensional map of **curated single-cycle waveforms**. It does not learn a whole song, lyrics, a vocal performance, rhythm or mix quality. The ordinary instrument and saved imported sounds work with the engine stopped.

## First setup

Use the [Windows suite installer](../../INSTALLATION.md). Open **Sound Design → Neural Lab**. Use **Start** after an intentional stop, or the matching installer’s **Repair** option when the engine fails to start. Finish or cancel active training before stopping the engine. Saved sounds with applied wavetables remain playable.

## Train your first sound

1. In FORGE, open **SOUND DESIGN → Neural Lab → Train from your sounds**. In AIFRED, open **FORGE sound design** and scroll to **NEURAL SOUND LAB**.
2. Enter a collection name and choose **New dataset**. Import WAV/AIFF files or a folder. Keep individual files under 16 MB; a collection holds at most 256 sounds.
3. Select a sound. Automatic detection suggests a period and channel, with a confidence indication. Adjust **Start frame**, **End frame** and **Channel** if necessary. Channel `-1` averages the channels; `0` selects the first channel. Opposite-polarity channels can cancel, so choose one explicitly when needed.
4. Choose **Preview cycle**, then **Audition**. The selected region is DC-centered, normalized to 0.95 peak and Fourier-resampled to exactly 2,048 samples. Audition is a quiet 220 Hz, two-second preview through the default output; it does not replace your patch. Choose **Keep this cycle** only when useful. Prepare at least eight distinct examples. More varied, consistently aligned cycles are usually more useful than duplicates.
5. Choose **Train model**. Defaults: 200 epochs, seed 42, batch 16, learning rate 0.001, 20% validation, two CPU threads. Advanced controls expose training settings. The bundled runtime supports CPU training. Accelerator controls in older AIFRED builds are not part of the supported installer configuration.
6. Progress reports actual completed epochs and held-out reconstruction loss. Time remaining appears after three epochs and is an estimate. **Cancel training** keeps completed checkpoints; **Resume checkpoint** creates a new job from the saved checkpoint with the same dataset, split and optimizer settings. Increase the total epoch count when needed.
7. When **Your model is ready** appears, choose it in the model list and click **Activate model**. Activation is explicit, validates the model again and preserves the previous selection on failure. Generate and audition several map positions before applying.
8. In FORGE choose **Apply to Synth**. In AIFRED, select and inspect the exact FORGE instance before generating the candidate, then choose **Apply to selected FORGE**. A changed revision stops the operation; inspect and generate again. **Save Preset** (FORGE) or **SAVE CURRENT** (AIFRED) retains the embedded cycle. Saving the DAW project also retains it.

**Save Wavetable** generates the current map coordinate and writes a new uniquely named WAV plus provenance sidecar under the library's `exports` directory. It never overwrites an existing export. It does not export a manually selected source preview; keep that cycle in the dataset or apply and save it as a preset.

## What training does

Training reconstructs individual cycles and builds a two-dimensional map you can explore. Learn the behavior of your map by generating and auditioning several points. If you see a seam warning, listen for discontinuities and revisit your curated examples. Keep cycles consistently aligned when practical. Start with the bundled Original Harmonics decoder, switch to the deterministic generator, or explicitly activate a model you trained.

## Library and recovery

Datasets retain original sample bytes and versioned curated cycles. Removing a sound removes its membership, retaining source files for recovery. Training snapshots are immutable and jobs have unique IDs; no published model is overwritten. Each job retains its latest and previous checkpoints. There is one active job, at most 128 retained jobs and 128 datasets. Archive the owned library explicitly when you reach those limits; no automatic deletion is performed. Back up this directory independently of Git.
