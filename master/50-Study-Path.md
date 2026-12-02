---
document_id: "university_theoretical_computer_science_de:studienweg"
series_id: "university_theoretical_computer_science_de:_index"
series_part: 188
document_version: "0.1.28"
created: "2026-11-28"
updated: "2026-11-29"
title: "Studienweg"
author: "Stephan Kühn"
document_type: "Studienweg"
project_name: "Learning Courses"
course: "Theoretische Informatik"
language: "de"
group: "Theoretische Informatik"
study_level: "Bachelor/Master"
study_role: "Lernweg"
categories: ["Bildung/Lernkurse", "Hochschule/Theoretische Informatik"]
keywords: ["Studienweg"]
website: "https://monowlith.com"
github: "https://github.com/monowlith-com/learning-courses-university-theoretical-computer-science-de"
license: "CC BY-NC-SA 4.0 International"
---

# Studienweg

## Reihenfolge {#S1}

Arbeite die verfügbaren Lektionen in Reihenfolge durch. Formuliere vor dem Aufklappen der Lösungen eigene Beweise. Alle 21 Module liegen als Entwurf vor; die fachliche und technische Endprüfung bleibt offen.

[_Kursübersicht_](20-Overview.md)

## Curriculare Ergänzungen {#S2}

Arbeite nach M4-L8 die beiden Berechenbarkeitslektionen, nach M6-L10 die vier Algorithmiklektionen, nach M11-L8 die CCS-Lektion und nach M12-L8 die Markovketten-Lektion durch:

- [M4-L9 – Sprachhierarchie: LBA und Typ 0](30-M04-L09.md)
- [M4-L10 – LOOP, WHILE und RAM](30-M04-L10.md)
- [M6-L11 – Dynamische Mengen und balancierte Suchbäume](30-M06-L11.md)
- [M6-L12 – Minimale Spannbäume und Union-Find](30-M06-L12.md)

- [M6-L13 – Stringsuche und Suffixstrukturen](30-M06-L13.md)

- [M6-L14 – Backtracking und Branch-and-Bound](30-M06-L14.md)

- [M12-L9 – Markovketten und Zufallswege](30-M12-L09.md)

- [M11-L9 – Prozesskomposition und CCS](30-M11-L09.md)

- [M11-L10 – Probabilistische und zeitbehaftete Modelle](30-M11-L10.md) – erst nach M12-L9 bearbeiten.

- [M8-L8 – Polynomielle Hierarchie und Ladner](30-M08-L08.md)

- [M8-L9 – Zählkomplexität und PP](30-M08-L09.md)

- [M12-L10 – Isolation und randomisierte Reduktionen](30-M12-L10.md)

- [M15-L9 – Parallele Komplexität und Matching](30-M15-L09.md) – nach M12-L10 und M17-L7.

- [M17-L7 – Polynomidentitätstests](30-M17-L07.md)

- [M11-L11 – ω-Automaten und Verifikationsspiele](30-M11-L11.md)

- [M10-L9 – Datenflussanalyse und Fixpunkte](30-M10-L09.md)

- [M9-L9 – Datalog und Beschreibungslogiken](30-M09-L09.md) – nach M9-L3, M9-L5, M10-L9.

- [M14-L8 – Constraint Satisfaction und Struktur](30-M14-L08.md) – nach M14-L3, M14-L4, M6-L14.

- [M12-L11 – Probabilistische Methode und geglättete Analyse](30-M12-L11.md) – nach M12-L2, M12-L3, M12-L9.

- [M13-L9 – Konvexe und robuste Optimierung](30-M13-L09.md) – nach M13-L4, M19-L5.

- [M19-L7 – Markov-Entscheidungsprozesse](30-M19-L07.md) – nach M12-L9, M19-L6.

- [M6-L15 – Modulare Arithmetik und euklidische Algorithmen](30-M06-L15.md) – nach M1-L6, M6-L1.

- [M6-L16 – Polynomalgorithmen und schnelle Fouriertransformation](30-M06-L16.md) – nach M6-L15, M6-L3.

