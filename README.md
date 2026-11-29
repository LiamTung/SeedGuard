# Seed Guard
A stainless steel grid stencil for offline, durable backup of cryptographic seed phrases, designed for laser engraving.

## Overview
Dimensions: 66 mm × 91 mm
Thickness: 5 mm
Recommended Material: AISI 304 / 316L stainless steel, ASTM Grade 2 Titanium
Surface finish: Fine brushed matte

This template implements an alphanumeric grid (A–F, 1–6), a Master Fingerprinting (MFP) zone, Pass Phrase (PPH) zone, label zone, and QR code zone. It is engineered for permanent, fire-resistant and corrosion-resistant offline seed phrase archival.
This design is exclusively intended for **24‑word BIP‑39 seed phrases**, compatible with the majority of commercial hardware wallets.
Layout concept derived from the SeedSigner documentation 29×29 grid.

![Preview Image](Preview.PNG)
![Automatic Center Punch](Punch.jpg)

## Files
- `design.step`: Universal STEP file, compatible with mainstream CAD platforms
- `EngravingPattern.dxf`: Vector contour file for laser engraving (grid, text labels, QR code geometry)
- `Grid 29x29 by Seed Signer.pdf`: Reference document; source 29×29 grid layout from SeedSigner
- `Preview.PNG`: Render preview
- `Punch.jpg`: Reference image of the Automatic Center Punch (ACP) used for marking indentations

## Machining Notes
> All specifications below must be transmitted to your fabricator. DXF vector files contain only geometry and do not encode engraving depth, surface texture or finishing parameters.
- Engraving depth for grid lines, characters and QR features: 0.2 mm
- Outer profile: 66 × 91 mm with rounded corners, 0.1 mm edge break / light chamfer
- QR punch grid cell size: 2.0 mm per square
- Surface specification: Fine brushed finish, 400 grit. Mirror polishing is not recommended, as it introduces severe optical reflection and impairs QR readability.
- Do not use raster PNG assets for fabrication; PNG files are for visual preview only.
- Fire resistance and corrosion performance are contingent entirely on the selected material alloy, material thickness and post-processing.

## Zone Definition
- **MFP (Master Fingerprinting)**: Verification zone to confirm seed integrity. Black pigment marker is recommended for contrast. This field is optional metadata.
- **PPH (Pass Phrase)**: Passphrase field. WARNING: Populate this field only when strictly required. A passphrase is best retained solely in human memory and should not be committed to any physical backup medium.

## Operating & Security Instructions
- The embedded QR zone encodes seed data in plaintext. Do not photograph, scan, copy or distribute this QR code to any third party.
- Do not employ online seed formatting or conversion utilities. Use an **Automatic Center Punch (ACP)** to create permanent indentations first; pigment marker may subsequently be applied into recesses to achieve sufficient contrast for QR decoding.
- Indentations form the persistent backup layer and remain intact after fire exposure or ink degradation. Marker pigment is auxiliary and may fade over time; contrast can be restored by reapplication of pigment as needed.

## Fabrication Routes
1. Laser engraving + laser cutting (Recommended: lower lead time and cost)
2. CNC milling (Higher cost, superior depth uniformity, minimal thermal discoloration)
> Wire electrical discharge machining (Wire EDM) is unsuitable for the fine grid engraving features.

## Author
Designed by @LiamTung

## License
MIT License
You are permitted to modify, fabricate, engrave and redistribute this design.
Refer to the separate LICENSE file for full legal terms.
No warranty is provided. Use for cryptographic seed backup at your own risk.

## Risk Warnings
 This is a physical backup template. Maintain strict physical security for the completed plate; protect it from cameras, visual surveillance and public exposure.
 Passphrases are ideally never inscribed or stored on any physical medium.
 The QR zone contains plaintext seed material; treat the entire assembled plate as highly sensitive security material.
