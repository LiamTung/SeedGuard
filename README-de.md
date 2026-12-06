# Seed Phrase QR Stahlplatte
Eine 5 mm starke Stahlplatte aus 316L-Edelstahl zur Speicherung von Seed-Phrase-QR-Codes, abgestimmt auf die Nutzung mit Seed Signer.

## Anwendung
1. Reinigen Sie die gesamte Oberfläche mit Isopropanol (Alkohol).
2. Füllen Sie die entsprechenden Felder des **29×29-Standard-QR-Codes**, der von Seed Signer exportiert wurde, mit einem schwarzen Lackstift aus.
3. Scannen Sie den Code und bestätigen Sie, dass er von Seed Signer erfolgreich importiert werden kann.
4. Nach erfolgreicher Prüfung drücken Sie mit einem Körner Vertiefungen in jedes QR-Modul.
5. Füllen Sie die Vertiefungen erneut mit schwarzem Lackstift aus.

> Wichtig: Überprüfen Sie die Scanbarkeit unbedingt vor der dauerhaften Markierung. Durch das Körnen kann sich das Muster verformen und der QR-Code unleserlich werden.

## Projektdateien
- `Core.DXF`: Datei der Plattenkontur

## Material und Verfahren
Maße: 85 × 85 × 5 mm, gebürsteter 316L-Edelstahl.

Warum 316L statt TC4-Titan:
Obwohl TC4 einen höheren Schmelzpunkt hat, bildet es ab ca. 400 °C Oxidschichten. Bei extremen Wohnungsbränden um 700 °C können poröse und spröde Oxidschichten entstehen, die das Oberflächenmuster zerstören.
316L verhält sich in diesem Szenario deutlich besser. Sein Soliduspunkt liegt bei ca. 1371 °C, was bei typischen Hausbränden praktisch nicht erreichbar ist – die Grundplatte schmilzt nicht.

Empfohlene Beschriftung: MOPA-Faserlaser, Fokus auf schwarze Markierung. Die Gravur sollte flach gehalten werden, um starke Umschmelzschichten zu vermeiden, die die Erkennbarkeit beeinträchtigen.

## Vorteile
1. Sehr gute Korrosionsbeständigkeit, unter normalen Bedingungen kaum rostanfällig.
2. Hoher Schmelzpunkt; ein Flashover in Wohnräumen schmilzt das Grundmaterial in der Regel nicht.
3. Bessere Erhaltung des Musters bei Hitzeeinwirkung als TC4-Titan.
4. Gut kontrollierbares Gewicht.
5. Kompatibel mit Coldcard Q, Blockstream Jade, Foundation Passport, Onekey Pro 2, Krux und Specter DIY.

## Hinweise
- Diese Platte speichert den Seed-Phrase-QR-Code im Klartext. **Arbeiten oder zeigen Sie ihn niemals in der Nähe von internetverbundenen Geräten.**
- Bewahren Sie ihn getrennt von Ihrem Seed Signer auf, idealerweise an einem anderen Ort.
- Die Platte ist nicht unzerstörbar: Lokale Hotspots, anhaltende Hitze, Rauch und chemische Einflüsse können den QR-Code trotzdem unleserlich machen. Lackfüllungen sind organisch und verkohlen bei Feuer.
- Halten Sie mehrere Offline-Sicherungen vor; verlassen Sie sich nicht nur auf diese eine Platte.
