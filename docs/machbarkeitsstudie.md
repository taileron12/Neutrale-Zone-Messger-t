# Machbarkeitsstudie: Messgerät für die neutrale Bürstenlage

Stand: 16.12.2026. Entwicklungskonzept, noch kein geprüfter Hardwareaufbau.

## Entscheidung für den ersten Prototyp

Eine stillstehende Gleichstrommaschine erhält eine reproduzierbare, wechselnde Hauptfelderregung. Eine getrennte Messelektronik erfasst die induzierte Spannung zwischen definierten Bürstenabgriffen. Der ESP32 wertet das Signal synchron zur tatsächlichen Erregung aus. Ein Balken mit Nullmarke und ein kalibrierter Richtungshinweis unterstützen die manuelle Einstellung des Bürstenkreuzes.

Der VESC ist als Leistungs- und Treiberstufe vorgesehen. Die Eignung des gewählten VESC und seiner Firmware für dieses Feldstromprofil muss im Versuch nachgewiesen werden. Eine motorische Verstellung des Bürstenkreuzes gehört zunächst nicht zum festgelegten Umfang.

**Neue Vorgabe: Die Auswerteelektronik behält einen festen Messbereich und eine feste Verstärkung. Das Gerät passt stattdessen die Felderregung innerhalb definierter Grenzen an.**

## Erwarteter Nutzen für das Prüffeld

- Eine kontinuierliche Anzeige kann wiederholte Einzelauswertungen des bisherigen Galvanometerausschlags ergänzen.
- Der Richtungshinweis kann das Suchen der passenden Verstellrichtung vereinfachen.
- Definierte Anregung, Mittelung und dokumentierte Messbedingungen können die Wiederholbarkeit verbessern.
- Ein späteres Messprotokoll kann Einstellung und Prüfbedingungen nachvollziehbar machen.

Diese Vorteile sind Entwicklungsziele. Es liegen noch keine gemessenen Zeitersparnisse, Kosten, Genauigkeiten oder Ergebnisse eines Prototyps vor.

## Was bereits belegt ist

ABB beschreibt die Einstellung der neutralen Zone mit Wechselspannung an der Feldwicklung und der Suche nach einem Minimum der zwischen benachbarten Bürstenhaltern gemessenen Wechselspannung. Das belegt das grundlegende Messverfahren, nicht unseren konkreten Niederspannungsaufbau. [1]

SCHLEICH beschreibt beim MotorAnalyzer3 einen Balken mit Mittelpunkt sowie einen Hinweis auf die notwendige Verstellrichtung. Die öffentlich zugängliche Beschreibung legt den internen Auswertealgorithmus nicht offen. Sie belegt deshalb nicht, dass dieses Gerät unsere vorgeschlagene Lock-in-Auswertung nutzt. [2]

Die Kombination aus VESC, ESP32, separatem Analogfrontend und begrenzter Erregungsanpassung ist unser eigener Entwurf. Sie bleibt experimentell zu überprüfen.

## Physikalisches Modell

Bei Stillstand entsteht das Signal durch die Änderung der Flussverkettung. Für eine festgehaltene Bürstenstellung und einen näherungsweise linearen Magnetkreis lautet das vereinfachte Modell:

`u_A(t) = -dΨ_A/dt ≈ -M(α) · dI_E/dt`

Dabei bezeichnet M(α) die effektive magnetische Kopplung am gewählten Bürstenabgriff. Das Vorzeichen hängt von der definierten Anschlussrichtung ab. In idealer neutraler Stellung geht die wirksame Kopplung gegen null. Auf den beiden Seiten der Nullstelle wechselt das Vorzeichen.

Für sinusförmigen Strom `I_E(t) = Î_E · sin(ωt)` folgt:

`u_A(t) ≈ -M(α) · ω · Î_E · cos(ωt)`

Die induzierte Spannung bezieht sich auf die Flussänderung. Im idealisierten linearen Modell ist sie daher gegenüber dem Feldstrom um 90° verschoben. Beim Durchgang durch die neutrale Lage wechselt ihre Polarität beziehungsweise ihre Phase um 180°. Direkt an einer idealen Nullstelle ist die Phase des verschwindenden Signals nicht aussagekräftig.

Reale Eisenverluste, Hysterese, Remanenz, Messfilter und Störeinkopplungen verändern die ideale Übertragung. Die Phase muss daher am tatsächlichen Aufbau kalibriert werden.

Die Messung bestimmt eine neutrale Stellung im Stillstand ohne Ankerlaststrom. Sie ersetzt keinen Nachweis der Kommutierung unter Last.

