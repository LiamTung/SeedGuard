Language: [English](./README-en.md)  | [Deutsch](./README-de.md) | [Español](./README-es.md) | [Français](./README-fr.md) | [简体中文](./README.md) | [繁體中文](./README-zh-TW.md)

# Seed Phrase QR Steel Plate
A 5 mm 316L stainless steel plate for seed phrase QR storage, designed for use with Seed Signer.

## Instructions
1. Clean the entire surface with isopropyl alcohol.
2. Fill the corresponding modules of the **29×29 standard QR code exported from Seed Signer** using a black paint marker.
3. Scan and confirm the QR code can be imported successfully by Seed Signer.
4. After verification, use a center punch to indent each QR module.
5. Refill the indentations with black paint marker.

> Critical: Always verify scan success before permanent punching. Punch distortion may break QR recognition.

## Project Files
- `Core.DXF`: Plate outline file

## Material & Process
Dimensions: 85 × 85 × 5 mm, brushed 316L stainless steel.

Why 316L instead of TC4 titanium:
While TC4 has a higher melting point, it begins forming oxide layers around 400°C. In extreme residential fires near 700°C, porous and brittle oxide layers can form and destroy the surface pattern.
316L performs far better in this scenario. Its solidus temperature is ~1371°C, which is practically unreachable in typical home fires, so the base plate will not melt.

Recommended marking: MOPA fiber laser, in-focus black marking. Keep engraving shallow to avoid heavy re-melt layers that hurt scan reliability.

## Features
1. Excellent corrosion resistance, resistant to rust under normal conditions.
2. High melting point; home flashover fires generally cannot melt the substrate.
3. Better pattern retention under fire exposure than TC4.
4. Manageable weight.
5. Compatible with Coldcard Q, Blockstream Jade, Foundation Passport, Onekey Pro 2, Krux, Specter DIY.

## Warnings
- This plate stores your seed phrase QR in plaintext. **Never work with or display it near any internet-connected device.**
- Store separately from your Seed Signer, ideally in a different physical location.
- This is not indestructible: local hotspots, sustained heat, smoke, and chemical exposure may still render the QR unreadable. Paint fill is organic and will carbonize in fire.
- Maintain multiple offline backups; do not rely on this single plate.
