# Seed Guard QR SEED PHRASE
> Open source DXF for metal seed phrase backup plate, compatible with hardware wallets
![Preview](./Preview.PNG)


## Introduction
Seed Guard is an open-source metal seed phrase backup template designed for use with Seed Signer. It maps seed phrases into QR code grid positions. Seed phrases are permanently stored by punching indentations and filling with paint.
The plate is designed at 70×70 mm with a thickness of 5 mm, made from 304 stainless steel or titanium. It provides excellent fire resistance and corrosion resistance. The standard 29×29 grid layout is compatible with Jade and Coldcard hardware wallets.

> IMPORTANT SECURITY WARNING: Your seed phrase represents full ownership of your assets. Machining, storage, photographing or sharing this plate carries the risk of losing funds. Do not upload photos of your finished plate online.

## File List
- EngravingPattern.DXF
- Preview.png
- Punch.jpg
- Gird 29x29 by Seed Signer.pdf
- License
- Readme.md

## Machining Parameters
- Material: 70 × 70 mm, 5 mm thick, 304 stainless steel or titanium
- Machining method: Laser engraver or UV machine for cold machining
- Line width: 0.2 mm
- Grid specification: 29 × 29 standard grid, compatible with Jade and Coldcard

## Workflow
1. Use Seed Signer to export your seed phrase as a QR position table and obtain coordinate markers such as A1, B3
2. Use a laser or UV machine for cold machining to engrave the grid and coordinate labels onto the plate using ./Design.DXF
3. Refer to the positions provided by Seed Signer, use a punch tool to create indentations at the corresponding grid cells
4. Fill the punched indentations with a 0.7 mm paint marker for improved readability. Recommended marker: MP-100N
5. Wipe excess paint from the plate surface to complete the offline seed backup
![Punch Reference](./Punch.jpg)

## Features
- Low cost compared to commercial metal seed plates
- Corrosion resistant and fire resistant for long-term offline storage
- Standard 29×29 grid layout, natively compatible with Jade and Coldcard
- Open-source DXF file. Users may machine, modify and redistribute the design

## Security Notice (Required Reading)
1. This project is only a physical backup carrier. No guarantee of asset security is provided. All risks are assumed by the user.
2. Do not store photos containing your real seed positions on internet-connected devices.
3. Perform machining in an offline environment. Store the finished plate physically isolated to prevent theft, photography or replication.
4. Stainless steel and titanium improve disaster resistance but do not provide absolute protection against theft.
5. Do not use this solution if you do not understand the operation of Seed Signer, Coldcard and Jade.
