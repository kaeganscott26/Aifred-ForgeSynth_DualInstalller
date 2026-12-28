# Windows installation

These instructions apply once an approved public release is available. The release notes will identify the exact assets, supported Windows versions and free-space requirements.

1. Save your work and close the DAW, plugin scanner and FORGE standalone.
2. Download the installer, every numbered payload part and the checksum list from the same release. Save them in one writable folder and keep the original filenames.
3. In PowerShell, run the following in the download folder. Each file must match its published SHA-256. If anything fails, download the affected file again and repeat the check.

   ```powershell
   Get-Content -LiteralPath '.\SHA256SUMS.txt' | ForEach-Object {
       if ($_ -match '^([0-9a-fA-F]{64})  (.+)$') {
           $expected = $Matches[1]
           $name = $Matches[2]
           $actual = (Get-FileHash -LiteralPath $name -Algorithm SHA256).Hash
           if ($actual -ne $expected) { throw "Checksum failed for $name" }
           Write-Output "Verified $name"
       }
   }
   ```

4. Open the verified installer under your normal Windows account. Choose Install and approve the Windows prompt when it requests access to protected install locations.
5. Reopen your DAW and rescan `C:\Program Files\Common Files\VST3`. In FL Studio, use **Options → Manage plugins → Find installed plugins**. Verify AIFRED appears as an effect and FORGE Synth as an instrument.

## First launch

Start playback through AIFRED and check that the meters respond. Open **Options → AI Services** for local chat readiness. Test a simple question with the bundled local provider when available. Custom local providers and cloud accounts are optional. If you choose one, save its settings and use **Test Provider** to check inference.

Load a FORGE factory preset and play a few notes. Use **Sound Design → Neural Lab** for optional generation or training. Ordinary synth playback and native AIFRED metering can be exercised independently of model inference.

Use the matching installer’s Repair option if program files are damaged. Back up sessions, presets, imported waves and model libraries before repair or removal. Follow the release-specific uninstall instructions when available.
