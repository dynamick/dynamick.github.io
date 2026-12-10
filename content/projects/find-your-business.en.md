---
title: "ZonaViva"
description: "An application that finds business opportunities by analysing population density and the distribution of existing services in an area. It suggests the businesses that are missing, based on geographic gaps and demographic data."
weight: 4
logo: "images/projects/zonaviva/icon.png"
image: "images/projects/zonaviva/mappa-opportunita.jpg"
logo_full: "images/projects/zonaviva/logo-dark.png"
tags: ["React", "TypeScript", "Vite", "Leaflet", "Gemini"]
external_url: "https://zonaviva.ai.studio/"
repo: "https://github.com/dynamick/find-your-business"
---

ZonaViva answers a simple question: in a given area, which business is missing? By combining population density with the map of services already present, the app highlights the gaps on the territory and suggests the businesses best suited to fill them.

## How it works

- **Interactive map.** The area of interest is explored on a Leaflet map, with the existing services already geolocated.
- **Gap analysis.** The comparison between population and supply shows where a type of service is under-represented.
- **Demo data.** Population and existing businesses are sample data built into the app, not yet connected to real sources.
- **AI suggestions.** Gemini integrates the analysis and proposes the most sensible businesses for each area.

## Stack

- Frontend in React and TypeScript, built with Vite.
- Maps with Leaflet.
- Suggestions with the Google Gemini SDK (`@google/genai`).

## Screenshots

![Business ROI simulator with sensitivity analysis](/images/projects/zonaviva/cruscotto-roi.jpg)

![Comparison of formats by store size](/images/projects/zonaviva/confronto-formati.jpg)

![Map with an opportunity heatmap around the analysis point](/images/projects/zonaviva/mappa-opportunita.jpg)
