---
title: "Sosia"
description: "Un'app Android che ti fa scoprire chi ti assomiglia dall'altra parte del mondo, grazie all'analisi facciale con AI."
weight: 3
image: "images/projects/sosia/banner.jpg"
logo: "images/projects/sosia/icon.png"
tags: ["Kotlin", "Jetpack Compose", "Firebase", "Firebase AI Logic", "Android"]
external_url: "https://sosia.dynamick.it"
play_url: "https://play.google.com/store/apps/details?id=com.aistudio.sosia.krmvqx"
repo: "https://github.com/dynamick/Sosia"
---

Sosia è un'app Android nativa, sviluppata in Kotlin e Jetpack Compose, per rispondere a una curiosità universale: esiste qualcuno dall'altra parte del pianeta con i miei stessi lineamenti?

L'app analizza un ritratto con i landmark facciali e genera una firma facciale con l'AI. Confronta le somiglianze in modo trasparente, mostra un Atlante Globale dei profili e permette di mettersi in contatto con i propri sosia tramite chat privata.

## Come funziona

- **Scansione del volto.** Una mappa geometrica a 9 punti misura proporzioni, simmetria, occhi, naso e linea della mandibola. L'AI genera una scheda descrittiva dei lineamenti.
- **Confronto.** Due foto si confrontano con un punteggio di affinità e il dettaglio delle singole metriche.
- **Atlante Globale.** Chi sceglie di farlo (opt-in) pubblica il proprio profilo su una mappa mondiale, con i match ordinati per somiglianza.
- **Chat e sicurezza.** Messaggi privati in tempo reale, con segnalazione, blocco e cancellazione completa dell'account direttamente dall'app.
- **Fidelizzazione.** Serie giornaliera di check-in, gradi e badge, e promemoria locali opzionali.

## Privacy

Sosia usa solo il selettore foto di sistema, senza permessi ampi sulla galleria. La condivisione del profilo è opt-in, e l'utente può rimuovere il profilo o cancellare l'account in qualsiasi momento. Le informazioni complete sono nella [privacy policy](https://sosia.dynamick.it/privacy.html) e nella [pagina di cancellazione dell'account](https://sosia.dynamick.it/delete-account.html).

## Stato

L'app è disponibile su Google Play.

## Screenshot

![Scansione del volto con la mappa a 9 punti e la firma AI](/images/projects/sosia/scan.jpg "phone") ![Atlante globale dei sosia con mappa e classifica](/images/projects/sosia/atlas.jpg "phone")
