---
title: Qwen4-35B-A3B-NVFP4 neu im AI-Hosting
date: 2026-12-07
---
Ab sofort ist das Modell Qwen4-35B-A3B-NVFP4 im AI-Hosting nutzbar. Das Modell hat 35 Milliarden Parameter, pro Token rechnen davon nur etwa 3 Milliarden (Mixture of Experts). Deshalb antwortet es besonders schnell, auch bei langen Eingaben.

- Kontextfenster mit 1.048.576 Token: Ganze Codebasen, Dokumentsammlungen oder lange Agent-Verläufe passen in eine Anfrage.
- Ausgabe: bis zu 262.144 Token pro Anfrage
- Eingabe und Funktionen: Text und Bilder als Eingabe, Tool-Calling und strukturierte Ausgabe per JSON-Schema
- Reasoning: vier Stufen, wählbar über reasoning_effort: xhigh, high (Standard), low und off
- Lizenz: Apache 2.0

Das Modell ist noch in der Testphase, Verhalten und Funktionen können sich ändern. Für den Produktivbetrieb empfehlen wir dir Modelle mit dem Status Stable oder LTS.

Details, Codebeispiele und Hinweise zum Umstieg von Qwen3.6 findest du in der [Dokumentation](https://developer.mittwald.de/de/docs/v2/platform/aihosting/models/qwen4-35b-a3b-nvfp4).
