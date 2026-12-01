---
title: Fehler mit KI analysieren lassen
date: 2026-12-04
---
Ein Cronjob schlägt fehl, ein Container startet nicht oder ein App-Update bricht ab, und im Log stehen hunderte Zeilen, von denen nur eine wirklich zählt. Diese Zeile zu finden und zu verstehen, kostet oft mehr Zeit als die eigentliche Lösung. Dabei hilft dir jetzt an drei Stellen im mStudio eine KI-Analyse.

- **Cronjobs:** Bei einer fehlgeschlagenen Ausführung findest du in der Historie die AI-Log-Analyse. Diese Funktion gibt es schon eine Weile, inzwischen antwortet sie auch auf Englisch, wenn dein mStudio auf Englisch eingestellt ist.
- **Container:** In den Logs eines Containers startest du die Analyse mit **Mit AI analysieren**.
- **App-Updates:** Schlägt ein Update fehl, öffnest du über **Fehlermeldung anzeigen** die Meldung, und die Analyse startet automatisch.

Du bekommst jeweils eine kurze Einschätzung, was wahrscheinlich schiefgelaufen ist, und einen konkreten Vorschlag zur Behebung, wo nötig mit Code-Beispiel. Wir berücksichtigen dabei auch den Kontext, also etwa den Befehl und das Intervall des Cronjobs oder Image und Startbefehl des Containers.

Die Analyse läuft über unser [AI Hosting](https://www.mittwald.de/mstudio/ai-hosting) auf KI-Modellen, die wir in unserem eigenen Rechenzentrum in Deutschland betreiben. Deine Logs verlassen also nicht unsere Infrastruktur. Wie bei jeder KI gilt: Die Analyse ist ein Vorschlag, kein Urteil. Und weil Logs manchmal mehr enthalten, als man denkt, schreib Passwörter und Tokens am besten gar nicht erst hinein. Wie hilfreich sind die Vorschläge für dich? [Erzähl es uns auf GitHub.](https://github.com/mittwald/feature-requests/issues)
