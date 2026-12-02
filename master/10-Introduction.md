---
document_id: "university_theoretical_computer_science_de:introduction"
series_id: "university_theoretical_computer_science_de:_index"
series_part: 1
document_version: "0.1.0"
created: "2026-11-29"
updated: "2026-11-29"
title: "Einführung – Theoretische Informatik"
author: "Stephan Kühn"
document_type: "Einführung"
project_name: "Learning Courses"
course: "Theoretische Informatik"
language: "de"
group: "Theoretische Informatik"
study_level: "Bachelor/Master"
study_role: "Einführung"
categories: ["Bildung/Lernkurse", "Hochschule/Theoretische Informatik"]
keywords: ["Theoretische Informatik"]
website: "https://monowlith.com"
github: "https://github.com/monowlith-com/learning-courses-university-theoretical-computer-science-de"
license: "CC BY-NC-SA 4.0 International"
---

# Einführung – Theoretische Informatik {#einleitung}

## Gegenstand der Theoretischen Informatik {#S1}

Die Theoretische Informatik untersucht Berechnung, Information und formale Strukturen mit mathematischen Mitteln. Ihr Gegenstand ist nicht primär ein bestimmter Computer oder eine Programmiersprache, sondern die Frage, was durch wohldefinierte Verfahren dargestellt, entschieden und berechnet werden kann. Ein Algorithmus ist ein präzise beschriebenes Verfahren; ein Berechnungsmodell legt fest, welche elementaren Schritte erlaubt sind. Erst zusammen erlauben sie Aussagen über die Möglichkeiten und Grenzen einer Lösung.

## Warum das Fach notwendig ist {#S2}

Eine funktionierende Implementierung zeigt zunächst nur, dass ein Verfahren auf bestimmten Eingaben brauchbare Ergebnisse liefert. Die Theorie fragt darüber hinaus, ob es auf allen zulässigen Eingaben korrekt arbeitet, wie viel Zeit und Speicher es benötigt und ob überhaupt ein allgemeines Lösungsverfahren existiert. So lassen sich technische Schwierigkeiten von prinzipiellen Grenzen unterscheiden. Diese Unterscheidung ist wichtig, wenn Ressourcen knapp sind, Systeme zuverlässig funktionieren müssen oder Sicherheit von der Schwierigkeit eines Problems abhängt.

## Historische Entwicklung {#S3}

Algorithmisches Denken reicht weit vor elektronische Computer zurück: Der euklidische Algorithmus bestimmt den größten gemeinsamen Teiler durch wiederholte Restbildung. Im 20. Jahrhundert rückten formale Logik und abstrakte Maschinenmodelle die Berechenbarkeit selbst in den Mittelpunkt. Die Unentscheidbarkeit des Halteproblems zeigt, dass auch ein idealisierter Rechner nicht jedes präzise formulierte Problem lösen kann. Die Komplexitätstheorie unterscheidet darüber hinaus lösbare Probleme nach den benötigten Ressourcen. Randomisierte und Quantenmodelle erweitern die Frage, welche Rechenoperationen und Ressourcen verfügbar sind.

## Zentrale Fragestellungen {#S4}

Kann eine Maschine erkennen, ob ein Wort zu einer formal definierten Sprache gehört? Kann ein Verfahren für jedes Programm entscheiden, ob es endet? Ist eine Lösung schneller zu überprüfen als zu finden? Welche Fehlerwahrscheinlichkeit ist bei einem randomisierten Verfahren zulässig? Diese Fragen betreffen unterschiedliche Ebenen: Ausdrucksstärke, Entscheidbarkeit, Aufwand und Güte einer Lösung. Ein negatives Resultat in einem Modell darf nicht ohne Beweis auf ein anderes Modell übertragen werden.

## Grundlagen und Teilgebiete {#S5}

Diskrete Mathematik liefert Mengen, Relationen, Graphen, Logik und Beweistechniken. Automaten und Grammatiken beschreiben Sprachen; Turingmaschinen modellieren allgemeine Berechnung. Berechenbarkeitstheorie untersucht die Existenz von Verfahren, Komplexitätstheorie deren Ressourcenbedarf. Algorithmik konstruiert und analysiert Lösungen; Logik, Semantik und Typentheorie formalisieren Aussagen über Programme. Zufall, Kommunikation und Quanteninformation führen weitere Ressourcen ein. Diese Bereiche verbinden sich etwa in Reduktionen, die ein Problem durch die Lösung eines anderen bearbeiten.

## Methoden und Denkweisen {#S6}

