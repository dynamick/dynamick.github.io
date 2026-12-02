# Piano del nuovo sito — dynamick.it

## Decisioni

- **Dominio**: si mantiene `dynamick.it`.
- **Migrazione articoli**: no. Dal blog WordPress si estraggono solo i dati utili alle pagine nuove (titoli dei progetti, descrizioni, link).
- **Lingua**: solo italiano.
- **Stack** (proposta, da confermare): Hugo + tema PaperMod (o simile) su GitHub Pages, con CNAME su `dynamick.it`.

## Attenzione: cosa succede al blog WordPress

Puntando `dynamick.it` al nuovo sito, il WordPress attuale va offline e i suoi articoli non sono più raggiungibili. Le URL vecchie (es. `/titolo-articolo/`) daranno 404 se non gestite. Opzioni:

1. Tenere WordPress su un sottodominio (es. `archivio.dynamick.it`) come archivio, senza migrarlo.
2. Spegnere WordPress e reindirizzare la home e le pagine principali, accettando che gli articoli spariscano.
3. Esportare il WordPress in HTML statico come archivio, senza convertire gli articoli in Markdown.

Da decidere prima del passaggio DNS.

## Mappa del sito

1. **Home**: foto, bio breve, link ai profili, progetti in evidenza.
2. **Chi sono**: sintesi, competenze, lingue, esperienza.
3. **Progetti**: vedi sezione dedicata sotto.
4. **Open source**: repository GitHub selezionati.
5. **Foto**: galleria (il profilo 500px resta come link esterno).
6. **Contatti**: LinkedIn, GitHub, Hackster, 500px, email.

## Dati estratti

### Profilo

- **Nome**: Michele Gobbi (GitHub `dynamick`, Hackster `dynamick`)
- **Luogo**: Verona, Veneto, Italia
- **Esperienza attuale**: TeamSystem
- **Focus dichiarato su LinkedIn**: applicazioni React di alta qualità (menzione di Milkman)
- **Lingue**: italiano (madrelingua), inglese (working proficiency limitata)
- **Formazione**: Università degli Studi di Verona
- **Hackster**: "Raspberry Pi entusiast", iscritto da febbraio 2017

### Progetti

| # | Progetto | Descrizione | Tecnologie | Link |
|---|---|---|---|---|
| 1 | **Receptionist AI 3D** (nuovo, da LinkedIn) | Prototipo di receptionist AI 3D interattivo. Parla, risponde e esegue comandi naturali ("saluta", "balla", "salta"). Pensato per showroom, reception, front-end di servizi digitali. | React, three.js, Gemini 2.5 Flash, PlayerZero (avatar), Mixamo (animazioni), Convert3D | Demo: https://receptionist-ai-696108077748.us-west1.run.app/ — Codice: https://github.com/dynamick/receptionistAi |
| 2 | **OpenLastMinute** | Marketplace di offerte last-minute per viaggi, ispirato a Pinterest, con integrazione Facebook. Infinite scroll, layout masonry, design responsive. Progettato e sviluppato interamente da Michele. | Ruby on Rails | http://openlastminute.it |
| 3 | **Sagra de l'Anara Pitanara e Maravilia Festival** | Sviluppo e direzione artistica del sito. Ripensato con stile moderno, contenuti riorganizzati in ottica user-centric, immagini evocative. | WordPress | https://www.anarapitanara.it |
| 4 | **App Parco Valle del Menago** | App turistico-naturalistica per il parco di Verona. Mappe tematiche con GPS e beacon Bluetooth BLE per la posizione dei visitatori nei punti di interesse. | Cordova / Ionic | http://www.parcovalledelmenago.it/app |
| 5 | **Orio Center** | Sito del centro commerciale Orio Center (nord Italia). Multilingua, integrazione API per i film al cinema. | Laravel | https://oriocenter.it |
| 6 | **Temi WordPress su ThemeForest** | Autore esclusivo di temi WordPress HTML5 responsive per Envato ThemeForest. | HTML5, WordPress | http://themeforest.net/user/dynamick74 |
| 7 | **Dynamick (blog)** | Blog personale, da sostituire con il nuovo sito (vedi sezione "Attenzione"). | WordPress | https://www.dynamick.it |

### Open source (GitHub `dynamick`)

Repository pinnati: `wpstartboostrap`, `roots`, `perfectcoding`, `multiple-filter-masonry`, `Syntax-Desktop`, `CordovaMagazine`, `receptionistAi`.

### Hackster

- *Phil05: A Raspberry Pi Robot*
- *Colordistance*

## Fasi

1. **Contenuti** (1-2 giorni): testi della home, chi sono, progetti. Foto per la galleria.
2. **Scaffold** (1-2 giorni): repo Hugo, tema, GitHub Actions per il deploy, CNAME su `dynamick.it`.
3. **Pagine progetti**: una pagina per progetto, con immagini e link. Il Receptionist AI 3D è il primo da curare.
4. **Galleria foto**: immagini ottimizzate nel repo, o un CDN se pesano troppo.
5. **Analytics e SEO**: Google Analytics oppure Plausible/Umami, sitemap, meta description, Open Graph.
6. **Passaggio DNS**: dopo la decisione sul blog vecchio, con redirect dove serve.

## Da decidere

- Quale opzione per il blog WordPress (1, 2 o 3 sopra).
- Quali progetti mostrare in home, e quali solo nella pagina progetti.
- Le immagini dei progetti: li hai? Altrimenti li cerchiamo nei repository o nei siti.
