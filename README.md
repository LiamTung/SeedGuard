# Seed Guard
A stainless steel grid stencil for offline, durable backup of cryptographic seed phrases, designed for laser engraving.

## Overview
Dimensions: 66 mm × 91 mm
Thickness: 5 mm
Recommended Material: AISI 304 / 316L stainless steel, ASTM Grade 2 Titanium
Surface finish: Fine brushed matte

This template includes an alphanumeric grid (A–F, 1–6), Master Fingerprinting (MFP) zone, Pass Phrase (PPH) zone, label zone and QR code zone. It is built for permanent, fire-resistant and corrosion-resistant offline storage of **24‑word BIP‑39 seed phrases**, compatible with most commercial hardware wallets.
Layout concept derived from the SeedSigner 29×29 grid specification.

![Preview Image](Preview.PNG)
![Automatic Center Punch](Punch.jpg)

## Files
- `design.step`: Universal STEP file, compatible with mainstream CAD platforms
- `EngravingPattern.dxf`: Vector file for laser engraving (grid, labels, QR geometry)
- `Grid 29x29 by Seed Signer.pdf`: Reference document for the original SeedSigner grid layout
- `Preview.PNG`: Render preview
- `Punch.jpg`: Reference image of the Automatic Center Punch (ACP) for marking indentations

## Machining Notes
> Forward all specifications to your fabricator. DXF files only contain geometry and do not define engraving depth, texture or finish.
- Engraving depth for grid lines, characters and QR features: 0.2 mm
- Outer profile: 66 × 91 mm with rounded corners, 0.1 mm light edge chamfer
- QR grid cell size for punching: 2.0 mm per square
- Surface: 400‑grit fine brushed finish. Mirror polishing is not recommended; heavy reflection will interfere with QR reading.
- PNG files are preview-only and must not be used for fabrication.
- Fire and corrosion resistance depend on the chosen alloy, thickness and post-processing.

## Zone Definition
- **MFP (Master Fingerprinting)**: Integrity verification zone. A black pigment marker is recommended for contrast. This field is optional.
- **PPH (Pass Phrase)**: Passphrase field. WARNING: Only fill this if absolutely necessary. Passphrases are best memorized and not stored on any physical medium.

## Operating & Security Instructions
- The QR zone stores seed data in plaintext. Do not photograph, scan, copy or share this QR code with others.
- Avoid online seed formatting or conversion tools. Use an **Automatic Center Punch (ACP)** to create permanent indentations first.
>  Tip: Punch each target position at least 3 times consecutively to form a deep, reliable indentation.
- Pigment marker can be added into indentations for QR readability. Indentations survive fire and ink fading; marker ink is only temporary contrast and can be reapplied later.

## Fabrication Routes
1. Laser engraving + laser cutting (Recommended: lower cost and faster turnaround)
2. CNC milling (Higher cost, consistent engraving depth, minimal thermal discoloration)
> Wire EDM is not suitable for fine grid engraving.

## Author
Designed by @LiamTung

## License
MIT License
You may modify, fabricate, engrave and redistribute this design.
See the separate LICENSE file for complete terms.
No warranty. Use for cryptographic seed backup at your own risk.

## Risk Warnings
 Secure the finished plate away from cameras and public view.
 Passphrases should generally never be written or stored physically.
 The QR zone holds plaintext seed data; treat the whole plate as highly sensitive material.
