---
title: Neues bei Cronjobs
date: 2026-12-03
---
Bisher blieb ein Cronjob, der eine URL aufruft, bei einer Weiterleitung einfach stehen, und eine Antwort wie 504 galt trotzdem als erfolgreich. Jetzt stellst du unter **URL aufrufen → Erweiterte Einstellungen** ein, ob der Cronjob **Weiterleitungen folgen** soll und ob Statuscodes ab 400 als Fehlschlag gelten. Außerdem wählst du zwischen GET und POST, gibst eigene Header mit, etwa einen Token für dein Backend, und steuerst, was im Log landet. Die Vorschau zeigt dir den curl-Befehl, der tatsächlich ausgeführt wird.

Bei neuen Cronjobs sind die empfohlenen Einstellungen schon aktiv. Bestehende Cronjobs laufen unverändert weiter, dort schaltest du sie mit wenigen Klicks selbst ein. Weiterleitungen folgt der Cronjob nur zu https-Adressen, eigene Header gehen dabei auch an andere Hosts, nur `Authorization` und `Cookie` nicht. Ein POST schickt bisher keinen Inhalt mit.

Und eine Änderung bei den Fehler-Mails: Trägst du eine neue E-Mail-Adresse für Benachrichtigungen ein, bekommt sie zuerst einen Bestätigungslink, der 7 Tage gültig ist. Erst danach gehen die Fehler-Mails an diese Adresse, bis dahin weiter an die bisherige. So landen unsere Mails nur in Postfächern, deren Inhaber:innen sie auch haben wollen. Adressen, die schon hinterlegt sind oder ein anderer Cronjob im selben Projekt schon nutzt, musst du nicht noch einmal bestätigen.