Typisch ist die Abfolge Definition, Beispiel, Behauptung und Beweis. Induktion und Invarianten begründen etwa die Korrektheit einer Schleife; Gegenbeispiele widerlegen eine allgemeine Behauptung. Eine Reduktion überführt Instanzen eines Problems in Instanzen eines anderen und muss die Lösungsbedingung erhalten. Für eine Laufzeitaussage wird zusätzlich der Aufwand der Überführung berücksichtigt. Experimentelle Tests können Fehler finden und Vermutungen stützen, ersetzen aber keinen Beweis für beliebige Eingaben. Die asymptotische Analyse untersucht das Wachstum des Aufwands statt der Laufzeit eines einzelnen Rechners.

## Anwendungen {#S7}

Ein Lexer kann reguläre Sprachen nutzen, um Zeichenfolgen in Token zu zerlegen. Graphalgorithmen bestimmen etwa erreichbare Zustände oder kürzeste Wege. In der formalen Verifikation werden Systemzustände und Anforderungen mathematisch beschrieben; ein Gegenbeispiel kann eine fehlerhafte Ausführung aufzeigen. Kryptographische Sicherheitsargumente verwenden präzise Angreifermodelle und Reduktionen, während Lerntheorie beschreibt, unter welchen Annahmen Stichproben Aussagen über unbekannte Daten erlauben. Die Modelle und ihre Annahmen begrenzen jeweils die Aussagekraft.

## Beziehungen zu anderen Disziplinen {#S8}

Die Mathematik liefert Beweis- und Strukturbegriffe; praktische Informatik setzt Algorithmen und formale Spezifikationen in Software um. Linguistik und Compilerbau verwenden formale Sprachen, Wirtschaftswissenschaften und Operations Research untersuchen Optimierung und strategische Entscheidungen. Wahrscheinlichkeitstheorie verbindet randomisierte Verfahren mit Statistik und maschinellem Lernen. Quanteninformation verbindet Berechnung mit physikalischen Modellen. Die theoretische Analyse ergänzt diese Fachgebiete, ersetzt aber weder empirische Messung noch domänenspezifische Sachkenntnis.

## Offene Fragen und Herausforderungen {#S9}

Eine zentrale offene Frage ist P versus NP: Es ist nicht bekannt, ob alle Entscheidungsprobleme mit effizient überprüfbaren Zertifikaten auch deterministisch in Polynomialzeit lösbar sind. Weitere Herausforderungen betreffen die nachweisbaren Grenzen randomisierter und quantenbasierter Berechnung sowie den Umgang mit großen Zustandsräumen in der Verifikation. Ein nachgewiesener Vorteil für eine spezielle Problemfamilie ist keine allgemeine Überlegenheit eines Rechenmodells. Die Unterscheidung zwischen bewiesenem Satz, offener Frage und bedingter Aussage ist daher wesentlich.

## Ausblick {#S10}

Die Theoretische Informatik verbindet Konstruktion und Grenznachweis: Sie entwickelt Verfahren, begründet ihre Eigenschaften und untersucht, wann bestimmte Ziele nicht erreichbar sind. Dadurch entsteht ein gemeinsamer Rahmen für unterschiedliche technische Aufgaben. Die [Kursübersicht](20-Overview.md) zeigt, wie die Grundlagen, die weiterführenden Fachgebiete und die Abschlussprojekte aufeinander aufbauen.

## Quellen {#S11}

- [MIT 6.1200J – Mathematics for Computer Science (2024), Syllabus](https://ocw.mit.edu/courses/6-1200j-mathematics-for-computer-science-spring-2024/pages/syllabus/) · Course Description: diskrete Grundlagen und Beweismethoden · Zuletzt abgerufen: 2026-11-29
- [MIT 6.045J – Automata, Computability, and Complexity (2011), Syllabus](https://ocw.mit.edu/courses/6-045j-automata-computability-and-complexity-spring-2011/pages/syllabus/) · Course Description / List of Topics: historische Einordnung, Modelle und Fachgrenzen · Zuletzt abgerufen: 2026-11-29
- [MIT 18.404J – Theory of Computation (2020), Syllabus](https://ocw.mit.edu/courses/18-404j-theory-of-computation-fall-2020/pages/syllabus/) · Course Outline: Berechenbarkeit, Reduktionen, Komplexität und P versus NP · Zuletzt abgerufen: 2026-11-29
- [Universität des Saarlandes – Verification](https://dcms.cs.uni-saarland.de/v/) · Contents: Modellprüfung und Zustandsraumproblem · Zuletzt abgerufen: 2026-11-29
