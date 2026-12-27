# Squirrel PDF releases

**Open PDF. Read PDF. Go nuts.**

This repository hosts the official, digitally signed installers for **Squirrel PDF** by Howspec Solutions.
It contains no source code.

## Download
Get Squirrel PDF from the official website: **https://howspec.com**

Or download the latest version directly:

- **Windows:** [SquirrelPDF-Setup.exe](../../releases/latest/download/SquirrelPDF-Setup.exe)
- **macOS** (13 Ventura or later, Apple Silicon and Intel): [SquirrelPDF.dmg](../../releases/latest/download/SquirrelPDF.dmg)

On a Mac, open the `.dmg` and drag **Squirrel PDF** into your Applications folder.

Squirrel PDF updates itself. Installed copies check this repository for new versions, so you don't need to download updates manually.

## Verify your download
Every download is signed by **Howspec Solutions**.

- **Windows:** Right-click the file → *Properties* → *Digital Signatures*.
- **macOS:** The app is signed with an Apple Developer ID and notarized by Apple, so it opens without an "unidentified developer" warning. To check it yourself, run this in Terminal:

  ```bash
  spctl --assess --type open --context context:primary-signature -vv ~/Downloads/SquirrelPDF.dmg
  ```

  The output should say `accepted` and `source=Notarized Developer ID`.

SHA-256 checksums are listed on each release: `SHA256SUMS.txt` for Windows and `SHA256SUMS-mac.txt` for macOS.

## Support
Please contact Howspec Solutions through https://howspec.com.
