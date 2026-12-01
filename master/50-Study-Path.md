---
document_id: "university_mechatronics_de:studienweg"
series_id: "university_mechatronics_de:_index"
series_part: 133
document_version: "1.1.1"
created: "2026-11-28"
updated: "2026-12-01"
title: "Studienweg"
author: "Stephan Kühn"
document_type: "Begleitseite"
project_name: "Learning Courses"
course: "Mechatronik"
language: "de"
group: "Universität"
study_level: "Universität · Bachelor-Niveau"
study_role: "Kursbegleitung"
categories: ["Bildung/Lernkurse", "Universität/Mechatronik"]
keywords: ["Mechatronik", "Universität"]
website: "https://monowlith.com"
github: "https://github.com/Monowlith-com/learning-courses-university-mechatronics-de"
license: "CC BY-NC-SA 4.0 International"
---

# Studienweg {#studienweg}

## Einstieg prüfen {#S1}

Schätze deine Vorkenntnisse mit drei kleinen Rechnungen ein. Bestimme aus 12 V und 2 A die Leistung, aus 6 N an 2 kg die Beschleunigung und die Ableitung von $x(t)=0{,}5t^2$. Die Ergebnisse sind 24 W, 3 m/s² und $t$ bei konsistenten Einheiten. Übe die betreffende Grundlage, falls du eine Beziehung oder Einheit noch nicht begründen kannst.

### Erweiterte Eingangsdiagnostik

Prüfe die folgenden Aufgaben ohne Lösung. Begründe Formeln, Vorzeichen und Einheiten. Die Aufgaben ergänzen den Einstiegstest oben; sie unterscheiden mathematische, mechanische, elektrische, informatische und regelungstechnische Grundlagen.

1. **Lineare Algebra:** Löse $2x+y=5$ und $x-y=1$. Welche Matrix ist zu invertieren? Wiederholung: [Lineare Algebra](30-M21-L02.md) nach Bedarf; prüfe die mathematischen Grundlagen zusätzlich in einem Grundlagenkurs.
2. **Mechanik:** Eine Masse von 4 kg wird horizontal mit 12 N angetrieben, Reibung entgegen der Bewegung 4 N. Berechne die Beschleunigung. Wiederholung: [Dynamik](30-M02-L01.md).
3. **Elektronik:** Zwei Widerstände 2 kΩ und 4 kΩ liegen in Reihe an 12 V. Bestimme den Strom und die Spannung über 4 kΩ. Wiederholung: [Schaltung](30-M03-L01.md).
4. **Differentialgleichung:** Für $\dot y=-2y$, $y(0)=3$ bestimme $y(0.5)$ (Zeit in s, Koeffizient in s⁻¹). Führe einen expliziten Euler-Schritt mit 0,1 s durch. Wiederholung: [Dynamik und Regelung](30-M02-L03.md).
5. **Programmierung und Abtastung:** Ein periodischer Task läuft alle 5 ms und benötigt maximal 1 ms pro Ausführung auf einem einzelnen Prozessor. Wie viele Freigaben liegen in [0, 1 s), wenn die erste bei 0 erfolgt? Wie hoch ist seine isolierte Auslastung? Wiederholung: [Echtzeit](30-M07-L02.md).
6. **Regelung:** Ein normierter Einheitsrückführkreis hat statische Streckenverstärkung 2 und Proportionalreglerverstärkung 3. Bestimme die statische Führungsverstärkung bei negativer Rückkopplung. Was kann daraus über Stabilität gefolgert werden? Wiederholung: [Regelung](30-M06-L01.md).

**Lösungen:** 1. $x=2$, $y=1$; Koeffizientenmatrix mit Zeilen (2, 1) und (1, −1), Determinante −3. 2. 2 m/s². 3. 2 mA, 8 V. 4. $y=3e^{-2t}$ bei Zeitmaß in s, $y(0.5)\approx1.104$; Euler: 2,4. 5. 200 Freigaben, 20 %; kein Beleg für Einhaltung von Fristen bei weiteren Tasks. 6. $6/7\approx0.857$; nur statische Aussage, keine Stabilitätsgarantie ohne Dynamikmodell.

