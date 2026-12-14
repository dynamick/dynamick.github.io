---
title: "Flurry Lane"
description: "Un gioco 3D isometrico e rilassante, pensato per Natale: spala la neve nel quartiere, concatena combo fino a 10× e potenzia lo spazzaneve. Grafica e audio sono generati nel browser, senza asset esterni."
weight: 5
image: "images/projects/flury-lane/hero-crossing.jpg"
tags: ["TypeScript", "React", "Three.js", "Vite", "Tailwind CSS", "Web Audio API"]
external_url: "https://flury-lane.dynamick.it/"
repo: "https://github.com/dynamick/Flury-lane"
---

Flurry Lane è un gioco 3D isometrico ambientato al tramonto tra strade in porfido, villette in mattoni, panchine in legno e lanterne calde. Il giocatore guida uno spazzaneve e scolpisce la neve in tempo reale: più strada pulisce di seguito, più sale il moltiplicatore combo.

Il manto nevoso è una griglia 3D che si abbassa sotto la lama e accumula argini ai bordi della carreggiata. Il motore audio è un synth procedurale in Web Audio API: il suono cambia con la neve effettivamente spalata e la scala musicale sale con la combo.

## Come si gioca

- **Quartieri.** Per passare al turno successivo serve almeno l'85% di pulizia; con il 98% si ottiene il bonus Strada Impeccabile. Dal quarto turno il gioco prosegue con cicli invernali infiniti.
- **Garage.** Con le monete raccolte si acquistano cinque potenziamenti (lama, motore, turbo, timer combo e lama riscaldata), ciascuno con cinque livelli. Ogni livello cambia anche il modello 3D dello spazzaneve.
- **Salvataggio locale.** Monete, record e potenziamenti restano nel browser, senza account.

## Galleria

![Lantern Park Square con cumuli di neve e cioccolata calda da raccogliere](/images/projects/flury-lane/lantern-square.jpg)

![Lo spazzaneve potenziato nel Garage di Flurry Lane](/images/projects/flury-lane/garage-plow.jpg)

## Stato

Il gioco è online e giocabile dal browser, anche da smartphone con il tocco.
