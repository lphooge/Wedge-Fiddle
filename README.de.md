# Wedge Fiddle

[English](README.md) | **Deutsch**

Bauplan für eine selbst gebaute elektrische Geige in Keilform aus Fichte-Leimholz: parametrisches CAD-Modell, bemaßte Zuschnittzeichnungen und Stückliste.

<img src="bilder/photos/10-fertig.jpg" alt="Fertige Wedge Fiddle vor einem Verstärker" width="420">

## Alle Teile im Überblick

[![Alle modellierten Teile auseinandergezogen](bilder/render/explosion.jpg)](bilder/render/explosion.jpg)

Dieselbe Ansicht mit Teilenamen steht auf Blatt 1 der [Zeichnungen](Zuschnitte.pdf). Elektronik, Tuner, Saiten und Schrauben sind nicht modelliert, sie stehen in der Stückliste.

## Motivation

- Nie mit dem Kinnhalten von Geigen warm geworden.
- Kommerziell verfügbare Produkte weit außerhalb des finanziellen Rahmens fürs Hobby eines Übungsallergikers.
- 2021 die physikalische Vorlage mit trial and error, Pappmodellen und minimaler Dokumentation auf Papier zusammengebaut.
- Minimale Dokumentation seitdem verloren
- Hier nun eine von Grund auf neu erstellte - einige Daten/Produkte/Details allerdings geraten da nicht mehr vorhanden bzw am zusammengebauten Instrument nicht leicht ermittelbar (zB exakte Maße der Elektronikkomponenten).

Es sind sicherlich zahlreiche Verbesserungen möglich - diese Version ist absichtlich aber so nah am tatsächlich gebauten Modell wie möglich.

## Benötigte Werkzeuge

- Bohrmaschine
- Stichsäge
- Stechbeitel-Set
- Ggf. Schnitzmesser
- Feile
- Schleifpapier

Bonus, sicher hilfreich, hatte ich beim Bau NICHT, geht ohne:
- Kreissäge für exaktere Schnitte
- Oberfräse für die Elektronikbox
- 3D-Drucker für Bohrschablonen u.ä. (Dübel exakt ausrichten...)
- CNC-Fräse für ganz Faule ohne Schnitz-Geschick.

## Eckdaten

- 4 Saiten (G, D, A, E), schwingende Saitenlänge etwa 317 mm
- Holzteile aus 18 mm Fichte-Leimholz, ein Brett 800 × 400 mm reicht
- Flügel um 20° nach unten abgewinkelt
- Piezo-Tonabnehmer mit Vorverstärker und Batteriefach auf der Rückseite
- Tuner für Gitarre am Kopf, Saiten hinten durch den Korpus geführt
- Verstellbare Stütze auf einem Stativkugelkopf

## Dateien

| Datei | Inhalt |
|---|---|
| `wedge-fiddle.sc` | Parametrisches Modell für SolidCraft, mit den Zeichnungen |
| `Zuschnitte.pdf` | 9 Zeichnungsblätter (A3), Blatt 1 zeigt alle Teile mit Namen |
| `Stueckliste.csv` / `.xlsx` | Teile, Preise und Bemerkungen, die `.xlsx` auch mit Zuschnittliste |
| `export/e-geige-gesaegt.step` | Teile, wie sie von der Säge kommen |
| `export/e-geige-geschnitzt.step` | Fertige Form nach dem Schnitzen und Schleifen |
| `export/e-geige-geschnitzt.stl` | Ansicht im Browser (GitHub zeigt sie direkt an) |
| `export/e-geige-geschnitzt.glb` | Farbige 3D-Ansicht |

## Zwei Varianten

Das Modell enthält zwei Varianten, die sich in SolidCraft umschalten lassen:

- **Säge:** gerade Kanten, Grundlage für die Zuschnitte (Blatt 2 bis 5)
- **Geschnitzt:** runder Hals, facettierter Kopf, gerundete Korpusnase, bündig geschliffene Flügel (Blatt 9)

