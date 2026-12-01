---
title: Auslastung pro Container und pro Projekt
date: 2026-12-03
---
Wenn dein Projekt an die Grenze von vCPU oder RAM stößt, war bisher nur zu sehen, dass es knapp wird, aber nicht, wer dafür verantwortlich ist. Jetzt zeigt dir das mStudio genau das: Im Projekt unter **vCPU & RAM** schlüsseln wir die Auslastung nach Containern auf.

Die Diagramme heben die drei Container mit der höchsten CPU- und die drei mit der höchsten RAM-Last hervor, den Rest fassen wir als „Weitere Container“ zusammen. Darunter findest du eine Tabelle mit allen Containern, gruppiert nach Stack, jeweils mit Durchschnitt und Spitze für CPU und RAM. So erkennst du auf einen Blick, ob der Suchindex, der Worker oder doch die Datenbank gerade den Speicher frisst, und kannst gezielt eingreifen, statt auf Verdacht den Tarif zu erhöhen.

Dasselbe gibt es eine Ebene höher: In der Auslastung deines Servers siehst du jetzt, welche Projekte wie viel vCPU und RAM verbrauchen.

Eine Einschränkung vorab: Apps wie WordPress oder TYPO3 zeigen wir zusammengefasst als „Apps (gesamt)“, nicht einzeln. Technisch lassen sie sich nicht sauber trennen, weil sich Apps teilweise Ressourcen teilen. Wenn du die Last einer einzelnen Anwendung genau beobachten willst, lohnt sich ein Blick ins [Container Hosting](https://developer.mittwald.de/docs/v2/platform/workloads/containers): Dort bekommt jeder Container seine eigene Zeile.

Welche Werte oder Zeiträume fehlen dir noch für die Fehlersuche? [Wünsch es dir auf GitHub.](https://github.com/mittwald/feature-requests/issues)
