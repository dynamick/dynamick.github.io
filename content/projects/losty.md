---
title: "Losty.me"
description: "La bacheca globale di oggetti smarriti e ritrovati, con mappa interattiva, privacy visiva e verifica della proprietà tramite AI."
weight: 2
logo: "images/projects/losty/icon.png"
logo_full: "images/projects/losty/logo-dark.png"
image: "images/projects/losty/home-map.jpg"
tags: ["React", "TypeScript", "Vite", "Supabase", "Gemini 2.5 Flash", "Vercel"]
external_url: "https://losty.dynamick.it"
repo: "https://github.com/dynamick/losty.me"
---

Losty.me nasce per mettere in contatto chi trova un oggetto con il suo legittimo proprietario, senza esporre pubblicamente i dettagli che ne provano il possesso e senza rendere visibile l'email di chi l'ha ritrovato.

## Come funziona

- **Mappa interattiva e ricerca.** Gli oggetti ritrovati sono geolocalizzati su OpenStreetMap e filtrabili per parola chiave, zona e categoria.
- **Privacy visiva.** Le miniature pubbliche sono offuscate con un effetto a «mosaico satinato»: restano silhouette e colori, ma i dettagli identificativi (testi, loghi, seriali) vengono eliminati.
- **Verifica della proprietà con AI.** Prima di mostrare la foto nitida e il modulo di contatto, un assistente basato su Gemini pone domande sui dettagli segreti del ritrovamento. Solo a verifica superata si sblocca il contatto, che arriva senza esporre l'email.

## Lo stack

- Frontend in React 18 e TypeScript, costruito con Vite e Tailwind CSS.
- Backend su Supabase: database con Row Level Security, autenticazione, storage delle immagini ed Edge Functions.
- AI con Gemini 2.5 Flash, invocato solo lato server, e email transazionali con Resend.
- Deploy su Vercel, come PWA installabile.

## Screenshot

![Mappa interattiva e lista oggetti su Losty.me](/images/projects/losty/home-map.jpg)

![Scheda dettaglio di un oggetto su Losty.me](/images/projects/losty/item-detail.jpg)

![Pagina «Come funziona» su Losty.me](/images/projects/losty/how-it-works.jpg)
