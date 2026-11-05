---
title: "blablabucks"
description: "Ein Live-Taxameter für Meetings: Zeigt in Echtzeit, wie viel Geld ein Meeting verbrennt – inklusive Buzzword-Bingo und Raum-Sync"
date: "2026-10-08"
tags: ["react", "vite", "cloudflare-workers", "durable-objects", "websockets", "tailwind"]
demoURL: "https://blablabucks.dimi.cool"
repoURL: "https://github.com/TheCodeOne/blablabucks"
---

Ein Live-**Taxameter** für Meetings: Zeigt sekundengenau an, wie viel Geld das aktuelle Meeting in Echtzeit verbrennt – mit interaktiven Buzzword-Reaktionen und Live-Teilnehmer-Synchronisation.

## 🎯 Warum blablabucks?

Meetings kosten Geld – oft viel mehr, als den Teilnehmern bewusst ist. **blablabucks** visualisiert diese Kosten transparent und spielerisch in Echtzeit, um Meetings fokussierter, kürzer und unterhaltsamer zu machen.

## 🚀 Features

- ✅ **Dynamische Rollen:** Erstelle und passe Rollen an (z. B. Manager, Dev, PO) mit individuellen Stundensätzen und Icons.
- ✅ **Live-Anpassung:** Quick-Settings-Panel mit `+`/`-`, um Teilnehmerzahlen im laufenden Meeting anzupassen. Die Burn-Rate passt sich ab dieser Sekunde an.
- ✅ **Team-Presets:** Speichere wiederkehrende Teilnehmer-Konstellationen (z. B. "Daily Standup", "Management Sync"), um sie mit einem Klick zu laden.
- ✅ **Echtzeit-Raum-Sync:** Bidirektionale Live-Synchronisation über Cloudflare Durable Objects und WebSockets.
- ✅ **Buzzword Bingo:** Teilnehmer können Buzzwords sammeln und antippen:
  - **Tally Counter:** Aggregierter Zähler mit 5 Sekunden Cooldown.
  - **Reaktionsblasen:** Schwebende Blasen mit `"<Word>" · <Persona>`.
- ✅ **Teilnehmer-Identitäten & Präsenz:** Lustige Corporate-Personas (z. B. "Sleepy Stakeholder", "Agile Llama") mit anpassbaren Badges und Live-Teilnehmerzähler.
- ✅ **Host-Controls:** Der Host kann Buzzwords vor dem Teilen oder live während des Meetings aktivieren/deaktivieren.
- ✅ **Zeitreise / Back-fill:** Vergangene Minuten nachtragen, falls die App erst mitten im Meeting gestartet wurde.
- ✅ **Robuster State:** Übersteht Tab-Wechsel, Hintergrund-Drosselung und Browser-Reloads. Die Kosten werden deterministisch anhand absoluter Zeitstempel berechnet.

## 🛠 Tech-Stack

- **Frontend:** React 19, Vite, Tailwind CSS v4, Base UI, Motion, Lucide Icons
- **Backend / Realtime:** Cloudflare Workers & SQLite-backed Durable Objects (`new_sqlite_classes`), WebSockets
