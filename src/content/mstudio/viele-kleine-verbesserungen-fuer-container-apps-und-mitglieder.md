---
title: Viele kleine Verbesserungen für Container, Apps und Mitglieder
date: 2026-12-22
---
In den letzten Monaten haben wir an vielen kleinen Stellen geschliffen, die dir im Alltag Klicks und Rätselraten sparen.

* **Mitglieder durchsuchen und erkennen:** Die Mitgliederlisten von Organisation und Projekt haben ein Suchfeld für Namen und E-Mail-Adressen und zeigen die Adresse hinter der Rolle an, sofern du sie sehen darfst.
* **Cluster und ausgehende IP-Adressen:** Das Dashboard deines Servers zeigt, in welchem Cluster er läuft und aus welchen IP-Bereichen deine Projekte nach außen verbinden, etwa für Firewall-Freigaben.
* **SFTP-Zugangsdaten an der App:** Neben den SSH-Zugangsdaten stehen jetzt auch Port und Pfad für SFTP.
* **Document Root:** Du siehst jetzt den vollen Pfad, zum Beispiel `/html/meine-app/public`.
* **Container-Logs:** Neue Zeilen erscheinen schneller, ohne dass die Ansicht neu lädt.
* **CPU- und RAM-Limits:** Änderst du die Limits eines Containers im mStudio, wirken sie wie die übrigen Einstellungen erst mit dem nächsten Recreate. So bestimmst du selbst, wann er neu startet.
* **Umgebungsvariablen:** Anführungszeichen in Werten bleiben bei Texteingabe und `.env`-Upload jetzt erhalten. Funktioniert ein Passwort nicht, trag es einmal neu ein.
* **Container eindeutig erkennen:** Wo du einen Container auswählst, etwa als Domainziel, und in der Liste deiner Cronjobs steht jetzt der Stack dabei.
* **Stack löschen:** Vorher zeigen wir dir jetzt auch, wie viele Cronjobs davon betroffen sind.

Dich bremst noch etwas aus? [Lass es uns auf GitHub wissen!](https://github.com/mittwald/feature-requests/issues)
