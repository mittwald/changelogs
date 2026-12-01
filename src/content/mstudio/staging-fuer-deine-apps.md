---
title: Staging für deine Apps
date: 2026-12-02
---
Ein Plugin-Update testen, ein neues Theme ausprobieren oder ein Major-Update vorbereiten, ohne dass die Live-Seite davon etwas mitbekommt: Dafür gibt es im mStudio seit September ein eingebautes Staging. Bisher hieß Staging im mStudio, eine App zu kopieren und die Domains danach von Hand umzustellen. Das erledigt jetzt ein Klick.

Unter **Staging und Kopie** an deiner App legst du mit **Staging anlegen** eine Kopie inklusive Dateien, Datenbank und Cronjobs an, erreichbar unter einer eigenen Domain oder Subdomain. Bist du mit deinen Änderungen zufrieden, klickst du auf **Live schalten**. Dann zeigen alle Domains der Ursprungs-App auf die Staging-App. Die bisherige App bleibt als „Archiv: …“ erhalten, falls du noch etwas nachschauen musst. Löschen kannst du sie, wenn du sie nicht mehr brauchst. Willst du das Staging stattdessen als eigenständige App behalten, wählst du **Staging auflösen**.

Das Staging gibt es für die gängigen CMS, Shops und Web-Apps wie WordPress, TYPO3, Contao, Joomla!, Drupal, Shopware, Magento, PrestaShop, Matomo, Moodle und Nextcloud. Für eigene PHP-, Node.js- oder Python-Apps ist es nicht verfügbar, weil wir dort zum Beispiel die Zugangsdaten zur Datenbank nicht zuverlässig anpassen können.

Wichtig für Shops und Seiten mit Nutzerinhalten: Nach dem Anlegen gleichen wir keine Daten zwischen Live- und Staging-App ab. Bestellungen, Kommentare oder Registrierungen, die in der Zwischenzeit auf der Live-Seite eingehen, fehlen nach dem Live schalten. Plane den Wechsel deshalb mit kurzem Abstand zum Anlegen oder übernimm neue Daten vorher selbst. Auch die Cronjobs werden mitkopiert und laufen auf beiden Apps. Prüfe also, ob das Staging zum Beispiel E-Mails verschicken soll.

Fehlt dir beim Staging noch etwas, etwa ein Abgleich der Daten oder Staging für weitere Apps? [Sag es uns auf GitHub](https://github.com/mittwald/feature-requests/issues), dort sammeln wir die Wünsche für die nächsten Schritte.
