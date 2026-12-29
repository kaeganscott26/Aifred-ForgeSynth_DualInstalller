# Windows installation

Get the installer, all numbered payload parts and the checksum file from the [Windows x64 beta release](https://github.com/kaeganscott26/Aifred-ForgeSynth_DualInstalller/releases/tag/windows-dual-v1.0.0-beta.2).

1. Save your work and close the DAW, plugin scanner and FORGE standalone.
2. Download the installer, every numbered payload part and the checksum list from the same release. Save them in one writable folder and keep the original filenames.
3. Open AIFRED-FORGE-Synth-Installer.exe under your normal Windows account. Choose **Install bundled suite** and approve the Windows prompt when it requests access to protected locations. Setup verifies the payload parts and installs the shared AI services.
4. Reopen your DAW and rescan `C:\Program Files\Common Files\VST3`. In FL Studio, use **Options → Manage plugins → Find installed plugins**. Verify AIFRED appears as an effect and FORGE Synth as an instrument.

## Optional download verification

To verify the installer executable and payload files independently, run the following in PowerShell in the download folder. Each file must match its published SHA-256. If anything fails, download the affected file again and repeat the check.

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

## First launch

Start playback through AIFRED and check that the meters respond. Open **Options → AI Services** for local chat readiness. Test a simple question with the bundled local provider. Custom local providers and cloud accounts are optional. If you choose one, save its settings and use **Test Provider** to check inference.

Load a FORGE factory preset and play a few notes. Use **Sound Design → Neural Lab** for optional generation or training. Ordinary synth playback and native AIFRED metering can be exercised independently of model inference.

Use the matching installer’s Repair option if program files are damaged. Back up sessions, presets, imported waves and model libraries before repair or removal. Close both plugins and FORGE standalone, then run the matching installer with its original parts and choose **Uninstall**. Setup removes receipt-owned program files and retains user projects, presets, models and history.

Beta 2 can recover a previous suite when its per-user receipt remains after all
protected suite files and the protected receipt have been removed. If protected
plugin or host files are still present without a matching receipt, use the
original uninstaller for that installation.
