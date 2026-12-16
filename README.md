# Messgerät zur Bestimmung der neutralen Zone

**Stand: 16.12.2026.** Konzept für das Einstellen der neutralen Bürstenlage an einer stillstehenden Gleichstrommaschine im Prüffeld.

## Präsentation und Unterlagen

| Datei | Inhalt |
| --- | --- |
| [index.html](index.html) | Interaktive Chef-Präsentation mit zehn Folien, Geräte-Demo, Oszillogramm, Architektur und Feldregelung |
| [docs/machbarkeitsstudie.md](docs/machbarkeitsstudie.md) | Technische Herleitung, Rollen der Baugruppen, Machbarkeit, offene Fragen und Nachweisplan |
| [docs/projektstart.md](docs/projektstart.md) | Unveränderte ursprüngliche Projektplanung und Beschreibung des bisherigen Galvanometerverfahrens |

### Präsentation öffnen

Die Datei [index.html](index.html) auf GitHub öffnen und über **Download raw file** herunterladen. Anschließend die heruntergeladene HTML-Datei im Browser öffnen. Die Präsentation ist vollständig in dieser einen Datei enthalten und benötigt weder Installation noch Internetverbindung für die Demo. Externe Quellenlinks benötigen Internet.

GitHub zeigt HTML-Dateien in der Repository-Ansicht als Quelltext. Für die Nutzung der heruntergeladenen Präsentation ist keine zusätzliche Webveröffentlichung erforderlich.

Bedienung:

- Mit **Weiter**, **Zurück** oder den Pfeiltasten durch die Folien wechseln.
- **Geräte-Demo öffnen** führt direkt zur interaktiven Ansicht.
- **Alle Folien** zeigt die gesamte Präsentation untereinander.
- **Drucken / PDF** verwendet den Druckdialog des Browsers.
- In der Demo Bürstenstellung, automatische Felderregung, manuelle Erregung und Fehlerzustände ausprobieren.

Die Demo zeigt normierte Modellwerte. Sie enthält keine echte Hardwareanbindung, keine Messdaten und keine kalibrierte Winkelanzeige.

## Projektziel und erwarteter Nutzen

Ein kontinuierlicher Lagebalken mit Nullmarke und ein kalibrierter Richtungshinweis sollen das Einstellen des Bürstenkreuzes nachvollziehbarer machen. Definierte Anregung und dokumentierte Prüfbedingungen sollen die Wiederholbarkeit unterstützen.

Das bisherige Verfahren mit Gleichstromerregung, Feldänderung und Galvanometerausschlag bleibt der Ausgangspunkt für den Vergleich. Die erste Entwicklungsstufe automatisiert die Messung. Die Bürstenbrücke wird weiterhin von Hand verstellt.

Zeitersparnis, Kosten, erreichbare Genauigkeit und Entwicklungsdauer sind noch nicht nachgewiesen.

## Aktueller Konzeptstand

| Bereich | Festgehaltener Ansatz |
| --- | --- |
| Maschine | Stillstehende Gleichstrommaschine |
| Erregung | Definiertes periodisches, möglichst sinusförmiges Feldstromprofil |
| Leistungsstufe | VESC als Treiberkandidat, konkreten Betriebsmodus und Firmware prüfen |
| Messung | Separates geschütztes, galvanisch getrenntes Analogfrontend und ADC |
| Auswertung | ESP32, phasensynchrone signierte Auswertung mit Referenz auf die tatsächliche Erregung |
| Kommunikation | ESP32–VESC über CAN für Freigaben, Parameter und Status |
| Anzeige | Relativer Lageindikator, Nullbereich, Richtung und Messgültigkeit |
| Messbereich | Feste Verstärkung und fester Messbereich der Auswerteelektronik |
| Anpassung | Begrenzte Änderung der Felderregung |
| Verstellung | Manuell, keine festgelegte motorische Verstellung |

Die getrennte Feldstromreferenz benötigt eine geeignete synchrone Erfassung. Gewöhnliche CAN-Statusnachrichten allein garantieren keinen ausreichenden Phasenbezug.

## Feldregelung bei festem Messbereich

Die Elektronik schaltet den Messbereich nicht um. Bei großem Messsignal reduziert das Gerät die Erregung. Bei kleinem Signal kann es die Erregung innerhalb der zulässigen Grenzen erhöhen.

Der Lageindikator berücksichtigt die tatsächlich gemessene Erregung. Im vereinfachten linearen Sinusmodell ist beispielsweise eine Normierung auf `2πf · Î_E` möglich. Ohne diese Normierung könnte die Feldregelung die Annäherung an die neutrale Lage verdecken.

An der idealen Nullstelle verschwindet das nützliche Signal. Deshalb sind Strom-, Spannungs-, Temperatur- und Zeitgrenzen notwendig. Die Regelung darf die Erregung dort nicht unbegrenzt erhöhen. Fehlende Erregung und ein ungültiger Messpfad dürfen ebenfalls keine Nullanzeige auslösen.

## Messprinzip und seine Grenzen

Vereinfacht gilt im Stillstand:

`u_A(t) ≈ -M(α) · dI_E/dt`

Die effektive Kopplung M hängt von der Bürstenstellung und dem gewählten Abgriff ab. Das Vorzeichen hängt von der Anschlusskonvention ab. Die signierte Auswertung benötigt Polarität und Phase. Eine einfache Gleichrichtung vor dem ADC würde diese Information entfernen.

Der Richtungspfeil muss für Anschlussbelegung und Blickrichtung kalibriert werden. Eine Gradangabe erfordert darüber hinaus eine maschinenspezifische Winkelkalibrierung.

Die Messung betrifft die neutrale Lage im Stillstand ohne Ankerlaststrom. Sie ersetzt keinen Kommutierungsnachweis unter Last.

## Belege und offene Machbarkeit

ABB dokumentiert das AC-Minimumverfahren. SCHLEICH beschreibt ein industrielles Bedienkonzept mit Mittelpunkt-Balken und Richtungshinweis. Die verlinkten Quellen belegen nicht, dass die konkrete VESC-/ESP32-Kombination bereits funktioniert oder dass SCHLEICH unseren vorgeschlagenen Algorithmus verwendet.

Die wesentlichen offenen Punkte sind:

- Feldwiderstand, Induktivität und benötigter Prüfstrom.
- Geeignete Erregerfrequenz und erreichbare Signalqualität.
- Eignung des konkreten VESC-Modus für die Feldwicklung und die Nulldurchgänge.
- Ausreichende Dynamik und Empfindlichkeit des festen Messbereichs.
- Synchronität, Übertragungsphase und Wiederholbarkeit der Messung.
- Technisch geeignete Isolation, Abschaltung und Aufnahme der Feldenergie.

Aus dem Gespräch stammen typische Feldnennspannungen von 200–300 V. 48, 60 und 72 V wurden als mögliche Versorgung der Treiberstufe diskutiert. Eine Auswahl ist noch nicht getroffen. Der reduzierte Messbetrieb muss anhand von R, L, Frequenz und erforderlichem Signalpegel beurteilt werden.

## Nächster Nachweis

Zuerst bei fester Anregung ein reproduzierbares Minimum und den passenden Vorzeichenwechsel nachweisen. Danach die Erregungsanpassung einschalten und prüfen, ob die normierte Nullstelle stabil bleibt. Fehlerzustände müssen die gültige Richtungs- und Nullanzeige sperren.

Der ausführliche Plan und die Quellen stehen in der [Machbarkeitsstudie](docs/machbarkeitsstudie.md) und auf der letzten Folie der Präsentation.
