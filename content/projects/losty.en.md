---
title: "Losty.me"
description: "The main problem of online Lost & Found services is connecting whoever finds an item with its rightful owner without publicly exposing the details that prove ownership. Losty.me solves it: the AI asks for the details, analysing the photo automatically."
weight: 2
logo: "images/projects/losty/icon.png"
logo_full: "images/projects/losty/logo-dark.png"
image: "images/projects/losty/cover.jpg"
tags: ["React", "TypeScript", "Vite", "Supabase", "Gemini 2.5 Flash", "Vercel"]
external_url: "https://losty.dynamick.it"
repo: "https://github.com/dynamick/losty.me"
---

The main problem of every online Lost & Found service is connecting whoever finds an item with its rightful owner without publicly exposing the details that prove ownership. Losty.me solves this problem: the AI asks for the details of the item, analysing the photo automatically, and the email address of the person who found it is never made public.

## How it works

- **Interactive map and search.** Found items are geolocated on OpenStreetMap and can be filtered by keyword, area and category.
- **Visual privacy.** Public thumbnails are obscured with a «satin mosaic» effect: silhouettes and colours remain, but identifying details (text, logos, serial numbers) are removed.
- **AI ownership verification.** Before the sharp photo and the contact form are shown, a Gemini-based assistant asks questions about the secret details of the find. Contact is unlocked only once the verification is passed, and it arrives without exposing the email address.

## Stack

- Frontend in React 18 and TypeScript, built with Vite and Tailwind CSS.
- Backend on Supabase: database with Row Level Security, authentication, image storage and Edge Functions.
- AI with Gemini 2.5 Flash, invoked only on the server side, and transactional emails with Resend.
- Deployed on Vercel, as an installable PWA.

## Screenshots

![Interactive map and item list on Losty.me](/images/projects/losty/home-map.jpg)

![Item detail page on Losty.me](/images/projects/losty/item-detail.jpg)

!["How it works" page on Losty.me](/images/projects/losty/how-it-works.jpg)
