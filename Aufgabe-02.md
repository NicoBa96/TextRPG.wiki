
[Home](home) --- [Vorherige Aufgabe: 01](Aufgabe-01) --- [Nächste Aufgabe: 03](Aufgabe-03)

---
# Aufgabe 02: Navigation in der Spielwelt

## Teil 1: Spielerklasse erstellen
- Erstelle eine `Player`-Klasse mit den folgenden Eigenschaften:
  - `Name` (string): Der Name des Spielers.
  - `Steps` (int): Die aktuell zurückgelegten Schritte des Spielers.
  - `Health` (int): Die aktuellen Lebenspunkte des Spielers.
  - `Location` (string): Der aktuelle Standort des Spielers.
  - Weite Eigenschaften die für dich sinnvoll erscheinen.

## Teil 2: Weltgestaltung mit einem Graphen
- Entwerfe eine Spielwelt, die als Graph organisiert ist. Jeder Ort auf der Welt sollte durch einen Knoten im Graphen repräsentiert werden.
- Definiere mindestens 10 verschiedene Orte auf der Welt, z.B., "Stadtzentrum", "Waldlichtung", "Berggipfel", usw.
- Jeder Ort soll folgende Eigenschaften haben: Name, Beschreibung
- Verknüpfe die Orte miteinander (Kanten im Graph), um die möglichen Bewegungen des Spielers darzustellen.
- Nicht jede Verknüpfung ist bidirektional.
- Jede Verknüpfung hat ein Gewichtung. Diese Gewichtung entspricht der Anzahl der Schritte, die benötigt werden um diesen Ort zu erreichen.

## Teil 3: Runden-basierten Modus im Spiel implementieren
- Der Spieler kann Runden weise entscheiden, was er machen möchte.
- Jede Runde soll die Charakter anzeige des Spielers und der jetzige Standort ausgegeben werden.

## Teil 4: Bewegungssystem implementieren
- Implementiere ein Bewegungssystem, das es dem Spieler ermöglicht, zwischen den benachbarten Orten zu reisen.
- Gib dem Spieler jede Runde ein Menü, das ihm die verfügbaren Orten zum Reisen anzeigt.
- Lasse den Spieler seine Wahl treffen und aktualisiere seinen Standort entsprechend. Gebe dann die Beschreibung des Ortes aus. Rechne ebenfalls die benötigten Schritte dem Spieler an.

## Hinweise
- Achte darauf, dass die Spielerklasse und die Weltstruktur sauber und gut strukturiert sind. Benutze Klassen zum Modellieren.
- Implementiere Fehlerprüfungen, um sicherzustellen, dass der Spieler nur gültige Orte wählen kann.

Diese Übungsaufgabe legt den Grundstein für die Navigation in der Spielwelt und ermöglicht dir, deine Kenntnisse in der Implementierung von Klassen, Graphen und Benutzerinteraktionen zu vertiefen.

---

[Home](home) --- [Vorherige Aufgabe: 01](Aufgabe-01) --- [Nächste Aufgabe: 03](Aufgabe-03)