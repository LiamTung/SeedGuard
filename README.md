# Stainless steel grid stencil for offline, durable backup of cryptographic seed phrases, designed for marking
![Preview Image](Preview.PNG)
## Overview
- Outer dimensions: 250 mm × 250 mm
- Material thickness: 4 mm
- Recommended materials: AISI 304 / 316L stainless steel
- Surface finish: Fine brushed matte

This QR layout follows the SeedSigner Export QR Code standard 29×29 grid, and is compatible with Blockstream Jade and Coldcard hardware wallets. It is built for permanent, fire-resistant and corrosion-resistant offline cold storage of 24-word BIP-39 seed phrases.

## File Inventory
- design.step: Universal STEP file, compatible with mainstream CAD platforms
- EngravingPattern.dxf: Vector file for marking, including grid, labels and QR geometry
- Grid 29x29 by Seed Signer.pdf: Reference document for the original SeedSigner Grid layout
- Preview.PNG: Rendered preview image
- Punch.jpg: Reference image of the Automatic Center Punch (ACP) marking tool

## Machining Notes
> Forward all specifications to your fabricator. DXF files contain geometry only and do not define engraving depth, texture or surface finish requirements.
- Engraving depth for grid lines, characters and QR features: 0.2 mm
- Outer profile: 250 × 250 mm, rounded corners R2, C1 edge chamfer
- QR grid cell size for punching: 3.0 mm per square
- Surface: 400-grit fine brushed finish. Mirror polishing is not recommended, as strong reflection will interfere with QR code scanning
- PNG files are for preview only and must not be used for fabrication
- Fire and corrosion resistance depend on the selected alloy, material thickness and post-processing

## SeedQR Encoding Principle (Compatible with Jade / SeedSigner / Coldcard)
The QR code on this stencil follows the standard SeedQR specification for 24-word BIP-39 mnemonics. This SeedQR is QR Code Version 7, constructed from a 29×29 matrix of black-and-white modules. Mainstream hardware wallets including Blockstream Jade, SeedSigner and Coldcard natively support exporting this format.

### Encoding Process
1. Take the 24 BIP-39 mnemonic words and look up each word's corresponding index in the official BIP-39 wordlist (range: 0–2047, 11 bits per index);
2. Format each index as a fixed 4-digit decimal string, padding with leading zeros where necessary (e.g. index 5 becomes 0005);
3. Concatenate all 24 groups of 4-digit strings in order to produce a 96-digit numeric string;
4. Encode the numeric string using QR Numeric mode, Error Correction Level L (7% correction), Version 7;
5. The resulting 29×29 module matrix is the standard SeedQR used for dot-matrix punching and marking on this steel plate.

### Decoding & Restoration Process
1. Scan the SeedQR to retrieve the 96-digit numeric string;
2. Split the string into 24 groups of 4 digits each to recover the 24 decimal indices;
3. Look up the indices in the BIP-39 wordlist to restore the complete 24-word mnemonic phrase.

### Format Notes
This stencil uses the standard format and is not Compact SeedQR. The standard format offers broad compatibility and is suitable for long-term storage. When exporting from your wallet, select the [Standard SeedQR] mode to avoid recognition failure caused by format mismatch.

> Note: It is recommended to record the Master Fingerprint (MFP) on the reverse side of the metal plate using a marker.

## Operation & Security Instructions
- The QR zone stores seed data in plaintext. Do not photograph, scan, copy or share this QR code with others;
- Avoid online seed formatting or conversion tools. Use an Automatic Center Punch (ACP) to create permanent indentations at the target positions;
> Tip: Punch each target position at least 3 times consecutively to form deep, reliably scannable indentations
- Pigment marker may be applied to indentations to improve QR contrast. The indentations themselves withstand high temperatures and ink fading; the marker serves only as temporary contrast enhancement and can be reapplied over time.
![Automatic Center Punch](Punch.jpg)

## Fabrication Methods
CNC machining

## Author
Designed by @LiamTung

## License
MIT License
You may modify, fabricate, engrave and redistribute this design. See the separate LICENSE file for complete terms.
No warranty is provided. Use for cryptographic seed backup is at your own risk.

## Risk Warnings
- Store the finished plate in a secure location away from cameras and public view;
- Passphrases should generally never be written or stored on physical media;
- The QR zone contains plaintext seed data — treat the entire plate as highly sensitive material and store it accordingly.
