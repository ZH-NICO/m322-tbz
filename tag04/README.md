# Tag 4 – Personas und User Stories

Die [Figma-Datei](https://www.figma.com/design/25SGMXpfCHxXm0E26EeVA5/Untitled) enthält die überarbeiteten Personas, [Lukas' User Story](https://www.figma.com/design/25SGMXpfCHxXm0E26EeVA5/Untitled?node-id=33-2) und das fiktive Interview. Die Personas sind Annahmen und sollen durch Interviews überprüft werden. Marco ist ein interner Stakeholder; Lukas und Sandra stehen für die Nutzenden der Plattform.

## Personas

**Lukas Meier, Käufer:** 24 Jahre, Elektroniker aus Winterthur. Er sucht sein erstes Auto für höchstens CHF 12'000, kennt sich wenig mit Autos aus und sucht oft unterwegs auf dem Handy. Er möchte zuverlässige Fahrzeuge anhand klarer Angaben vergleichen und Verkäufer einfach kontaktieren. Viele ähnliche Inserate und Unsicherheit über Preis und Zustand erschweren ihm die Suche.

**Sandra Keller, Verkäuferin:** 47 Jahre, Lehrerin aus Uster. Ihre Kinder sind ausgezogen, und sie möchte ihren grossen Familienwagen erstmals privat verkaufen. Sie benutzt dafür bevorzugt den Laptop. Sie möchte ein vollständiges Inserat erstellen und einen fairen Preis erzielen; sie sorgt sich um den Fahrzeugwert und betrügerische Anfragen.

## US 01 – Passende Autos finden

**Story:** Als Lukas, der sein erstes Auto sucht und unterwegs auf dem Handy stöbert, möchte ich Angebote nach Marke, Modell und einem Höchstpreis filtern, damit ich schnell Fahrzeuge innerhalb meines Budgets von CHF 12'000 finde und gezielt ansehen kann.

**Persona und Kontext:** Lukas sucht sein erstes Auto. Während einer Zugfahrt hat er nur wenig Zeit. Er kennt sich mit Autos wenig aus und möchte nicht jedes Inserat einzeln öffnen, um den Preis zu prüfen.

**Auslöser:** Lukas öffnet die Fahrzeugsuche, um ein geeignetes Inserat zu finden.

**Voraussetzungen:** Die Website ist erreichbar und veröffentlichte Inserate sind vorhanden. Für die Suche ist keine Anmeldung erforderlich.

**Ablauf:**

1. Lukas öffnet die Fahrzeugsuche auf seinem Handy.
2. Er gibt CHF 12'000 als Höchstpreis ein. Optional wählt er eine Marke und ein dazugehöriges Modell.
3. Er wendet die Filter an und sieht passende Inserate sowie seine aktiven Filter.
4. Er vergleicht Preis, Modell, Erstzulassung und Kilometerstand und öffnet ein vielversprechendes Inserat.
5. Falls keine Treffer erscheinen, entfernt oder lockert er einen Filter und sucht erneut.

**Akzeptanzkriterien:**

- Marke, Modell und Höchstpreis können einzeln oder kombiniert gewählt werden.
- Das Modellangebot passt zur gewählten Marke; beim Markenwechsel wird ein ungültiges Modell zurückgesetzt.
- Nach Anwenden erscheinen nur Inserate, die alle gesetzten Filter erfüllen. Ein Auto für genau CHF 12'000 erscheint; eines für CHF 12'001 nicht.
- Jedes Ergebnis zeigt Modell, Preis, Erstzulassung und Kilometerstand, sofern angegeben; fehlende Angaben sind erkennbar.
- Aktive Filter lassen sich einzeln entfernen oder vollständig zurücksetzen.
- Bei null Treffern erscheint eine verständliche Meldung mit der Möglichkeit, Filter anzupassen.
- Ungültige oder negative Preise werden erklärt und nicht angewendet.
- Suche, Filter und Ergebnisse sind auf dem Smartphone bedienbar.

**Abgrenzung:** Die Story endet beim Öffnen eines Inserats. Kontaktaufnahme und Probefahrt sind eigene Schritte; Zahlung, Finanzierung und Versicherung liegen ausserhalb des Projekts.

**Offene Fragen:** Welche Fahrzeugdaten sind verpflichtend? Wie aktuell sind Inserate? Welche Marken und Modelle werden angeboten?

## Fiktives Interview mit einer Person aus Lukas’ Zielgruppe

**Hinweis:** Dieses Interview und alle Antworten sind erfunden. Es handelt sich nicht um eine durchgeführte Befragung; die Erkenntnisse sind Hypothesen für ein späteres echtes Interview.

**Person:** Nils aus Bachenbülach. Für den bisherigen Entwurf wurden ein Alter von 23 Jahren, der Beruf Mediamatiker und ein Budget von höchstens CHF 12'000 angenommen. Er sucht sein erstes Auto, nutzt meist sein Smartphone und kennt sich wenig mit Gebrauchtwagen aus. Diese Angaben und die Antworten müssen anhand des tatsächlichen Interviews überprüft werden.

**Ziel:** Verstehen, wie eine Person aus Lukas’ Zielgruppe sucht, welche Informationen fehlen und was Vertrauen schafft.

**Warum suchst du ein Auto?**  
Ich möchte am Wochenende flexibler sein und auch Orte erreichen, die mit dem Zug umständlich sind.

**Wie gehst du bei der Suche vor?**  
Ich schaue meistens unterwegs auf dem Handy. Zuerst gebe ich mein Budget ein, danach schaue ich nach Modellen, die mir gefallen.

**Was ist dir besonders wichtig?**  
Der Preis muss passen. Ich möchte ausserdem sehen, wie viele Kilometer das Auto gefahren ist und wann es erstmals zugelassen wurde.

**Was ist bei der Suche schwierig?**  
Viele Angebote sehen ähnlich aus. Ich weiss nicht immer, ob der Preis zum Zustand passt oder ob später teure Reparaturen kommen.

**Welche Angaben helfen dir bei der Entscheidung?**  
Mehrere Fotos, Kilometerstand, Erstzulassung und eine ehrliche Beschreibung. Wenn etwas fehlt, möchte ich das sofort erkennen.

**Was machst du, wenn nichts passt?**  
Ich würde einzelne Filter lockern. Es wäre hilfreich, wenn ich direkt sehe, welche Filter noch aktiv sind.

**Wie würdest du bei einem interessanten Inserat weiterfahren?**  
Ich würde das Inserat öffnen und dem Verkäufer Fragen zum Service und zu einer Probefahrt stellen.

**Was würde dich von der Kontaktaufnahme abhalten?**  
Wenige Fotos, widersprüchliche Angaben oder wenn ich nicht verstehe, wie ich den Verkäufer erreichen kann.

**Was wäre für dich eine gute Suche?**  
Ich kann mein Budget schnell einstellen und sehe auf dem Handy übersichtliche, vergleichbare Ergebnisse.

**Abgeleitete Hypothesen:** Ein Höchstpreis ist ein naheliegender Einstieg; Preis, Kilometerstand und Erstzulassung helfen bei der ersten Auswahl. Sichtbare aktive Filter und ein verständlicher Leerzustand erleichtern Anpassungen. Fehlende Angaben und unklare Fotos können Vertrauen mindern. Diese Annahmen passen zu US 01 und müssen mit echten Zielpersonen überprüft werden.
