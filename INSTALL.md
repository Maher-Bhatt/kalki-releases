# Install KALKI

[Choose a package](README.md#choose-your-installer) · [Getting started](https://www.getkalki.xyz/docs) · [Support](https://www.getkalki.xyz/support)

## Verify a direct download

Open the [Windows release](https://github.com/Maher-Bhatt/kalki-releases/releases/tag/v2.5.1) or [Mac and Linux beta](https://github.com/Maher-Bhatt/kalki-releases/releases/tag/v2.5.1-preview). Open `SHA256SUMS.txt` from the same release as your download. In the folder containing the installer, run the command for your file.

| File | Command |
| --- | --- |
| Windows EXE | `Get-FileHash .\KALKI-2.5.1-win-x64.exe -Algorithm SHA256` |
| Windows MSI | `Get-FileHash .\KALKI-2.5.1-win-x64.msi -Algorithm SHA256` |
| Apple Silicon | `shasum -a 256 KALKI-2.5.1-preview-mac-arm64.dmg` |
| Intel Mac | `shasum -a 256 KALKI-2.5.1-preview-mac-x64.dmg` |
| Linux DEB | `sha256sum KALKI-2.5.1-preview-linux-amd64.deb` |
| Linux AppImage | `sha256sum KALKI-2.5.1-preview-linux-x86_64.AppImage` |

Compare all 64 characters with the line for the exact filename. Uppercase and lowercase are equivalent. If the values differ, stop and download a fresh copy. A matching hash checks file integrity. It does not provide a publisher signature.

## Windows

Use the [Microsoft Store](https://apps.microsoft.com/detail/9P6HJPQZBGFQ) for a signed installation. For a standalone install, open the verified EXE or MSI and follow the setup wizard. If Windows blocks the file, use the Store. The blockmap and YAML files are used by the updater.

## macOS beta

Open the matching DMG, drag KALKI into Applications, eject the disk image and open KALKI from Applications. If Gatekeeper blocks launch, leave protections enabled and report the exact warning. Shortcuts can require Accessibility permission.

## Linux beta

On Ubuntu or Debian, run `sudo apt install ./KALKI-2.5.1-preview-linux-amd64.deb` and open KALKI from Applications. For a portable installation, use these commands as your desktop user instead.

```sh
chmod +x KALKI-2.5.1-preview-linux-x86_64.AppImage
./KALKI-2.5.1-preview-linux-x86_64.AppImage
```

If FUSE is unavailable, try the AppImage with `--appimage-extract-and-run`. Use the on-screen microphone on Wayland. Microsoft Defender tools are specific to Windows.

## If setup stalls

- **Sign-in stays in the browser** — Open KALKI, retry sign-in and allow the browser to open the KALKI link. Never post the callback URL.
- **No microphone input** — Check operating system permission and **Settings → Voice**. On Windows, enable microphone access for desktop apps. Reconnect your headset or choose the default input, then try again.
- **No voice reply** — Check output volume and your connection. Online voices may fall back to a local voice.
- **Still stuck** — Include your OS, processor, KALKI version, package type and the steps that caused the issue in a [support request](https://www.getkalki.xyz/support). Remove personal details and access tokens.