**Auswertung:** Markiere jede Aufgabe als selbstständig gelöst, mit Hilfe gelöst oder offen. Wiederhole die betreffende Grundlage und löse anschließend eine Aufgabe mit veränderten Parametern. Prüfe vor M21–M30 zusätzlich Zustandsraumrechnung, Statistik, numerische Simulation und den Umgang mit reproduzierbaren Mess- oder Simulationsdaten. Praktische Labor-, Konstruktions- und Programmierkompetenz muss gesondert nachgewiesen werden. Die Universität Stuttgart verlangt für den Master fachlich gleichwertige Bachelor-Kompetenzen; dieser selbst erstellte Test ist weder ein offizieller Zulassungstest noch ein Nachweis akademischer Leistungen. Siehe [Quellenverzeichnis](60-Sources.md).

- [Universität Stuttgart – Mechatronik M.Sc.](https://www.uni-stuttgart.de/studium/studienangebot/Mechatronik-M.Sc.-00001/) · Zugangsvoraussetzungen / admission requirements; diagnostic is original · Zuletzt abgerufen: 2026-11-29 · Domainfreigabe offen

## Kernpfad und Projekt {#S2}

1. Starte mit [Systementwurf](30-M01-L01.md) und [Dynamik](30-M02-L01.md). Zeichne den Signalpfad und leite die Kraftbilanz ab.
2. Arbeite [Schaltung](30-M03-L01.md), [Messkette](30-M04-L01.md) und [Motor](30-M05-L01.md) durch. Führe ein gemeinsames Fehler-, Spannungs- und Kraftbudget.
3. Verbinde [Regelung](30-M06-L01.md), [Echtzeit](30-M07-L01.md) und [Automatisierung](30-M08-L01.md). Lege fest, was bei einer überschrittenen Zeitgrenze beobachtet werden soll.
4. Gehe über die [Bewegungsplanung](30-M09-L01.md) zur [Identifikation](30-M10-L01.md) und zum [Projekt](30-M10-L03.md). Bewahre die fünf Simulationsbefunde und eine Abweichungsanalyse auf.

## Vertiefungswege {#S3}

**Vertiefung Regelung:** Beginne bei [PI-Auslegung](30-M06-L02.md). Stelle die Mechanik als Zustandsraum mit Zustand $(x,v)$ dar, untersuche die Beobachtbarkeit aus Position und vergleiche die Geschwindigkeitsdifferenz mit einem einfachen Beobachter. Das Quellenverzeichnis nennt Kapitel 7 und 8 in *Feedback Systems*.

**Vertiefung Bewegung:** Variiere bei [Kinematik](30-M09-L02.md) Längen und Zielpunkte. Zeichne den erreichbaren Bereich, kontrolliere Gelenkgrenzen und kartiere kleine Werte von $|\det J|$ mit [Singularitäten](30-M09-L03.md).

**Vertiefung Echtzeit:** Ergänze den [Zeitnachweis](30-M07-L02.md) um eine begründete Blockierzeit, variierende Datenalter und eine kurze Testmatrix. Eine Projektaufgabe auf Hochschulniveau kann zusätzlich Parameteridentifikation aus gemessenen Daten, HIL oder Mehrgrößenregelung umfassen.

## Selbstprüfung zum Abschluss {#S4}

Du bist mit dem Kernpfad fertig, wenn du eine Gleichung aus einer Skizze ableiten, ein Toleranzfenster auswerten und die Unterschiede zwischen den fünf Projektbefunden erklären kannst. Dokumentiere für jede Annahme einen Test oder eine Konsequenz. Die Quellen für Vertiefungen und Curricula stehen im [Quellenverzeichnis](60-Sources.md).

## Erweiterter Bachelor- und Master-Pfad {#S5}

M11–M20 vertiefen Mechanik, Mathematik, Elektronik, Antriebe, Echtzeit, Messtechnik, Automation, FEM und Mikromechatronik. M21–M24 verbinden diese Kenntnisse in Labor und Entwurf. Für das Master-Profil wähle M25 Regelung, M26 Robotik, M27 Zuverlässigkeit, M28 adaptive Strukturen oder M29 eingebettete Systeme. Bearbeite anschließend [M30 Forschungsprojekt](30-M30-L01.md) mit Referenzdaten, Baseline und Sensitivitätsprüfung. Das Selbststudium ersetzt keine Hochschul-Laborleistung.
