---
title: API-Token jetzt auch pro Projekt
date: 2026-12-01
---
Ab sofort kannst du API-Tokens anlegen, die nur auf ein einziges Projekt zugreifen. Bisher hing jede Automatisierung an einem persönlichen API-Token und konnte damit alles, was du auch kannst, in allen deinen Projekten und Organisationen. Für eine Deployment-Pipeline, ein Terraform-Setup oder ein Skript beim Kunden war das deutlich mehr Zugriff als nötig.

Du findest die Projekt-API-Tokens im Projekt unter **Einstellungen**. Für jedes Token legst du pro Bereich fest, ob es nur lesen oder auch schreiben darf, etwa für Apps, Datenbanken, Domains, Cronjobs, Backups, Container oder SSH-User. Ein Ablaufdatum ist optional. Leg am besten für jede Anwendung ein eigenes Token an: Dann siehst du im Aktivitätslog genau, welches Token was geändert hat, und kannst einen Zugang gezielt widerrufen, ohne die anderen anzufassen.

Ein paar Dinge solltest du wissen: Das Token wird dir nur einmal angezeigt. Berechtigungen und Ablaufdatum lassen sich nachträglich nicht ändern, dafür legst du einfach ein neues an. Noch nicht jede API-Route kommt mit Projekt-Tokens zurecht. Wenn du Domains abfragst, gib zum Beispiel die Projekt-ID mit. Für Container-Deployments brauchst du an einer Stelle vorerst noch ein persönliches Token. Hakt bei dir etwas? [Sag uns auf GitHub Bescheid.](https://github.com/mittwald/feature-requests/issues)