| Säge | Geschnitzt |
|---|---|
| ![Modell in der Variante Säge](bilder/render/gesaegt.jpg) | ![Modell in der Variante Geschnitzt](bilder/render/geschnitzt.jpg) |

## Der Bau in Bildern

| | |
|---|---|
| ![Hals grob mit dem Stechbeitel geschnitzt](bilder/photos/5-hals2.jpg) | ![Fertig gerundeter Hals mit Griffbrett](bilder/photos/6-hals3.jpg) |
| **Hals, grob geschnitzt:** Der Hals entsteht mit dem Stechbeitel aus dem gesägten Halsbrett. | **Hals, fertig gerundet:** D-Profil mit weichem Übergang zum Korpus. |
| ![Leere E-Box mit Ausschnitten](bilder/photos/8-e-box.jpg) | ![E-Box mit eingebauter Elektronik](bilder/photos/8-e-box-2.jpg) |
| **E-Box, leer:** Ausschnitte für Vorverstärker und Batteriebox, unten der Raum für Schalter und Buchse. | **E-Box, bestückt:** Vorverstärker, Batteriebox, Schalter und Buchse sind eingebaut. |
| ![Unbehandelte Geige mit Saiten](bilder/photos/9-raw.jpg) | ![Steg und Saitenauflage](bilder/photos/0-teaser.jpg) |
| **Probelauf vor dem Beizen:** fertig verleimt, mit Saiten und angeschlossenem Kabel. | **Steg und Saitenauflage:** Hinter dem Steg laufen die Saiten über die Ebenholzleiste. |
| ![Rückseite mit Elektronik und Saitenhülsen](bilder/photos/11-hinten.jpg) | ![Stütze mit Kugelkopf und Kordel](bilder/photos/12-st%C3%BCtze.jpg) |
| **Rückseite:** Vorverstärker, Batteriefach, Schalter, Buchse und die vier Saitenhülsen. | **Stütze:** Kugelkopf, Rundholz und Platte. Die Kordel zum Gurtpin ist nötig, der Kugelkopf trägt das Gewicht nicht allein. |

## Vor dem Nachbauen lesen

Der Plan ist nach einem fertigen Instrument entstanden. Ein Teil der Maße wurde nachgemessen, ein Teil geschätzt:

- Lippe am Halsanfang und Spitze der Korpusnase
- Halsprofil
- Lage der Bohrungen für Gurtpins und Gewindeeinsatz, Durchmesser des Gewindeeinsatzes
- Bohrungen für die Saitenhülsen, Tiefe der Tunerbohrung
- Höhe des Sattels, Schrauben der Saitenniederhalter

Miss Tuner, Hülsen, Gewindeeinsatz und Elektronik nach, bevor du bohrst. In der Stückliste steht bei jedem Teil, ob die Angaben vollständig, geschätzt oder offen sind.

Den Abstand der Saitenniederhalter zum Holz stellst du mit der Schraube ein. Er hängt von der Saitenspannung ab und muss beim Zusammenbau ausprobiert werden.

Drucke die Zeichnungen in „tatsächlicher Größe“ auf A3 und miss ein Maß nach.

## Lizenz

Wedge Fiddle © 2026 Lutz-Peter Hooge. Lizenziert unter [Creative Commons Namensnennung – Weitergabe unter gleichen Bedingungen 4.0 International (CC BY-SA 4.0)](https://creativecommons.org/licenses/by-sa/4.0/deed.de), siehe `LICENSE`.

Privates Selbstbauprojekt ohne Verbindung zu anderen Instrumentenherstellern. Die Lizenz umfasst nur die Dateien in diesem Repository, keine Marken-, Patent- oder Designrechte Dritter. Genannte Produkte sind Beispiele. Nachbau auf eigene Verantwortung, ohne Gewähr.