## Architektur und Aufgabenverteilung

| Baugruppe | Aufgabe | Noch nachzuweisen |
| --- | --- | --- |
| DC-Versorgung | Energie für die Treiberstufe liefern | Passende Spannung, Strom und Aufnahme rückgespeister Energie |
| VESC als Treiberkandidat | Definiertes periodisches Feldstromprofil erzeugen | Geeigneter Modus, Firmware, kleine Ströme und Nulldurchgänge |
| Feldstromerfassung | Reale Amplitude und Phasenreferenz bereitstellen | Genauigkeit, Isolation und Synchronität |
| Anker-Messfrontend | Differenzielles Signal schützen, galvanisch trennen und mit festem Gain aufbereiten | Rauschen, Bandbreite, Übersteuerungsfestigkeit und Phasenfehler |
| ADC und ESP32 | Zeitlich zusammengehörige Samples erfassen, synchron demodulieren und normieren | Abtastung, Filter, Referenzabgleich und Fehlererkennung |
| Anzeige | Balken, Nullbereich, Richtung und Messgültigkeit darstellen | Bedienbarkeit und stabile Anzeige am realen Motor |

CAN überträgt Parameter, Freigaben und Status zwischen ESP32 und VESC. Die Sinuserzeugung soll lokal und zeitlich deterministisch an der Treiberstufe erfolgen. Periodische CAN-Sollwerte allein garantieren keine phasenrichtige Messung. Die tatsächliche Referenz muss synchron erfasst oder über einen nachgewiesen synchronisierten Zeitbezug bereitgestellt werden.

Ein gewöhnlicher Motorbefehl oder ein Openloop-Modus ist kein bereits bestätigter Generator für sinusförmigen Strom in einer einzelnen Feldwicklung. Der konkrete Betriebsmodus bleibt eine technische Prüfaufgabe.

## Phasensynchrone Auswertung

Das Ankersignal muss vor der Auswertung seine Polarität und Phaseninformation behalten. Eine einfache Gleichrichtung vor dem ADC würde diese Information entfernen. Vorgesehen sind ein geeigneter bipolarer Messpfad oder eine definierte Offset-Aufbereitung und anschließende digitale Demodulation.

Die Auswertung ermittelt eine Inphase- und eine Quadraturkomponente bezüglich der kalibrierten Referenz. Die signierte Komponente liefert nach Anschluss- und Richtungskalibrierung den Lageindikator. Die zweite Komponente unterstützt die Beurteilung von Phasenfehlern und Störeinflüssen.

Ein Betrag allein beschreibt die Größe des Signals, aber keine eindeutige Verstellrichtung. Die Richtung muss zur tatsächlichen Anschlussbelegung und zu einer dokumentierten Blickrichtung passen. Eine Anzeige in mechanischen Grad erfordert zusätzlich eine maschinenspezifische Kalibrierung.

## Feldregelung bei festem Messbereich

Der Messbereich der Elektronik bleibt unverändert. Eine übergeordnete, begrenzte Amplitudenregelung passt die Erregung an:

1. Mit kleiner, kontrollierter Erregung starten.
2. Erregungsnachweis und gültiges Messsignal prüfen.
3. Bei großen Signalen die Erregung reduzieren und Abstand zur Übersteuerung halten.
4. Bei kleinen Signalen die Erregung innerhalb der zulässigen Grenzen erhöhen.
5. Nach einer Änderung die Einschwingzeit berücksichtigen und erst dann eine gültige Lageanzeige bilden.
6. In der Nähe der Nullstelle eine geeignete Erregung halten und den Restfehler mit seiner Unsicherheit bewerten.

**Der Lagebalken darf nicht einfach das unnormierte Rohsignal anzeigen.** Würde die Feldregelung dieses Signal konstant halten, könnte sie die Annäherung an die neutrale Stellung verdecken.

Bei sinusförmiger Erregung und linearem Verhalten ist beispielsweise eine Normierung der signierten Grundwellenkomponente auf `ω · Î_E` möglich. Dafür wird die tatsächlich gemessene Erregung verwendet, nicht ausschließlich der Sollwert. Spitzen- und Effektivwerte dürfen dabei nicht vermischt werden. Der normierte Wert beschreibt zunächst eine Kopplung beziehungsweise einen relativen Lagefehler, noch keinen Winkel.

Für nichtideale Stromformen kann eine synchrone Auswertung gegen die gemessene Referenz sinnvoller sein als eine direkte numerische Ableitung verrauschter Samples. Diese Entscheidung gehört in die Messkampagne.

