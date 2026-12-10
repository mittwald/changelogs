---
title: cohere-transcribe-2.0 im AI-Hosting
date: 2026-12-10
---
Im AI-Hosting steht ab sofort cohere-transcribe-2.0 bereit. Es löst cohere-transcribe-03-2026 ab und macht in allen 14 unterstützten Sprachen weniger Fehler: im Mittel 3,84 % statt 6,33 % Wortfehlerrate, auf Deutsch 2,06 % statt 3,40 %.\

- Groß- und Kleinschreibung und Satzzeichen in jedem Transkript, Zahlen öfter als Ziffern
- Leise Aufnahmen kommen in allen Antwortformaten nicht mehr leer zurück
- Sprechertrennung, Wort-Zeitstempel und Untertitel als `srt` oder `vtt`, wie bisher
- Aufnahmen bis 95 Minuten und 25 MB pro Anfrage
- Gleicher Preis, gleiche Parameter, gleiche Antwortformate

\
\
Bestehende Integrationen laufen ohne Änderung weiter: Anfragen an `cohere-transcribe-03-2026` landen automatisch bei cohere-transcribe-2.0. Den Modellnamen könnt ihr umstellen, wann es euch passt.\
\
Das Modell ist in der Testphase. Verhalten und Funktionsumfang können sich noch ändern. Für den Produktivbetrieb empfehlen wir Modelle mit dem Status Stable oder LTS.\
\
Details, Messwerte je Sprache und Codebeispiele: [https://developer.mittwald.de/de/docs/v2/platform/aihosting/models/cohere-transcribe-2-0](https://developer.mittwald.de/de/docs/v2/platform/aihosting/models/cohere-transcribe-2-0)
