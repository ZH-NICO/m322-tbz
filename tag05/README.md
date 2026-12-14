# Tag 5 – Wireframes und Design System

## Key Screens

Wir haben uns auf fünf Screens beschränkt, die den wichtigsten Weg von Lukas (Käufer) und den Einstieg von Sandra (Verkäuferin) abdecken:

| Nr. | Screen | Gerät | Wozu |
|---|---|---|---|
| 01 | Startseite mit Suche | Handy | Marke, Modell und Höchstpreis eingeben (US 01) |
| 02 | Trefferliste | Handy | Aktive Filter sehen, einzeln entfernen, Ergebnisse vergleichen |
| 03 | Inserat | Handy | Fotos, wichtigste Daten, Beschreibung und Verkäufer |
| 04 | Verkäufer kontaktieren | Handy | Nachricht schreiben, Probefahrt abmachen |
| 05 | Inserat erstellen | Laptop | Sandra erfasst ihr Auto und sieht einen Preisvorschlag |

Lukas sucht fast nur am Handy, deshalb sind 01 bis 04 mobile Screens. Sandra macht das Inserat lieber am Laptop, deshalb ist 05 eine Desktop-Ansicht.

## LoFi Wireframes

[Wireframes in Figma](https://www.figma.com/design/25SGMXpfCHxXm0E26EeVA5/Untitled?node-id=74-3)

![LoFi Wireframes](img/wireframes.png)

Was wir aus US 01 und dem Interview übernommen haben:

- Die aktiven Filter stehen als Chips über den Ergebnissen und lassen sich einzeln entfernen.
- Ein Auto für genau CHF 12'000 erscheint in der Liste.
- Fehlende Angaben (z. B. Kilometerstand) werden in der Karte angezeigt und nicht einfach weggelassen.

## Design System

[Design System in Figma](https://www.figma.com/design/25SGMXpfCHxXm0E26EeVA5/Untitled?node-id=74-319)

![Design System](img/design-system.png)

- **Schrift:** Inter
- **Farben:** Petrol als Hauptfarbe, sonst neutrale Grautöne. Orange nur für Warnungen (z. B. fehlende Angaben).
- **Komponenten:** Button (Primary / Secondary), Eingabefeld, Dropdown, Filter-Chip und Auto-Karte

Farben und Textstile sind in Figma als Variablen und Styles gespeichert, die HiFi-Screens benutzen sie direkt.
