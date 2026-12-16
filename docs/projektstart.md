# Planung für ein Messgerät zur Bestimmung der neutralen Zone

**Stand:** 16.12.2026 – Projektstart / Grobplanung

## 1. Projektziel

Entwicklung eines automatisierten Messgeräts für das Einstellen der neutralen Zone (Bürstenstellung) an Gleichstrommaschinen im Prüffeld. Das Gerät soll das bisherige Verfahren mit Galvanometer unterstützen bzw. perspektivisch ersetzen und die Einstellung nachvollziehbarer und reproduzierbarer machen.

Diese README ist das zentrale Planungsdokument. Anforderungen, Entscheidungen, offene Fragen, Messversuche und spätere Hardware- und Softwarekonzepte werden hier fortlaufend festgehalten.

## 2. Bisheriges Messverfahren (Ist-Zustand)

- Die Gleichstrommaschine steht still.
- Die Hauptfeldwicklung wird mit Gleichstrom erregt.
- Durch Abschalten der Erregung wird eine zeitliche Änderung des magnetischen Flusses erzeugt.
- Ein Galvanometer am Anker bzw. zwischen den Bürsten erfasst den daraus entstehenden Spannungsausschlag.
- Die Bürstenbrücke wird verstellt und der Versuch wiederholt, bis der resultierende Ausschlag möglichst nahe null liegt.

Dieses Verfahren wird als induktive Stoßmethode (Kick-Test) bezeichnet. Die Feldabschaltung muss mit einer geeigneten, sicheren Beschaltung erfolgen.

## 3. Physikalisches Messprinzip

Bei stillstehendem Anker beruht das Messsignal auf der zeitlichen Änderung der Flussverkettung, nicht auf einer durch Drehbewegung erzeugten Generatorspannung.

Vereinfacht gilt bei festgehaltener Bürstenstellung und näherungsweise linearem Magnetkreis:

`u_A(t) = -dΨ_A/dt ≈ -M(α) · dI_E/dt`

- `u_A`: induzierte Spannung zwischen den Bürsten (Vorzeichen abhängig von der Anschlusskonvention)
- `Ψ_A`: effektive Flussverkettung des abgegriffenen Ankerkreises
- `I_E`: Hauptfeldstrom
- `M(α)`: effektive Gegeninduktivität als Funktion der elektrischen Bürstenstellung α

In der idealen neutralen Stellung stehen die magnetischen Achsen der Feld- und Ankerwicklung elektrisch im rechten Winkel. Die resultierende induzierte Spannung am Bürstenabgriff verschwindet idealerweise. In einzelnen Spulen können weiterhin Spannungen entstehen, deren Beiträge sich am Abgriff aufheben.

Auf den beiden Seiten der neutralen Zone besitzt der Spannungsstoß entgegengesetzte Polarität (bei gleicher Erregerstromänderung und Anschlusskonvention). Damit lässt sich ein Nulldurchgang suchen. Das Verfahren bestimmt die neutrale Stellung im Stillstand ohne Ankerlaststrom; es ist kein direkter Nachweis der Kommutierungsqualität unter Last.

## 4. Zielkonzept für die Automatisierung (Entwurf)

- Reproduzierbare, gesteuerte Erregung und Feldstromänderung.
- Zeitlich synchronisierte Erfassung des induzierten Spannungssignals am Anker.
- Digitale Auswertung von Vorzeichen, Amplitude und ggf. Spannungs-Zeit-Fläche.
- Anzeige der Abweichung von der neutralen Zone und nach Kalibrierung der erforderlichen Verstellrichtung der Bürstenbrücke.
- Wiederholbare Messungen und ggf. automatische Messwertmittelung sowie Dokumentation.

Eine motorische Verstellung der Bürstenbrücke ist derzeit nicht festgelegt. Zunächst geht es um die Automatisierung der Messung.

## 5. Offene Planungsfragen

- Welche Gleichstrommaschinen und Größenklassen sollen geprüft werden?
- Welche Feldspannungen, Feldströme, Induktivitäten und Abschaltzeiten treten in der Praxis auf?
- Welche Spannungsbereiche, Signalformen und Zeitverläufe sind am Anker zu erwarten? Welche Galvanometer-Empfindlichkeit wird heute benötigt?
- Soll das Gerät eine eigene Erregerquelle enthalten oder eine vorhandene Prüffeldversorgung steuern?
- Welche Messauflösung, Wiederholgenauigkeit und Nulltoleranz sind erforderlich?
- Wie werden Anschluss- und Verstellrichtung eindeutig kalibriert?
- Welche Auswertemethode ist robuster: Spitzenwert, zeitliches Integral oder eine andere Signalkenngröße? Soll der Feldstrom bzw. seine Änderung mit erfasst werden?
- Welche Bedienung, Anzeige und ggf. Protokollierung werden benötigt?
- Welche Hardware (Messverstärker, ADC, Mikrocontroller, Schaltelemente) und welche galvanische Trennung sind geeignet?

## 6. Sicherheit und Randbedingungen

Die Hauptfeldwicklung speichert magnetische Energie. Eine schnelle Feldstromänderung kann erhebliche induktive Überspannungen verursachen. Schutz- und Abschaltbeschaltung, Spannungsfestigkeit, Energieaufnahme, galvanische Trennung, Messkreisschutz sowie sichere Stillsetzung und Freigabe der Maschine sind vor einem Aufbau für die tatsächlichen Maschinenparameter auszulegen. Ein ungeschütztes Unterbrechen des Feldkreises ist nicht vorgesehen.

## 7. Nächste Schritte

1. Anforderungen und bisherige Prüffeldpraxis im Detail besprechen.
2. Vorhandene Messschaltung, Galvanometer und typische Maschinendaten dokumentieren.
3. Spannungs- und Feldstromverläufe mit geeigneter Messtechnik erfassen.
4. Anforderungen an Messsignalaufbereitung, Feldschaltung und Bedienung ableiten.
5. Erst danach Hardware und Software festlegen und einen sicheren Prototyp planen.

**Status:** Messprinzip und Projektziel besprochen. Alle konkreten Hardware-, Software- und Sicherheitsauslegungen sind noch offen. Die unter Zielkonzept genannten Funktionen sind Vorschläge für die weitere Planung, keine bereits endgültig freigegebenen Anforderungen.
