# Energie im Kieswerk

Ein Lernspiel für den Ausbildungsberuf **Verfahrensmechaniker/in in der Stein- und Erdenindustrie**, Fach **Maschinen- und Gerätetechnik**. Thema: mechanische Energie – kinetische Energie, potenzielle Energie und Federenergie.

Das Spiel ist eine einzelne HTML-Datei (`index.html`) und läuft ohne Installation im Browser, auf dem Computer genauso wie auf Tablet und Handy.

## Spielmodi

- **Schicht** – Fünf Stationen im Kieswerk (Radlader, Muldenkipper, Brecher, Schwingsieb, Becherwerk & Silo) mit je drei Aufgaben. Jede Schicht stellt 15 von 25 Aufgaben neu zusammen. Am Ende gibt es einen Schichtbericht, den man für die Ausbilderin oder den Ausbilder kopieren kann.
- **Sortier-Blitz** – 60 Sekunden: Situationen aus dem Werk der richtigen Energieform zuordnen.
- **Energie-Duell** – Welche von zwei Situationen hat mehr Energie? Erst schätzen, dann nachrechnen.
- **Formel-Memory** – Paare aus Formelzeichen, Formeln, Einheiten und Merksätzen finden.
- **Rechentraining** – Unbegrenzt neue Aufgaben mit Lösungsweg, in zwei Schwierigkeitsstufen.
- **Simulator** – Fallender Stein, Siebfeder, Muldenkipper und Schwingung des Siebkastens zum Ausprobieren.
- **Formelkarte** – Alle Formeln, umgestellte Formeln, Energieerhaltung und Einheiten.
- **Abzeichen** – 13 Abzeichen, die man in allen Modi sammeln kann.

## Formeln

| Energieform | Formel |
| --- | --- |
| Kinetische Energie | E<sub>kin</sub> = ½ · m · v² |
| Potenzielle Energie | E<sub>pot</sub> = m · g · h |
| Federenergie | E<sub>F</sub> = ½ · D · s² |

Gerechnet wird mit g = 9,81 m/s². Rechenergebnisse werden auf ±2 % genau gewertet.

## Starten

- **Lokal:** `index.html` herunterladen und im Browser öffnen.
- **Online mit GitHub Pages:** Im Repository unter *Settings → Pages* bei *Branch* `main` und den Ordner `/ (root)` auswählen und speichern. Nach kurzer Zeit ist das Spiel unter `https://quvisan.github.io/energie-kieswerk/` erreichbar.

## Hinweise

- Fortschritt, Bestwerte, Abzeichen und die Ton-Einstellung werden nur im Browser des jeweiligen Geräts gespeichert (localStorage). Es gibt keine gemeinsame Rangliste.
- Die Schriftarten (Barlow, Barlow Condensed) werden von Google Fonts geladen. Ohne Internet erscheint eine Ersatzschrift, das Spiel funktioniert trotzdem.
- Wer im Betriebssystem „Bewegung reduzieren“ eingestellt hat, sieht das Spiel ohne Animationen.
