---
title: API-Token jetzt auch pro Projekt
date: 2026-12-01
---
Ab sofort kannst du API-Tokens anlegen, die nur auf ein einziges Projekt zugreifen. Bisher hing jede Automatisierung an einem persönlichen API-Token und konnte damit alles, was du auch kannst, in allen deinen Projekten und Organisationen. Für eine Deployment-Pipeline, ein Terraform-Setup oder ein Skript beim Kunden war das deutlich mehr Zugriff als nötig.

Du findest die Projekt-API-Tokens im Projekt unter **Einstellungen**. Für jedes Token legst du fest, ob es nur lesen oder auch schreiben darf. Ein Ablaufdatum ist optional. Leg am besten für jede Anwendung ein eigenes Token an: Dann siehst du im Aktivitätslog genau, welches Token was geändert hat, und kannst einen Zugang gezielt widerrufen, ohne die anderen anzufassen.