### Verhalten an der Nullstelle

An der idealen Nullstelle entsteht auch mit höherer Erregung kein nützliches Lagesignal. Deshalb braucht die Regelung eine harte Obergrenze für Strom und Spannung, thermische Grenzen, Rampen und eine begrenzte Messdauer. Ein eventuell eingesetzter Integrator darf an diesen Grenzen nicht weiter auflaufen.

Kleines Rohsignal bedeutet nicht automatisch „neutral“. Es kann auch durch fehlende Erregung, eine unterbrochene Messleitung oder eine ungeeignete Empfindlichkeit entstehen. Die Freigabe der Nullanzeige erfordert daher:

- nachgewiesene Erregung und gültigen Messpfad,
- ausreichende erreichbare Empfindlichkeit für die festgelegte Toleranz,
- keine Übersteuerung und abgeschlossene Einschwingphase,
- reproduzierbares Minimum und plausibles Vorzeichen auf beiden Seiten.

Innerhalb der gültigen Nulltoleranz wird der Richtungspfeil ausgeblendet. Bei fehlender Messgültigkeit erscheint ausdrücklich ein ungültiger Zustand.

## Versorgung und Feldwicklung

Aus der bisherigen Diskussion: Feldwicklungen haben typischerweise eine Nennspannung von 200–300 V. Als Versorgung der Treiberstufe wurden 48, 60 oder 72 V erwogen. Eine Auswahl ist noch nicht getroffen.

Die Nennspannung allein beweist weder, dass ein reduzierter Messbetrieb mit kleinerer Spannung funktioniert, noch dass er unmöglich ist. Im vereinfachten Wicklungsmodell gilt:

`u_E = R_E · I_E + L_E · dI_E/dt`

Für sinusförmige Erregung ergibt sich näherungsweise:

`Û_E = Î_E · sqrt(R_E² + (ωL_E)²)`

Widerstand, Induktivität, Frequenz und der benötigte Prüfstrom bestimmen die erforderliche Spannung. Eine niedrigere Frequenz kann den induktiven Spannungsbedarf senken, verkleinert bei gleichem Feldstrom aber ebenfalls das induzierte Messsignal. Der passende Arbeitspunkt muss daher gemessen werden.

Eine Batterie oder ein Netzteil darf nicht ohne Prüfung als geeigneter Zwischenkreis angenommen werden. Rückspeisung, gespeicherte Feldenergie, Abschaltpfad und Spannungsfestigkeit gehören zur Treiberauslegung.

## Machbarkeitsentscheidung

| Teilfrage | Bewertung heute |
| --- | --- |
| AC-Minimumverfahren an einer Gleichstrommaschine | Durch Herstellerunterlagen grundsätzlich belegt |
| Verständlicher Balken und Richtungshinweis | Als industrielles Bedienkonzept belegt |
| Digitale signierte Auswertung im eigenen Gerät | Physikalisch plausibler Entwicklungsansatz |
| VESC für das benötigte Feldstromprofil | Offen, am gewählten Gerät und Firmware zu prüfen |
| Ausreichende Empfindlichkeit mit festem Messbereich | Offen, von Analogfrontend und erreichbarer Erregung abhängig |
| Wiederholbarkeit und absolute Nulltoleranz | Offen, keine Messdaten vorhanden |
| Produktiver Einsatz | Erst nach Vergleichsmessungen und technischer Freigabe |

Der sinnvolle nächste Schritt ist ein begrenzter Machbarkeitsversuch an einer bekannten Maschine. Zuerst wird bei fester Erregung ein reproduzierbares Minimum mit korrektem Vorzeichenwechsel nachgewiesen. Erst danach wird die automatische Erregungsanpassung ergänzt und geprüft, ob die normierte Nullstelle stabil bleibt.

## Quellen

[1] ABB, DCS880 Service Manual, 3ADW000488R0301, Abschnitt „DC-Motor neutral zone adjustment“, Seite 123:
https://library.e.abb.com/public/49d7f4b7178f403f9108c0b27e3acb76/3ADW000488R0301%20DCS880%20Service%20manual%20en%20c.pdf#page=123

[2] SCHLEICH, MotorAnalyzer3, Abschnitt „Neutral zone setting“:
https://www.schleich.com/en/product/motoranalyzer3/

Weitere technische Quellen und ihre Aussagegrenzen stehen in der Präsentation. Formeln und Regelkonzept in diesem Dokument sind die vereinfachte technische Herleitung für das eigene Projekt.
