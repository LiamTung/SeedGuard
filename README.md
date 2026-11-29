# Seed Guard
A stainless steel grid stencil for safely backing up crypto seed phrases.
Designed for laser engraving.

## Overview
Dimensions: 66 mm × 91 mm
Thickness: 5 mm
Recommended Material: AISI 304/316L stainless steel | ASTM Grade 2 Titanium
Surface finish: Fine brushed matte

This template features a letter-number grid (A–F, 1–6), MFP (Master Fingerprinting) area, PPH (Pass Phrase) area, label area, and a QR code zone.
It is built for permanent, fire-resistant, corrosion-resistant offline seed phrase storage.
This design is for **24-word seed phrases only**, matching the standard used by most hardware wallets.
Inspired by the SeedSigner Docs 29×29 grid layout.

![Preview Image](Preview.PNG)

## Files
- `design.step`: Universal STEP file, compatible with most CAD software
- `EngravingPattern.dxf`: Vector path for laser engraving (grid, labels, QR code)
- `Grid 29x29 by Seed Signer.pdf`: Reference document, original inspiration grid from SeedSigner
- `Preview.PNG`: Render preview image

## Machining Notes
> These parameters must be sent to your fabricator; DXF files do not contain depth or finish information.
- Engraving depth for grid, characters and QR code: 0.2 mm
- Outer shape: 66×91 mm, rounded corners, 0.1 mm edge break
- QR punch grid square size: 2.0 mm
- Surface: Fine brushed finish (400 grit). Mirror polish is NOT recommended, it causes heavy reflection.
- Do not use bitmap PNG for machining; PNG is for preview only.
- Fire resistance and corrosion resistance depend entirely on the material and thickness you select.

## Area Description
- **MFP (Master Fingerprinting)**: Used to verify that your seed is correct. Black marker pen is recommended. This is optional data.
- **PPH (Pass Phrase)**: Passphrase field. WARNING: Do NOT fill this in unless absolutely necessary. A passphrase is strongly recommended to be memorized only in your brain, not stored anywhere, including physical media.

## Important Usage Instructions
- The QR code stores your seed data in plaintext. Do not take photos of it or share it with anyone.
- Never use online formatting tools to arrange your seed. Use a punch stamp to create indentations first, then fill the recesses with a black marker for QR recognition.
- Indentations provide protection against fire and corrosion. Marker ink can wear off, but the indentations remain, so you can reapply ink later when needed.

## Manufacturing Options
1. Laser engraving + laser cut (Recommended, lower cost, fast)
2. CNC milling (Higher cost, better depth consistency, less thermal discoloration)
> Wire EDM is NOT suitable for the fine grid engraving.

## Author
Designed by @LiamTung

## License
MIT License
You are free to modify, print, engrave, and share this design.
See the LICENSE file for full license text.
No warranty — use at your own risk for cryptocurrency backup.

## Warning
⚠️ This is a backup template. Keep your seed phrase secure, away from cameras and public view.
⚠️ Passphrases should ideally not be written down or stored physically.
⚠️ The QR zone contains plaintext seed data; treat it as highly sensitive information.
