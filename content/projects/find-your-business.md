---
title: "ZonaViva"
description: "Un'applicazione che individua le opportunità di business analizzando la densità di popolazione e la distribuzione dei servizi esistenti in un'area. Suggerisce le attività che mancano, in base alle lacune geografiche e ai dati demografici."
weight: 4
logo: "images/projects/zonaviva/icon.png"
image: "images/projects/zonaviva/mappa-opportunita.jpg"
logo_full: "images/projects/zonaviva/logo-dark.png"
tags: ["React", "TypeScript", "Vite", "Leaflet", "Gemini"]
external_url: "https://zonaviva.ai.studio/"
repo: "https://github.com/dynamick/find-your-business"
---

ZonaViva risponde a una domanda semplice: in una certa zona, quale attività manca? Incrociando la densità di popolazione con la mappa dei servizi già presenti, l'app evidenzia i vuoti sul territorio e propone le attività più adatte a riempirli.

## Come funziona

- **Mappa interattiva.** L'area di interesse si esplora su mappa con Leaflet, con i servizi esistenti già geolocalizzati.
- **Analisi delle lacune.** Il confronto tra popolazione e offerta indica dove un tipo di servizio è sotto-rappresentato.
- **Dati dimostrativi.** Popolazione e attività esistenti sono dati di esempio incorporati nell'app, non ancora collegati a fonti reali.
- **Suggerimenti con AI.** Gemini integra l'analisi e propone le attività più sensate per ciascuna zona.

## Lo stack

- Frontend in React e TypeScript, costruito con Vite.
- Mappe con Leaflet.
- Suggerimenti con l'SDK di Google Gemini (`@google/genai`).

## Screenshot

![Simulatore ROI con analisi di sensibilità](/images/projects/zonaviva/cruscotto-roi.jpg)

![Confronto dei formati per dimensione della struttura](/images/projects/zonaviva/confronto-formati.jpg)

![Mappa con heatmap delle opportunità intorno al punto di analisi](/images/projects/zonaviva/mappa-opportunita.jpg)
