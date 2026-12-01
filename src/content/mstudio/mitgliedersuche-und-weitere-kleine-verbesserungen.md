---
title: Mitgliedersuche und weitere kleine Verbesserungen
date: 2026-12-08
---
In den letzten Monaten haben wir an vielen kleinen Stellen geschliffen. Einzeln ist keine davon einen eigenen Eintrag wert, zusammen sparen sie dir im Alltag einiges an Klicks und Rätselraten.

* **Mitglieder durchsuchen:** Die Mitgliederlisten von Organisation und Projekt haben ein Suchfeld. Du findest Mitglieder über ihren Namen und, sofern du sie sehen darfst, über ihre E-Mail-Adresse. Offene Einladungen findest du über die E-Mail-Adresse.
* **Cluster und ausgehende IP-Adressen:** Im Dashboard von Server und Projekt siehst du, in welchem Cluster dein Projekt läuft und mit welchen IP-Adressen es nach außen verbindet. Praktisch, wenn du eine Störungsmeldung einordnen oder eine Firewall beim Kunden freischalten willst.
* **Einladungen ohne Konto:** Wer eingeladen wird und noch kein mStudio-Konto hat, erfährt das jetzt direkt in der Einladungs-Mail.
* **SFTP-Zugangsdaten an der App:** Neben den SSH-Zugangsdaten einer App stehen jetzt auch Port und Pfad für SFTP.
* **Container-Logs:** Neue Zeilen erscheinen schneller und ohne dass die Ansicht neu lädt. Ob Zeitstempel angezeigt werden, merkt sich das mStudio pro Container.
* **Eindeutige Container-Auswahl:** Wo du einen Container auswählst, etwa als Domainziel oder für einen Cronjob, steht jetzt auch der Stack dabei. Gleichnamige Services lassen sich so auseinanderhalten.
* **Stack löschen:** Bevor du einen Stack löschst, zeigen wir dir die Cronjobs, die davon betroffen sind.
* **Weniger Fehlermeldungen:** Solange ein Container noch startet, ist „Neustart“ ausgeblendet. Ein Volume-Mount auf `/` lehnen wir direkt bei der Eingabe ab, statt beim Speichern scheinbar nichts zu tun.

Dir fällt noch etwas auf, das dich im Alltag ausbremst? [Lass es uns auf GitHub wissen!](https://github.com/mittwald/feature-requests/issues)