## Brückendiagnostik Bachelor → Master {#S3}

Bearbeite die folgenden sechs Aufgaben ohne Lösungen und erkläre deinen Lösungsweg schriftlich. Je Aufgabe: 2 Punkte für korrektes Ergebnis mit tragfähiger Begründung, 1 Punkt für richtige Idee mit behebbarer Lücke, sonst 0. Die Diagnose ist kursintern und keine Hochschulzulassungsprüfung.

| Bereich | Aufgabe | Wiederholung bei 0–1 Punkten |
|---|---|---|
| Logik | Negiere ∀x ∃y R(x,y). | [M1-L2](30-M01-L02.md), [M9-L3](30-M09-L03.md) |
| Beweise | Beweise 1+…+n=n(n+1)/2 durch Induktion. | [M1-L3](30-M01-L03.md), [M1-L4](30-M01-L04.md) |
| Diskrete Wahrscheinlichkeit | Zwei faire unabhängige Münzwürfe: Wahrscheinlichkeit mindestens eines Kopfs? | [M1-L7](30-M01-L07.md) |
| Automaten | Konstruiere einen DFA für Binärwörter mit gerader Anzahl Einsen. | [M2-L2](30-M02-L02.md), [M2-L7](30-M02-L07.md) |
| Berechenbarkeit | Wenn A≤m B und B entscheidbar ist, warum ist A entscheidbar? | [M4-L1](30-M04-L01.md), [M5-L4](30-M05-L04.md) |
| Komplexität | T(n)=2T(n/2)+n, T(1)=1 für Zweierpotenzen: asymptotische Schranke und Begründung? | [M6-L2](30-M06-L02.md), [M7-L2](30-M07-L02.md) |

**Musterlösungen:** (1) ∃x ∀y ¬R(x,y). (2) Basis n=1; addiere n+1 zur Annahme, erhalte (n+1)(n+2)/2. (3) 1−1/4=3/4. (4) Zustände gerade/ungerade; gerade ist Start und akzeptierend; 0 bleibt, 1 wechselt. (5) Berechne die totale berechenbare Reduktionsfunktion f und entscheide B auf f(x); die Äquivalenz garantiert die Antwort. (6) Auf jeder der log₂ n inneren Ebenen entstehen Kosten n; die n Blätter kosten zusammen n, also T(n)=n(log₂ n+1)=Θ(n log n).

**Auswertung:** 0–5 Punkte: Grundlagenroute M1–M7, danach erneut diagnostizieren. 6–9: jede schwache Kompetenz gezielt nacharbeiten. 10–12: Master-Vertiefungen beginnen, aber jede Aufgabe mit weniger als 2 Punkten wiederholen. Vor M20 zusätzlich komplexe Zahlen, Vektorräume, Skalarprodukte und Matrizenmultiplikation wiederholen; vor M13/M19 Analysis, lineare Algebra und Wahrscheinlichkeit. Beispiel für den Zusatzcheck: Die Matrix [[0,1],[1,0]] vertauscht die Komponenten des Vektors (1,0) zu (0,1). Für ein mathematisch vollständiges Grundlagenstudium sind eigenständige Mathematikangebote erforderlich.

Die RWTH Aachen nennt fachliche Voraussetzungen in theoretischer Informatik und Mathematik und beschreibt individuelle Auflagen bei begrenzten Lücken. Dieses Kursraster ist ein eigener Lernweg, keine Abbildung der dortigen Anerkennungsregeln.


Für das Abschlussprojekt bearbeite zuerst [M21-L5](30-M21-L05.md) und anschließend [M21-L6](30-M21-L06.md).

## Quellen {#S4}

- [RWTH Aachen – Admission requirements](https://sc.informatik.rwth-aachen.de/en/studium/master/informatik/start-ins-studium/) · Zulassungsvoraussetzungen und individuelle Auflagen; Brückendiagnostik · Zuletzt abgerufen: 2026-11-29
